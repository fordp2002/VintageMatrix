# 04 — Keys and outline

| | |
|---|---|
| **ID prefix** | `KEY` |
| **Owner** | Core model |
| **Depends on** | [02-dimensions](02-dimensions.md), [03-matrix](03-matrix.md) |
| **Related questions** | [Q07](../decisions/Q07-rotation-z.md), [Q08](../decisions/Q08-key-field-defaults.md) |

## Position

- **KEY-001** [Decided] A key's position is its **switch stem centre**, not the switch body or keycap corner.
- **KEY-009** [Decided] Every switch footprint used by VintageMatrix MUST have its **origin at the centre of the key stem**. Footprints whose origin is elsewhere are not supported; there is no offset mechanism.
- **KEY-002** [Decided] Every per-key module's geometry (switch footprint, stabiliser, LED, diode, keycap outline) is placed **relative to the stem centre**, so swapping a module never moves a key.
- **KEY-003** [Decided] Every placed element (key, controller, row/column diode) has an optional `rot`: a number of degrees from 0 to under 360, about its origin (PCB-026), in the same sense as KiCad. Absent means 0. It is edited in the properties panel (GUI-005). There is no `z`; a `z` field is preserved but has no meaning (CON-005). See [Q07](../decisions/Q07-rotation-z.md).

## Key diodes

- **KEY-010** [Decided] When the diode scheme is `per_key` (MAT-005), every key gets one diode placed relative to its stem centre (KEY-002) and connected by the PCB generator (PCB-035), unless that key's **Key diode** is set to **No** (KEY-018).
- **KEY-012** [Proposed] Key diodes are placed for every key except those with a side marked **unconnected** (MAT-019), including keys not yet connected. The board layout then does not shift while rows and columns are being allocated; the diode gets its nets once both sides are connected.
- **KEY-011** [Decided] The key diode's position and rotation relative to the stem centre are **project-wide** (`diode.offset`), the same for every key, applied in the key's own rotated frame so the diode follows the key. There is no per-key placement override.
- **KEY-018** [Decided] Each key has a **Key diode: Yes/No** setting (`diode`, boolean, default Yes), shown in the properties panel. It only applies with the `per_key` scheme. A key set to No gets no diode, and its switch is wired directly between its row and column.
- **KEY-019** [Decided] A key has **no size property**. Its size and shape come from its **keycap**, chosen in the properties panel alongside its **switch**.
- **KEY-020** [Proposed] Keycaps come from a built-in list. Each entry gives the keycap's size (in multiples of the key pitch, DIM-012), its shape, and whether it needs a stabiliser.
- **KEY-021** [Decided] A key's keycap also records its **row angle** (the sculpted profile row) and whether it has a **homing mark** (e.g. the bumps on F and J). These are **for a BOM only** (ARCH-007): they change nothing on the PCB or in the firmware. They are edited in the properties panel from the start. The canvas shows homing marks.
- **KEY-022** [Proposed] Row angle is `R1` to `R4`, or absent for a uniform (flat) profile. The homing mark is a boolean, default No.

- **KEY-013** [Decided] A key without `x` and `y` is valid in a design that does not target a PCB. In a design that does, generating the PCB with such a key is a semantic **error**. A key without a position is not drawn on the canvas.

## Coordinate system

- **KEY-004** [Proposed] The origin is the top-left corner of the outline's rectangle, **+x right, +y down** (matching KiCad).

## Fields

- **KEY-005** [Decided] Field requirements ([Q08](../decisions/Q08-key-field-defaults.md)): `id` is always present but assigned automatically (CON-016); `x` and `y` are required only for designs that target a PCB (KEY-013); every other field is optional, with its default stated in the schema. The fields are:

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Stable identifier (CON-009). |
| `x`, `y` | lengths (DIM-001) | Stem centre. Either both or neither. |
| `rot` | number | Rotation in degrees (KEY-003). Default 0. |
| `keycap` | string | The keycap, e.g. `1u`, `2.25u`, `6.25u`, `iso-enter` (KEY-019). Default `1u`. |
| `rowAngle` | string | Keycap row angle, `R1`–`R4`; absent for a uniform profile. BOM only (KEY-021). |
| `homing` | boolean | Keycap has a homing mark. BOM only (KEY-021). Default No. |
| `row`, `col` | string | Matrix address, by net name (MAT-007, MAT-020). |
| `keycodes` | array of strings | QMK keycodes, one per layer, base layer first, e.g. `["KC_A"]`. An empty string means not set. Missing entries are not set on the base layer, and `KC_TRNS` on the others. |
| `legends` | object | Legend override by position, e.g. `{ "tl": "£", "bl": "3" }`. Absent: the standard legend for the keycode in the design's layout (KEY-025, KEY-026). |
| `switch` | string | The key switch, e.g. MX, Alps, or a vintage-specific type (KEY-009). Chosen in the properties panel. Default: the design's `defaults.switch`. |
| `modules` | array of `{type, …}` | Additional per-key modules (KEY-002). |
| `diode` | boolean | Key diode Yes/No; default Yes (KEY-018). |
| `collection` | object | Back-reference to the collection instance the key came from ([05](05-collections.md)). |

- **KEY-006** [Decided] Legends are display and BOM data only. A keycode is never derived from a legend.
- **KEY-023** [Decided] A keycap can carry **several legends**, as is common on retro keyboards (e.g. a shifted symbol above the unshifted one, or graphics characters on the front).
- **KEY-024** [Decided] Legend positions are a fixed set: `tl` (top left), `tr` (top right), `c` (centre), `bl` (bottom left), `br` (bottom right) and `front`.
- **KEY-025** [Decided] **A key shows the standard legend for its keycode in the design's layout** (KEY-027): `KC_3` shows `£` and `3` with a UK layout, `#` and `3` with a US one. The user can **override** it.
- **KEY-026** [Decided] `legends` holds overrides only. A position that is absent shows the standard legend; a position that is present replaces it, and an empty string leaves it blank. Standard legends are never written to the file. Tools that read the design (ARCH-007) derive them from the keycode and layout the same way.
- **KEY-027** [Decided] `layout` names the one national layout the design is worked in, as an xkeyboard-config ID (`gb`, `de`, `us:dvorak`). It sets the standard legends and the shape of the presets. It never changes a keycode, because keycodes name key positions. If absent, it is `us`.
- **KEY-028** [Proposed] A key's **main legend** is what it does without Shift, such as `Q`, `1` or `Enter`. It is used where there is room for only one, such as the schematic (SCH-013). It is the legend, standard or overridden, at the position where the standard one is printed. If that is blank, it is the first override found in the order `c`, `bl`, `tl`, `tr`, `br`. A space bar with no legend is called `Space`.
- **KEY-008** [Decided] `keycodes` is meaningful only to firmware. A keyboard without firmware (PRIN-009, FW-010) does not need them, so they cannot be unconditionally required ([Q08](../decisions/Q08-key-field-defaults.md)).

## PCB outline

The design's outline only starts a new board. Once the board exists, the PCB's outline wins ([Q20](../decisions/Q20-board-outline-owner.md)).

- **KEY-007** [Decided] The design's outline is a **rectangle**: `width` and `height`, with its top-left corner at the origin (KEY-004). It is the starting outline for a new board (PCB-006).
- **KEY-016** [Decided] **The PCB's outline wins.** Once the board exists, its outline, cut-outs and slots are whatever is on KiCad's board-edge layer, drawn or imported there by the user. The design's rectangle no longer changes the board.
- **KEY-029** [Proposed] **The PCB's outline is read back.** Update KiCad reports the shapes on the board-edge layer exactly, as lines, arcs and circles in whole nanometres from the design's origin, and the design screen keeps them in `outline.pcb`, saves the design, and shows them as the board; the check for keys outside the outline uses them too, with cut-outs counting as outside. While it has them, the rectangle isn't used. Rectangles and polygons come back as their lines and arcs, rounded corners included; shapes that can't be described that way, such as ellipses, are reported and left out. While the board is open in KiCad, its outline is also read when VintageMatrix gets the focus (GUI-037).
- ~~**KEY-014** An outline can be imported from a DXF file.~~ [Removed in 0.6]: KiCad imports DXF onto the board (KEY-016).
- ~~**KEY-015** Import keeps lines, arcs, and circles.~~ [Removed in 0.6]: with KEY-014.
- ~~**KEY-017** On DXF import, the largest closed path becomes the outer edge.~~ [Removed in 0.6]: with KEY-014.

## Extension points

**Add a per-key module type** (LED, stabiliser variant, hall-effect sensor, …). Define a new `modules[].type` value here with its fields, geometry given relative to the stem centre (KEY-002). Add it to the schema, and say which generators use it ([08](08-schematic.md), [09](09-pcb.md), [10](10-firmware.md)); generators that don't use it must ignore it safely.

**Add a switch type.** Add a `switch` value and map it to a footprint in the PCB generator ([09](09-pcb.md#extension-points)). Footprint geometry comes from upstream or a KiCad library, never copied in (UP-001).

**Add a key field.** Add a row to the table above with a new ID if it carries rules, plus its schema entry and its default.

**Richer outlines** (e.g. mounting holes, shaped boards). Draw them in KiCad (KEY-016). To show a new kind of board-edge shape in the design screen, add it to what KEY-029 reads back.
