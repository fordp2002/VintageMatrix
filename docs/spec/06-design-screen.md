# 06 — Design screen (GUI)

| | |
|---|---|
| **ID prefix** | `GUI` |
| **Owner** | Design screen |
| **Depends on** | [01-contract](01-contract.md), [04-keys](04-keys.md), [02-dimensions](02-dimensions.md) |
| **Related questions** | [Q02](../decisions/Q02-app-stack.md), [Q06](../decisions/Q06-reference-image-calibration.md) |

## Role

- **GUI-001** [Decided] The design screen **edits the design file** directly. It holds no design state that the contract cannot represent (PRIN-003).
- **GUI-002** [Decided] **The main target is a desktop program** (`desktop/`): a Python program that shows the front end (`frontend/`) in a window of its own, with normal file access. The front end is plain HTML, CSS and JavaScript with no build step and no server. See [Q02](../decisions/Q02-app-stack.md).
- **GUI-029** [Decided] **The web version is secondary and for designing only.** It is the same front end, opened in a browser. It opens a design with a file dialog, downloads a copy to save, and has no KiCad or firmware output. Nothing is added to the front end to get round browser limits.
- **GUI-030** [Proposed] **Update KiCad** saves the design, updates its KiCad project (KICAD-016) and then shows the errors, the warnings and a count of what changed, with every change listed on request, and a button that opens the project in KiCad, or shows its board if it's already open there. Nothing else can be done in the window, and it can't be closed, until the update ends.
- **GUI-037** [Proposed] **Coming back from KiCad**: when VintageMatrix's window gets the focus and the design's board is open in KiCad, the board's outline is read, including changes not yet saved there. If it has changed, the design keeps it (KEY-029) as one undo step, and is saved unless it already had unsaved changes. Nothing else is read, and KiCad is never changed: only Update KiCad does that.
- **GUI-031** [Proposed] **Generate firmware** saves the design, builds its firmware (FW-021) and then shows the errors and warnings, or where the file is, how to put it on the controller, and a button that opens the folder. If the only problem is keys without a keycode, it lists them and offers to carry on (FW-018). Nothing else can be done in the window, and it can't be closed, until the build ends.

## Canvas

- **GUI-003** [Decided] The canvas shows the PCB outline (the board's own once it has been read back, KEY-029, otherwise the design's starting rectangle), the keys, any controllers placed on it (modules or discrete MCUs, GUI-014), row/column diodes (GUI-017), and an optional scaled reference image beneath them.
- **GUI-004** [Decided] **Several objects can be selected**, by Shift+click or by dragging a box, and moved or edited together. In the properties panel, a field that differs between them shows "mixed", and setting it sets all of them.
- **GUI-005** [Decided] A **properties panel** shows and edits the exact fields of the selected object, including arbitrary off-grid positions.
- **GUI-039** [Decided] The **mouse wheel changes a key's width** while adding keys, and whenever exactly one key is selected. It steps through the standard widths, and the selected key's centre stays where it is. Otherwise, and always with Ctrl held, the wheel zooms. [Proposed] It also zooms while allocating rows and columns, placing a preset or measuring the reference image.

- **GUI-024** [Proposed] Keys are drawn as vector graphics generated from the design data (keycap, legend, rotation), with no per-key image files. SVG is the natural fit for the web UI.

## Controllers on the canvas

- **GUI-014** [Decided] The user can place a controller (module or discrete MCU, FW-011) on the canvas, move it, and remove it. Placing it on the canvas is what makes the PCB generator place it on the board (PCB-020).
- ~~**GUI-015** Controller placement is not snapped.~~ [Removed in 0.5]: superseded by GUI-006 (everything snaps).

- **GUI-017** [Proposed] With the `per_row` or `per_column` diode scheme, the user places each line's diode on the canvas like a controller. Key diodes are not placed by hand; they follow their key (KEY-011).
- **GUI-038** [Decided] Settings have a **Connections** page, with USB, PS/2, the PS/2 pins, and whether the PS/2 socket is on the board ([proposal 0009](../features/0009-ps2-socket.md)). Turning PS/2 on fills in the module's usual pins if they are free. The socket and its diode are drawn on the canvas, and are selected, moved, turned and snapped like a controller. The box for the socket can't be ticked for a controller that can't have one (FW-043), and says why. [Proposed] The socket starts at the back edge of the board, beside the controller, on the side where it fits.

## Connecting rows and columns

- **GUI-018** [Decided] A **matrix toolbar** on the left-hand side of the canvas has a button for each row, a button for each column, and a **Not connected** button. It also shows how far allocation has got: the number of keys on each row and column, and how many keys are still *not yet connected*.
- **GUI-019** [Decided] Choosing a row or column button enters **allocation mode** for that row/column. Keys already on it are made **prominent** on the canvas compared with all other keys. Clicking any key allocates that row/column to it. Allocation mode is not selection.
- **GUI-020** [Decided] Clicking a key that already has a *different* row (in row mode) or column (in column mode), or that is marked unconnected, asks **"Are you sure?"** before replacing it. Clicking a key already on the active row/column does nothing.
- **GUI-021** [Decided] The toolbar has a **Not connected** button for rows and one for columns. Each enters a mode where clicking a key marks that side **unconnected** (MAT-019), with the same "Are you sure?" if the side is already connected.
- **GUI-022** [Decided] In the properties panel, a key's row and column can each be set, marked unconnected, or put back to **not yet connected**.
- **GUI-026** [Decided] The matrix toolbar has an **Add row** and an **Add column** button, and so have the matrix settings. A new design starts with no rows or columns. [Proposed] Adding one enters allocation mode for it.
- **GUI-040** [Decided] The user can choose each row's and column's **signal name** (its net name, MAT-011), its **controller pin**, both or neither. What they don't choose is allocated automatically: a new row or column gets the next free name (`ROW0`, `COL0`…) and, if there is a module, its next free pin. [Proposed] The module's usual PS/2 pins are given out last.
- **GUI-041** [Proposed] The name and pin are edited in the properties panel while the row or column is the active one, and in one table in the matrix settings. Renaming one takes its keys and pin with it. A name that breaks MAT-011, MAT-012, MAT-020 or MAT-024 is refused, with the reason. With no controller, or an `addressed` matrix, rows and columns have no pins to choose.
- **GUI-042** [Proposed] Changing the controller keeps the pins that the new one has too, and replaces the others with its free ones.
- **GUI-023** [Decided] Escape, or choosing the active button again, leaves allocation mode.

## Snap-to-grid

- **GUI-006** [Decided] Placement by direct manipulation (drag, nudge) **snaps to the grid**, for every element. There are two exceptions: keys placed against each other (GUI-027), and holding **Alt** while dragging, which moves freely.
- **GUI-027** [Decided] **Touch placement.** A key placed or dragged where it would overlap another key moves out until their edges touch. It starts centred on that key the other way, and can be moved that way in grid steps.
- **GUI-007** [Decided] The grid is **user-selectable**: first the system (inches, millimetres or keys), then a size from that system's list. For any position at all, use the properties panel (GUI-005).
- **GUI-008** [Decided] Snap is **never enforced by the schema** or by validation. Off-grid positions are always valid.
- **GUI-009** [Proposed] Snap never moves an element the user did not touch. Changing the grid does not re-snap existing elements.

## Moving placed parts

- **GUI-016** [Decided] Moving a **non-key** element (e.g. a controller) shows a **strong warning** that tracks connected to it on the PCB will be ripped up at the next PCB update (PCB-027). The move happens only once the user confirms. The API returns the same warning as a diagnostic (API-001).

- **GUI-025** [Decided] Moving a **key** also rips up the tracks connected to it at the next PCB update, but shows **no** strong warning: moving keys is the normal way of working.

## Reference image

- **GUI-010** [Decided] The design holds the reference image's **file name** and settings (position, size, rotation), never the image.
- **GUI-028** [Decided] On opening a design, the desktop program looks for the image **in the design file's folder**. Only a plain file name is accepted, never a path. If the image can't be found, or in the web version, the user is told and can load it or carry on without it. Its settings are kept for when it is loaded later.
- **GUI-011** [Decided] Calibration: the user clicks two points on the image and enters the real distance between them, in any unit, including keys ([Q06](../decisions/Q06-reference-image-calibration.md)).
- **GUI-032** [Decided] **Automatic scaling**: when a new reference image is loaded, and on request, the front end finds the keys in it with no clicking. It scales the image so their pitch across and down matches the design's pitch, each separately, and turns it so their rows are level, keeping its centre where it is. If a key at least 4 keys long but clearly shorter than the rows, with unbroken top and bottom edges (the space bar), is nearer the top of the keys than the bottom, the image is upside down and is turned the right way up too; a keyboard without one is left the way up it is. It is one undo step. If it finds no clear rows of keys, or what it finds isn't the shape of the design's keys, it leaves the image as it is and says so. It doesn't correct perspective, so the photo should be taken from straight above, standing back with the camera zoomed in, and it should show at least 6 keys across and 3 rows. Loading the missing image of a design that already has settings for it doesn't scale it (GUI-028). The New design dialog can take a reference image too, with tick boxes for scaling and cropping it, both ticked to start with.
- **GUI-033** [Decided] **Cropping to the keys**: on request, or when a new design starts with a reference image and its tick box, the front end finds where the keys are, as for GUI-032, and crops the image to them, leaving a key's pitch round them. Wide keys at the ends of the rows, which don't repeat like the rest, and the space bar count as keys. The crop is stored as how many of the image's own pixels are cut off each side, along the image's own edges, so it moves, scales and turns with the image. A new picture starts uncropped. Removing the crop is one step.
- **GUI-035** [Decided] **Board outline to the reference image**: on request, the rectangular board outline becomes the box round the reference image as cropped (the whole image if it isn't), turned as it is on the board. The outline's corner stays at 0,0, so the image, keys and controller all move together by the same amount and keys stay over the image. It is one undo step. It sizes the design's starting rectangle, so it changes the board only if the board hasn't been made yet (KEY-016). A new design started with a scaled or cropped image does this automatically.
- **GUI-034** [Decided] The design is drawn at **75% opacity** over a new reference image, so the image shows through.

## Numbers in the UI

- **GUI-012** [Decided] The UI stores only whole nanometres (DIM-001) and converts typed text exactly (DIM-007). Floating-point numbers may be used for rendering and pointer positions, and are rounded before being stored.
- ~~**GUI-013** The engine's result is authoritative after a drag.~~ [Removed in v0.6]: the UI edits the design directly (GUI-001).

## Choosing a keycode

- **GUI-036** [Decided] A key's **keycode is chosen, not typed from memory**. Each layer's keycode box searches QMK's keycodes by plain name ("page down"), by legend in the design's layout ("£" finds `KC_3` in a UK design) or by QMK name, and lists the matches under it with their legends. Before anything is typed it lists the common ones by group. Beside it, **Press a key** takes the next key pressed on the computer's own keyboard, by its position, whatever the computer's layout. A modifier pressed on its own is taken when it is let go, so shortcuts such as Ctrl+Z still work, and Esc finishes. Anything else QMK accepts can still be **typed as it is**. In property mode the same box or button is ready for the next key clicked, so a whole keyboard can be done by clicking each key and pressing it. The list is generated from QMK's own keycode tables, with the design's layer keys and VintageMatrix's Shift Lock added. The design file is unchanged: it still holds QMK names.

## Extension points

**Add a GUI feature.** What it produces must be ordinary design data (GUI-001). If it needs a new field, add that to the contract first ([01-contract](01-contract.md#extension-points)).

**Change a [Decided] rule.** Write a [feature proposal](../features/README.md).
