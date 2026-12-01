# Ratcom LoRa Interop Fixes — Implementation Plan

## Context

Ratcom is a C++ ESP32-S3 Cardputer firmware for Reticulum mesh networking over LoRa. It uses the `microReticulum` library (https://github.com/ratspeak/microReticulum.git) — a C++ reimplementation of the Python RNS/LXMF stack.

During live testing with a ReticulumPi node running MeshChat (`<reticulumpi-meshchat-lxmf-address>`) over LoRa (RNode, 3.12 kbps), four issues were identified on the Ratcom side. The ReticulumPi side has already been fixed (announce_cap raised, path_warmer configured, lora_diagnostics plugin added).

**Ratcom LXMF address:** `<ratcom-lxmf-address>`
**Ratcom code:** `~/ratcom/` (kaini-industries fork)

---

## Issue 2a: Delivery proof callbacks not registered on PacketReceipt

### Problem

When Ratcom sends an LXMF message, `sendDirect()` creates a `PacketReceipt` from `packet.send()` but only checks it as a boolean (did send succeed?). It never registers a delivery callback, so even if the recipient sends a proof back, Ratcom ignores it. Messages stay at SENT forever, never reaching DELIVERED.

### Current code

**`src/reticulum/LXMFManager.cpp` lines 237-243** (opportunistic path):
```cpp
RNS::Packet packet(outDest, payloadBytes);
RNS::PacketReceipt receipt = packet.send();
if (receipt) { sent = true; }
```

**Lines 267-274** (status assignment):
```cpp
if (sent) {
    msg.status = LXMFStatus::SENT;
} else {
    msg.status = LXMFStatus::FAILED;
}
```

The `receipt` object is discarded immediately after the boolean check.

### Fix

1. **Store the receipt** and register a delivery callback that fires when the proof arrives.

2. In `LXMFManager.h`, add a receipt tracking structure:
```cpp
// Receipt tracking for delivery proofs
struct PendingReceipt {
    RNS::PacketReceipt receipt;
    RNS::Bytes destHash;
    double timestamp;        // message timestamp for status callback
    unsigned long createdMs; // millis() at creation for timeout cleanup
};
std::vector<PendingReceipt> _pendingReceipts;
static constexpr int MAX_PENDING_RECEIPTS = 8;  // matches build flag RATCOM_MAX_RECEIPTS
static constexpr unsigned long RECEIPT_TIMEOUT_MS = 30000; // 30s for LoRa RTT
```

3. In `sendDirect()`, after `packet.send()`, store the receipt:
```cpp
RNS::PacketReceipt receipt = packet.send();
if (receipt) {
    sent = true;
    // Store receipt for delivery proof tracking
    if ((int)_pendingReceipts.size() >= MAX_PENDING_RECEIPTS) {
        _pendingReceipts.erase(_pendingReceipts.begin()); // evict oldest
    }
    _pendingReceipts.push_back({receipt, msg.destHash, msg.timestamp, millis()});
}
```

4. In `loop()`, poll pending receipts for delivery status:
```cpp
// Check pending receipts for delivery proofs
auto now = millis();
for (auto it = _pendingReceipts.begin(); it != _pendingReceipts.end(); ) {
    if (it->receipt.status() == RNS::Type::PacketReceipt::DELIVERED) {
        Serial.printf("[LXMF] DELIVERED: proof received for %s\n",
                      it->destHash.toHex().substr(0, 8).c_str());
        if (_statusCb) {
            _statusCb(it->destHash.toHex(), it->timestamp, LXMFStatus::DELIVERED);
        }
        it = _pendingReceipts.erase(it);
    } else if (now - it->createdMs > RECEIPT_TIMEOUT_MS) {
        Serial.printf("[LXMF] Receipt timeout for %s (no proof after %lums)\n",
                      it->destHash.toHex().substr(0, 8).c_str(), RECEIPT_TIMEOUT_MS);
        it = _pendingReceipts.erase(it);
    } else {
        ++it;
    }
}
```

**Alternative (if microReticulum supports it):** Check if `PacketReceipt` has a `set_delivery_callback()` method. If so, use callback-based notification instead of polling. The Python RNS PacketReceipt supports this pattern:
```python
receipt.set_delivery_callback(on_delivered)
receipt.set_timeout_callback(on_timeout)
```
If microReticulum mirrors this API, use callbacks. If not, the polling approach above works and avoids callback-context threading issues on ESP32.

**IMPORTANT:** Check the microReticulum `PacketReceipt` class (in `Packet.h`) for:
- `status()` method and return values (DELIVERED, FAILED, SENT, etc.)
- `set_delivery_callback()` / `set_timeout_callback()` methods
- Whether the receipt automatically processes incoming proof packets via `Transport::inbound()`

### Files to modify
- `src/reticulum/LXMFManager.h` — add `PendingReceipt` struct and `_pendingReceipts` vector
- `src/reticulum/LXMFManager.cpp` — modify `sendDirect()` to store receipts, add polling in `loop()`
- `src/config/Config.h` — add `RATCOM_RECEIPT_TIMEOUT_MS` constant (optional)

---

## Issue 2b: Verify microReticulum PROVE_ALL actually generates proofs

### Problem

`ReticulumManager.cpp:224` sets `PROVE_ALL` on the LXMF delivery destination:
```cpp
_destination.set_proof_strategy(RNS::Type::Destination::PROVE_ALL);
```

In Python RNS, when a Destination has `PROVE_ALL` and receives a packet, it automatically calls `packet.prove()` which generates and sends a cryptographic proof back to the sender. **It is unknown whether microReticulum implements this automatic proof generation.**

If microReticulum's `PROVE_ALL` only sets a flag but doesn't actually auto-prove, then every sender (MeshChat, NomadNet, any LXMF client) will see messages to Ratcom as "failed" even though they were delivered.

### Verification steps

1. **Read microReticulum source** — In the microReticulum library (`Destination.h`/`.cpp` or `Packet.h`/`.cpp`), search for:
   - `PROVE_ALL` enum value definition
   - `prove()` method on the Packet class
   - Any code in `Destination::receive()` or `Destination::incoming()` that checks `proof_strategy` and calls `prove()`

2. **Add diagnostic logging** — In `LXMFManager::onPacketReceived()` (line 282), add:
```cpp
Serial.printf("[LXMF-PROOF] Packet received on dest with proof_strategy=%d\n",
              (int)_instance->_rns->destination().proof_strategy());
```

3. **Watch LoRa TX after receiving a message** — When MeshChat sends a message to Ratcom:
   - Ratcom should receive it (RX in LoRa log)
   - Immediately after, Ratcom should transmit a proof packet (TX in LoRa log)
   - If no TX follows the RX, PROVE_ALL is broken

### If PROVE_ALL is broken

Add explicit proof generation in `processIncoming()`. After successfully unpacking and deduplicating the message:

```cpp
// Generate delivery proof if proof strategy requires it
// This mirrors Python RNS's LXMRouter.delivery_packet() which calls
// packet.prove() at line 1818 before processing the message.
if (_rns && _rns->destination().proof_strategy() == RNS::Type::Destination::PROVE_ALL) {
    // The 'packet' parameter from onPacketReceived contains the original
    // RNS::Packet — call prove() on it to send a proof back to the sender
    // NOTE: This may need to happen in onPacketReceived() where we still
    // have the original packet reference, not in processIncoming().
}
```

**The proof must be generated in `onPacketReceived()` (line 282), NOT in `processIncoming()` (line 324)**, because `onPacketReceived()` has the original `RNS::Packet` reference needed for proof generation. By the time `processIncoming()` runs (in the main loop), the packet may be gone.

Modify `onPacketReceived()`:
```cpp
void LXMFManager::onPacketReceived(const RNS::Bytes& data, const RNS::Packet& packet) {
    if (!_instance) return;
    
    // Generate delivery proof BEFORE processing
    // This must happen here while we have the packet reference
    packet.prove();  // If microReticulum supports this
    
    // ... rest of existing code (reconstruct fullData, call processIncoming)
}
```

### Files to modify
- `src/reticulum/LXMFManager.cpp` — add `packet.prove()` call in `onPacketReceived()` if needed
- microReticulum library — may need a bug fix if `PROVE_ALL` is supposed to auto-prove but doesn't

---

## Issue 3: TX queue too small (4 packets)

### Problem

`LoRaInterface.h:38` defines:
```cpp
static constexpr int TX_QUEUE_MAX = 4;
```

When the LoRa radio is busy transmitting, new outgoing packets are queued. With only 4 slots:
- Message packets compete with proof packets, path requests, and announces
- Under load (e.g., sending multiple messages + announce + proof), the oldest packet is silently dropped (FIFO eviction at `LoRaInterface.cpp:59`)
- User messages can be evicted by protocol overhead packets

### Fix

1. **Increase TX_QUEUE_MAX from 4 to 8** in `src/transport/LoRaInterface.h`:
```cpp
static constexpr int TX_QUEUE_MAX = 8;
```

8 is reasonable for ESP32-S3 with 8MB flash. Each queued packet is at most 500 bytes (Reticulum MTU), so 8 × 500 = 4KB worst case — negligible memory impact.

2. **Consider priority queuing** (optional, more complex): Instead of pure FIFO, give user message packets priority over retries/announces. This would require tagging packets with a priority level. Not essential for the first fix, but worth considering for Issue 6 (session degradation).

### Files to modify
- `src/transport/LoRaInterface.h` — change `TX_QUEUE_MAX = 4` to `TX_QUEUE_MAX = 8`

---

## Issue 5: No DELIVERED status in UI + broken status color updates

### Problem (TWO bugs)

**Bug 1 — SENT and DELIVERED indistinguishable:** The status switch in `notifyStatusChange()` uses `Theme::PRIMARY` for both SENT and DELIVERED. The user can't distinguish "transmitted over radio" from "confirmed received by peer."

**Bug 2 — Status updates are silently ignored (the bigger problem):** `notifyStatusChange()` at line 290 searches for chat lines matching `line.color == Theme::WARNING`. But outgoing messages are NEVER created with `Theme::WARNING`:
- `sendCurrentInput()` line 343: `line.color = Theme::PRIMARY;`
- `notifyNewMessage()` line 257: `line.color = Theme::PRIMARY;`
- `refreshMessages()` line 84: `Theme::ERROR` for FAILED, `Theme::PRIMARY` otherwise

So the color check `line.color == Theme::WARNING` **never matches**, and status callbacks (SENT, DELIVERED, FAILED) silently do nothing. This is why the UI doesn't reflect message status changes.

### Current code

**`src/ui/screens/MessageView.cpp` line 343** (in `sendCurrentInput()`):
```cpp
line.color = Theme::PRIMARY;  // BUG: should be WARNING so status updates can find it
```

**Lines 284-305** (in `notifyStatusChange()`):
```cpp
void MessageView::notifyStatusChange(const std::string& peerHex, double timestamp, LXMFStatus status) {
    if (peerHex != _peerHex) return;

    for (int i = _chatLines.size() - 1; i >= 0; i--) {
        auto& line = _chatLines[i];
        if (line.text.find("you>") != std::string::npos && line.color == Theme::WARNING) {
            // ^^^ BUG: never matches because messages start as PRIMARY, not WARNING
            switch (status) {
                case LXMFStatus::SENT:
                case LXMFStatus::DELIVERED:
                    line.color = Theme::PRIMARY;
                    break;
                case LXMFStatus::FAILED:
                    line.color = Theme::ERROR;
                    break;
                default:
                    break;
            }
            break;
        }
    }
}
```

**`src/ui/Theme.h`** color palette:
```
PRIMARY   = #00FF41 (signal green)
SECONDARY = #00CC33 (dimmed green)
WARNING   = #FFFF00 (bright yellow)
ERROR     = #FF3333 (red)
ACCENT    = #00CFFF (cyan)
```

### Fix (two parts)

**Part A — Fix the color matching (Bug 2):**

In `sendCurrentInput()` (line 343), start outgoing messages as WARNING (yellow = pending):
```cpp
line.color = Theme::WARNING;  // was: Theme::PRIMARY
```

In `notifyNewMessage()` (line 257), same for programmatically-added outgoing messages:
```cpp
line.color = Theme::WARNING;  // was: Theme::PRIMARY
```

Now `notifyStatusChange()` can find outgoing pending messages by their WARNING color.

**Part B — Distinct DELIVERED color (Bug 1):**

In `notifyStatusChange()`, update the switch:
```cpp
switch (status) {
    case LXMFStatus::SENT:
        line.color = Theme::SECONDARY;   // Dimmed green = "sent, no proof yet"
        break;
    case LXMFStatus::DELIVERED:
        line.color = Theme::PRIMARY;     // Full green = "confirmed delivered"
        break;
    case LXMFStatus::FAILED:
        line.color = Theme::ERROR;
        break;
    default:
        break;
}
```

Also update `refreshMessages()` line 84 to show status colors for historical messages:
```cpp
// was: (msg.status == LXMFStatus::FAILED) ? Theme::ERROR : Theme::PRIMARY
uint16_t color;
switch (msg.status) {
    case LXMFStatus::QUEUED:
    case LXMFStatus::SENDING:
        color = Theme::WARNING;    break;
    case LXMFStatus::SENT:
        color = Theme::SECONDARY;  break;
    case LXMFStatus::DELIVERED:
        color = Theme::PRIMARY;    break;
    case LXMFStatus::FAILED:
        color = Theme::ERROR;      break;
    default:
        color = Theme::PRIMARY;    break;
}
line.color = color;
```

**Color semantics after the fix:**

| Status | Color | Hex | Visual |
|--------|-------|-----|--------|
| QUEUED | Yellow (WARNING) | #FFFF00 | Pending — waiting to send |
| SENDING | Yellow (WARNING) | #FFFF00 | Radio TX in progress |
| SENT | Dim green (SECONDARY) | #00CC33 | Transmitted, unconfirmed |
| DELIVERED | Full green (PRIMARY) | #00FF41 | Proof received from peer |
| FAILED | Red (ERROR) | #FF3333 | Send failed after retries |

### Files to modify
- `src/ui/screens/MessageView.cpp` — four changes:
  - Line 84: full status color switch in `refreshMessages()`
  - Line 257: `Theme::WARNING` in `notifyNewMessage()`
  - Line 290-301: distinct SENT vs DELIVERED in `notifyStatusChange()`
  - Line 343: `Theme::WARNING` in `sendCurrentInput()`

---

## Implementation Order

| Step | Issue | Risk | Dependency |
|------|-------|------|------------|
| 1 | **5 Bug 2** — Fix WARNING color matching | Low | None — fixes dead code NOW |
| 2 | **2b** — Verify/fix PROVE_ALL | Medium | None — diagnostic first |
| 3 | **3** — TX queue 4→8 | Low | None |
| 4 | **2a** — Receipt delivery callbacks | Medium | Depends on microReticulum PacketReceipt API |
| 5 | **5 Bug 1** — DELIVERED distinct color | Low | Depends on Issue 2a being implemented |

Start with **5 Bug 2** (fix the color matching) — it's a 2-line fix that makes all existing status callbacks actually work. Without it, SENT and FAILED status changes are silently ignored in the UI. Then **2b** (verify PROVE_ALL) because if microReticulum doesn't auto-prove, that's the root cause of the "messages show as failed" problem on the sender side.

---

## Testing

1. **Proof generation test (Issue 2b):** Send a message from MeshChat to Ratcom. Watch Ratcom serial log for:
   - `[LXMF] Queued incoming from ...` (message received)
   - `[LORA_IF] TX ... bytes` shortly after (proof being sent back)
   - If no TX after RX, PROVE_ALL is broken

2. **Delivery callback test (Issue 2a):** Send a message from Ratcom to MeshChat. Watch for:
   - `[LXMF] SENT OK: msgId=...`
   - Then `[LXMF] DELIVERED: proof received for ...` (new log line from fix)
   - MeshChat should show the message as "delivered" not "failed"

3. **TX queue test (Issue 3):** Queue 5+ messages rapidly and watch serial log for:
   - `[LORA_IF] TX queued (N in queue)` — should see up to 8 now
   - No `TX queue full, dropping oldest` until queue exceeds 8

4. **UI color test (Issue 5):** Send a message and observe the color transition:
   - Yellow (QUEUED/SENDING) → Dim green (SENT) → Full green (DELIVERED)
   - If send fails: Yellow → Red (FAILED)
   - **Before Bug 2 fix:** Send a message — it stays green forever (status callback is dead code)
   - **After Bug 2 fix:** Send a message — it starts yellow, then transitions to dim green on SENT

---

## Key Files Reference

| File | Lines | What |
|------|-------|------|
| `src/reticulum/LXMFManager.h` | 52-88 | Message manager class definition |
| `src/reticulum/LXMFManager.cpp` | 126-279 | `sendDirect()` — send flow |
| `src/reticulum/LXMFManager.cpp` | 282-292 | `onPacketReceived()` — receive + proof |
| `src/reticulum/LXMFManager.cpp` | 324-371 | `processIncoming()` — message unpacking |
| `src/reticulum/LXMFManager.cpp` | 25-78 | `loop()` — queue drain, add receipt polling here |
| `src/reticulum/ReticulumManager.cpp` | 217-226 | Destination setup with PROVE_ALL |
| `src/transport/LoRaInterface.h` | 38 | `TX_QUEUE_MAX = 4` |
| `src/transport/LoRaInterface.cpp` | 53-66 | TX queue management, FIFO eviction |
| `src/ui/screens/MessageView.cpp` | 84 | `refreshMessages()` — outgoing msg color (only FAILED vs PRIMARY) |
| `src/ui/screens/MessageView.cpp` | 257 | `notifyNewMessage()` — outgoing line color (PRIMARY, should be WARNING) |
| `src/ui/screens/MessageView.cpp` | 284-305 | `notifyStatusChange()` — status color switch (checks WARNING, never matches) |
| `src/ui/screens/MessageView.cpp` | 343 | `sendCurrentInput()` — sent msg color (PRIMARY, should be WARNING) |
| `src/ui/Theme.h` | 11-25 | Color constants |
| `src/config/Config.h` | 50-58 | Queue and limit constants |

## microReticulum Library (external)

**Source:** https://github.com/ratspeak/microReticulum.git

Key classes to examine:
- `PacketReceipt` — Does it have `status()`, `set_delivery_callback()`, `set_timeout_callback()`?
- `Packet` — Does it have `prove()`?
- `Destination` — Does `PROVE_ALL` trigger auto-proof on packet receipt?

The library is fetched by PlatformIO at build time into `.pio/libdeps/`. If working on a machine with PlatformIO, run `pio pkg install` to fetch it.
