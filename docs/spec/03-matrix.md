# 03 — Matrix

| | |
|---|---|
| **ID prefix** | `MAT` |
| **Owner** | Core model |
| **Depends on** | [01-contract](01-contract.md), [04-keys](04-keys.md) |
| **Related questions** | [Q11](../decisions/Q11-collection-matrix-addressing.md), [Q12](../decisions/Q12-unassigned-keycode.md) |

The matrix is the spine (PRIN-004). Schematic, PCB netlist, and firmware are all derived from it.

## Rules

- **MAT-001** [Decided] Key-to-matrix assignments exist only in the design document. No generator keeps its own copy or infers connectivity on its own.

## Structure

- **MAT-002** [Decided] The matrix is described by these fields ([Q18](../decisions/Q18-file-format-reconciliation.md)):

```json
"matrix": {
	"rows": ["ROW0", "ROW1"],
	"cols": ["COL0", "COL1"],
	"diodes": "per_key",
	"direction": "COL2ROW"
},
"diode": {
	"footprint": "Diode_SMD:D_SOD-123",
	"offset": { "x": 4000000, "y": 4000000, "rot": 0 }
}
```

  Controller pins are in `controller.pins` (MAT-006).

- **MAT-003** [Proposed] `type` names the scanning topology: `rowcol` (the default), with a controller pin for each row and column, or `addressed` (MAT-024).
- **MAT-004** [Proposed] `rows` and `cols` are ordered lists; their order defines firmware matrix indices.
- **MAT-005** [Decided] `matrix.diodes` holds the **project's diode scheme**. A design uses exactly one:
  - `none`: no diodes (common on vintage boards);
  - `per_key` (the default): one diode per key;
  - `per_row`: one diode per row line;
  - `per_column`: one diode per column line.
- **MAT-015** [Decided] `direction` is `COL2ROW` or `ROW2COL` (QMK semantics). Every diode in the design is oriented so that current flows in that direction.
- **MAT-016** [Proposed] Only per-key diodes prevent ghosting, so any scheme other than `per_key` raises a ghosting **warning** in semantic validation.
- **MAT-017** [Proposed] `diode.footprint` is the KiCad footprint used for every diode in the design. It must follow the diode pad convention (PCB-036).
- **MAT-018** [Decided] A design never mixes schemes: in particular, it never has both row diodes and column diodes.
- **MAT-006** [Decided] `controller.pins` maps each row or column net name to a controller pin name. With an `addressed` matrix it maps the signals in MAT-024 instead, and any keys with their own pin (MAT-025). Names that match nothing are ignored. Pin names are QMK's names for the MCU's pins, used exactly as QMK expects (FW-015). The core MUST NOT hard-code any MCU's pinout.
- **MAT-013** [Decided] `controller.pins` is optional. A keyboard without firmware (PRIN-009) has no controller pins: its rows and columns reach the host through net names (MAT-011), e.g. to the host's keyboard connector in the user's schematic.
- **MAT-014** [Proposed] For a host-scanned keyboard, the matrix (row/column count and which key is at which address) is dictated by the host machine. Collections that reproduce a vintage host matrix SHOULD state the host and the source of the matrix in `description` (COL-007).

## Addressed matrices

For a keyboard with its own decoder chips, such as a BBC Micro's ([proposal 0002](../features/0002-addressed-matrix.md)). The controller chooses a key by number and reads whether it is pressed.

- **MAT-024** [Decided] An `addressed` matrix has these signals in `controller.pins`, all outputs except `DATA`. A row's or column's number is its place in the list, from 0 (MAT-004). The names, and those of the lights, `CAPS_LOCK` (FW-025), `SHIFT_LOCK` (FW-027) and `SCROLL_LOCK` (FW-029), and of PS/2's lines, `PS2_CLOCK` and `PS2_DATA` (FW-030), are reserved: no row or column in any design can have them. Nor can they have the names of the power nets, `GND`, `+5V` and `PS2_5V` (PCB-056).

| Signal | Meaning |
|---|---|
| `COL_BIT0`, `COL_BIT1`… | The column number, lowest bit first, with as many bits as the number of columns needs |
| `ROW_BIT0`, `ROW_BIT1`… | The row number, in the same way |
| `CLOCK` | The keyboard takes in the column number when this goes high |
| `DATA` | High if the chosen key is pressed |

- **MAT-025** [Decided] With an `addressed` matrix, `controller.pins` can also name a key by its `id`. That key has a pin of its own, which it connects to 0V when pressed, and its row and column MUST both be `unconnected`. With any other type of matrix, a key with its own pin is an **error**.

## Matrix addresses

- **MAT-007** [Decided] A key's row and its column are set independently. Each is in one of three states: **connected** (to one row / one column), **not yet connected** (still to do; the state of a newly placed key), or **unconnected** (MAT-019).
- **MAT-019** [Decided] **Unconnected** is set separately for the row and for the column. It means *deliberately* not connected on that side, which is different from *not yet connected*.
- **MAT-020** [Proposed] Representation in `keys[].row` and `keys[].col`:
  - absent or `null`: not yet connected;
  - a row/column net name: connected;
  - `"unconnected"`: unconnected. `unconnected` is therefore a reserved word and cannot be used as a net name.
- **MAT-008** [Decided] Two or more keys **may share the same row and column** (both connected), but they **must be allocated the same keycodes** on every layer (KEY-005). In a design that targets firmware (FW-010), a mismatch is a semantic **error**. Without firmware, keycodes are not used (KEY-008), so sharing is always allowed. There is no separate `sharedWith` declaration.
- **MAT-009** [Decided] A key may have no address: each side is either not yet connected or unconnected (MAT-007).
- **MAT-021** [Proposed] Generation proceeds with keys that have a side not yet connected, but reports each as a **warning**, since the design is unfinished. Unconnected sides produce no warning. Only keys connected on both sides appear in the firmware matrix. A connected side's switch pad gets its net; nothing else does.
- **MAT-010** [Proposed] When a controller is selected, semantic validation warns if the matrix needs more pins than it provides. With no controller, this check does not apply.

## Connecting keys

- **MAT-022** [Decided] Rows and columns can be connected to keys three ways, all through the same API operation (`assignMatrix`, API-010): the properties panel (GUI-022), the graphical allocation mode (GUI-018 to GUI-021), or the design file.
- **MAT-023** [Decided] Key collections are normally stored with rows and columns not yet connected, but this is not mandatory: a collection may carry connected rows and columns, and its keys arrive with them. Collisions on insertion are [Q11](../decisions/Q11-collection-matrix-addressing.md).

## Net names

- **MAT-011** [Decided] Each entry in `rows` and `cols` is the **net name** used on the board and is the contract with the user's schematic (PCB-016). It is unique across all rows and columns, and is how keys and pins refer to the row or column (CON-011).
- **MAT-012** [Decided] A name has only letters, digits and `_` `+` `-` `/`, with at least one letter or digit. It can have `~{` `}` round all of it, which is how KiCad writes a line over the name: `~{RESET}`. That covers the names in vintage circuit diagrams. KiCad would also take spaces and most other characters, but they are easy to mistype, and square or curly brackets would make the name a bus. In KiCad a `/` separates sheet names, so one in a name is stored as `{slash}`, as KiCad does with a label that the user types.

## Extension points

**Add a scanning topology** (e.g. direct pins, shift-register scanning, the vintage "column strobe + data bus" styles). Add a `type` value to MAT-003 with its own subsection here: its fields, how keys are addressed, and its validation rules. Each generator must then handle it or report it as unsupported with a diagnostic. It must never ignore it silently.

**Add a matrix-level property** (e.g. debounce hints, ghost-key tables). Add a field with a new ID and a default, following [01-contract](01-contract.md#extension-points).
