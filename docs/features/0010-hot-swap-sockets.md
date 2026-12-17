# 0010: Hot-swap sockets

| | |
|---|---|
| **Status** | Draft, undecided |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 04-keys, 06-design-screen, 09-pcb |

## Summary

One setting for the whole board puts a hot-swap socket under every MX and Choc switch, instead of holes to solder the switch into. The switches then plug in, and can be changed without soldering.

## Motivation

A vintage keyboard is usually built around how its keys feel, and that is hard to choose from a description. With sockets, you can try different switches in the finished keyboard, and replace a worn one in seconds. The sockets do add cost, and they still have to be soldered, as surface-mounted parts on the back of the board.

## Design

### In the design file

```json
"hotswap": true
```

If it is absent, the switches are soldered, as they are now. It is for the whole board, not for each key (PRIN-010). A board with some of each is possible to make, but nobody has asked for one.

### On the design screen

A tick box in **Settings**: **Hot-swap sockets**. The canvas doesn't change, as the keys stay where they are.

### Which sockets

marbastlib already has the footprints, with their origins at the stem centre (KEY-009), and accurate 3D models of the sockets.

| Switch | Socket | marbastlib footprint |
|---|---|---|
| MX | Kailh CPG151101S11 | `SW_MX_HS_CPG151101S11_1u` |
| Choc | Kailh CPG135001S30 | `SW_choc_v1_HS_CPG135001S30_1u` |
| Alps | None that we know of | Soldered, as now, with a warning |

marbastlib also has a Gateron socket for MX, KS-2P02B01-01. One kind is enough until somebody needs the other.

### On the board

- **The socket's footprint replaces the switch's**, with the same tag, pads `1` and `2` (PCB-036), and connections. The schematic doesn't change apart from the footprint's name.
- **It goes on the back of the board.** marbastlib draws it as seen from the back. Turned over, its holes are where the switch's pins are.
- **Turning the setting on or off on an existing board** replaces every MX and Choc footprint, and rips up the tracks connected to them. Nothing moves.

### Two things to solve

1. **The 3D models.** KiCad puts a footprint's models on the footprint's own side, so the switch and keycap would hang below the board. They have to be turned over and moved up by the board's thickness, which the adapter can't do yet. The socket's own model is needed as well.
2. **The diode under a Choc key.** The default `diode.offset`, 4 mm right and 4 mm down (PCB-049), is clear of the MX socket. With the Choc one it is too close: the gap between their pads is about 0.05 mm, and the diode is partly under the socket. 4 mm right and 4 mm **up** looks clear for Choc, but not for MX, and the offset is the same for every key (KEY-011).

## Questions to decide

| Question | Suggestion |
|---|---|
| Do we want this at all, and before or after 3.3V PS/2? | Undecided |
| One setting for the board, or one for each key? | One for the board |
| What happens to the diodes on a Choc board? | Give an error that names the problem and the offset to use. Changing the offset ourselves would move the user's diodes |
| What about a board with both MX and Choc sockets, where neither offset suits both? | The same error. A diode position that clears both may exist, and should be looked for first |
| Should we warn about steadiness? | Yes, in the setting's help text: a socket holds a switch less firmly than solder, so use 5-pin MX switches or a plate |

## Spec changes

| Requirement | Change |
|---|---|
| `KEY-030` (new) | `hotswap`: sockets for every switch that has one |
| `PCB-057` (new) | Which socket each switch gets, that it goes on the back, and its models |
| `PCB-047` (modified, Decided) | Switch footprints are the soldered or the socket ones, as `hotswap` says |
| `PCB-049` (modified, Proposed) | Where the default diode offset is clear, with sockets |
| Next free `GUI` number (new) | The tick box |

## Schema changes

A new top-level `hotswap`, boolean, default `false`.

## Affected modules

`schema`, `frontend` (Settings) and `kicad` (plan and adapter). The firmware doesn't change. No module gains a dependency on another (ARCH-001).

## Compatibility

Existing designs load, validate and generate the same output, because the default is soldered switches. Older versions keep the field without using it (CON-005). The file's `version` stays 1, as for other optional fields.

## Open questions touched

None. It follows [Q21](../decisions/Q21-switch-footprints.md), which chose marbastlib.

## Test plan

- KEY-030, and the tick box: the setting is saved, left out when off, and reloaded.
- PCB-057: each switch gets the right footprint on the back, with its holes where the switch's pins are at every rotation, and an Alps key gives the warning.
- PCB-057: the switch, keycap and socket are the right way up, checked in a 3D render.
- PCB-049: KiCad's design rule check finds no clash between sockets, diodes and stabilisers.
- Turning it on and off on an existing board changes only the footprints and the tracks connected to them.
- By hand: a full-size print checked against real sockets before anyone orders a board.

## Reversibility

Easy before release. Afterwards the field would have to stay in the schema, but could be ignored.
