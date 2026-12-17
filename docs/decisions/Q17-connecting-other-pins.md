# Q17: Connecting controller pins beyond the matrix

| | |
|---|---|
| **Status** | Partly decided |
| **Affects** | [09-pcb.md](../spec/09-pcb.md), [10-firmware.md](../spec/10-firmware.md), [03-matrix.md](../spec/03-matrix.md) |
| **Decided** | 2026-12-16 for PS/2, 2026-12-17 for the user's own controller circuit |

## Context

The generator only connects pins it knows about, which when this was raised meant the matrix rows and columns (PCB-022). A controller placed on the canvas is drawn on a generated sheet, which the user can't edit (SCH-003), so their schematic cannot reach its other pins (power, USB, reset, interface pins such as PS/2 clock/data or serial TX/RX) the usual way.

For a module that carries its own USB and power, that is often fine (PCB-024). For a **discrete MCU** it is not: its support circuitry (supply, decoupling, crystal, USB, boot/reset) has to connect to pins the generator leaves unconnected.

## Known constraints

- PCB-022: only known pins are connected; more may be supported in future.
- PCB-010: user changes to tagged elements are normally reverted. PCB-023 proposes an exception for nets on unknown pins.
- KICAD-001: everything goes through the KiCad API.
- FW-015: pin names are QMK's MCU pin names.

## Options

1. **User assigns the other pads' nets in KiCad**, and the generator leaves them alone (PCB-023 as proposed).
2. **Named pin-to-net assignments in the design**, e.g. `"GP0": "PS2_DATA"`, which the generator applies like row/column nets. This is the natural route for "more pins in future".
3. **New known pin types**, added one at a time with their own rules (interface pins first, e.g. PS/2, serial).
4. **Discrete MCUs not placeable on the canvas** until one of the above exists. The user places them through their schematic instead.

5. **A global label on every other pin**, named after the controller and the pin, e.g. `PICO1_GP16`. The user puts the same label on their own sheet. The design needs no new fields, and KiCad's own update keeps the connections.

These candidates are not exhaustive and are not recommendations.

## Decision

**Option 3 for PS/2** (2026-12-16, [proposal 0009](../features/0009-ps2-socket.md)): when a design has a PS/2 socket, the generator also connects the controller's PS/2 pins, VCC and GND (PCB-022, PCB-056). Other kinds of pin can be added in the same way.

**For the user's own controller circuit, out of scope** (2026-12-17). When the controller isn't a module, VintageMatrix designs the matrix, and everything else is the user's, on their own sheets. The row and column names are global labels, so their circuit joins the matrix by using the same names.

**For every other pin of a module, deferred** (2026-11-19, confirmed 2026-12-07). Not needed to get going: a module with its own USB connector needs no power connection, and PS/2 comes after the firmware works. Until decided, the generator leaves them alone.
