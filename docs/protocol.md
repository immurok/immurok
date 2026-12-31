# immurok BLE Protocol Specification

## Overview

immurok communicates over Bluetooth Low Energy (BLE) using two channels:

1. **HID Keyboard Service** — Standard BLE HID profile. Used for keystroke simulation (screen unlock, pre-auth Enter key). Also serves as a connection anchor so macOS maintains a persistent link.
2. **Custom GATT Service** — Proprietary service for commands, notifications, and data transfer.

All multi-byte integers are **little-endian** unless noted otherwise.

---

## GATT Services

### Custom immurok Service

All custom UUIDs are full-entropy random 128-bit (v4) UUIDs. They deliberately
avoid the Bluetooth Base UUID suffix (`-0000-1000-8000-00805f9b34fb`) and the
SIG Member Service range (`0xFE00–0xFFFF`) for qualification compliance.

| Attribute | UUID | Properties |
|-----------|------|------------|
| Service | `45529919-7668-48f9-b9fe-e4eabe6595d9` | — |
| Command Characteristic | `8a537e1f-3992-4b2c-8b77-8d4e778186e1` | Write (encrypted — bond required), max 64 B |
| Response Characteristic | `76a1660d-8cf6-44d1-b3fc-70486028e289` | Notify + Read (encrypted — bond required), max 64 B |

The command value uses `ENCRYPT_WRITE` and the response value `ENCRYPT_READ`,
with `ENCRYPT_WRITE` on the response CCCD — so only a bonded peer (encrypted
link) can drive the service or subscribe to notifications.

### Device Information Service (Standard)

| Attribute | UUID |
|-----------|------|
| Service | `0x180A` |
| Firmware Revision | `0x2A26` (Read) |

### Battery Service (Standard)

| Attribute | UUID |
|-----------|------|
| Service | `0x180F` |
| Battery Level | `0x2A19` (Read/Notify) |

### OTA Service

Also moved off the SIG Member range (`0xFEE0/0xFEE1`) to random 128-bit UUIDs.

| Attribute | UUID |
|-----------|------|
| Service | `d29005de-1391-4a54-8168-bf4e3c080430` |
| OTA Data Characteristic | `c75f4c30-9a2d-4445-92e0-0e034c53d092` (Read/Write) |

---

## Packet Format

All commands and responses follow:

```
[cmd: 1B][payload_len: 1B][payload: 0–62 B]
```

Maximum packet size: 64 bytes.

---

## Response Codes

| Code | Name | Meaning |
|------|------|---------|
| `0x00` | OK | Success |
| `0x06` | ERR_TIMEOUT | Operation timed out |
| `0x07` | ERR_FP_NOT_MATCH | Fingerprint did not match |
| `0x11` | WAIT_FP | Waiting for fingerprint verification (FP gate) |
| `0xF0` | WAIT_BUTTON | `PAIR_INIT` accepted; waiting for a physical button press |
| `0xF1` | NEEDS_RESET | `PAIR_INIT` rejected — device still holds enrolled fingerprints; factory reset required |
| `0xFD` | BUSY | Device busy (OTA in progress) or invalid state (e.g. pairing state machine) |
| `0xFE` | INVALID_PARAM | Invalid parameter |
| `0xFF` | ERROR | Unrecognized command or internal operation failure |

The status code in the second byte of a `PAIR_INIT` response is the pairing-specific value (`0xF0`/`0xF1`) rather than a generic response code.

---

## Commands

### System

| Command | Code | Direction | Payload | Response |
|---------|------|-----------|---------|----------|
| GET_STATUS | `0x01` | App -> Device | — | see below |
| GET_BATT_RAW | `0x02` | App -> Device | — | `[0x00][mv_lo:1B][mv_hi:1B][pct:1B][adc_lo:1B][adc_hi:1B]` |
| GET_CONN_PARAMS | `0x03` | App -> Device | — | `[0x03][0x00][interval:2B BE][latency:2B BE][timeout:2B BE]` — the link-layer values currently in effect (not the PPCP wish). Allowed before pairing. |
| AUTH_REQUEST | `0x33` | App -> Device | — | `[0x11]` (wait for fingerprint) |
| FACTORY_RESET | `0x36` | App -> Device | — | `[0x00]` or `[0x11]` (FP-gated) |
| GATE_CANCEL | `0x37` | App -> Device | — | `[0x00]` (cancels a pending FP-gated command) |
| CHALLENGE | `0x38` | App -> Device | `[nonce:8B]` | `[0x38][hmac:8B]` — `HMAC-SHA256(shared_key, nonce)[0:8]` |

`GET_STATUS` response (9 bytes + optional tail):

```
[0x00][fp_bitmap:1B][paired:1B][batt_pct:1B]
[fw_major:1B][fw_minor:1B][fw_patch:1B][build_hi:1B][build_lo:1B]
```

- `paired` reflects the **active host slot**, not "any slot" — a connecting host is asking about itself.
- `batt_pct` comes from a 5-minute periodic measurement cache (no blocking ADC read in the GATT callback).
- Firmware version is carried here because macOS blocks the standard Device Information Service for HID devices.
- If a fingerprint-match notification was lost during a disconnect, byte 9 is `0x21` followed by the 10-byte signed match payload (pending-match tail); otherwise byte 9 is `0`.

`CHALLENGE` is used after reconnection to verify the device identity without re-pairing (see [security.md](security.md)).

A physical factory reset is also available without the app: hold the device
button for ~3 seconds (LED turns yellow after 1 s as a warning, red when the
wipe starts). It clears all keys, BLE bonds, and fingerprint templates.

### Fingerprint

| Command | Code | Direction | Payload | Response |
|---------|------|-----------|---------|----------|
| ENROLL_START | `0x10` | App -> Device | `[slot_id:1B]` | `[0x00]` or `[0x11]` (FP-gated) |
| ENROLL_CANCEL | `0x11` | App -> Device | — | `[0x00]` |
| DELETE_FP | `0x12` | App -> Device | `[slot_id:1B]` | `[0x00]` or `[0x11]` (FP-gated) |
| FP_LIST | `0x13` | App -> Device | — | `[0x00][bitmap:1B]` |
| FP_MATCH_ACK | `0x22` | App -> Device | — | `[0x00]` |

The fingerprint slot bitmap is one byte covering 6 slots: `0–4` are
authentication fingerprints, slot `5` is the dedicated **host-switch
fingerprint** (dual-host, firmware 1.7+). The switch fingerprint only switches
the active host; it never unlocks or authorizes anything.

### ECDH Pairing

| Command | Code | Direction | Payload | Response |
|---------|------|-----------|---------|----------|
| PAIR_INIT | `0x30` | App -> Device | — | `[0x30][0xF0]` (WAIT_BUTTON), `[0x30][0xF1]` (NEEDS_RESET); later `[0x30][pubkey:33B]` or `[0x30][0xFF]` (ECDH aborted, see below) |
| PAIR_CONFIRM | `0x31` | App -> Device | `[app_pubkey:33B]` | Async: `[0x31][status:1B]`; `[0x31][0xFF]` = ECDH aborted |
| PAIR_STATUS | `0x32` | App -> Device | — | `[0x32][paired:1B]` |

**Pairing is button-gated.** `PAIR_INIT` does not start ECDH immediately:

1. App sends `PAIR_INIT`. If the device already holds fingerprints **and this
   is not a second-host registration** (see below) it replies `[0x30][0xF1]`
   (a factory reset is required first).
2. Otherwise the device replies `[0x30][0xF0]` (WAIT_BUTTON), blinks its LED, and opens a 30-second window.
3. The user **short-presses the physical button** on the device to confirm. The device emits a `PAIR_BUTTON` notification (`0x34`, status `0x01`) and starts ECDH key generation (~2 s, deferred via TMOS events).
4. The device sends its compressed public key asynchronously as `[0x30][compressed_pubkey:33B]`.
5. App sends `PAIR_CONFIRM` with its own compressed public key; the device computes the shared secret (~2 s, deferred) and replies `[0x31][status]`.

A 30-second timeout or a long press aborts the wait (see `PAIR_BUTTON` below). See [security.md](security.md) for the full key-derivation flow.

**`[0x30][0xFF]` / `[0x31][0xFF]` — ECDH aborted.** The ~2 s ECC computation
only runs when the link's supervision timeout is long enough to survive it
(the device asks the central for 6 s at `PAIR_INIT` and again before the
computation). If 5 s after the button press the timeout is still too short,
or key generation itself fails, the device answers the stage's command byte
with `0xFF` instead of a bare `0xE1` (which the button-wait stage would drop).
Apps should tell the user to reconnect the device and link again.

**Second-host registration** (dual-host, firmware 1.7+): when the device's
active slot is empty but the other slot is already claimed, `PAIR_INIT` opens a
two-factor gate instead of demanding a factory reset — the user first touches
an **already-enrolled fingerprint** (proves ownership; `PAIR_BUTTON` status
`0x03`), then presses the button (proves presence). The flow then continues
from step 3. Apps should call `SLOT_STATUS` before pairing to pick the right
user guidance.

### Dual-Host Slots (firmware 1.7+)

The device maintains two independent host slots, each with its own BLE
identity, bond, and pairing key. Touching the host-switch fingerprint (slot 5)
switches the active slot; the current link drops and the other computer
reconnects automatically.

| Command | Code | Direction | Payload | Response |
|---------|------|-----------|---------|----------|
| SLOT_STATUS | `0x39` | App -> Device | — | `[0x39][0x00][bitmap:1B][active:1B]` |
| SLOT_CLEAR | `0x3C` | App -> Device | `[slot:1B]` | `[0x00]` or `[0x11]` (FP-gated) |

- `SLOT_STATUS` is allowed pre-pairing — a connecting host uses it to learn
  whether it is the first or second host.
- `SLOT_CLEAR` unbinds the **other** host's slot: it clears that slot's pairing
  key, reclaims its BLE bond, and leaves the caller's slot and connection
  untouched (no reboot). Requires a touch from an enrolled fingerprint.

### Key Storage (SSH / OTP / API)

Key categories: `0` = SSH, `1` = OTP, `2` = API.

| Command | Code | Direction | Payload | Response |
|---------|------|-----------|---------|----------|
| KEY_COUNT | `0x60` | App -> Device | `[cat:1B]` | `[0x00][count:1B][checksum:4B LE]` |
| KEY_READ | `0x61` | App -> Device | `[cat:1B][idx:1B][off:1B]` | `[0x00][total_lo:1B][off:1B][data:<=59B]` or `[0x11]` (FP-gated for API secret) |
| KEY_WRITE | `0x62` | App -> Device | `[cat:1B][idx:1B][off:1B][data:<=59B]` | `[0x00]` |
| KEY_DELETE | `0x63` | App -> Device | `[cat:1B][idx:1B]` | `[0x00]` or `[0x11]` (FP-gated) |
| KEY_COMMIT | `0x64` | App -> Device | `[cat:1B][idx:1B]` | `[0x00]` or `[0x11]` (FP-gated) |
| KEY_SIGN | `0x65` | App -> Device | `[cat(0):1B][idx:1B][hash_off:1B][hash_data]` | `[0x00][size:1B]` or `[0x11]` (FP-gated) |
| KEY_GETPUB | `0x66` | App -> Device | `[cat(0):1B][idx:1B]` | `[0x00][size:1B]` |
| KEY_GENERATE | `0x67` | App -> Device | `[cat(0):1B][name:16B]` | `[0x00][size:1B][idx:1B]` or `[0x11]` (FP-gated) |
| KEY_RESULT | `0x68` | App -> Device | `[off:1B]` | `[0x00][total:1B][off:1B][data:<=59B]` |
| KEY_OTP_GET | `0x69` | App -> Device | `[idx:1B][ts:4B LE]` | `[0x00][code:6B]` or `[0x11]` (FP-gated) |
| KEY_INFO | `0x6A` | App -> Device | `[idx:1B]` | `[0x00][algorithm:1B]` |
| KEY_WRITE_EXT | `0x6B` | App -> Device | `[idx:1B][algorithm:1B][off:1B][data:<=59B]` | `[0x00]` |
| KEY_GENERATE_EXT | `0x6C` | App -> Device | `[algorithm:1B][name:16B]` | `[0x00][public_size:1B][idx:1B]` or `[0x11]` (FP-gated) |
| KEY_SIGN_EXT | `0x6D` | App -> Device | P-384: `[idx][1][0][SHA384_digest:48B]`; Ed25519: `[idx][2][1]` | P-384: `[0x00][96]`; Ed25519: `[0x12]` (stream ready); either may return `[0x11]` (FP-gated) |
| KEY_SIGN_DATA | `0x6E` | App -> Device | `[phase:1B][offset:4B LE][data:<=50B]` | `[0x00]`; final phase returns `[0x00][64]` |

SSH algorithm IDs are `0` = legacy P-256, `1` = P-384, and `2` = Ed25519.
The existing P-256 key format and 32-entry limit are unchanged. Up to 12
P-384/Ed25519 records use the reserved 0x7400–0x7FFF DataFlash pages, for a
maximum of 44 SSH entries. Extension entries follow the legacy P-256 entries
in the logical index space; adding or deleting keys can therefore change
indices, so clients should sync using KEY_COUNT's checksum.

Key read privacy: P-256 returns only 80 B (name + public key), P-384 112 B,
and Ed25519 48 B; private key bytes are never exposed. OTP keys return only
60 B (secret masked). API key reads at offset >= 32 (secret region) return
`WAIT_FP` and require fingerprint verification before data is returned.

P-384 sign requests provide the SHA-384 digest of the original SSH agent
message and return the 96-byte raw `r || s` signature in big-endian form.
Ed25519 signs the original message. The app streams that message twice:
phase 1 sends first-pass chunks, phase 2 finishes the first pass, phase 3
sends second-pass chunks from offset zero, and phase 4 finishes the signature.
Offsets are absolute offsets within each pass, chunks contain 1–50 bytes, and
the message limit is 65,536 bytes. The device aborts an incomplete stream
after 30 seconds, on malformed/out-of-order chunks, `GATE_CANCEL`, or BLE
disconnect. After phase 4, clients read the 64-byte signature with KEY_RESULT.

---

## Notifications (Device -> App)

### Fingerprint Match (`0x21`)

Sent when a stored fingerprint is matched on the sensor.

```
[0x21][page_id:2B LE][hmac:8B]    (11 bytes total)
```

- `page_id` — Matched template slot ID.
- `hmac` — First 8 bytes of `HMAC-SHA256(shared_key, 0x21 || page_id)`.

The app must verify the HMAC before acting on the notification, then reply with `FP_MATCH_ACK` (`0x22`).

### Enrollment Progress (`0x11`)

Sent during fingerprint enrollment to report status.

```
[0x11][status:1B][captured:1B][total:1B]    (4 bytes)
```

| Status | Value | Meaning |
|--------|-------|---------|
| WAITING | `0x00` | Waiting for finger |
| CAPTURED | `0x01` | Image captured |
| PROCESSING | `0x02` | Processing template |
| LIFT_FINGER | `0x03` | Lift and re-place finger |
| COMPLETE | `0x04` | Enrollment complete |
| OVERLAP | `0x06` | Capture overlapped the previous one too much — shift the finger and press again (progress does not advance) |
| FAILED | `0xFF` | Enrollment failed |

**Six captures** are required per enrollment, prompted at guided positions
(center, left, right, fingertip, base, center again). The sensor's mode-1
enrollment rejects captures that overlap a previous one, which forces broad
coverage of the finger.

### Lock Request (`0x23`)

```
[0x23]    (1 byte, no payload)
```

Sent when the user **holds a finger on the sensor for ~1 second** to request a
screen lock. The app decides based on the current screen state: if already
locked it is ignored (it may follow a `0x21` unlock notification); if unlocked
it triggers a system lock.

### Pair Button (`0x34`)

```
[0x34][status:1B]    (2 bytes)
```

| Status | Meaning |
|--------|---------|
| `0x00` | 30-second wait timed out — pairing aborted |
| `0x01` | Button pressed — ECDH key exchange starting |
| `0x02` | Long press — user cancelled pairing |
| `0x03` | Enrolled fingerprint confirmed — second-host registration advances to the button step |

### Connection Parameter Update (`0xF0`)

```
[0xF0][interval_hi:1B][interval_lo:1B][latency:1B][timeout_hi:1B][timeout_lo:1B]    (6 bytes)
```

Informational notification reporting the negotiated BLE connection parameters (interval in units of 1.25 ms, timeout in units of 10 ms). The multi-byte fields in this notification are **big-endian**.

---

## Fingerprint Gate (FP Gate)

Sensitive operations (delete fingerprint, factory reset, key signing/generation/deletion/commit, OTP generation) require biometric verification before execution:

1. App sends a command (e.g. `DELETE_FP`).
2. Device returns `0x11` (WAIT_FP).
3. User touches the sensor.
4. Device sends `0x21` notification (HMAC-signed).
5. App verifies HMAC, replies with `0x22` (FP_MATCH_ACK).
6. Device executes the buffered command.

A 10-second cooldown allows consecutive operations without re-verification. `GATE_CANCEL` (`0x37`) cancels a pending gated command before the touch.

---

## BLE Connection Parameters

| Parameter | Value | Unit |
|-----------|-------|------|
| Min Interval | 24 | × 1.25 ms = 30 ms |
| Max Interval | 40 | × 1.25 ms = 50 ms |
| Slave Latency | 29 | intervals |
| Supervision Timeout | 600 | × 10 ms = 6 s |
| Effective idle interval | ~1.5 s | 50 ms × 30 |

Apple Accessory Design Guidelines require:
```
Supervision Timeout > Interval Max × (Slave Latency + 1) × 3
6000 ms > 50 ms × 30 × 3 = 4500 ms  ✓
```

Parameter update is requested 30 s after connection (after macOS completes
service discovery). Recent macOS releases (26/27) may override the requested
parameters with their own (observed: 15 ms interval, latency 22, 2 s
supervision timeout). Before long on-device crypto operations (ECDSA signing,
key generation) the firmware therefore re-requests a link with latency 20 and
a 6 s supervision timeout so the operation cannot outlive the timeout.

---

## BLE Advertising

| Property | Value |
|----------|-------|
| Device Name | `immurok IK-1` (in scan response) |
| Appearance | `0x03C1` (HID Keyboard) |
| Bonding | Enabled, No Input No Output |
| Services Advertised | HID (`0x1812`) and Battery (`0x180F`), as 16-bit UUIDs |

The custom 128-bit immurok service is **not** advertised; it is discovered via
GATT service discovery after connection.

---

## HID Keyboard

Standard 8-byte HID input report:

```
[modifier:1B][reserved:1B][keycode0:1B]...[keycode5:1B]
```

Used for:
- **Screen unlock** — Simulates password input + Enter.
- **Pre-auth trigger** — Sends Ctrl key to wake authentication dialogs before fingerprint notification.

Keys are auto-released after 80 ms (> 1 connection interval).

---

## OTA Firmware Update

| Property | Value |
|----------|-------|
| Encryption | AES-128-CTR |
| Integrity | HMAC-SHA256 + SHA256 |
| Max image size | 216 KB |

Flash layout (WCH Method 1):

```
0x00000 – 0x01000  JumpIAP     (4 KB)
0x01000 – 0x37000  Image A     (216 KB, running firmware)
0x37000 – 0x6D000  Image B     (216 KB, OTA staging)
0x6D000 – 0x70000  IAP         (12 KB, bootloader)
```
