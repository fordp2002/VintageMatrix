# 01 — Configuration contract

| | |
|---|---|
| **ID prefix** | `CON` |
| **Owner** | Core model |
| **Depends on** | [02-dimensions](02-dimensions.md) |
| **Related questions** | [Q03](../decisions/Q03-config-layout.md), [Q18](../decisions/Q18-file-format-reconciliation.md) |

## Format and versioning

- **CON-001** [Proposed] A design is described in JSON, validated against a published JSON Schema (draft 2020-12) kept in `schema/`.
- **CON-002** [Decided] Every design starts with `format` (always `"vintagematrix"`) and `version`, a whole number, currently `1`. Readers MUST refuse a file with any other `format` or a higher `version`. Before 1.0 the format can change without the number changing (CON-017).
- **CON-017** [Decided] **No backwards compatibility before version 1.0.** The file format may change without notice, and software MUST NOT carry code to read or convert older formats.
- **CON-003** [Decided] A design is **one JSON file** ([Q03](../decisions/Q03-config-layout.md)).
- **CON-015** [Decided] **The file holds only what is needed.** A field equal to its default is left out, and so is a section or list left empty by that. Every default is stated in the schema and is part of the format, so leaving a field out never changes what the design means.

## Logical structure

The format is the front end's ([Q18](../decisions/Q18-file-format-reconciliation.md)). [frontend/docs/file-format.md](../../frontend/docs/file-format.md) describes every field, and [`schema/`](../../schema/README.md) defines it exactly.

- **CON-004** [Decided] The document has these top-level fields. `format`, `version` and `keys` are required.

```json
{
	"format": "vintagematrix",
	"version": 1,
	"name": "C64 replica",
	"layout": "gb",
	"matrix": { "rows": ["ROW0"], "cols": ["COL0"] },
	"controller": { "kind": "module", "module": "pico", "pins": { "ROW0": "GP2", "COL0": "GP3" } },
	"keys": [ { "id": "k_1", "x": 19050000, "y": 19050000, "row": "ROW0", "col": "COL0", "keycodes": ["KC_A"] } ]
}
```

| Field | Owner module | Specified in |
|---|---|---|
| `format`, `version` | Core | CON-002 |
| `generator`, `created`, `modified` | Core | The program that last wrote the file, and when. Information only; `modified` is the date in KiCad's title blocks (KICAD-017). |
| `name`, `description` | Core | Free text. |
| `nextId` | Core | CON-016 |
| `units` | Design screen | [06-design-screen](06-design-screen.md). How the design is shown, never what it contains. |
| `pitch` | Core | [02-dimensions](02-dimensions.md#key-pitch) |
| `layout` | Core | [04-keys](04-keys.md#fields) |
| `defaults` | Core | The `switch` and `keycap` given to new keys. `switch` is also the switch of any key that doesn't name one. |
| `outline` | Core / PCB | [04-keys](04-keys.md#pcb-outline) |
| `reference` | Design screen | [06-design-screen](06-design-screen.md#reference-image) |
| `matrix`, `diode` | Core | [03-matrix](03-matrix.md) |
| `keys` | Core | [04-keys](04-keys.md) |
| `controller` | Firmware (selection, pins); PCB (placement) | [10-firmware](10-firmware.md), [09-pcb](09-pcb.md#controllers-on-the-pcb) |
| `firmware` | Firmware | Keymap layer names, and whether the switches are old ([10-firmware](10-firmware.md)) |
| `interfaces` | Firmware | [10-firmware](10-firmware.md#interfaces). The front end only turns PS/2 on and off. |
| `output` | Generators | Output options, such as `autoroute` (PCB-030). |

- **CON-005** [Decided] Implementations MUST preserve every JSON member they do not recognise, at any depth, including inside arrays of objects. Unknown config keys are never silently dropped.
- **CON-006** [Proposed] Implementations SHOULD preserve member order, so diffs stay minimal.
- **CON-007** [Proposed] Vendor or experimental fields use an `x-` prefix (e.g. `"x-myfork-ledColour"`). The schema MUST permit them everywhere.
- **CON-008** [Proposed] A module reads only the sections it needs and MUST tolerate the absence of sections it does not own. A missing optional section means "nothing to do", not an error.

## Identifiers

- **CON-009** [Proposed] Every key, and every other object referenced from elsewhere in the document, has an `id` string unique within the design.
- **CON-016** [Decided] **IDs are assigned automatically** by the engine when an object is created, or when a design is loaded with objects lacking one. Nobody has to invent IDs. Once assigned, an ID is kept (CON-010).
- **CON-010** [Proposed] IDs are opaque and stable. Changing a legend or moving a key MUST NOT change its ID.
- **CON-011** [Decided] Cross-references never use array indices. Rows and columns are referred to by their net name, which is unique (MAT-011), and everything else by its ID.

## Validation

- **CON-012** [Proposed] Validation has two levels: **schema** (structure and types, the same schema for every module and the API) and **semantic** (rules the schema cannot express, e.g. duplicate matrix addresses, matrix too large for the controller).
- **CON-013** [Proposed] Each diagnostic has a severity (`error` refuses generation, `warning` does not), a stable machine-readable `code`, a JSON Pointer to the offending location, a human message, and, where applicable, the requirement ID it enforces.
- **CON-014** [Decided] Snap-to-grid is never a validation rule (see GUI-008).

## Extension points

**Add a field to an existing section.** Add it to the owning area's spec file with a new ID, add it to `schema/`, and state its default when absent. Old readers will preserve it (CON-005), so `version` doesn't change.

**Add a top-level section.** Requires a [feature proposal](../features/README.md). Name the owner module, add a row to the table above, give the section its own schema file, and ensure every other module ignores it safely (CON-008).

**Add a semantic check.** Add the rule as a requirement in the area it protects, give the diagnostic a `code`, and add a test that triggers it.

**Experiment without a spec change.** Use `x-` fields (CON-007). Promote them to real fields through the normal process once they prove useful.
