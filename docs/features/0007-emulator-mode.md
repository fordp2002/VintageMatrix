# 0007: Emulator mode

| | |
|---|---|
| **Status** | Deferred |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 03-matrix, 10-firmware |

## Summary

An emulator can claim the keyboard over USB. While it holds the claim, the keyboard stops typing into the computer and sends its keys only to the emulator, over a raw HID interface, whether or not the emulator has the focus. The emulator chooses what it gets: the key's position in the original machine's own matrix (with a PC keycode as well), so it can feed the keyboard matrix it emulates with no PC layout in between; or the same keyboard reports a normal USB keyboard sends, for an emulator that only wants the claim. If the emulator stops, the keyboard goes back to being a normal keyboard within a second.

## Motivation

A retro keyboard on a PC is usually there to drive an emulator. Today that goes through the PC's keyboard handling, which causes three problems:

- **Focus.** The emulator only gets keys while its window has the focus. Keys typed while another window has it go to that window, and desktop shortcuts (Alt+Tab, Ctrl+Alt+…, the Windows key) are taken before the emulator sees them.
- **Translation.** The keyboard sends PC keycodes, the PC's layout setting turns them into characters, and the emulator turns those back into its own matrix. Every step loses something. Shift+2 is `"` on a BBC Micro but `@` or `"` on a PC depending on the layout. BREAK, COPY and Shift Lock have no PC keys. Each emulator has its own table for this, which is why there's no Acorn standard yet.
- **Lights.** On a BBC Micro the computer controls Caps Lock, Shift Lock and the cassette motor lights. Through the PC's keyboard handling, an emulator can't reach them.

The keyboard already knows which key of the original matrix was pressed. Sending that straight to the emulator removes the translation altogether, and gives a common form that the Acorn keyboard standard can build on.

### Without firmware changes

On Linux an emulator can open the keyboard's input device (`/dev/input/eventN`) and take it with `EVIOCGRAB`. It then gets every key whatever has the focus, and the desktop gets none. That solves focus on Linux today, but not translation or lights, and Windows has no equivalent that also stops other programs getting the keys. It is worth recommending in the meantime.

Tried on 2026-12-09 with the Master 128 keyboard and `tools/grab_test.py`: every key reached the grabbing program and none reached the desktop, while another keyboard typed normally. The script also sets Caps Lock's light this way, but whether the keyboard showed it wasn't checked.

## Design

### Turning it on

Emulator mode is a USB interface of its own in the design, beside `usb-hid` (FW-005):

```json
"interfaces": [{ "type": "usb-hid" }, { "type": "emulator", "matrix": "acorn-bbc" }]
```

`matrix` names the original machine's matrix that the design's row and column numbers follow, so an emulator knows how to read them (see **Positions**). It is optional. Without it, the positions are just the design's own.

In the editor it is an **Emulator mode** tick box under **Connection** in the controller settings, with the matrix name beside it.

Emulator mode needs USB. It uses QMK's raw HID (`RAW_ENABLE = yes`) on VintageMatrix's own usage page (see **Finding the keyboard**). The development commands of 0006 should move to the same interface, so there is only one.

### Finding the keyboard

An emulator doesn't need to know any USB vendor or product IDs. It finds VintageMatrix keyboards like this:

1. List the HID interfaces with `hidapi`, and keep those with **usage page `0xFF56` and usage `0x4D`** ("V", "M"). This is VintageMatrix's own raw HID interface, set with QMK's `RAW_USAGE_PAGE` and `RAW_USAGE_ID`. It isn't QMK's default (`0xFF60`, `0x61`), which VIA uses, so the two can't be confused. Its reports are 32 bytes (QMK's `RAW_EPSIZE`, the same on every board).
2. Open each one and send **Hello**, giving the newest API version the emulator understands.
3. Keep the ones whose reply starts with the signature `VMTX`. Anything else is not a VintageMatrix keyboard, and is closed again.
4. Read each keyboard's details (**Hello reply** and **Text**) to choose one. The serial number tells two keyboards of the same design apart, so an emulator can remember which one it used last.

Hello and Text work whether or not the keyboard is claimed, so an emulator can list keyboards, with their names and versions, without disturbing anyone.

On Linux the raw HID device needs the udev rule from 0006, matched on the usage page rather than on IDs if possible, or on the IDs the project chooses.

### API version

The API has a version of two numbers, **major.minor**. This proposal is **1.0**.

- **Minor** goes up when something is added: a new message, a new format, a new capability bit, or a new text field. Older emulators carry on working, because they never ask for the new things.
- **Major** goes up only when an existing message changes in a way older emulators can't understand. A keyboard supports one major version.

The emulator gives its newest version in **Hello**, and the keyboard gives its own in the reply. If the major versions differ, the keyboard refuses a **Claim** (reply 3), but still answers Hello and Text, so the emulator can tell the user what's wrong. Within one major version, each side only uses what the lower minor version has, and the **capabilities** bits say exactly which optional features this keyboard has.

Any message type the keyboard doesn't know gets **Unknown**, naming it, so a newer emulator can tell "not supported" from "lost".

Hello, its reply and Unknown keep their layout in every future version, so any emulator can always find out what it's talking to.

### Claiming

1. The emulator finds the keyboard and checks its version (above).
2. It sends **Claim**, with a heartbeat time and a format.
3. The keyboard releases every held key on its normal connection (as in 0006), stops sending normal key presses, and from then on sends keys to the emulator. Keys still held at the claim are ignored until they are released.
4. The emulator sends **Heartbeat** at least once per heartbeat time.
5. **Release**, or a missed heartbeat, ends the claim. The keyboard sends a release for every held key to the emulator, then goes back to its normal connection, again ignoring keys still held until they are released.

So a crashed or closed emulator leaves at worst a keyboard that is dead for one heartbeat time. Only one program can hold a claim at a time. A second Claim is refused until the first ends.

### Messages

Reports are 32 bytes. Byte 0 is the message type. Unused bytes are zero. Numbers are little-endian. Text is UTF-8, zero-padded.

**From the emulator to the keyboard**

| Byte 0 | Message | Contents |
|---|---|---|
| `0x10` | Hello | bytes 1–2: the newest API version the emulator understands (major, minor) |
| `0x11` | Claim | bytes 1–2: heartbeat time in ms (100 to 5000; 0 means 1000); byte 3: format, 0 = key events, 1 = keyboard reports (see **Formats**) |
| `0x12` | Heartbeat | none |
| `0x13` | Release | none |
| `0x14` | State | none: asks for every key currently down |
| `0x15` | Lights | byte 1: a bit for each light (bit 0 Caps Lock, bit 1 Shift Lock, bit 2 Scroll Lock / cassette motor, bit 3 Num Lock) |
| `0x16` | Text | byte 1: which text (0 design name, 1 serial number, 2 firmware, 3 keyboard name) |

**From the keyboard to the emulator**

| Byte 0 | Message | Contents |
|---|---|---|
| `0x90` | Hello reply | bytes 1–4: `VMTX`; bytes 5–6: the keyboard's API version (major, minor); bytes 7–8: capabilities (below); byte 9: rows; byte 10: columns; byte 11: lights present (the same bits as **Lights**); byte 12: reserved; bytes 13–15: firmware version (major, minor, patch); bytes 16–31: the `matrix` name |
| `0x91` | Claim reply | byte 1: 0 = claimed, 1 = already claimed by another program, 2 = format not supported, 3 = API major version differs |
| `0x92` | Key events | byte 1: sequence number; byte 2: number of events (1 to 6); bytes 3–4: time in ms (wraps); then 4 bytes per event (below) |
| `0x93` | State reply | the keys currently down, in the claimed format |
| `0x94` | Claim ended | byte 1: 0 = released, 1 = heartbeat missed |
| `0x95` | Keyboard report | bytes 1–8: a standard 8-byte USB keyboard boot report (modifiers, reserved, six keys) |
| `0x96` | Text reply | byte 1: which text; bytes 2–31: the text (up to 30 bytes) |
| `0xFF` | Unknown | byte 1: the message type that wasn't understood |

**Capabilities** (bits of bytes 7–8 of the Hello reply):

| Bit | Means |
|---|---|
| 0 | Key events (format 0) |
| 1 | Keyboard reports (format 1) |
| 2 | Lights can be set by the emulator |
| 3 | Keys outside the matrix (such as BREAK) |
| 4 | A Shift Lock key |

The texts are: the design's name; a serial number unique to this keyboard (from the controller's own unique ID, so it needs no setting); the firmware, such as `VintageMatrix 0.19.0 / QMK 0.27`; and the keyboard's name as shown in USB.

### Formats

The emulator chooses one when it claims:

- **Key events (format 0)** are for emulators that want the original machine's matrix. Each key's row and column come straight from the matrix, before layers, Shift Lock or anything else in the firmware, so the emulated machine sees what the real one would.
- **Keyboard reports (format 1)** are for emulators that already handle a PC keyboard and only want the claim, so they get the keys whatever has the focus and the desktop doesn't. The keyboard sends exactly the reports it would have sent as a normal USB keyboard, after layers and Shift Lock (in its current mode), but over raw HID instead. An emulator can pass them to the code it already has for PC keyboards. The **State** reply is then one keyboard report.

Each key event is 4 bytes:

| Byte | Meaning |
|---|---|
| 0 | Row |
| 1 | Column |
| 2 | Bit 0: 1 = pressed, 0 = released. Bit 1: 1 = a key outside the machine's matrix (see below) |
| 3 | The key's base-layer keycode as a USB HID keyboard usage, or 0 if it has none |

Events are sent in the order they happen. The sequence number lets the emulator spot a lost report. If it does, it sends **State** to catch up.

Keys go through the design's debouncing (including `firmware.oldSwitches`, FW-033) before they are sent. They don't repeat: the emulated machine repeats keys itself.

### Positions

The row and column are the ones the firmware already uses: the design's own row and column numbers, counted in the order of `matrix.rows` and `matrix.cols`. A design with `matrix` set promises that its numbering follows that machine's own matrix, so an emulator for that machine can use them as they are.

| `matrix` | Means |
|---|---|
| `acorn-bbc` | The BBC Micro and Master 128 keyboard matrix, as the machine's keyboard decoding numbers it: rows 0–7, and columns 0–9 on the BBC Micro or 0–12 on the Master 128, whose keypad uses columns 10–12 |
| `acorn-electron` | The Electron's matrix: rows 0–3 are data lines D0–D3, and columns 0–13 are address lines A13 down to A0, the order the Electron design lists them in |

More names are added as machines are supported. The list is kept in `docs/spec/10-firmware.md`. For the Acorn machines, it should agree with the Acorn keyboard standard once that is settled.

Keys outside the machine's matrix set bit 1 of byte 2. They keep the place the firmware already gives them, which for both Acorn designs is the first row after the machine's matrix, with BREAK at column 0:

| Design | BREAK is at | Because |
|---|---|---|
| BBC Micro (`addressed`) | row 8, column 0 | A key with its own pin goes in the rows after the matrix (MAT-025) |
| Electron | row 4, column 0 | The design gives BREAK's wire a row of its own, `BREAK` |

An emulator that doesn't know the design's `matrix` can still use byte 3, the HID keycode, like a normal keyboard.

### Lights

While the keyboard is claimed, its lights follow **Lights** from the emulator, so a BBC emulator can light Caps Lock, Shift Lock and the cassette motor as the real machine does. When the claim ends, the lights go back to the normal connection's state.

### Shift Lock

With key events, the `VM_SHIFT_LOCK` key (FW-026) is sent to the emulator as a plain key at its matrix position. Its PC and BBC modes, and its latch, don't apply: the emulated machine does that itself. With keyboard reports, Shift Lock works as it does on a normal connection.

### For emulator writers

`tools/emulator_demo.py` claims the keyboard, prints each event, and flashes the lights, as a working example. A small C file, `host/vm_emulator.c`, wraps the messages with `hidapi`, for adding to emulators such as b-em and BeebEm. On Linux the raw HID device needs the same udev rule as in 0006.

### Left out

- Sending events over PS/2. Emulator mode is USB only.
- Mouse and joystick input.
- Any change in an emulator. Support in b-em, BeebEm and others is a separate piece of work, offered to their maintainers.

## Spec changes

| Requirement | Change |
|---|---|
| `FW-005` (modified) | `emulator` joins the interface types |
| `FW-036` (new) | An `emulator` interface, with optional `matrix`, adds emulator mode on USB raw HID |
| `FW-037` (new) | Finding the keyboard: usage page `0xFF56`, usage `0x4D`, the `VMTX` signature, and Hello and Text answered at any time |
| `FW-038` (new) | The API version (major.minor), the capability bits, the Unknown reply, and Hello keeping its layout in every version |
| `FW-039` (new) | Claiming, the heartbeat, and going back to the normal connection when a claim ends, releasing held keys on both sides |
| `FW-040` (new) | The message format (API 1.0), and the two formats chosen at a claim: 4-byte key events from the matrix, or standard keyboard reports |
| `FW-041` (new) | The `matrix` names and their row and column numbering, including keys outside the machine's matrix in the rows after it |
| `FW-042` (new) | While claimed, the lights follow the emulator. With key events, Shift Lock is sent as a plain key; with keyboard reports, it works as normal |

## Schema changes

`interfaces[].type` gains `"emulator"`, with an optional `matrix` string from the list above. Defaults: no emulator interface.

## Affected modules

| Module | Change |
|---|---|
| `core/` | The new interface type and its checks (a known `matrix` name; USB must be present) |
| `firmware/` | The raw HID messages, claiming, and sending key events |
| `frontend/` | The **Emulator mode** tick box and matrix name |
| `frontend/examples/` | `bbc-micro.json`, `master-128.json` and `electron.json` turn it on with their matrix names |
| `tools/`, `host/` | The demo script and the C helper |

No new dependency between modules (ARCH-001).

## Compatibility

Designs without an `emulator` interface give the same firmware as before. `version` stays 1.

## Open questions touched

- **Privacy.** Any program the user can run can claim the keyboard and read its keys. Claiming is visible, because normal typing stops, but should a claim also need a key press on the keyboard to accept it the first time?
- **Matrix names.** Should `acorn-bbc` wait for the Acorn keyboard standard, so that the two agree from the start?
- **BREAK on the Master 128.** The Master design has BREAK inside the matrix, at row 0, column 2, where it is wired. In the BBC Micro's numbering that is one of the start-up option links, not a key. Should the firmware move it to row 8, column 0 for `acorn-bbc`, as on the BBC Micro, or should `acorn-bbc` say that row 0, column 2 is BREAK on a Master?
- **Electron column order.** The Electron design lists its columns from A13 down to A0, so column 0 is A13. Emulators usually number by address line, A0 first. Should the design's columns be turned round, or should `acorn-electron` keep this order?
- **USB IDs.** Emulators don't need them (they use the usage page and Hello), but the keyboard still needs a vendor and product ID. Which should VintageMatrix keyboards use?
- **Usage page.** `0xFF56` is in the vendor-defined range, so nobody owns it. Is it worth checking that no common device already uses it?

## Test plan

- **Finding:** a keyboard is found among other HID devices, including a VIA keyboard, by usage page and Hello alone; Text gives the right names and a stable serial number (FW-037).
- **Versions:** an emulator asking for 1.5 works with a 1.0 keyboard; a 2.0 emulator gets Claim reply 3 but still Hello and Text; an unknown message gets Unknown (FW-038).
- **Simulation:** claims in both formats (keyboard reports must match what the normal connection would have sent for the same keys), events in order with the right positions and keycodes, a missed heartbeat ending the claim, held keys released on both sides at a claim and at its end, a second claim refused, and lights following the emulator (FW-039 to FW-042).
- **Checks:** an unknown `matrix` name, or `emulator` without `usb-hid`, is reported, the same way in the editor and in `core/` (FW-036).
- **Firmware:** builds for a Pro Micro and a Pico, and is unchanged for designs without emulator mode.
- **By hand:** the Master 128 keyboard with `emulator_demo.py`, on Linux and Windows, including killing the script mid-claim.

## Reversibility

Easy for the keyboard: it is an optional interface. Once emulators support the API, Hello and its reply can never change, and everything else can only be added to within major version 1. Those are the parts to get right first.
