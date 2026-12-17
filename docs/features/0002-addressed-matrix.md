# 0002: Keyboards that choose the key by number

| | |
|---|---|
| **Status** | Accepted 2026-12-08 |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 03-matrix, 10-firmware, 14-kicad |

## Summary

Adds a second kind of matrix scanning, `addressed`, for keyboards with their own decoder chips. The controller puts out a column number and a row number, and reads back whether that one key is pressed. It also lets a key have its own pin, and gives Caps Lock a light.

## Motivation

The BBC Micro's keyboard has 10 columns and 8 rows, but its connector carries none of them. It has a 4-bit column number, a 3-bit row number, a clock and one data line (Acorn service manual, section 9.6). Break is a separate wire, and the lights are on the same connector.

VintageMatrix can describe that keyboard's keys, but not its wiring, because `controller.pins` only holds one pin per row and column. The alternative is to take the chips out of a working vintage keyboard.

An Arduino sketch, `key3.ino` (Simon R. Ellwood, 2022), already reads this keyboard this way over PS/2, so the method is known to work.

## Design

```json
"matrix": {
	"type": "addressed",
	"rows": ["ROW0", "ROW1", "ROW2", "ROW3", "ROW4", "ROW5", "ROW6", "ROW7"],
	"cols": ["COL0", "COL1", "COL2", "COL3", "COL4", "COL5", "COL6", "COL7", "COL8", "COL9"],
	"diodes": "none",
	"direction": "ROW2COL"
},
"controller": {
	"kind": "module",
	"module": "promicro",
	"pins": {
		"COL_BIT0": "D4", "COL_BIT1": "C6", "COL_BIT2": "D7", "COL_BIT3": "E6",
		"ROW_BIT0": "B4", "ROW_BIT1": "B5", "ROW_BIT2": "B6",
		"CLOCK": "B2", "DATA": "B3",
		"k_11": "B1",
		"CAPS_LOCK": "F7"
	}
}
```

Keys don't change: each still has a `row` and a `col`. A row's or column's number is its place in the list, counting from 0 (MAT-004).

### Scanning

For each column, the firmware:

1. puts the column number on `COL_BIT0` (lowest bit) upwards;
2. takes `CLOCK` high, then low;
3. for each row, puts the row number on `ROW_BIT0` upwards and reads `DATA`. High means pressed.

There are as many bits as the number of columns or rows needs: 4 and 3 here. The clock edge and the meaning of `DATA` are fixed. They become settings only if a real keyboard needs them different.

### A key with its own pin

`controller.pins` can also name a key by its `id`, as `k_11` (Break) above. The key connects that pin to 0V when pressed, and its row and column are both `unconnected`. The firmware gives it a place after the matrix. This is only for `addressed` designs for now.

### Caps Lock light

`CAPS_LOCK` is the pin of a light that is lit when the pin is low. The computer decides when it is lit, and QMK already supports it (`indicators.caps_lock`).

### Wiring a BBC Micro keyboard

| Connector pin | Signal | Goes to |
|---|---|---|
| 1, 15 | 0V, +5V | Ground and 5V |
| 2 | Break | `k_11` |
| 3 | 1 MHz clock | `CLOCK` |
| 4 | Keyboard enable | 0V, so each clock loads the column number |
| 5, 6, 7 | PA4 to PA6 | `ROW_BIT0` to `ROW_BIT2` |
| 8, 9, 10, 11 | PA0 to PA3 | `COL_BIT0` to `COL_BIT3` |
| 12 | PA7 | `DATA` |
| 16 | LED 1 | `CAPS_LOCK` (to be confirmed on the keyboard) |
| 13, 14, 17 | LED 3, key pressed, LED 2 | Not connected |

The chips are 5V, so the controller must be too. This uses 11 of a Pro Micro's 18 pins. The example leaves D0 to D3 free because they can interrupt the processor, which a PS/2 output is likely to need.

### Left out

- **Shift Lock that latches, and its light.** The sketch has this, but QMK has no keycode for it. It would be the first keycode that isn't QMK's, which changes FW-004, so it should be decided separately. Until then the key can be an ordinary Shift.
- **PS/2 output.** Scanning and output are independent, so it has its own proposal.
- **Drawing the decoder chips in KiCad.** This is for keyboards that already have them.
- **The start-up option switches.** They are in the BBC's matrix but aren't keys, and a place with no key is ignored.

## Spec changes

| Requirement | Change |
|---|---|
| `MAT-003` (modified) | `rowcol` is the only type → the types are `rowcol` (the default) and `addressed` |
| `MAT-006` (modified, Decided) | `controller.pins` maps each row or column → with `rowcol` it does that. With `addressed` it maps the signals in MAT-024, and any keys with their own pin (MAT-025) |
| `MAT-024` (new) | The signals of an `addressed` matrix, their order and their meaning, as above. The names can't be used for rows or columns |
| `MAT-025` (new) | A key with its own pin, as above. It is an error if the key is also on a row or column, or if the matrix isn't `addressed`. Names that match nothing are ignored, as before |
| `FW-001` (modified) | The output also has the scanning code, `matrix.c`, for an `addressed` matrix |
| `FW-020` (modified) | Every row and column needs a pin → every row and column, or every signal in MAT-024, needs a pin |
| `FW-025` (new) | `CAPS_LOCK` in `controller.pins` is the Caps Lock light, lit when low. It is optional, works with either type, and can't be used for a row or column |
| `KICAD-018` (new) | The KiCad back end refuses an `addressed` design, with the error `MATRIX_TYPE_UNSUPPORTED` |

## Schema changes

`matrix.type`: `"rowcol"` or `"addressed"`, default `"rowcol"`. `controller.pins` already accepts any name, so only its description changes.

## Affected modules

| Module | Change |
|---|---|
| `core/` | Works out which names need pins, and checks them |
| `firmware/` | Writes `matrix.c` and uses QMK's custom matrix support (`custom_lite`). QMK itself isn't changed |
| `frontend/` | The pin table and the design checks use the new names. A setting for the type |
| `kicad/` | Refuses the new type |

There is no new dependency between modules (ARCH-001).

## Compatibility

Designs without `matrix.type` mean what they did before and give the same output. `version` stays 1 (CON-002). Older copies of the editor keep the new fields, but wrongly report that the rows and columns have no pins.

## Open questions touched

None.

## Test plan

- **Schema and core:** a BBC Micro design is accepted. Missing signals, repeated pins, reserved names and wrongly used key pins are each reported (MAT-003, MAT-006, MAT-024, MAT-025, FW-020).
- **Scanning:** `matrix.c` is compiled on the computer against a simulated keyboard. Every key is found at the right place, including several at once and Break (MAT-024, MAT-025).
- **Firmware:** the BBC Micro design builds for a Pro Micro, and existing designs give the same files as before (FW-001, FW-025).
- **KiCad:** the design is refused with the right error (KICAD-018).
- **Editor and core** give the same results for the same designs (TEST-009).
- **By hand:** a real BBC Micro keyboard on a Pro Micro, every key and the Caps Lock light, over USB.

## Reversibility

Easy before version 1.0, as the format can still change (CON-017). Afterwards the signal names would be hard to change, because they are in people's designs.
