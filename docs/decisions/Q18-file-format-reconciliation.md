# Q18: Reconciling the front end's file format with the contract

| | |
|---|---|
| **Status** | Decided |
| **Affects** | [01-contract.md](../spec/01-contract.md), [03-matrix.md](../spec/03-matrix.md), [04-keys.md](../spec/04-keys.md), [06-design-screen.md](../spec/06-design-screen.md), [10-firmware.md](../spec/10-firmware.md) |
| **Decided** | 2026-12-07 |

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

## Decision

**Option 1, with one change: the contract adopts the front end's format, and the front end leaves out defaults** (CON-015).

- The front end's format works today and is flatter. No designs in the contract's format are known to exist, and there is no compatibility to keep (CON-017).
- A field equal to its default is left out, whether or not the user chose it. v0.5 kept a default the user had chosen, but that means recording who set every field, for a file that means the same either way.
- An absent field takes the default in the schema, not the starting values of a new design. In particular, no `controller` means no firmware (FW-010).
- Rows and columns are referred to by net name. Renaming one means updating the keys and pins that use it. The front end can't rename them yet.
- Parts of the contract the front end doesn't edit yet (`description`, `interfaces`, `controller.bootloader`, per-key `modules` and `collection`) stay, in the same style. The front end preserves them (CON-005).
- The outline is left to [Q20](Q20-board-outline-owner.md).
