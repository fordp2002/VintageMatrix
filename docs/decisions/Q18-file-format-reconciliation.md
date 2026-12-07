# Q18: Reconciling the front end's file format with the contract

| | |
|---|---|
| **Status** | Open |
| **Affects** | [01-contract.md](../spec/01-contract.md), [03-matrix.md](../spec/03-matrix.md), [04-keys.md](../spec/04-keys.md), [06-design-screen.md](../spec/06-design-screen.md), [10-firmware.md](../spec/10-firmware.md) |
| **Decided** | — |

## Context

The front end writes its own format, described in [frontend/docs/file-format.md](../../frontend/docs/file-format.md). [Proposal 0001](../features/0001-adopt-front-end.md) settled lengths, but these differences remain:

| Topic | Contract | Front end |
|---|---|---|
| Identification | `schemaVersion` (semver, CON-002) | `format`, `version: 1`, `generator` |
| Defaults | Only what the user set (CON-015) | Every field, including defaults |
| Name | `design.name` | `name`, plus `created` and `modified` |
| Key position | `position: {x, y}` | `x`, `y` |
| Rotation | Decimal string `rotation` (KEY-003) | Number `rot` |
| Matrix address | `matrix: {row, col}` by ID (CON-011) | `row`, `col` by net name |
| Matrix lines | Objects with `id` and `name` | Net names only |
| Diodes | `matrix.diodes.scheme` (`key`, `row`, `column`) | `matrix.diodes` (`per_key`, `per_row`, `per_column`), plus `diode` |
| Keycodes | `keycode` + `layers` | `keycodes`, one per layer |
| Legend positions | `topLeft`, `centre`, … (KEY-024) | `tl`, `c`, … |
| Row angle | `keycapRow` | `rowAngle` |
| Grid | `units.grid`, one length | A grid name for each unit system |
| Outline | `rect`, or an imported path copied in (KEY-007, KEY-014) | Width and height, or a DXF file path |
| Reference image | `referenceImage` | `reference` |

## Known constraints

- Unknown fields are preserved at every depth (CON-005).
- The back end should read one format only (PRIN-004, PRIN-010).
- Existing front end files don't have to open: there is no backwards compatibility before version 1.0 (CON-017).

## Options

1. The contract adopts the front end's format
2. The front end writes the contract's format
3. Field by field

These candidates are not exhaustive and are not recommendations.

## Interim rule

The front end keeps writing format version 1. Settle this question before writing `schema/` or any generator.

## Decision

*Not yet decided.* When deciding, record the choice and the reasoning here, set Status to `Decided`, update every file under **Affects** (turn `[Open]` into `[Decided]`), and add a line to the spec changelog.
