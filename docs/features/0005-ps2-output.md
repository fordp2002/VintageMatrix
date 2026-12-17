# 0005: PS/2 output

| | |
|---|---|
| **Status** | Accepted 2026-12-08. Built. Typing and the lights work over PS/2 on a real BBC Master 128 keyboard; Shift Lock over PS/2 hasn't been tried |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 03-matrix, 10-firmware |

## Summary

Lets one keyboard be used with USB or with PS/2, one at a time. It works out which by itself. Over PS/2 it listens as well as sends, so the computer can reset it, identify it and control its lights.

## Motivation

FPGA versions of vintage computers usually take a PS/2 keyboard, and so do old PCs. The first use is an original BBC Micro keyboard with BeebFpga.

QMK can read PS/2 mice, but can't be a PS/2 keyboard. FW-007 said to build on [`BuzzL123/QMK-PS2-USB-Dual-Mode-Keyboard`](https://github.com/BuzzL123/QMK-PS2-USB-Dual-Mode-Keyboard) (GPL-2.0, read at commit 13bfacc), but that only sends, and that isn't enough here:

- BeebFpga resets the keyboard and asks what it is when it starts. Without the right replies it ignores every key.
- The BBC's three lights are controlled by the computer.
- A computer holds the clock line low to stop the keyboard while it is busy. A keyboard that ignores this loses keys.

So this is new code. It is one C file that uses QMK's own interface for outputs, so that it can be offered to QMK later. BuzzL123's project is no longer listed as one we build on; the link above is kept for reference.

## Design

### In the design file

PS/2 is turned on by its entry in `interfaces`, and has two pins:

```json
"interfaces": [{ "type": "usb-hid" }, { "type": "ps2" }],
"controller": { "pins": { "PS2_CLOCK": "D0", "PS2_DATA": "D1" } }
```

In the editor it is **Connection** in the controller settings. USB is always there, since it costs nothing.

### USB or PS/2

The keyboard uses PS/2 until a computer sets it up over USB. From then on it uses USB until it loses power. There is no switch or setting. A USB charger doesn't count as a computer, so one can power the keyboard while it uses PS/2.

### What it does over PS/2

| | |
|---|---|
| Codes | Scan Code Set 2, for every key a PC keyboard has |
| Repeating | Done by the keyboard, at the rate the computer asks for. Modifiers don't repeat |
| Commands | Reset, identify, lights, repeat rate, enable, disable, defaults, echo, send again, and which scan code set |
| Interruptions | A key's code that is interrupted is sent again from its start |

The last one matters because of how simple computers decode the codes. If a command arrives between the two bytes that mean "A released", and the keyboard carries on with the second byte alone, BeebFpga sees A pressed again and it sticks.

The timing is that of the Arduino library that the first version of the BBC keyboard used (12.5 kHz, with 1 ms between bytes), which is known to work with real computers. No code was copied from it.

### Electrical

PS/2 is 5V. A 5V controller connects directly, and a 3.3V one such as a Pico needs a level shifter. USB and PS/2 both supply 5V, so they must not be plugged in together.

### Left out

- **Media and mouse keys.** They do nothing over PS/2.
- **Scan Code Sets 1 and 3.** PCs and FPGA systems use Set 2.
- **Waking a sleeping computer over USB**, for designs with PS/2. QMK normally stops and waits while USB is idle, and it is always idle on PS/2. The setting that prevents this also turns off waking. It can be added back if it is missed.
- **Connecting the PS/2 pins in KiCad**, which is [Q17](../decisions/Q17-connecting-other-pins.md).

## Spec changes

| Requirement | Change |
|---|---|
| `FW-001` (modified) | `ps2_output.c` joins the generated files |
| `FW-005` (modified) | Choosing an interface "follows upstream behaviour" → follows FW-031 |
| `FW-006` (modified, Decided) | USB only for now → USB is always there |
| `FW-007` (modified, Decided) | Built on `BuzzL123/QMK-PS2-USB-Dual-Mode-Keyboard`, with its table of codes → our own, sending and receiving |
| `FW-020` (modified) | The PS/2 pins are needed too |
| `FW-028` (modified, Decided) | "Once there is PS/2 output" is removed, as there is now |
| `FW-030` (new) | `PS2_CLOCK` and `PS2_DATA` |
| `FW-031` (new) | How USB or PS/2 is chosen |
| `FW-032` (new) | Interrupted codes are sent again |
| `MAT-024` (modified) | `PS2_CLOCK` and `PS2_DATA` join the reserved names |

## Schema changes

None to the structure. The descriptions of `interfaces` and `controller.pins` mention PS/2.

## Affected modules

| Module | Change |
|---|---|
| `core/` | The two pins and their checks |
| `firmware/` | `ps2_output.c`, and `shift_lock.c` starts in BBC mode on PS/2 |
| `frontend/` | The **Connection** choice, and the same checks |
| `frontend/examples/bbc-micro.json` | Has the PS/2 pins |

QMK isn't changed. There is no new dependency between modules (ARCH-001).

## Compatibility

Designs without PS/2 give the same firmware as before. A design that already had `ps2` in `interfaces` now needs its two pins before firmware can be generated. A row or column called `PS2_CLOCK` or `PS2_DATA` becomes an error. `version` stays 1.

## Open questions touched

[Q17](../decisions/Q17-connecting-other-pins.md) stays open. Until it is decided, the PS/2 connector is wired by hand or in the user's own schematic.

## Test plan

- **Protocol:** the real `ps2_output.c` runs against a simulated computer that checks every byte and the length of every clock pulse. It is stopped at every microsecond of a byte, and sent commands throughout a key's press and release (FW-007, FW-031, FW-032).
- **Checks:** missing and repeated pins and the reserved names are reported, the same way in the editor and in `core/` (FW-030, TEST-009).
- **Shift Lock:** it starts in BBC mode on PS/2, and a swap there isn't saved (FW-028).
- **Firmware:** it builds for a Pro Micro and a Pico (FW-001, FW-002).
- **By hand:** on the real BBC keyboard, with BeebFpga, a PC's PS/2 socket, and USB.

## Reversibility

Easy. The design file gains two optional pin names, and the C file can be replaced by QMK's own support if it gets some.
