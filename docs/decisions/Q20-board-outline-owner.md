# Q20: Who owns the board outline

| | |
|---|---|
| **Status** | Decided |
| **Affects** | [04-keys.md](../spec/04-keys.md), [09-pcb.md](../spec/09-pcb.md), [14-kicad.md](../spec/14-kicad.md), [01-contract.md](../spec/01-contract.md), [06-design-screen.md](../spec/06-design-screen.md) |
| **Decided** | 2026-12-09 |

## Context

The spec defines the whole outline in the design, and VintageMatrix owns and locks KiCad's board-edge layer (KEY-016, PCB-041, PCB-044). KiCad 11 is the target ([Q16](Q16-minimum-kicad-version.md)) and has better tools for drawing shapes, including geometric constraints. An outline drawn with them would be overwritten at the next update.

Not yet checked: whether geometric constraints work on the board-edge layer.

## Known constraints

- The generator only edits things that are its own (PCB-005).
- Prefer one simple rule over options (PRIN-010).
- The design screen needs some board area to show.

## Options

1. **The design owns it**, as the spec says now, including DXF import and cut-outs.
2. **KiCad owns it.** The user draws it there and VintageMatrix never touches the board-edge layer. The design keeps only a rectangle as a working area on screen. DXF import, cut-outs and the special ownership rule go. The design file alone no longer describes the whole board.
3. **Either, chosen per design.** Two sets of rules.

## Discussion

2026-12-07: the maintainer expects to end up with option 2, but other work comes first.

## Interim rule

Changed 2026-12-07, after the maintainer tried the first boards and missed the outline. VintageMatrix draws the design's rectangle and rectangular cut-outs, and keeps them in step with the design. If the user deletes them and draws an outline in KiCad, that one is theirs and is left alone (PCB-044). This gives what option 2 is for without taking anything away yet.

Do no more than that: no DXF import. What the front end already has stays until this is decided.

## Decision

**The PCB wins.** Decided by the maintainer on 2026-12-09.

- The design's outline is only for starting a PCB from scratch: a rectangle, `width` by `height` (KEY-007). VintageMatrix draws it on a **new** board, and never draws, changes or removes anything on the board-edge layer after that (PCB-006, PCB-044).
- From then on the board's outline is whatever is on KiCad's board-edge layer, including cut-outs and slots, drawn or imported there by the user (KEY-016). KiCad already imports DXF.
- The design screen shows the PCB's real outline: Update KiCad reads the board-edge shapes back, exactly, and the design keeps them (KEY-029).
- DXF import and cut-outs leave the design (KEY-014, KEY-015, KEY-017 removed). The outline isn't locked in KiCad any more (PCB-041 removed), and changing the design's rectangle no longer changes the board (PCB-043 removed).

This is option 2 with a starting rectangle: the design still describes a new board completely, and KiCad's drawing tools are used for everything after that.
