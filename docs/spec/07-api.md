# 07 — Headless API

| | |
|---|---|
| **ID prefix** | `API` |
| **Owner** | Core model |
| **Depends on** | [01-contract](01-contract.md) |
| **Related questions** | [Q02](../decisions/Q02-app-stack.md), [Q19](../decisions/Q19-front-end-to-back-end.md) |

## Requirements

- **API-001** [Decided] Every check and output is available headlessly. Any edit the GUI can make can also be made by writing the design file (PRIN-003); the editing operations below are a convenience for scripts.
- **API-002** [Proposed] Operations take and return contract-conformant JSON.
- **API-003** [Proposed] Errors and warnings use the diagnostic format in CON-013, so AI agents can act on them without parsing prose.
- **API-004** [Proposed] Operations are pure with respect to the design: input design + parameters → output design + diagnostics. Undo/redo is built on this by the GUI.

## Surfaces

- **API-005** [Proposed] There are two surfaces: a **library API** in the core implementation language, and a **CLI** (`vmx`) wrapping it one-to-one. The back end language is Python ([Q02](../decisions/Q02-app-stack.md)).
- **API-006** [Proposed] CLI output is JSON by default (`--format text` for humans). Exit code is 0 on success, 1 when there are validation errors, and 2 on usage errors.
- **API-007** [Proposed] A network service is later work and, if added, wraps the library API without adding operations of its own.
- **API-009** [Proposed] The desktop program calls the library API directly, in the same process ([Q19](../decisions/Q19-front-end-to-back-end.md)). There is no separate engine protocol; other clients use the library or the CLI.

## Operations

- **API-008** [Proposed] The core operations are:

| Operation | CLI | Effect |
|---|---|---|
| `load` / `save` | — | Read/write a design, preserving unknown fields (CON-005). |
| `validate` | `vmx validate <design>` | Schema + semantic validation. |
| `addKey` / `updateKey` / `removeKey` | `vmx key add|update|remove` | Key CRUD. `snap: true` applies grid snapping (GUI-006). |
| `insertCollection` | `vmx collection insert` | [05-collections](05-collections.md). |
| `setMatrix` / `assignMatrix` | `vmx matrix set|assign` | [03-matrix](03-matrix.md). `assignMatrix` is specified in API-010. |
| `setReferenceImage` / `calibrateReferenceImage` | `vmx image set|calibrate` | [06-design-screen](06-design-screen.md#reference-image). |
| `setOutline` | `vmx outline set` | The starting rectangle for a new board (KEY-007). Shaped outlines and cut-outs are drawn in KiCad (KEY-016). |
| `route` | `vmx route` | Optional autorouting through Freerouting ([09-pcb](09-pcb.md#autorouting-optional)). |
| `generate` | `vmx generate schematic|pcb|firmware` | Run generators ([08](08-schematic.md), [09](09-pcb.md), [10](10-firmware.md)). |

- **API-010** [Proposed] `assignMatrix(keyId, axis, value, replace?)`: `axis` is `row` or `col`; `value` is a row/column net name, `"unconnected"`, or `null` for *not yet connected*. If that side already has a different value, the operation fails with code `MATRIX_ALREADY_ASSIGNED` unless `replace: true`. The GUI's "Are you sure?" (GUI-020) is the user's answer to that error.

## Extension points

**Add an operation.** Add a row to API-008, define its parameters in `schema/` (operation parameters are schema-validated too), implement it in the library, expose it in the CLI with the same name, and test it headlessly. It must follow API-004.
