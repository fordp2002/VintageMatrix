# Q04: Sheet naming convention format

| | |
|---|---|
| **Status** | Decided |
| **Affects** | [08-schematic.md](../spec/08-schematic.md), [11-provenance.md](../spec/11-provenance.md) |
| **Decided** | 2026-12-07 |

## Context

Generated KiCad sheets are recognised by name and provenance block together (SCH-004). The name format must be unambiguous and unlikely to clash with names users choose.

## Known constraints

- Must work with KiCad's sheet name and file name rules.
- Must encode at least the module/application the sheet belongs to (SCH-001).

## Options

1. `vmx_<module>` (e.g. `vmx_matrix.kicad_sch`)
2. `VM-<module>-<design id>`

These candidates are not exhaustive and are not recommendations.

## Discussion

2026-12-07: schematic generation is now next (KICAD-006), so this needs an answer.

**Recommended:** the file `vintagematrix-<module>.kicad_sch` and the sheet name `VintageMatrix <module>`, for example `vintagematrix-matrix.kicad_sch`. It is clear to someone who finds it in their project, and a KiCad project holds only one design, so no design ID is needed.

## Decision

**2026-12-16: the file is `<project>-auto.kicad_sch` and the sheet name is `Auto-generated`** (SCH-002), for example `zx81-auto.kicad_sch`. The first name, below, was the same in every project and said little about the sheet. The whole project is a keyboard, so the name only has to say that the sheet is generated. There is one generated sheet. If there are ever more, their names need deciding.

**2026-12-07, replaced:** the file is `vintagematrix-<module>.kicad_sch` and the sheet name is `VintageMatrix <module>`, for example `vintagematrix-matrix.kicad_sch` (SCH-002).
