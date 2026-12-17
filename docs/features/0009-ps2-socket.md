# 0009: A PS/2 socket on the board

| | |
|---|---|
| **Status** | Accepted 2026-12-16 |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 06-design-screen, 08-schematic, 09-pcb, 10-firmware |

## Summary

A design with PS/2 gets a PS/2 socket that you place on the canvas like the controller. **Update KiCad** then adds the socket to the schematic and the board, already connected. This first version is for 5V controllers, which need no level shifting: the 5V Pro Micro and the Elite-C.

## Motivation

The firmware has had PS/2 since [proposal 0005](0005-ps2-output.md), and it has worked on a real keyboard. The board side has nothing: no socket, and the clock and data pins are left unconnected. The user has to know the socket's pin numbers and draw the circuit, which is the sort of knowledge VintageMatrix is meant to supply. [Q17](../decisions/Q17-connecting-other-pins.md) put this off until the firmware worked.

## Design

### In the design file

The socket's position goes in PS/2's own entry in `interfaces`, in nanometres, as the controller's does in `controller`:

```json
"interfaces": [{ "type": "usb-hid" }, { "type": "ps2", "x": 190500000, "y": 9525000, "rot": 0 }]
```

Without `x` and `y` there is no socket on the board, so a hand-wired keyboard, or one with its own PS/2 board, works as it does now.

### On the design screen

- **Settings get a Connections page**, with USB, PS/2 and the PS/2 pins together. The pins leave the list of rows and columns.
- **Turning PS/2 on fills in its pins**, if they are free: D0 for the clock and D1 for the data on a Pro Micro or Elite-C, as on the BBC Micro keyboard.
- **Put the socket on the board** is a tick box on that page. The socket then appears on the canvas, and is moved, turned and snapped like the controller.
- **Only a 5V controller can have the socket.** For a Pico the tick box is greyed out, and says that 3.3V controllers aren't supported yet.
- **A Pro Micro comes in 3.3V and 5V versions that look the same.** The page says that the 5V one is needed, as the circuit puts 5V on its VCC pin.
- **Keys that PS/2 doesn't have** (media and mouse keys) are listed as a warning, not an error, as they still work over USB.

### The circuit

| Socket pin | Signal | Goes to |
|---|---|---|
| 1 | Data | the `PS2_DATA` pin |
| 3 | 0V | GND |
| 4 | +5V | VCC, through a Schottky diode (1N5817), striped end towards VCC |
| 5 | Clock | the `PS2_CLOCK` pin |
| 2, 6 | Not used | nothing |

Pins 1, 3, 4 and 5 are connected this way on Simon's 2022 BBC keyboard board, without the diode: that board was PS/2 only, so it didn't need one.

**The diode** stops a keyboard powered by USB from feeding 5V back into the computer's PS/2 socket. It loses about 0.3V. It is the only diode: nothing is added on the USB side, which has its own protection (decided by Simon, 2026-12-16). The keyboard still uses one connection at a time (FW-031), so the advice stays to plug in only one.

There are no pull-up resistors, as the controller's own are used and the computer has its own (FW-030).

The socket and diode are drawn on the generated sheet beside the controller. They are tagged `interface:ps2/socket` and `interface:ps2/diode`, and looked after like our other parts. The diode stays beside the socket, and turns with it. The socket's metal shell isn't connected.

### Nets

Five more are connected: `PS2_CLOCK`, `PS2_DATA`, `GND`, `+5V` and `PS2_5V`, each with a global label, so that the user's own sheets can join them. `+5V` is the controller's VCC pin, after the diode, and `PS2_5V` is the socket's pin 4, before it. Only one of the controller's GND pins is used, as they are joined on the module.

### The socket's footprint

KiCad 11 has a symbol (`Connector:Mini-DIN-6`), but no footprint, and nor does marbastlib. The part is the **CUI MD-60SM**, a right-angle socket whose metal shield has a leg on each side to hold it when a plug is pushed in. This was first the upright MD-60SV from Simon's 2022 board. That suited its adapter, which stood at right angles to the keyboard, but on the keyboard itself the plug would stick up (changed by Simon, 2026-12-16). Our footprint is drawn new from CUI's data sheet, with KiCad's own tools. It goes in a small KiCad library, `VintageMatrix`, in this repository. Update KiCad gives it to each project, with marbastlib, so the user has nothing to install (KICAD-021).

### Left out

- **3.3V controllers**, such as the Pico. They need level shifting, and are the next step. Nothing here has to change for them: the same socket gets a level shifter between it and the controller.
- **Keyboards with their own decoder chips**, such as the BBC Micro's. They can't be put in KiCad at all yet (KICAD-018).
- **Discrete MCUs.** Their own support circuit isn't generated either.
- **A choice of socket.** One part, until somebody needs another.
- **The development build** (FW-034) stays a command for testers.

## Spec changes

| Requirement | Change |
|---|---|
| `FW-043` (new) | `x`, `y` and `rot` on the `ps2` interface place its socket; without them there is none |
| `FW-044` (new) | Warning for keys that PS/2 doesn't have |
| `PCB-022` (modified, Decided) | The generator also connects the PS/2 socket, the controller's PS/2 pins, and its VCC and GND when there is a socket |
| `PCB-056` (new) | The socket, its diode, their tags and the circuit above |
| `SCH-006` (modified, Decided) | Global labels also carry the five nets above |
| `SCH-014` (new) | Where the socket and diode are drawn |
| `GUI-038` (new) | The Connections page, and the socket on the canvas |

[Q17](../decisions/Q17-connecting-other-pins.md) becomes partly decided: option 3, known kinds of pin added one at a time, with PS/2 first.

## Schema changes

`x`, `y` and `rot` are allowed on a `ps2` interface. All are optional, and `rot` defaults to 0.

## Affected modules

| Module | Change |
|---|---|
| `schema/`, `core/` | The position, and the check for keys that PS/2 doesn't have |
| `frontend/` | The Connections page, and the socket on the canvas |
| `kicad/` | The two parts and their nets, and the footprint library |

The firmware doesn't change. There is no new dependency between modules (ARCH-001).

## Compatibility

Existing designs load as before, and give the same firmware and the same board, because none has a socket position. `version` stays 1.

## Open questions touched

Q17, as above. Its other options stay open for other pins.

## Test plan

- **Plan:** each socket pin goes to the right net, the diode is the right way round, and nothing is added without a position (PCB-056, FW-043).
- **KiCad:** the socket and diode are added, moved and removed in a real KiCad, and its electrical check finds nothing wrong with them (PCB-056, SCH-014).
- **Design screen:** PS/2 on and off, the pins filled in, the socket placed, moved and undone, and the box greyed out for a Pico (GUI-038).
- **By hand:** the footprint is printed at full size and checked against a real socket. The circuit is tried on a breadboard with a 5V Pro Micro. Neither is done yet, and **no board should be ordered before they are**.

## Reversibility

Easy for the design file, which gains three optional fields. Harder for boards already made, which is why the footprint and circuit are checked by hand first.
