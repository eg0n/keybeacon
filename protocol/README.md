<a id="en-kbp"></a>

# KeyBeacon Protocol (KBP)

**English** · [中文](#zh-kbp)

**Version**: 1.3.0 · **License**: MIT · **Status**: Released standard

> **What this is**: KeyBeacon is an open, implementation-neutral protocol by which a keyboard
> reports its **live internal state the host cannot otherwise know** — the active layer and the
> held modifier keys — to a desktop application over BLE. This document is the single source of
> truth for that interface; a keyboard and an app that both follow it interoperate with no shared
> code.
>
> **Home & scope**: This is the authoritative, independently-versioned `protocol/` module of the
> KeyBeacon app repository. It is self-contained: it depends on no application source and no
> firmware-repo-internal files, so a third party can implement a conforming keyboard or host from
> this document alone. It may be referenced by tag, vendored as a pinned snapshot, or extracted to
> a neutral repository without change.

This specification uses MUST / SHOULD / MAY per RFC 2119. The keyboard is the **producer**; the
desktop app is the **consumer**. Normative sections describe the wire contract only; vendor- and
OS-specific notes are clearly marked **non-normative**.

---

## 1. Transport

A keyboard exposes one custom BLE GATT **primary service** containing one **status
characteristic**:

| Item | Value |
|------|-------|
| Service UUID | `AA440AA0-F5ED-4C48-84A1-8062D20D3D55` |
| Status characteristic UUID | `AA440AA1-F5ED-4C48-84A1-8062D20D3D55` |
| Characteristic properties | `READ` \| `NOTIFY` |
| Descriptor | Client Characteristic Configuration (CCC) |
| Permission | readable |

The service UUID is also the **protocol-compatibility identifier** — see §8 (Versioning).

## 2. Discovery & identification

- A device is a **KeyBeacon keyboard** if and only if it exposes the service UUID above. A host
  MUST NOT use the device name, make, or model as a compatibility test.
- A connected BLE HID keyboard **stops advertising**, so a host MUST discover it by **enumerating
  already-connected peripherals** (filtering on the KeyBeacon service and, as an aid, the HID
  service `0x1812`) rather than by scanning. After connecting, the host MUST confirm the service
  via GATT service discovery. Active scanning MAY be used only for a keyboard not yet connected
  to the host.
- A device that does not expose the service after discovery MUST NOT be treated as compatible,
  even if it is a keyboard.

## 3. Keyboard identity (name)

- The keyboard's human-readable **display name is its BLE GAP device name**. It is obtained once
  at discovery/connection and is NOT part of the status payload.
- A host MUST render the GAP name when present and non-empty; when it is absent/empty, the host
  MUST show a generic fallback (e.g. `Keyboard <short-identifier>`) and still connect.
- A host MUST NOT maintain a registry/whitelist of models; identity comes only from the service
  (compatibility) and the GAP name (display).

## 4. Status payload

The status characteristic value is a **variable-length, little-endian** snapshot:

| Offset | Size | Field | Meaning |
|--------|------|-------|---------|
| `[0]` | 1 | `layer_index` | Active layer index, `uint8`. Debug/fallback; hosts primarily show the name. |
| `[1]` | 1 | `mods` | Held-modifier bitmask, `uint8` (HID layout below). |
| `[2..N]` | ≥ 0 | `layer_name` | Active layer name, UTF-8, **no trailing `NUL`**. Length = total − 2. |

The payload MUST be at least 2 bytes. `layer_name` MAY be empty.

### 4.1 Modifier bitmask (`mods`)

Standard HID modifier byte:

| Bit | Mask | Key | Bit | Mask | Key |
|-----|------|-----|-----|------|-----|
| 0 | `0x01` | Left Control | 4 | `0x10` | Right Control |
| 1 | `0x02` | Left Shift | 5 | `0x20` | Right Shift |
| 2 | `0x04` | Left Alt | 6 | `0x40` | Right Alt |
| 3 | `0x08` | Left Gui | 7 | `0x80` | Right Gui |

A host SHOULD merge left/right into four logical indicators:

| Indicator | Active when any bit set |
|-----------|-------------------------|
| Shift | `0x02 \| 0x20` |
| Control | `0x01 \| 0x10` |
| Alt | `0x04 \| 0x40` |
| Gui | `0x08 \| 0x80` |

## 5. Behavior

- **READ** returns the current snapshot (used as the initial value on connect).
- **NOTIFY** is sent only when the snapshot **changes** (layer or modifier change); the producer
  MUST suppress notifications when the recomputed snapshot equals the last-sent one. An idle
  keyboard therefore produces zero traffic.
- The consumer enables notifications via the CCC; on reconnect it re-READs and re-subscribes.

## 6. Worked examples

**Example A — layer `SYM` (index 2), holding Left Shift + Right Shift**

- `layer_index = 0x02`, `mods = 0x02 | 0x20 = 0x22`, `layer_name = "SYM" = 53 59 4D`

```
┌──────┬──────┬────────────────┐
│ 0x02 │ 0x22 │ 53 59 4D       │   → "SYM", Shift indicator ON (others off)
└──────┴──────┴────────────────┘
 layer   mods   "S" "Y" "M"
```

**More snapshots**

| State | Bytes (hex) | Host shows |
|-------|-------------|------------|
| `BASE` (0), no modifiers | `00 00 42 41 53 45` | "BASE", all indicators dim |
| `NAVI` (1), Left Control only | `01 01 4E 41 56 49` | "NAVI", Control ON |
| Layer 2 with **no name** | `02 00` | fallback "L2" |
| (malformed) 1-byte value | `02` | discarded (payload < 2 bytes) |

## 7. Consumer (host) rules

1. Reject payloads shorter than 2 bytes.
2. Decode `layer_name` as UTF-8; if empty or undecodable, display `L{layer_index}`.
3. Merge modifier halves per §4.1.
4. Treat the absence of a live subscription as *not connected*; never display stale state as
   current.
5. Identify and remember a specific keyboard by its stable connection identifier, not by name
   (names are not unique).

## 8. Producer (firmware) rules

1. Derive all reported state from the keyboard's authoritative keymap/HID sources (never a
   second, cached copy).
2. Report state the host cannot cheaply obtain itself (the active layer is the canonical case).
3. Emit no notification when the recomputed snapshot equals the last-sent snapshot.
4. Expose the feature from the role that owns the host BLE link (for split keyboards, the
   central half) and nowhere else.
5. (KBP 1.3) Require an encrypted link: give every KBP characteristic and its CCC encrypted
   read/write permissions (in Zephyr, `BT_GATT_PERM_READ_ENCRYPT` / `BT_GATT_PERM_WRITE_ENCRYPT`),
   so only a bonded host can read the keyboard's state. A host that types on the keyboard is
   bonded already and is unaffected; a stranger in range gets *Insufficient Encryption*.

## 9. Versioning & compatibility

KeyBeacon is versioned with semantic versioning, and compatibility is detectable **on the wire**:

- **MAJOR (breaking)** — reinterpreting existing byte positions or changing identifiers. A MAJOR
  revision MUST use a **new service UUID**. Hosts recognize the set of service UUIDs they
  support; a keyboard exposing only an unknown (newer/incompatible) service is cleanly reported
  as *unsupported* rather than mis-parsed.
- **MINOR (additive)** — appending new **reserved trailing bytes** after `layer_name`, or adding
  a new optional characteristic/descriptor. The service UUID is unchanged; old hosts ignore the
  tail and keep working.
- **PATCH** — clarifications with no wire change.

KBP `1.x` is the service UUID `AA440AA0-…` with the payload of §4. There is no explicit version
field in the v1 payload; the service UUID *is* the MAJOR-version signal.

## 10. Conformance checklist

A keyboard conforms to KBP 1.x when all of the following hold (these are the checks a conformance
tool automates):

1. Exposes service `AA440AA0-…` with characteristic `AA440AA1-…` (`READ`+`NOTIFY`, CCC present).
2. READ returns a snapshot ≥ 2 bytes matching §4; `layer_name` is valid UTF-8 or empty.
3. NOTIFY fires on layer/modifier change and is suppressed when the snapshot is unchanged.
4. Remains discoverable while connected via connected-peripheral enumeration (it stops
   advertising once connected).
5. Advertises a non-empty GAP device name (RECOMMENDED; else the host uses a generic fallback).
6. For split keyboards: the feature is present only on the central (host-link) role and absent
   from secondary and reset images.

## 11. Reserved / future extensions (non-normative)

- A dedicated **read-once "keyboard name" characteristic**, for keyboards needing a display name
  distinct from their GAP name. Additive (MINOR); same service UUID.
- Additional reserved trailing payload fields (e.g., profile/output indicators) — additive only.

## 12. Reference implementation notes (non-normative)

- **ZMK firmware**: the snapshot maps to `zmk_keymap_highest_layer_active()` (→ `[0]`),
  `zmk_hid_get_explicit_mods()` (→ `[1]`), and `zmk_keymap_layer_name(layer_index_to_id(idx))`
  (→ `[2..]`). The feature is gated by `CONFIG_ZMK_KEYBEACON` + `ZMK_BLE` + central role. A
  reference keyboard implements this as a shield-scoped kit so it can reach ZMK private headers.
- **Firmware name-length note**: a reference firmware truncates `layer_name` to 32 bytes so a
  snapshot fits the default ATT MTU. This is an implementation limit, **not** a protocol limit.
- **macOS host**: discovery uses CoreBluetooth `retrieveConnectedPeripherals(withServices:)`
  (connected HID keyboards stop advertising); the display name is `CBPeripheral.name`; the stable
  remember-key is `CBPeripheral.identifier`.

## 13. Changelog

- **1.3.0** — KBP 1.3 (MINOR): adds the optional Activity characteristic `AA440AA5-…`
  (`[wpm, layer_count, flags]`, flags = Caps Word and the host's Caps Lock), defines
  Connectivity byte `[7]` (`open_profiles`, which profiles have no bonded host), specifies the
  dongle topology for `split_link_flags` and Battery, adds KBP over USB HID for keyboards
  reached by USB, adds the optional Layer Name characteristic `AA440AA6-…` (§17), and asks
  producers to require an encrypted link (§8). All earlier payloads are unchanged. See §16–17
  and `CHANGELOG.md` 1.3.0.
- **1.2.0** — KBP 1.2 (MINOR): adds one optional, read-only characteristic
  `AA440AA4-…` (per-link host context: the bonded slot *this* BLE connection maps
  to, learned with zero configuration), enabling "in use on this computer" vs
  "active on another computer" disambiguation across hosts bonded at once;
  service UUID and all 1.0/1.1 payloads are unchanged. See §15 and
  `CHANGELOG.md` 1.2.0.
- **1.1.0** — KBP 1.1 (MINOR): adds two optional characteristics `AA440AA2-…`
  (Connectivity: capability bits + host-state + profile + split-link + output
  endpoint + per-half charging flags) and `AA440AA3-…` (Battery: overall or
  per-half percent); service UUID and the `AA440AA1-…` payload are unchanged.
  See §14 and `CHANGELOG.md` 1.1.0.
- **1.0.0** — Initial KeyBeacon Protocol: BLE GATT service/characteristic, service-UUID
  identification, GAP-name identity, `[layer_index][mods][layer_name]` payload, READ/NOTIFY with
  change suppression, conformance checklist, and UUID-based MAJOR versioning. Consolidates the
  feature-001 status-snapshot contract and the feature-002 discovery-and-identity amendment.

## 14. KBP 1.1 Connectivity & Power (optional)

**Added in KBP 1.1 (MINOR).** The service UUID is unchanged at `AA440AA0-…`;
the KBP 1.0 characteristic `AA440AA1-…` is **completely untouched**. KBP 1.1
introduces **two new optional characteristics** that a keyboard MAY expose to
describe its live connectivity and battery state. A host that does not
recognise these characteristics ignores them and keeps working as a KBP 1.0
host.

### 14.1 Scope & version

- **KBP MAJOR**: 1 (service UUID `AA440AA0-F5ED-4C48-84A1-8062D20D3D55` **unchanged**).
- **KBP MINOR**: bumped to **1.1**.
- **Breaking changes**: none. The KBP 1.0 characteristic `AA440AA1-…` is **unchanged**.
- Backward-compatibility guarantees:
  - A KBP 1.0 host (subscribes to `AA440AA1-…` only) connecting to a KBP 1.1
    keyboard → the 1.1 characteristics are not subscribed, firmware emits no
    notifications on them, and the behaviour degrades cleanly to 1.0.
  - A KBP 1.1 host connecting to a KBP 1.0 keyboard → GATT discovery does not
    find the new characteristics, the host MUST **hide the entire 1.1 UI**,
    and all other behaviour is identical to 1.0.

### 14.2 The two new characteristics

| Item | Connectivity characteristic | Battery characteristic |
|------|------------------------------|------------------------|
| UUID | `AA440AA2-F5ED-4C48-84A1-8062D20D3D55` | `AA440AA3-F5ED-4C48-84A1-8062D20D3D55` |
| Properties | `READ` \| `NOTIFY` | `READ` \| `NOTIFY` |
| Descriptor | Client Characteristic Configuration (CCC, `0x2902`) | Client Characteristic Configuration (CCC, `0x2902`) |
| Carries | all state-ish fields + capability bits | battery percent (overall or per half) |
| notify throttling | emit-on-change (state-ish) | ≥ 1 pp change **OR** ≥ 1 s since last emit (numeric) |
| Optional | yes — whole characteristic MAY be absent if firmware implements no 1.1 optional fields | yes — whole characteristic MAY be absent if firmware does not report battery |

Both characteristics live under the **same** primary service as KBP 1.0
(`AA440AA0-…`); the producer MUST NOT introduce a new service for 1.1.

### 14.3 Connectivity characteristic payload

#### 14.3.1 Layout (little-endian, **fixed length ≥ 7 bytes**)

| Offset | Size | Field | Range / encoding |
|--------|------|-------|------------------|
| `[0]` | 1 | `capability_bits` | uint8, per-bit meaning in §14.3.2 |
| `[1]` | 1 | `host_state` | bit 0: `connected`; bits 1–2: `last_disconnect_reason` (0 unknown / 1 explicit / 2 timeout / 3 reserved); bits 3–7 reserved (1.1 firmware MUST emit 0) |
| `[2]` | 1 | `profile_index` | bits 0–6: 1-based index (0 = field not applicable); bit 7: `profile_open` (1 = open, waiting-to-pair) |
| `[3]` | 1 | `profile_max_slots` | uint8, firmware-declared max slot count (0 = field not applicable) |
| `[4]` | 1 | `split_link_flags` | bit 0: left_online; bit 1: right_online; bits 2–7 reserved (1.1 MUST emit 0) |
| `[5]` | 1 | `output_endpoint` | 0 = unknown / 1 = USB / 2 = BLE / 3–255 reserved (future use) |
| `[6]` | 1 | `charging_flags` | bit 0: left_charging (overall when `is_split = 0`, **requires** `has_left_charging = 1`); bit 1: right_charging (**requires** `is_split = 1` **and** `has_right_charging = 1`; firmware MUST emit 0 when `is_split = 0`); bits 2–7 reserved |
| `[7..N]` | ≥ 0 | reserved trailing bytes | future MINOR fields; **producer** emits 0 bytes in 1.1 (payload is exactly 7 bytes); **consumer** MUST ignore the tail |

KBP 1.3 defines byte `[7]` (`open_profiles`, §16.3); a 1.3 producer emits 8 bytes.

#### 14.3.2 `capability_bits` (byte 0)

| Bit | Mask | Name | Meaning |
|-----|------|------|---------|
| 0 | `0x01` | `is_split` | the keyboard is a split (ZMK reference binds to `CONFIG_ZMK_SPLIT`) |
| 1 | `0x02` | `has_host_connection` | `host_state` field is meaningful |
| 2 | `0x04` | `has_profile` | `profile_index` + `profile_max_slots` are meaningful |
| 3 | `0x08` | `has_split_link` | `split_link_flags` is meaningful; **requires** bit 0 = 1 |
| 4 | `0x10` | `has_output_endpoint` | `output_endpoint` is meaningful |
| 5 | `0x20` | `has_left_charging` | `charging_flags.bit 0` is meaningful (overall when integer board) |
| 6 | `0x40` | `has_right_charging` | `charging_flags.bit 1` is meaningful; **requires** bit 0 = 1 (`is_split = 1`); firmware MUST emit 0 when `is_split = 0` |
| 7 | `0x80` | reserved | 1.1 firmware MUST emit 0 |

#### 14.3.3 Producer invariants (firmware MUST)

- **P-C1**: if `has_split_link = 1`, then `is_split = 1`.
- **P-C2**: for any field whose capability bit = 0, firmware MAY emit 0 bytes; consumers MUST ignore the specific value.
- **P-C3**: `profile_index` bits 0–6 ≤ `profile_max_slots` (index MUST NOT be out of range).
- **P-C4**: 1.1 firmware MUST emit 0 for all reserved positions (byte 1 bits 3–7, byte 4 bits 2–7, byte 6 bits 2–7, byte 0 bit 7, byte 7+).
- **P-C5**: if `has_right_charging = 1`, then `has_left_charging = 1` **and** `is_split = 1`; on an integer board (`is_split = 0`), both `has_right_charging` and `charging_flags.bit 1` MUST be 0.

#### 14.3.4 Consumer rules (host MUST)

- **C-C1**: payload length **< 7 bytes** → drop entire frame, log a structured diagnostic, do **not** update UI.
- **C-C2**: payload length **≥ 7 bytes** → consume bytes 0..6, ignore bytes 7+ (ensures MINOR forward-compatibility).
- **C-C3**: if `capability_bits.has_split_link = 1` but `is_split = 0`, host MUST treat `has_split_link` as 0 (firmware bug) and log a `capability.inconsistent` diagnostic.
- **C-C4**: if `profile_index` bits 0–6 > `profile_max_slots`, host MUST clamp the UI-displayed index to `profile_max_slots` and log a `profile.out_of_range` diagnostic.
- **C-C5**: for `output_endpoint` reserved values 3–255, host MUST display "unknown endpoint (0x__)" rather than crashing.
- **C-C6**: if `has_right_charging = 1` but `is_split = 0`, host MUST treat `has_right_charging` as 0 (firmware bug), log a `capability.inconsistent` diagnostic, and MUST NOT render the right-half charging icon.
- **C-C7**: if `has_left_charging = 0` but `charging_flags.bit 0` is non-zero, host MUST ignore the bit value and log a `capability.inconsistent` diagnostic (bit 1 similarly).

#### 14.3.5 Notify throttling (producer MUST)

- Any state-ish bit flip or enum value change → notify the current snapshot **immediately**.
- Inherit KBP 1.0 §5 "snapshot-unchanged suppression": firmware MUST suppress notification when the recomputed snapshot equals the last-sent snapshot byte-for-byte.

### 14.4 Battery characteristic payload

#### 14.4.1 Layout (little-endian, **length varies with `is_split`**)

| Case (from `capability_bits.is_split`) | payload length | bytes |
|------|------|------|
| `is_split = 0` (integer board) | **1 byte** | `[0]` = `overall_battery_percent` (uint8) |
| `is_split = 1` (split) | **2 bytes** | `[0]` = `left_battery_percent`, `[1]` = `right_battery_percent` (each uint8) |

#### 14.4.2 Battery percent (uint8 encoding)

| Value range | Meaning |
|------|------|
| `0..100` | normal percent |
| `101..254` | reserved |
| `255` | sentinel: read failed / temporarily unavailable (e.g., brief I²C loss) |

#### 14.4.3 Producer invariants (firmware MUST)

- **P-B1**: payload length strictly matches `is_split` (do not emit 0 bytes, do not emit 3+ bytes).
- **P-B2**: firmware **passes raw readings through**; MUST NOT perform smoothing / sliding average at the firmware layer, to prevent masking a transient failure as a "normal low battery".
- **P-B3**: if firmware cannot report battery at all → the entire Battery characteristic MUST NOT be exposed (GATT discovery simply doesn't find it).

#### 14.4.4 Consumer rules (host MUST)

- **C-B1**: if `capability_bits.is_split = 0` and payload ≠ 1 byte → drop and log `battery.length_mismatch`.
- **C-B2**: if `is_split = 1` and payload ≠ 2 bytes → drop and log `battery.length_mismatch`.
- **C-B3**: byte value ∈ [0, 100] → display percent; = 255 → display "read failed"; 101–254 → display "read failed" and log `battery.out_of_range`.
- **C-B4**: host MAY apply a ≤ 3 s sliding average to the rendered value, but MUST NOT affect SC-003 judgement (i.e., diagnostic logs preserve the raw byte).

#### 14.4.5 Notify throttling (producer MUST)

Numeric-field throttling, **OR** relation:

- Condition A: raw byte value changes by ≥ 1 relative to last-sent (i.e., ≥ 1 percentage point).
- Condition B: ≥ 1 second has elapsed since this field was last notified.

**A ∨ B** holds → notify. Inherit KBP 1.0 §5 "snapshot-unchanged suppression" (byte-for-byte identical snapshots suppress notification).

### 14.5 Discovery & subscription (consumer flow)

- Service discovery remains per KBP 1.0 §2: enumerate connected peripherals via `retrieveConnectedPeripherals(withServices: [HID, KBPService])`, confirm `AA440AA0-…` present over GATT.
- After the service is confirmed, consumers MUST request discovery of **all** characteristics under that service and determine the keyboard's declared KBP MINOR from characteristic UUID **presence**:
  - Only `AA440AA1-…` found → 1.0 only; consumer MUST NOT render 1.1 UI.
  - `AA440AA1-…` + `AA440AA2-…` found → 1.1 Connectivity fields are supported; also check `AA440AA3-…` to decide battery UI.
  - `AA2` found but `AA1` missing → anomaly; host MUST log `discovery.anomaly` and fall back to 1.0-only behaviour (never trust 1.1 fields on an incompatible wire).
- On every reconnect, consumer MUST re-READ and re-CCC-subscribe each new characteristic it had previously subscribed to.

### 14.6 Version signal & upgrade path

- Unchanged service UUID means KBP 1.0 / 1.1 are **wire-detectably equivalent**; MINOR distinction is determined by characteristic presence.
- Future KBP 1.2+ MUST follow the same strategy: **append new characteristics** or **append reserved trailing bytes to Connectivity** (per README §9 MINOR rule).
- Any change that reinterprets existing byte positions or modifies UUIDs is **MAJOR** and MUST follow the service-UUID-replacement path.

### 14.7 Extension of the §10 conformance checklist

This section introduces the following new conformance items (implemented in
`conformance/checklist.md` as C7–C12; see `conformance/CONFORMANCE.md`):

- **C7**: if `AA440AA2-…` is present → properties = `READ`+`NOTIFY`, with CCC.
- **C8**: Connectivity READ returns ≥ 7 bytes; each field satisfies §14.3 and invariants P-C1..P-C5.
- **C9**: if `AA440AA3-…` is present → properties = `READ`+`NOTIFY`, with CCC, and payload length matches `is_split`.
- **C10**: state-ish field changes trigger NOTIFY; snapshot-unchanged suppression applies.
- **C11**: numeric-field throttling satisfies §14.4.5 (≥ 1 pp **OR** ≥ 1 s, OR relation).
- **C12**: 1.1 characteristics are exposed only by the central role of a split keyboard (extends §8.4 "feature from central only" to 1.1).

### 14.8 Firmware reference mapping (non-normative, ZMK)

| KBP 1.1 field | ZMK reference source |
|------|------|
| `is_split` bit | `IS_ENABLED(CONFIG_ZMK_SPLIT) && IS_ENABLED(CONFIG_ZMK_SPLIT_ROLE_CENTRAL)` |
| `host_state.connected` | `zmk_ble_active_profile_is_connected()` + subscribe `zmk_ble_active_profile_changed` |
| `profile_index` + `profile_open` + `profile_max_slots` | `zmk_ble_active_profile_index()`, `zmk_ble_active_profile_is_open()`, `ZMK_BLE_PROFILE_COUNT` |
| `split_link_flags` | subscribe `zmk_split_bt_peripheral_status_changed`; read `zmk_split_bt_peripherals_connected()` |
| `output_endpoint` | subscribe `zmk_endpoint_changed`; read `zmk_endpoints_selected()` (map USB_HID → 1, BLE → 2) |
| `charging_flags.bit 0` (`has_left_charging`) | optional board-local charger GPIO (overall when integer board; most boards do not implement) |
| `charging_flags.bit 1` (`has_right_charging`) | optional peripheral-side charger GPIO reported via split sync bus (split central only) |
| `overall_battery` / `left_battery` / `right_battery` | subscribe `zmk_battery_state_changed` + `zmk_peripheral_battery_state_changed`; central-side aggregation |

API names may evolve across ZMK releases; the implementation phase (`zmk-keybeacon` module) MUST verify against ZMK main at build time.

## 15. KBP 1.2 Per-link host context (optional)

**Added in KBP 1.2 (MINOR).** The service UUID is unchanged at `AA440AA0-…`; all
KBP 1.0 / 1.1 characteristics (`AA440AA1-…`, `AA440AA2-…`, `AA440AA3-…`) are
**byte-for-byte unchanged** and §14 is untouched. KBP 1.2 introduces **one new
optional, read-only characteristic** that lets each connected host learn, with
zero configuration, which bonded profile (slot) *its own* BLE link corresponds
to — so a keyboard bonded to several hosts at once can tell "the keyboard is
typing on **this** computer" apart from "active on another computer". A host that
does not recognise this characteristic ignores it and keeps working as a KBP 1.1
host.

### 15.1 Scope & version

- **KBP MAJOR**: 1 (service UUID `AA440AA0-F5ED-4C48-84A1-8062D20D3D55` **unchanged**).
- **KBP MINOR**: bumped to **1.2**.
- **Breaking changes**: none. `AA440AA1/AA2/AA3-…` are unchanged; §14 is untouched.
- Backward-compatibility guarantees:
  - A KBP ≤ 1.1 host connecting to a 1.2 keyboard → the new characteristic is not
    in the host's list, so it is never read/subscribed; all 1.0/1.1 behaviour is
    identical.
  - A 1.2 host connecting to a ≤ 1.1 keyboard → GATT discovery does not find
    `AA440AA4-…`; the host MUST fall back to link-level status only and MUST NOT
    fabricate an "in use here / active elsewhere" claim.

### 15.2 Why a read-only characteristic (rationale, non-normative)

The active profile in §14 Connectivity is delivered by **broadcast NOTIFY** —
every bonded host receives byte-identical payloads, so `profile_index` names the
*globally* active slot, identical on every host. A GATT **READ**, by contrast, is
inherently **per-connection**: the firmware knows which link issued it and MAY
answer differently per host. Carrying the per-link slot on a **read-only**
characteristic (no NOTIFY) guarantees a host's read is always its own
per-connection value, with no broadcast frame to disambiguate from.

### 15.3 The new characteristic

| Item | Link-slot characteristic |
|------|---------------------------|
| UUID | `AA440AA4-F5ED-4C48-84A1-8062D20D3D55` |
| Properties | `READ` only (MUST NOT `NOTIFY`; MUST NOT expose a CCC `0x2902`) |
| Carries | the profile slot that *this* BLE connection maps to |
| Optional | yes — the whole characteristic MAY be absent (firmware without per-link support) |
| Presence | presence **is** the per-link capability signal (same convention as §14.5) |

The characteristic lives under the **same** primary service as KBP 1.0
(`AA440AA0-…`); the producer MUST NOT introduce a new service for 1.2.

### 15.4 Link-slot characteristic payload

#### 15.4.1 Layout (little-endian, **fixed length ≥ 1 byte**)

| Offset | Size | Field | Range / encoding |
|--------|------|-------|------------------|
| `[0]` | 1 | `local_link_profile` | bits 0–6: 1-based slot this connection maps to (`0` = not determined / not applicable); bit 7: reserved (1.2 firmware MUST emit 0) |
| `[1..N]` | ≥ 0 | reserved trailing bytes | future MINOR fields; **producer** emits 0 bytes in 1.2 (payload is exactly 1 byte); **consumer** MUST ignore the tail |

#### 15.4.2 Per-connection semantics

- The `local_link_profile` in a READ response is the slot of **the BLE connection that issued the READ**.
- Because `AA440AA4-…` has no NOTIFY, there is no broadcast frame; every read a consumer performs returns its own per-connection value.

#### 15.4.3 Producer invariants (firmware MUST)

- **P-L1**: if `AA440AA4-…` is exposed → properties are exactly `READ` (no `NOTIFY`, no CCC).
- **P-L2**: if the connection's peer cannot be resolved to a bonded slot (empty / unpaired / open / resolvable-private-address mismatch) → emit `local_link_profile` bits 0–6 = `0`; firmware MUST NOT emit a guessed slot.
- **P-L3**: when bits 0–6 > 0, the value MUST be ≤ `profile_max_slots` (§14.3.1 `[3]`).
- **P-L4**: `[0]` bit 7 MUST be 0 (reserved).
- **P-L5**: like the §14 characteristics, `AA440AA4-…` is exposed only by the central (host-link) role of a split keyboard (extends §14.7 C12).

#### 15.4.4 Consumer rules (host MUST)

- **C-L1**: if `AA440AA4-…` is present → READ it once to learn `local_link_profile`; no subscription.
- **C-L2**: if `AA440AA4-…` is absent → render link-level status only; MUST NOT render "in use here / active elsewhere" and MUST NOT fabricate a slot.
- **C-L3**: payload length **< 1 byte** → treat as not-determined and log `hostlink.cannot_determine`.
- **C-L4**: bits 0–6 > `profile_max_slots` → clamp the displayed slot to `profile_max_slots` and log `profile.out_of_range` (as §14.3.4 C-C4).
- **C-L5**: payload `[1..]` MUST be ignored (MINOR forward-compatibility).
- **C-L6**: all §14 Connectivity parsing (`[0..6]`, C-C1..C-C7) is **unchanged**.

### 15.5 Discovery & read (consumer flow)

- Discovery follows §14.5. After the service is confirmed and all characteristics are enumerated, the per-link capability is determined by `AA440AA4-…` **presence**:
  - `AA440AA4-…` present → per-link host context available: READ it to learn this host's slot.
  - `AA440AA4-…` present but `AA440AA2-…` absent → anomaly; host MUST log `discovery.anomaly` and treat per-link as unavailable (per-link needs the Connectivity active/output fields to compare against).
- On every reconnect, the consumer MUST re-READ `AA440AA4-…` (session-scoped learning); the slot is **not** persisted across launches.

### 15.6 Extension of the §10 / §14.7 conformance checklist

This section introduces the following new conformance items (implemented in
`conformance/checklist.md` as C13–C14):

- **C13**: if `AA440AA4-…` is present → properties = `READ` only (no `NOTIFY`, no CCC), READ payload ≥ 1 byte, and `[0]` bit 7 = 0. *(REQUIRED if present.)*
- **C14**: if `AA440AA4-…` is present → `[0]` bits 0–6 ∈ `{0} ∪ [1, profile_max_slots]` (0 allowed, meaning not-determined; otherwise within range). *(REQUIRED if present.)*

### 15.7 Firmware reference mapping (non-normative, ZMK)

| KBP 1.2 field | ZMK reference source |
|------|------|
| `local_link_profile` | in the GATT read callback, resolve `bt_conn_get_dst(conn)` to a bonded profile index (compare against the bonded-slot identity tables); emit `0` when no bonded slot matches the peer |

API names may evolve across ZMK releases; the implementation phase (`zmk-keybeacon` module) MUST verify against ZMK main at build time.

## 16. KBP 1.3 Activity, open profiles, dongles and USB (optional)

### 16.1 Scope & version

- **KBP MINOR**: **1.3**. Service UUID `AA440AA0-…` and the AA1–AA4 payloads are unchanged.
- Everything in this section is optional. A 1.2 host ignores the new characteristic and the new
  Connectivity byte; a 1.3 host treats their absence as "not reported".

### 16.2 Activity characteristic (`AA440AA5-…`)

`READ` | `NOTIFY` with a CCC, under the same service. Little-endian, **length ≥ 2**:

| Offset | Size | Field | Encoding |
|--------|------|-------|----------|
| `[0]` | 1 | `wpm` | words per minute, `0..254`; `255` = the keyboard computes none |
| `[1]` | 1 | `layer_count` | layers in the keymap, so a host can draw one mark per layer; `0` = unknown |
| `[2]` | 1 | `flags` | bit 0: Caps Word active; bit 1: Caps Lock on (the host's own LED, as reported to the keyboard by the host it is typing to); bits 2–7 reserved, 0. Optional: a 2-byte payload means all flags 0 |
| `[3..N]` | ≥ 0 | reserved | consumer MUST ignore |

- **Producer**: notify when any byte changes (the §5 snapshot-suppression rule applies). WPM may
  change several times a second while typing; it SHOULD settle to `0` when typing stops.
- **Consumer**: payload < 2 bytes → drop. A missing `[2]` means no flags.

### 16.3 Connectivity byte `[7]`: `open_profiles`

| Offset | Size | Field | Encoding |
|--------|------|-------|----------|
| `[7]` | 1 | `open_profiles` | bit *n* set = profile *n*+1 has no bonded host (empty, or waiting to pair); profiles beyond 8 are not reported |

A host can draw empty profiles differently from paired ones. A 7-byte payload means
`open_profiles` is not reported; only the active profile's `profile_open` bit (§14.3.1) is known.

### 16.4 Dongle topology

When the keyboard's central is a dongle and **both halves are peripherals**:

- `split_link_flags` bit 0 is the **left half's link** (peripheral 0) and bit 1 the right
  half's (peripheral 1). Bit 0 is no longer implied by the central.
- Battery `[0]` / `[1]` are the left and right halves' levels; the dongle's own supply is not
  reported. `255` until a half has reported a level.
- `charging_flags` bit 0 / bit 1 are the left and right halves', likewise. As P-C5 requires,
  `has_left_charging` and `has_right_charging` are set together, once either half reports charging.
- `is_split` and `has_split_link` stay 1, so the payload shapes are those of a split keyboard.

### 16.5 KBP over USB HID

A keyboard reached by USB, whose host may have no BLE link to it, MAY expose the same payloads on
a **vendor-defined HID interface**:

| Item | Value |
|------|-------|
| Usage page / usage | `0xFFAA` / `0x44` (top-level application collection) |
| Report IDs | `1` = AA1 status, `2` = AA2 connectivity, `3` = AA3 battery, `4` = AA5 activity |
| Report body | **15 bytes** after the report ID: `[length]`, then `length` payload bytes, then zeros |
| Input report | sent when that payload changes (the NOTIFY of BLE) |
| Feature report | Get_Report returns the payload's current value (the READ of BLE) |

- The report fits one 16-byte HID interrupt packet, so a payload is at most **14 bytes**: an AA1
  `layer_name` is cut to 12 bytes, at a UTF-8 character boundary.
- **Identity**: the display name is the USB product string; a host remembers the keyboard by
  its USB vendor, product and serial number.
- **Discovery**: a host matches the usage page and usage, then reads feature reports 2, 3, 1
  and 4 (Connectivity first, so it knows `is_split` before Battery). A report that fails or is
  absent means that payload is not exposed, as a missing characteristic would on BLE.
- AA4 has no USB report: a host on USB is the computer the keyboard is plugged into, so output
  endpoint USB means "in use here".
- A vendor-defined interface needs no input-monitoring permission on macOS.

### 16.6 Firmware reference mapping (non-normative, ZMK)

| KBP 1.3 field | ZMK reference source |
|------|------|
| `wpm` | `zmk_wpm_get_state()`, notified on `zmk_wpm_state_changed` |
| `layer_count` | `ZMK_KEYMAP_LAYERS_LEN` |
| Caps Word | a `zmk_caps_word_state_changed` event, where the ZMK tree provides one |
| Caps Lock | `zmk_hid_indicators_get_current_profile() & HID_INDICATOR_CAPS_LOCK` (`CONFIG_ZMK_HID_INDICATORS`) |
| `open_profiles` | `zmk_ble_profile_is_open(i)` per profile |
| dongle links | the split transport's per-peripheral link state (e.g. zmk-split-esb's link event) |

## 17. KBP 1.3 Layer names (optional)

### 17.1 Scope & version

- **KBP MINOR**: **1.3**, with §16. Service UUID `AA440AA0-…` and the AA1–AA5 payloads are unchanged.
- AA1 carries only the active layer's name. A host that shows other layers (a roller, a list)
  can look each one up here; without this characteristic it learns names as layers become active.

### 17.2 Layer Name characteristic (`AA440AA6-…`)

`READ` | `WRITE`, no CCC, under the same service. A lookup:

1. The host **writes** one byte, the layer index (`0..layer_count-1`, as in AA1 `[0]`).
2. The host **reads** `[layer_index, layer_count, layer_name...]` for that index:

| Offset | Size | Field | Encoding |
|--------|------|-------|----------|
| `[0]` | 1 | `layer_index` | the index last written; `0` before any write |
| `[1]` | 1 | `layer_count` | layers in the keymap, as AA5 `[1]` |
| `[2..N]` | ≥ 0 | `layer_name` | UTF-8, no terminator, as AA1's; empty when the layer has no name or the index is past the last layer |

- **Producer**: the selection is one value for the keyboard, not per host; a write of more than
  one byte uses the first. A read always reflects the current keymap (names may change at run time).
- **Consumer**: write, wait for the write response, then read; check `layer_index` against the
  index written and drop a mismatch. Look layers up one at a time, `0` to `layer_count - 1`,
  after connecting. Payload < 2 bytes → drop. An empty name reads as `L<index>`, as for AA1.

### 17.3 Over USB HID

Report ID **`5`** = AA6, **feature report only** (no input report), with the §16.5 body:

- **Select**: Set_Report (feature, ID 5) with body `[1, layer_index]`. A host MAY prefix the
  report ID byte, as macOS does; the keyboard skips it.
- **Read**: Get_Report (feature, ID 5) returns the payload above; `layer_name` is cut to 12 bytes
  at a UTF-8 character boundary, as for AA1.
- A keyboard without AA6 has no report 5: the Set_Report fails, and the host stops looking.

### 17.4 Firmware reference mapping (non-normative, ZMK)

| KBP 1.3 field | ZMK reference source |
|------|------|
| `layer_name` | `zmk_keymap_layer_name(zmk_keymap_layer_index_to_id(layer_index))` |
| `layer_count` | `ZMK_KEYMAP_LAYERS_LEN` |

---

# KeyBeacon 协议（KBP）— 中文版

[English](#en-kbp) · **中文**

<a id="zh-kbp"></a>

**版本**：1.3.0 · **许可**：MIT · **状态**：已发布标准

> **本文档是什么**：KeyBeacon 是一个开放的、与实现无关的协议。通过该协议，键盘可将**主机无法直接
> 获知的活跃内部状态**——当前激活的层与按住的修饰键——通过 BLE 上报给桌面应用。本文档是该接口的
> 唯一真相源；只要键盘与应用都遵循本协议，二者无需共享代码即可互操作。
>
> **归属与范围**：本文档是 KeyBeacon 应用仓库中权威的、独立版本化的 `protocol/` 模块。它是自包含
> 的，不依赖任何应用源码或固件仓库内部文件，因此第三方仅凭本文档即可实现合规的键盘端或主机端。本文档
> 可通过标签引用、作为固定快照 vendored，或单独提取至独立仓库，内容不变。

本规范中 MUST / SHOULD / MAY 的含义遵循 RFC 2119。键盘为**生产者**；桌面应用为**消费者**。规范
性章节仅描述线上合约；厂商与操作系统相关的注释均明确标注为**非规范性**。

---

## §1. 传输层

键盘暴露一个包含一个**状态特征**的自定义 BLE GATT **主服务**：

| 项目 | 值 |
|------|---|
| 服务 UUID | `AA440AA0-F5ED-4C48-84A1-8062D20D3D55` |
| 状态特征 UUID | `AA440AA1-F5ED-4C48-84A1-8062D20D3D55` |
| 特征属性 | `READ` \| `NOTIFY` |
| 描述符 | 客户端特征配置（CCC） |
| 权限 | 可读 |

服务 UUID 同时也是**协议兼容性标识符**——详见 §9（版本与兼容性）。

## §2. 发现与身份识别

- 当且仅当设备暴露上述服务 UUID 时，该设备才是 **KeyBeacon 键盘**。主机 MUST NOT 以设备名称、
  品牌或型号作为兼容性判断依据。
- 已连接的 BLE HID 键盘**会停止广播**，因此主机 MUST 通过**枚举已连接外设**（按 KeyBeacon 服务
  过滤，辅以 HID 服务 `0x1812`）来发现键盘，而非扫描广播包。连接后，主机 MUST 通过 GATT 服务
  发现来确认服务存在。仅当键盘尚未连接至主机时，主动扫描 MAY 被使用。
- 发现后若设备未暴露该服务，MUST NOT 将其视为兼容设备，即便它是键盘。

## §3. 键盘身份（名称）

- 键盘的人类可读**显示名称**是其 **BLE GAP 设备名称**。它在发现/连接时获取一次，**不**属于状态
  载荷的一部分。
- 主机 MUST 在 GAP 名称存在且非空时显示它；若不存在或为空，主机 MUST 显示通用占位名（如
  `Keyboard <短标识符>`）并继续连接。
- 主机 MUST NOT 维护任何型号注册表/白名单；身份仅来自服务 UUID（兼容性）与 GAP 名称（显示）。

## §4. 状态载荷

状态特征的值是一个**可变长度、小端序**快照：

| 偏移 | 大小 | 字段 | 含义 |
|------|------|------|------|
| `[0]` | 1 | `layer_index` | 当前激活层索引，`uint8`。调试/回退用；主机优先显示层名称。 |
| `[1]` | 1 | `mods` | 按住的修饰键位掩码，`uint8`（HID 布局见下）。 |
| `[2..N]` | ≥ 0 | `layer_name` | 当前激活层名称，UTF-8 编码，**无尾部 `NUL`**。长度 = 总长 − 2。 |

载荷 MUST 至少为 2 字节。`layer_name` MAY 为空。

### §4.1 修饰键位掩码（`mods`）

标准 HID 修饰字节：

| 位 | 掩码 | 按键 | 位 | 掩码 | 按键 |
|----|------|------|----|------|------|
| 0 | `0x01` | 左 Control | 4 | `0x10` | 右 Control |
| 1 | `0x02` | 左 Shift | 5 | `0x20` | 右 Shift |
| 2 | `0x04` | 左 Alt | 6 | `0x40` | 右 Alt |
| 3 | `0x08` | 左 Gui | 7 | `0x80` | 右 Gui |

主机 SHOULD 将左右两侧合并为四个逻辑指示器：

| 指示器 | 任意对应位置位时激活 |
|--------|---------------------|
| Shift | `0x02 \| 0x20` |
| Control | `0x01 \| 0x10` |
| Alt | `0x04 \| 0x40` |
| Gui | `0x08 \| 0x80` |

## §5. 行为规范

- **READ** 返回当前快照（连接时作为初始值使用）。
- **NOTIFY** 仅在快照**变化**（层切换或修饰键按下/松开）时发送；生产者 MUST 在重新计算的快照
  与上次发送的快照相同时抑制通知。空闲键盘因此不产生任何流量。
- 消费者通过 CCC 启用通知；重新连接时重新 READ 并重新订阅。

## §6. 示例

**示例 A — 层 `SYM`（索引 2），同时按住左 Shift + 右 Shift**

- `layer_index = 0x02`，`mods = 0x02 | 0x20 = 0x22`，`layer_name = "SYM" = 53 59 4D`

```
┌──────┬──────┬────────────────┐
│ 0x02 │ 0x22 │ 53 59 4D       │   → "SYM"，Shift 指示器亮起（其余熄灭）
└──────┴──────┴────────────────┘
 层索引  修饰键  "S" "Y" "M"
```

**更多快照示例**

| 状态 | 字节（十六进制） | 主机显示 |
|------|-----------------|---------|
| `BASE`（0），无修饰键 | `00 00 42 41 53 45` | "BASE"，所有指示器熄灭 |
| `NAVI`（1），仅左 Control | `01 01 4E 41 56 49` | "NAVI"，Control 亮起 |
| 层 2，**无名称** | `02 00` | 回退显示 "L2" |
| （畸形）1 字节值 | `02` | 丢弃（载荷 < 2 字节） |

## §7. 消费者（主机）规则

1. 丢弃长度小于 2 字节的载荷。
2. 以 UTF-8 解码 `layer_name`；若为空或无法解码，则显示 `L{layer_index}`。
3. 按 §4.1 合并修饰键左右两侧。
4. 将无活跃订阅视为*未连接*；永远不将过时状态显示为当前状态。
5. 通过稳定的连接标识符（而非名称）识别并记忆特定键盘。

## §8. 生产者（固件）规则

1. 从键盘权威的键映射/HID 源派生所有上报状态，永不使用第二份缓存副本。
2. 上报主机难以自行廉价获取的状态（当前激活层是典型案例）。
3. 当重新计算的快照与上次发送的快照相同时，不发出通知。
4. 仅在拥有主机 BLE 链路的角色（对于分体键盘，即中央半）上暴露该功能，其他地方均不暴露。
5. （KBP 1.3）要求加密链路：为每个 KBP 特征及其 CCC 设置加密读/写权限（Zephyr 中为
   `BT_GATT_PERM_READ_ENCRYPT` / `BT_GATT_PERM_WRITE_ENCRYPT`），使只有已绑定的主机能读取键盘状态。
   用该键盘打字的主机本就已绑定，不受影响；范围内的陌生设备会收到 *Insufficient Encryption*。

## §9. 版本与兼容性

KeyBeacon 采用语义化版本，兼容性可**在线上检测**：

- **MAJOR（破坏性）** — 重新解释现有字节位置或更改标识符。MAJOR 修订 MUST 使用**新的服务
  UUID**。主机识别其支持的服务 UUID 集合；仅暴露未知（更新/不兼容）服务的键盘将被干净地报告为
  *不受支持*，而非被错误解析。
- **MINOR（向后兼容的新增）** — 在 `layer_name` 之后追加新的**保留尾部字节**，或添加新的可选
  特征/描述符。服务 UUID 不变；旧主机忽略尾部并继续工作。
- **PATCH** — 仅澄清说明，无线上变更。

KBP `1.x` 是服务 UUID `AA440AA0-…` 加上 §4 的载荷。v1 载荷中没有显式版本字段；服务 UUID *即为*
MAJOR 版本信号。

## §10. 一致性检查清单

当以下所有条件均满足时，键盘符合 KBP 1.x（这些是一致性工具自动检查的项目）：

1. 暴露服务 `AA440AA0-…` 及特征 `AA440AA1-…`（`READ`+`NOTIFY`，存在 CCC）。
2. READ 返回满足 §4 格式且 ≥ 2 字节的快照；`layer_name` 为有效 UTF-8 或为空。
3. NOTIFY 在层/修饰键变化时触发，且在快照未变化时被抑制。
4. 已连接时仍可通过已连接外设枚举被发现（停止广播后仍可被连接至主机时发现）。
5. 广播非空 GAP 设备名称（建议；若缺失，主机使用通用占位名）。
6. 对于分体键盘：该功能仅存在于中央（主机链路）角色，副手和重置镜像中均不包含。

## §11. 保留 / 未来扩展（非规范性）

- 专用的**一次性读取"键盘名称"特征**，适用于需要与 GAP 名称不同的显示名称的键盘。向后兼容
  新增（MINOR）；服务 UUID 不变。
- 额外的保留尾部载荷字段（例如配置/输出指示器）——仅向后兼容新增。

## §12. 参考实现说明（非规范性）

- **ZMK 固件**：快照映射到 `zmk_keymap_highest_layer_active()`（→ `[0]`）、
  `zmk_hid_get_explicit_mods()`（→ `[1]`）和
  `zmk_keymap_layer_name(layer_index_to_id(idx))`（→ `[2..]`）。该功能由
  `CONFIG_ZMK_KEYBEACON` + `ZMK_BLE` + 中央角色控制。参考键盘以 shield 范围的套件形式实现，
  以便访问 ZMK 私有头文件。
- **固件名称长度注意事项**：参考固件将 `layer_name` 截断至 32 字节，使快照适配默认 ATT MTU。
  这是实现限制，**不是**协议限制。
- **macOS 主机**：发现使用 CoreBluetooth 的 `retrieveConnectedPeripherals(withServices:)`
  （已连接的 HID 键盘停止广播）；显示名称来自 `CBPeripheral.name`；稳定的记忆键为
  `CBPeripheral.identifier`。

## §13. 变更日志

- **1.3.0** — KBP 1.3（MINOR）：新增可选 Activity 特征 `AA440AA5-…`
  （`[wpm, layer_count, flags]`，flags = Caps Word 与主机的 Caps Lock），定义 Connectivity
  第 `[7]` 字节（`open_profiles`：哪些 profile 未绑定主机），规定接收器（dongle）拓扑下
  `split_link_flags` 与 Battery 的含义，新增经 USB HID 传输 KBP，新增可选 Layer Name 特征
  `AA440AA6-…`（§17），并要求生产者使用加密链路（§8）。此前全部载荷均不变。详见 §16–17
  与 `CHANGELOG.md` 1.3.0。
- **1.2.0** — KBP 1.2（MINOR）：新增一个可选、只读特征 `AA440AA4-…`（每连接主机
  上下文：**本** BLE 连接对应的已绑定槽位，零配置学到），使同时绑定的多台主机间可区分
  "在此电脑使用"与"在另一台电脑使用"；服务 UUID 与全部 1.0/1.1 载荷均不变。详见 §15
  与 `CHANGELOG.md` 1.2.0。
- **1.1.0** — KBP 1.1（MINOR）：新增两个可选特征 `AA440AA2-…`（Connectivity：能力位 +
  主机状态 + profile + 分体链路 + 输出端点 + 按半充电位）与 `AA440AA3-…`（Battery：
  整板或按半电量百分比）；服务 UUID 与 `AA440AA1-…` 载荷均**不变**。详见 §14 与
  `CHANGELOG.md` 1.1.0。
- **1.0.0** — 初始 KeyBeacon 协议：BLE GATT 服务/特征、基于服务 UUID 的身份识别、GAP 名称
  身份、`[layer_index][mods][layer_name]` 载荷、带变化抑制的 READ/NOTIFY、一致性检查清单，以及
  基于 UUID 的 MAJOR 版本控制。整合了 feature-001 状态快照合约与 feature-002 发现与身份修正。

## §14. KBP 1.1 连接与电量（可选特征）

**KBP 1.1（MINOR）新增**。服务 UUID 保持 `AA440AA0-…` 不变；KBP 1.0 的特征 `AA440AA1-…`
**完全不动**。KBP 1.1 引入**两个新的可选特征**，键盘 可 暴露它们以描述其实时连接与电量
状态。不识别这两个特征的主机忽略它们并继续按 KBP 1.0 主机工作。

### §14.1 范围与版本

- **KBP MAJOR**：1（服务 UUID `AA440AA0-F5ED-4C48-84A1-8062D20D3D55` **不变**）。
- **KBP MINOR**：升至 **1.1**。
- **破坏性变更**：无。KBP 1.0 的特征 `AA440AA1-…` **不变**。
- 向后兼容保证：
  - KBP 1.0 主机（只订阅 `AA440AA1-…`）连接 KBP 1.1 键盘 → 新特征未被订阅，固件不在
    其上发出通知，行为完全退化为 1.0。
  - KBP 1.1 主机连接 KBP 1.0 键盘 → GATT 发现找不到新特征，主机 必须 **整张隐藏 1.1
    UI**，其他行为与 1.0 完全一致。

### §14.2 两个新特征

| 项 | Connectivity 特征 | Battery 特征 |
|---|------------------|-------------|
| UUID | `AA440AA2-F5ED-4C48-84A1-8062D20D3D55` | `AA440AA3-F5ED-4C48-84A1-8062D20D3D55` |
| 属性 | `READ` \| `NOTIFY` | `READ` \| `NOTIFY` |
| 描述符 | 客户端特征配置（CCC，`0x2902`） | 客户端特征配置（CCC，`0x2902`） |
| 承载 | 所有状态性字段 + 能力位 | 电量百分比（整板或按半） |
| notify 节流 | 变即发（状态性） | 变化 ≥ 1 pp **或** 距上次 ≥ 1 秒（数值性） |
| 可选 | 是——若固件不实现任何 1.1 可选字段，整个特征 可 缺省 | 是——若固件不上报电量，整个特征 可 缺省 |

两个特征均位于 KBP 1.0 **同一个** 主服务 `AA440AA0-…` 下；生产者 必须 不新增 service。

### §14.3 Connectivity 特征载荷

#### §14.3.1 布局（小端序，**固定长度 ≥ 7 字节**）

| 偏移 | 大小 | 字段 | 范围 / 编码 |
|------|-----|-----|------------|
| `[0]` | 1 | `capability_bits` | uint8，每位含义见 §14.3.2 |
| `[1]` | 1 | `host_state` | bit 0: `connected`；bits 1–2: `last_disconnect_reason`（0 未知 / 1 主动 / 2 超时 / 3 保留）；bits 3–7 保留（1.1 固件 必须 发 0） |
| `[2]` | 1 | `profile_index` | bits 0–6: 1 起索引（0 = 字段不适用）；bit 7: `profile_open`（1 = open 待配对） |
| `[3]` | 1 | `profile_max_slots` | uint8，固件声明的最大槽位数（0 = 字段不适用） |
| `[4]` | 1 | `split_link_flags` | bit 0: left_online；bit 1: right_online；bits 2–7 保留（1.1 必须 发 0） |
| `[5]` | 1 | `output_endpoint` | 0 = 未知 / 1 = USB / 2 = BLE / 3–255 保留（预留未来扩展） |
| `[6]` | 1 | `charging_flags` | bit 0: left_charging（`is_split = 0` 时为整板，**要求** `has_left_charging = 1`）；bit 1: right_charging（**要求** `is_split = 1` **且** `has_right_charging = 1`；整板时固件 必须 发 0）；bits 2–7 保留 |
| `[7..N]` | ≥ 0 | 保留尾部字节 | 未来 MINOR 的追加字段；**生产者** 在 1.1 发 0 字节（即载荷恰为 7 字节）；**消费者** 必须 忽略尾部 |

#### §14.3.2 `capability_bits`（byte 0）

| 位 | 掩码 | 名称 | 含义 |
|----|------|------|------|
| 0 | `0x01` | `is_split` | 该键盘为分体（ZMK 参考实现绑定 `CONFIG_ZMK_SPLIT`） |
| 1 | `0x02` | `has_host_connection` | `host_state` 字段有效 |
| 2 | `0x04` | `has_profile` | `profile_index` + `profile_max_slots` 有效 |
| 3 | `0x08` | `has_split_link` | `split_link_flags` 有效；**要求** bit 0 = 1 |
| 4 | `0x10` | `has_output_endpoint` | `output_endpoint` 有效 |
| 5 | `0x20` | `has_left_charging` | `charging_flags.bit 0` 有效（整板时为 overall） |
| 6 | `0x40` | `has_right_charging` | `charging_flags.bit 1` 有效；**要求** bit 0 = 1（`is_split = 1`）；整板时固件 必须 发 0 |
| 7 | `0x80` | 保留 | 1.1 固件 必须 发 0 |

#### §14.3.3 生产者不变量（固件 必须 保证）

- **P-C1**：若 `has_split_link = 1`，则 `is_split = 1`。
- **P-C2**：对任一能力位 = 0 的字段，固件 可 填 0 字节；消费者 必须 忽略该字段的具体值。
- **P-C3**：`profile_index` bits 0–6 ≤ `profile_max_slots`（索引 必须 不越界）。
- **P-C4**：1.1 固件 必须 把保留位全部发 0（byte 1 bits 3–7、byte 4 bits 2–7、byte 6 bits 2–7、byte 0 bit 7、byte 7+）。
- **P-C5**：若 `has_right_charging = 1`，则 `has_left_charging = 1` **且** `is_split = 1`；整板键盘（`is_split = 0`）下 `has_right_charging` 必须 = 0 且 `charging_flags.bit 1` 必须 = 0。

#### §14.3.4 消费者规则（主机 必须 保证）

- **C-C1**：载荷长度 **< 7 字节** → 整条丢弃，记一次结构化诊断日志，**不** 更新 UI。
- **C-C2**：载荷长度 **≥ 7 字节** → 消费 byte 0..6，忽略 byte 7+（保证 MINOR 向上兼容）。
- **C-C3**：若 `capability_bits.has_split_link = 1` 但 `is_split = 0`，主机 必须 把 `has_split_link` 当作 0（视为固件 bug），记一次 `capability.inconsistent` 诊断日志。
- **C-C4**：若 `profile_index` bits 0–6 > `profile_max_slots`，主机 必须 把 UI 显示的 index 钳制在 `profile_max_slots` 并记一次 `profile.out_of_range` 诊断日志。
- **C-C5**：对 `output_endpoint` 的 3–255 保留值，主机 必须 显示为"未知端点（0x__）"而非崩溃。
- **C-C6**：若 `has_right_charging = 1` 但 `is_split = 0`，主机 必须 把 `has_right_charging` 当作 0（视为固件 bug），记一次 `capability.inconsistent` 诊断日志，且 必须 不渲染右半充电图标。
- **C-C7**：若 `has_left_charging = 0` 但 `charging_flags.bit 0` 非 0，主机 必须 忽略该位值并记一次 `capability.inconsistent` 诊断日志（bit 1 同理）。

#### §14.3.5 Notify 节流（生产者 必须 保证）

- 状态性字段的任一比特翻转或枚举值变化 → **立即** notify 当前 snapshot。
- 继承 KBP 1.0 §5 "snapshot 未变不发" 抑制规则：固件 必须 在重新计算的 snapshot 与上次发送的 snapshot 字节相等时**抑制**通知。

### §14.4 Battery 特征载荷

#### §14.4.1 布局（小端序，**长度随 `is_split`**）

| 情形（来自 `capability_bits.is_split`） | 载荷长度 | 字节 |
|------|------|------|
| `is_split = 0`（整板） | **1 字节** | `[0]` = `overall_battery_percent`（uint8） |
| `is_split = 1`（分体） | **2 字节** | `[0]` = `left_battery_percent`，`[1]` = `right_battery_percent`（各 uint8） |

#### §14.4.2 电量取值（uint8 编码）

| 值范围 | 含义 |
|------|------|
| `0..100` | 正常百分比 |
| `101..254` | 保留 |
| `255` | sentinel：读取失败 / 临时不可用（例如 I²C 短暂失联） |

#### §14.4.3 生产者不变量（固件 必须 保证）

- **P-B1**：载荷长度与 `is_split` 严格一致（不发 0 字节、不发 3 字节以上）。
- **P-B2**：固件 **透传原始读数**；必须 不在固件层做滑动平均 / 平滑，以防把"读取瞬时失败"洗成"正常低电"。
- **P-B3**：若固件整体无法上报电量 → 整个 Battery 特征 必须 不实现（GATT 发现时不出现）。

#### §14.4.4 消费者规则（主机 必须 保证）

- **C-B1**：若 `capability_bits.is_split = 0` 而载荷 ≠ 1 字节 → 丢弃并记 `battery.length_mismatch`。
- **C-B2**：若 `is_split = 1` 而载荷 ≠ 2 字节 → 丢弃并记 `battery.length_mismatch`。
- **C-B3**：字节值 ∈ [0, 100] → 显示百分比；= 255 → 显示 "读取失败"；101–254 → 显示 "读取失败" 并记 `battery.out_of_range`。
- **C-B4**：主机 可 对渲染值做 ≤ 3 秒的滑动平均作为抖动平滑，必须 不影响 SC-003 判定（即诊断日志中保留原始字节）。

#### §14.4.5 Notify 节流（生产者 必须 保证）

数值性字段节流规则，**或** 关系触发：

- 条件 A：相对上一次已发送的字节值变化 ≥ 1（即 ≥ 1 个百分点）。
- 条件 B：距上一次该字段 notify 已 ≥ 1 秒。

**A ∨ B** 成立 → notify。继承 KBP 1.0 §5 的 "snapshot 未变不发" 规则（即原始字节完全相等时不触发）。

### §14.5 发现与订阅（消费者流程）

- 服务发现仍按 KBP 1.0 §2：通过 `retrieveConnectedPeripherals(withServices: [HID, KBPService])` 枚举已连接外设，GATT 中确认 `AA440AA0-…` 服务存在。
- 服务存在后，消费者 必须 请求发现 service 下 **所有** characteristics，根据各 UUID 的 **存在性** 判定键盘声称支持的 KBP MINOR：
  - 只找到 `AA440AA1-…` → 1.0 only；消费者 必须 不展示 1.1 UI。
  - 找到 `AA440AA1-…` 和 `AA440AA2-…` → 支持 1.1 Connectivity 字段；再按 `AA440AA3-…` 是否存在决定电量 UI。
  - 找到 `AA2` 但 `AA1` 缺失 → 异常；主机 必须 记 `discovery.anomaly` 并按 1.0-only 行为处理（永不裸信任 1.1 字段）。
- 消费者 必须 对已订阅的每个新特征在重连时 **重新** READ + CCC subscribe。

### §14.6 版本信号与升级路径

- 服务 UUID 不变意味着 KBP 1.0 / 1.1 **wire 可识别性等价**；MINOR 判定靠 characteristic 存在性。
- 未来 KBP 1.2+ 必须 继续按本契约的 "**追加 characteristic** 或 **在 Connectivity 的保留尾部字节中追加**" 策略推进（README §9 MINOR 规则）。
- 任何涉及重新解释 byte 位置 / 修改 UUID 的变更一律 **MAJOR**，必须 走 service UUID 替换路径。

### §14.7 与 §10 一致性清单的扩展

本节对应的新增一致性条目（在 `conformance/checklist.md` 落实为 C7–C12；见 `conformance/CONFORMANCE.md`）：

- **C7**：`AA440AA2-…` 若存在：properties = `READ`+`NOTIFY`，带 CCC。
- **C8**：Connectivity READ 返回 ≥ 7 字节，各字段符合 §14.3 与不变量 P-C1..P-C5。
- **C9**：`AA440AA3-…` 若存在：properties = `READ`+`NOTIFY`，带 CCC，且载荷长度与 `is_split` 一致。
- **C10**：状态性字段变化触发 NOTIFY；snapshot 未变抑制继续生效。
- **C11**：数值性字段节流符合 §14.4.5（≥ 1 pp **或** ≥ 1 s，或 关系）。
- **C12**：1.1 新特征仅在分体键盘的 central 角色实现（§8.4 "feature 仅从 central 暴露" 规则延伸到 1.1）。

### §14.8 固件参考映射（非规范性，ZMK）

| KBP 1.1 字段 | ZMK 参考源 |
|-------------|-----------|
| `is_split` 位 | `IS_ENABLED(CONFIG_ZMK_SPLIT) && IS_ENABLED(CONFIG_ZMK_SPLIT_ROLE_CENTRAL)` |
| `host_state.connected` | `zmk_ble_active_profile_is_connected()` + 订阅 `zmk_ble_active_profile_changed` |
| `profile_index` + `profile_open` + `profile_max_slots` | `zmk_ble_active_profile_index()`、`zmk_ble_active_profile_is_open()`、`ZMK_BLE_PROFILE_COUNT` |
| `split_link_flags` | 订阅 `zmk_split_bt_peripheral_status_changed`；读 `zmk_split_bt_peripherals_connected()` |
| `output_endpoint` | 订阅 `zmk_endpoint_changed`；读 `zmk_endpoints_selected()`（映射 USB_HID → 1，BLE → 2） |
| `charging_flags.bit 0`（`has_left_charging`） | 可选：板级 charger GPIO（整板时为 overall；多数板不实现） |
| `charging_flags.bit 1`（`has_right_charging`） | 可选：peripheral 侧 charger GPIO 经分体同步总线上报（仅 split central 需要） |
| `overall_battery` / `left_battery` / `right_battery` | 订阅 `zmk_battery_state_changed` + `zmk_peripheral_battery_state_changed`；central 侧聚合 |

API 名随 ZMK 版本可能有变；实施阶段（`zmk-keybeacon` 外部模块）必须 核对当前 ZMK main 分支的实际符号。

## §15. KBP 1.2 每连接主机上下文（可选特征）

**KBP 1.2（MINOR）新增**。服务 UUID 保持 `AA440AA0-…` 不变；KBP 1.0 / 1.1 的所有特征（`AA440AA1-…`、`AA440AA2-…`、`AA440AA3-…`）**逐字节不变**，§14 完全不动。KBP 1.2 引入**一个新的可选、只读特征**，让每台已连接主机**零配置**学到**它自己**这条 BLE 链路对应的是哪个已绑定 profile（槽位）——于是同时绑定多台主机的键盘能区分"键盘正在**此**电脑打字"与"正在另一台电脑使用"。不识别该特征的主机忽略它并继续按 KBP 1.1 主机工作。

### §15.1 范围与版本

- **KBP MAJOR**：1（服务 UUID `AA440AA0-F5ED-4C48-84A1-8062D20D3D55` **不变**）。
- **KBP MINOR**：升至 **1.2**。
- **破坏性变更**：无。`AA440AA1/AA2/AA3-…` 均不变；§14 完全不动。
- 向后兼容保证：
  - KBP ≤ 1.1 主机连接 1.2 键盘 → 新特征不在主机的列表中，永不被读取/订阅；1.0/1.1 行为完全一致。
  - 1.2 主机连接 ≤ 1.1 键盘 → GATT 发现找不到 `AA440AA4-…`；主机 必须 仅退化为链路级状态，必须 不臆造"在此使用 / 在别处使用"的结论。

### §15.2 为何采用只读特征（设计理由，非规范性）

§14 Connectivity 的活跃 profile 通过**广播 NOTIFY** 下发——每台已绑定主机收到逐字节相同的载荷，故 `profile_index` 命名的是**全局**活跃槽位，在每台主机上都相同。相较之下，GATT **READ** 天然是**每连接的**：固件知道是哪条链路发起的读，可 对每台主机给出不同答案。把每连接槽位承载在**只读**特征（无 NOTIFY）上，可保证主机读到的永远是它自己的每连接值，不存在需要区分的广播帧。

### §15.3 新特征

| 项 | Link-slot 特征 |
|---|----------------|
| UUID | `AA440AA4-F5ED-4C48-84A1-8062D20D3D55` |
| 属性 | `READ` only（必须 不 `NOTIFY`；必须 不暴露 CCC `0x2902`） |
| 承载 | **本** BLE 连接对应的 profile 槽位 |
| 可选 | 是——整个特征 可 缺省（固件不支持 per-link 时） |
| 存在性 | 其存在**即**为 per-link 能力信号（与 §14.5 同一约定） |

该特征位于 KBP 1.0 **同一个** 主服务 `AA440AA0-…` 下；生产者 必须 不新增 service。

### §15.4 Link-slot 特征载荷

#### §15.4.1 布局（小端序，**固定长度 ≥ 1 字节**）

| 偏移 | 大小 | 字段 | 范围 / 编码 |
|------|-----|-----|------------|
| `[0]` | 1 | `local_link_profile` | bits 0–6：本连接对应的 1 起槽位（`0` = 未确定 / 不适用）；bit 7：保留（1.2 固件 必须 发 0） |
| `[1..N]` | ≥ 0 | 保留尾部字节 | 未来 MINOR 的追加字段；**生产者** 在 1.2 发 0 字节（即载荷恰为 1 字节）；**消费者** 必须 忽略尾部 |

#### §15.4.2 每连接语义

- READ 响应中的 `local_link_profile` 是**发起该 READ 的这条 BLE 连接**对应的槽位。
- 因 `AA440AA4-…` 无 NOTIFY，不存在广播帧；消费者的每一次读都得到它自己的每连接值。

#### §15.4.3 生产者不变量（固件 必须 保证）

- **P-L1**：`AA440AA4-…` 若暴露 → 属性恰为 `READ`（无 `NOTIFY`、无 CCC）。
- **P-L2**：若无法把连接 peer 解析到已绑定槽位（空 / 未配对 / open / 可解析私有地址不匹配）→ 发 `local_link_profile` bits 0–6 = `0`；固件 必须 不发猜测的槽位。
- **P-L3**：bits 0–6 > 0 时，其值 必须 ≤ `profile_max_slots`（§14.3.1 `[3]`）。
- **P-L4**：`[0]` bit 7 必须 为 0（保留）。
- **P-L5**：与 §14 诸特征一样，`AA440AA4-…` 仅由分体键盘的 central（host-link）角色暴露（延伸 §14.7 C12）。

#### §15.4.4 消费者规则（主机 必须 保证）

- **C-L1**：`AA440AA4-…` 若存在 → READ 一次以学到 `local_link_profile`；无需订阅。
- **C-L2**：`AA440AA4-…` 若缺失 → 仅渲染链路级状态；必须 不渲染"在此使用 / 在别处使用"，必须 不臆造槽位。
- **C-L3**：载荷长度 **< 1 字节** → 视为未确定并记 `hostlink.cannot_determine`。
- **C-L4**：bits 0–6 > `profile_max_slots` → 把显示的槽位钳制在 `profile_max_slots` 并记 `profile.out_of_range`（同 §14.3.4 C-C4）。
- **C-L5**：载荷 `[1..]` 必须 被忽略（MINOR 向上兼容）。
- **C-L6**：§14 Connectivity 的全部解析（`[0..6]`、C-C1..C-C7）**不变**。

### §15.5 发现与读取（消费者流程）

- 发现沿用 §14.5。服务确认且所有特征枚举完毕后，per-link 能力由 `AA440AA4-…` 的**存在性**判定：
  - `AA440AA4-…` 存在 → per-link 主机上下文可用：READ 它以学到本主机槽位。
  - `AA440AA4-…` 存在但 `AA440AA2-…` 缺失 → 异常；主机 必须 记 `discovery.anomaly` 并按 per-link 不可用处理（per-link 需要 Connectivity 的 active/output 字段做比较）。
- 每次重连，消费者 必须 重新 READ `AA440AA4-…`（会话级学习）；槽位 **不** 跨启动持久化。

### §15.6 与 §10 / §14.7 一致性清单的扩展

本节对应的新增一致性条目（在 `conformance/checklist.md` 落实为 C13–C14）：

- **C13**：`AA440AA4-…` 若存在 → properties = `READ` only（无 `NOTIFY`、无 CCC），READ 载荷 ≥ 1 字节，且 `[0]` bit 7 = 0。*（若存在则 REQUIRED。）*
- **C14**：`AA440AA4-…` 若存在 → `[0]` bits 0–6 ∈ `{0} ∪ [1, profile_max_slots]`（允许 0，表未确定；否则在范围内）。*（若存在则 REQUIRED。）*

### §15.7 固件参考映射（非规范性，ZMK）

| KBP 1.2 字段 | ZMK 参考源 |
|-------------|-----------|
| `local_link_profile` | 在 GATT read 回调中，用 `bt_conn_get_dst(conn)` 把 peer 解析到已绑定 profile 索引（与绑定槽位身份表比对）；无匹配槽位时发 `0` |

API 名随 ZMK 版本可能有变；实施阶段（`zmk-keybeacon` 外部模块）必须 核对当前 ZMK main 分支的实际符号。

## §16. KBP 1.3 活动、空 profile、接收器与 USB（可选）

### §16.1 范围与版本

- **KBP MINOR**：**1.3**。服务 UUID `AA440AA0-…` 与 AA1–AA4 载荷均不变。
- 本节内容全部可选。1.2 主机忽略新特征与 Connectivity 新字节；1.3 主机把它们缺失视为"未上报"。

### §16.2 Activity 特征（`AA440AA5-…`）

`READ` | `NOTIFY`（含 CCC），位于同一服务下。小端序，**长度 ≥ 2**：

| 偏移 | 长度 | 字段 | 编码 |
|------|------|------|------|
| `[0]` | 1 | `wpm` | 每分钟单词数 `0..254`；`255` = 键盘不计算 |
| `[1]` | 1 | `layer_count` | 键位图的层数，供主机每层画一个标记；`0` = 未知 |
| `[2]` | 1 | `flags` | bit 0：Caps Word 生效；bit 1：Caps Lock 开（键盘正在输入的那台主机报给键盘的 LED 状态）；bit 2–7 保留，为 0。可省略：2 字节载荷表示全部为 0 |
| `[3..N]` | ≥ 0 | 保留 | 消费者必须忽略 |

- **生产者**：任一字节变化即 notify（沿用 §5 快照不变抑制）。打字时 WPM 每秒可变化数次，停止打字后应回落到 `0`。
- **消费者**：载荷 < 2 字节则丢弃；缺少 `[2]` 表示无标志。

### §16.3 Connectivity 第 `[7]` 字节：`open_profiles`

| 偏移 | 长度 | 字段 | 编码 |
|------|------|------|------|
| `[7]` | 1 | `open_profiles` | bit *n* 置位 = profile *n*+1 未绑定主机（空，或等待配对）；第 8 个之后的 profile 不上报 |

主机可据此把空 profile 与已配对的区分显示。7 字节载荷表示未上报 `open_profiles`，仅知道当前 profile 的 `profile_open` 位（§14.3.1）。

### §16.4 接收器（dongle）拓扑

当键盘的 central 是接收器、**两半都是 peripheral** 时：

- `split_link_flags` bit 0 为**左半的链路**（peripheral 0），bit 1 为右半（peripheral 1）；bit 0 不再由 central 隐含。
- Battery `[0]` / `[1]` 为左右两半的电量；不上报接收器自身的供电。某半上报电量之前为 `255`。
- `charging_flags` bit 0 / bit 1 同样分属左右两半。按 P-C5 的要求，`has_left_charging` 与 `has_right_charging` 一同设置：任一半上报充电状态后即置位。
- `is_split` 与 `has_split_link` 保持为 1，载荷形状与分体键盘一致。

### §16.5 经 USB HID 传输 KBP

经 USB 连接、主机可能与其没有 BLE 链路的键盘，可以在一个**厂商自定义 HID 接口**上提供相同载荷：

| 项 | 值 |
|----|----|
| Usage page / usage | `0xFFAA` / `0x44`（顶层 application collection） |
| Report ID | `1` = AA1 状态，`2` = AA2 连接，`3` = AA3 电量，`4` = AA5 活动 |
| Report 主体 | report ID 之后 **15 字节**：`[length]`，接着 `length` 个载荷字节，其余补 0 |
| Input report | 该载荷变化时发送（对应 BLE 的 NOTIFY） |
| Feature report | Get_Report 返回该载荷的当前值（对应 BLE 的 READ） |

- 一个 report 正好放进 16 字节的 HID 中断包，因此载荷至多 **14 字节**：AA1 的 `layer_name` 截断到 12 字节，且在 UTF-8 字符边界处截断。
- **身份**：显示名为 USB 产品字符串；主机以 USB 厂商 ID、产品 ID 与序列号记住键盘。
- **发现**：主机按 usage page 与 usage 匹配，然后依次读取 feature report 2、3、1、4（先读 Connectivity，以便在读 Battery 前知道 `is_split`）。读取失败或不存在的 report 表示该载荷未提供，等同 BLE 上缺少该特征。
- AA4 没有 USB report：经 USB 连接的主机就是键盘插着的那台电脑，因此输出端点为 USB 即表示"在此电脑使用"。
- 在 macOS 上，厂商自定义接口无需"输入监控"权限。

### §16.6 固件参考映射（非规范性，ZMK）

| KBP 1.3 字段 | ZMK 参考源 |
|-------------|-----------|
| `wpm` | `zmk_wpm_get_state()`，在 `zmk_wpm_state_changed` 时 notify |
| `layer_count` | `ZMK_KEYMAP_LAYERS_LEN` |
| Caps Word | ZMK 树提供的 `zmk_caps_word_state_changed` 事件 |
| Caps Lock | `zmk_hid_indicators_get_current_profile() & HID_INDICATOR_CAPS_LOCK`（`CONFIG_ZMK_HID_INDICATORS`） |
| `open_profiles` | 逐个 profile 调用 `zmk_ble_profile_is_open(i)` |
| 接收器链路 | 分体传输的每个 peripheral 链路状态（如 zmk-split-esb 的链路事件） |

## §17. KBP 1.3 层名（可选）

### §17.1 范围与版本

- **KBP MINOR**：**1.3**，与 §16 同属该版本。服务 UUID `AA440AA0-…` 与 AA1–AA5 载荷均不变。
- AA1 只携带当前层的名字。需要显示其他层（滚轮、列表）的主机可在此逐个查询；没有此特征时，主机只能在各层被激活时逐步得知其名字。

### §17.2 Layer Name 特征（`AA440AA6-…`）

`READ` | `WRITE`，无 CCC，位于同一服务下。查询流程：

1. 主机**写入**一个字节：层索引（`0..layer_count-1`，同 AA1 `[0]`）。
2. 主机**读取**该索引的 `[layer_index, layer_count, layer_name...]`：

| 偏移 | 长度 | 字段 | 编码 |
|------|------|------|------|
| `[0]` | 1 | `layer_index` | 最近一次写入的索引；未写入前为 `0` |
| `[1]` | 1 | `layer_count` | 键位图的层数，同 AA5 `[1]` |
| `[2..N]` | ≥ 0 | `layer_name` | UTF-8，无结束符，同 AA1；该层无名或索引超出最后一层时为空 |

- **生产者**：选择是键盘上的单一值，不区分主机；写入多于一个字节时取第一个。读取总是反映当前键位图（名字可能在运行时改变）。
- **消费者**：写入，等待写响应，再读取；核对 `layer_index` 与写入的索引，不一致则丢弃。连接后从 `0` 到 `layer_count - 1` 逐个查询。载荷 < 2 字节则丢弃。空名字按 AA1 的做法显示为 `L<索引>`。

### §17.3 经 USB HID

Report ID **`5`** = AA6，**仅 feature report**（无 input report），主体格式同 §16.5：

- **选择**：Set_Report（feature，ID 5），主体 `[1, layer_index]`。主机可以在前面带上 report ID 字节（macOS 即如此），键盘会跳过它。
- **读取**：Get_Report（feature，ID 5）返回上述载荷；`layer_name` 截断到 12 字节，且在 UTF-8 字符边界处截断，同 AA1。
- 不支持 AA6 的键盘没有 report 5：Set_Report 失败，主机即停止查询。

### §17.4 固件参考映射（非规范性，ZMK）

| KBP 1.3 字段 | ZMK 参考源 |
|-------------|-----------|
| `layer_name` | `zmk_keymap_layer_name(zmk_keymap_layer_index_to_id(layer_index))` |
| `layer_count` | `ZMK_KEYMAP_LAYERS_LEN` |
