# 08 — Schematic generator (KiCad)

| | |
|---|---|
| **ID prefix** | `SCH` |
| **Owner** | Schematic generator |
| **Depends on** | [01-contract](01-contract.md), [03-matrix](03-matrix.md), [04-keys](04-keys.md), [11-provenance](11-provenance.md), [14-kicad](14-kicad.md) |
| **Related questions** | [Q04](../decisions/Q04-sheet-naming.md), [Q05](../decisions/Q05-provenance-contents.md), [Q13](../decisions/Q13-attaching-generated-sheets.md), [Q14](../decisions/Q14-kicad-api-schematic.md) |

> **Next to be built.** KiCad 11's API can do this (KICAD-006).

All KiCad interaction goes through KiCad's Python API ([14-kicad](14-kicad.md)).

## Requirements

- **SCH-001** [Decided] Output is a **multi-sheet KiCad schematic**, one sheet per application/module (e.g. key matrix, controller, PS/2 interface, serial interface).
- **SCH-002** [Decided] The generated sheet is the file `<project>-auto.kicad_sch`, such as `zx81-auto.kicad_sch` beside the root sheet `zx81.kicad_sch`, has the sheet name `Auto-generated` ([Q04](../decisions/Q04-sheet-naming.md)), and carries a provenance block ([11-provenance](11-provenance.md)).
- **SCH-003** [Decided] The tool MUST NOT modify, move, or delete any sheet it did not generate. The one exception is placing its sheet symbols on the root sheet (SCH-012).
- **SCH-004** [Proposed] The generated sheet is found by its file name (SCH-002), or by its old name `vintagematrix-matrix.kicad_sch` in projects made before 2026-12-16, which keep it. If neither is there, such as after the project was renamed, it is found by its provenance block. Either way it **must carry the provenance block** to be changed.
- **SCH-005** [Proposed] If a sheet's file name matches but its provenance block is missing or altered, the generator MUST refuse to overwrite it and report a diagnostic. The same applies to a file with that name that isn't part of the schematic.
- **SCH-006** [Decided] Generated sheets connect to user sheets only through **global labels** carrying the row and column net names (PCB-016) and those of the PS/2 socket (PCB-056), so users can wire their own sheets to them without editing them.
- **SCH-007** [Decided] Connectivity comes from the matrix (MAT-001).
- **SCH-013** [Decided] On the matrix sheet, each key is **where it is on the keyboard**, with its main legend (KEY-028) beside it. The keys are in straight rows and columns: the stagger of a real keyboard is left out, so that keys on the same column line up. Neighbouring keys on the same row or column are joined by a line. Columns never cross columns, and rows never cross rows; a row crosses a column without a junction dot. A matrix row or column that is in several places on the keyboard is drawn as several lines with the same name, not wired together. Each line has one global label. A row's label is clear of the keys: at the left edge of the keyboard, or at the right edge for the last of several rows in a line of keys. [Proposed] A row with other keys on both sides has its label in the gap before it. Stabilisers are drawn underneath. The paper is the smallest from A4 to A0 that fits, and the drawing is **in the middle of it**, clear of the title block.
- **SCH-014** [Proposed] The PS/2 socket and its diode (PCB-056) are drawn on the matrix sheet, below the controller, with a global label on each connected pin and a no-connect cross on each unused one.

## Root sheet

- **SCH-008** [Decided] If the KiCad project has no root sheet, the generator MAY create one. If a root sheet already exists, the generator MUST NOT modify it, apart from placing its sheet symbols (SCH-012).
- **SCH-009** [Decided] A root sheet created by the generator contains **only** its sheet symbols (SCH-012) and a text note telling the user that the sheet is theirs to edit as they wish. The generator places no components, wires, labels, or other design content on it.
- **SCH-010** [Decided] A root sheet belongs to the user from the moment it is created. It carries no provenance block, is not a generated artifact (PROV-001 and PROV-002 do not apply), and the generator never regenerates, overwrites, or deletes it.
- **SCH-011** [Proposed] The text note reads:
  > This root sheet was created by VintageMatrix and belongs to you. Edit it freely. VintageMatrix only adds its own sheets to it.
  > Sheets carrying a VintageMatrix provenance block are generated: do not edit those, as they are replaced on every regeneration.
- **SCH-012** [Decided] The generator places **one sheet symbol for each generated sheet** on the root sheet, because KiCad needs it. It is placed only if it is missing, and clear of what is already there. The user may move or rename it. Nothing else on the root sheet is touched ([Q13](../decisions/Q13-attaching-generated-sheets.md)).

## Extension points

**Add a generated sheet type** (e.g. a new interface circuit). Define it here with its name stem, its inputs (which config sections it reads), and the hierarchical pins it exposes (SCH-006). It is usually added together with an interface ([10-firmware](10-firmware.md#extension-points)) or a per-key module ([04-keys](04-keys.md#extension-points)).
