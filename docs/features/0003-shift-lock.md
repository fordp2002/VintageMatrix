# 0003: Shift Lock

| | |
|---|---|
| **Status** | Accepted 2026-12-08 |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 03-matrix, 04-keys, 10-firmware |

## Summary

Adds a Shift Lock key that latches: press it once and Shift stays on, press it again and it goes off. It can have a light. This needs a keycode of our own, `VM_SHIFT_LOCK`, because QMK has none that does this.

## Motivation

The BBC Micro has a Shift Lock key with its own light. Modern computers have no such key, so the keyboard has to do the latching itself. The Arduino sketch `key3.ino` (Simon R. Ellwood, 2022) does this by holding down the right Shift, and this proposal does the same. In the BBC Micro design the key is an ordinary Shift for now ([proposal 0002](0002-addressed-matrix.md)).

Nothing that QMK or an emulator already has is quite right:

| Option | Why not |
|---|---|
| QMK's Key Lock (`QK_LOCK`) | Takes two presses: Key Lock, then Shift |
| QMK's One Shot Shift, locked by tapping | Needs at least two taps, and one tap shifts the next key |
| Let the emulator do it: jsbeeb uses Home as Shift Lock | Other emulators use other keys (b-em uses Alt), it does nothing useful outside an emulator, and the keyboard's light can't follow it |

The last one needs no new code. Anyone who only uses jsbeeb can choose `KC_HOME` for the key today.

## Design

```json
"controller": {
	"pins": { "CAPS_LOCK": "F7", "SHIFT_LOCK": "F6" }
},
"keys": [
	{ "id": "k_59", "row": "ROW5", "col": "COL0", "keycodes": ["VM_SHIFT_LOCK"] }
]
```

### The key

Pressing `VM_SHIFT_LOCK` presses the right Shift if it is up, and releases it if it is down. Letting go of the key does nothing.

There is no separate record of whether the lock is on: **it is on when the right Shift is down.** So the lock, the light and what the computer sees can't disagree. QMK releases every key when the computer wakes up or the output changes, and that turns the lock off too.

The ordinary Shift keys should be the left Shift (`KC_LSFT`), as both are on the BBC Micro. They can then be pressed and released without affecting the lock.

### The light

`SHIFT_LOCK` in `controller.pins` is a light that is lit while the right Shift is down. Like `CAPS_LOCK`, it is optional, lit when the pin is low, and a reserved name. On a BBC Micro keyboard it is LED 2, connector pin 17, which is the one the sketch uses.

### What to expect

The computer sees a held Shift key, not a Shift Lock, so while it is on:

- mouse clicks and the arrow keys are shifted too, and often select things;
- Break is Shift+Break, which can start a disc in an emulator. The sketch does the same;
- with Caps Lock on as well, most computers type small letters.

Avoiding these would mean deciding key by key when Shift applies. That is more complicated, and can be added later if it turns out to matter.

### Keycodes of our own

FW-004 says keycodes are QMK's and are passed through. This is the first exception, so the rule needs a limit: a keycode of our own starts with `VM_`, is listed in the spec, and is only added when QMK has nothing that does the job. If QMK gains a Shift Lock, ours is removed.

## Spec changes

| Requirement | Change |
|---|---|
| `FW-004` (modified) | Keycodes are QMK's → keycodes are QMK's, or one of ours in FW-026 |
| `FW-026` (new) | Our own keycodes start with `VM_`, and exist only where QMK has no equivalent. The only one is `VM_SHIFT_LOCK`, which works as above. Any other `VM_` name is an error |
| `FW-027` (new) | `SHIFT_LOCK` in `controller.pins` is the Shift Lock light, as above. It works with any type of matrix |
| `FW-001` (modified) | The output also has `shift_lock.c`, if the design uses the key or the light |
| `MAT-024` (modified) | `SHIFT_LOCK` joins the reserved names |
| `KEY-025` (unchanged) | The standard legend for `VM_SHIFT_LOCK` is `Shift Lock`, in the centre |

## Schema changes

None to the structure. `controller.pins` and `keycodes` already accept these names; the description of `pins` mentions `SHIFT_LOCK`.

## Affected modules

| Module | Change |
|---|---|
| `core/` | The reserved name, the light's pin checks, and the legend |
| `firmware/` | Declares the keycode to QMK and adds `shift_lock.c`, only for designs that need it |
| `frontend/` | The light in the pin table, the same checks, and the legend |
| `frontend/examples/bbc-micro.json` | Uses the key and the light |

QMK isn't changed. A trial build of the BBC Micro design with the key and light worked, and was 80 bytes bigger. There is no new dependency between modules (ARCH-001).

## Compatibility

Existing designs give the same output, unless one has a row or column called `SHIFT_LOCK`, which becomes an error. `version` stays 1.

## Open questions touched

None.

## Test plan

- **Behaviour:** `shift_lock.c` is compiled on the computer against a stand-in for QMK. One press turns Shift on and the next turns it off, letting go changes nothing, the left Shift doesn't affect it, and the light always matches, including after QMK releases every key (FW-026, FW-027).
- **Checks:** a repeated pin, the reserved name and an unknown `VM_` keycode are reported, the same way in the editor and in `core/` (MAT-024, FW-026, TEST-009).
- **Firmware:** the BBC Micro design builds for a Pro Micro, an ordinary matrix with the key builds for a Pico, and designs without it give the same files as before (FW-001).
- **By hand:** on the real keyboard, in a text editor and in jsbeeb.

## Reversibility

Easy. It is one keycode and one pin name, and designs that don't use them aren't affected. Removing it later would mean changing the keycode in designs that do.
