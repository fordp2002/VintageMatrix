# Q13: How generated sheets are attached to the schematic hierarchy

| | |
|---|---|
| **Status** | Decided |
| **Affects** | [08-schematic.md](../spec/08-schematic.md) |
| **Decided** | 2026-12-07 |

## Context

In KiCad, a sheet is only part of a schematic if a **sheet symbol** for it is placed on its parent sheet (ultimately, the root sheet). The generator never places design content on the root sheet (SCH-009) and never modifies an existing one (SCH-008). So something else has to place the sheet symbols for generated sheets.

## Known constraints

- SCH-003, SCH-008, SCH-009, SCH-010: the root sheet is user-owned and is never changed by the generator beyond the initial text note.
- SCH-006: generated sheets connect to user sheets only through documented hierarchical pins/labels.
- PRIN-003: the workflow must be possible headlessly.

## Options

1. **The user places the sheet symbols.** The generator reports which generated sheets exist and which aren't yet placed, and documents the pins each one exposes.
2. **Allow sheet symbols as an exception to SCH-009.** On a root sheet the generator has just created, it places one sheet symbol per generated sheet, once. After that the root sheet is user-owned.
3. **A generated intermediate sheet.** The user places a single sheet symbol (e.g. "VintageMatrix") on their root sheet. That points to one generated sheet, which contains the symbols for all the other generated sheets and is regenerated freely.
4. **Global labels only.** Generated sheets are separate top-level sheets in the project, connected by global labels rather than through the hierarchy. This depends on KiCad version support.

These candidates are not exhaustive and are not recommendations.

## Discussion

2026-12-07: schematic generation is now next (KICAD-006), so this needs an answer.

- **Option 4 can't be done** through KiCad 11's API: it has no way to add a top-level sheet.
- **Options 1 and 3** make the user do a step by hand in KiCad before anything works, so a first run can't be headless.
- **Recommended: a variation of option 2.** The generator places one sheet symbol for each generated sheet on the root sheet, new or existing, and touches nothing else there. The sheet symbol is one of its own things, so this follows the same rule as the board: only edit what is ours (PCB-005). The user can move it, and it is added again only if it is missing. This amends SCH-003, SCH-008, SCH-009 and SCH-010.

## Decision

**The recommended variation of option 2: the sheet symbol is an exception.** KiCad needs a sheet symbol for each generated sheet, so the generator places one on the root sheet, new or existing. It changes nothing else there (SCH-012).
