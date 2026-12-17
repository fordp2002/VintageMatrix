# 09 — PCB generator (KiCad)

| | |
|---|---|
| **ID prefix** | `PCB` |
| **Owner** | PCB generator |
| **Depends on** | [02-dimensions](02-dimensions.md), [03-matrix](03-matrix.md), [04-keys](04-keys.md), [11-provenance](11-provenance.md), [14-kicad](14-kicad.md) |
| **Related questions** | [Q09](../decisions/Q09-autoplacement-routing.md) (routing and diodes decided), [Q07](../decisions/Q07-rotation-z.md), [Q17](../decisions/Q17-connecting-other-pins.md), [Q16](../decisions/Q16-minimum-kicad-version.md), [Q14](../decisions/Q14-kicad-api-schematic.md), [Q15](../decisions/Q15-tagging-untaggable-pcb-items.md), [Q20](../decisions/Q20-board-outline-owner.md) (decided: the PCB wins) |

All PCB reads and writes go through KiCad's Python API ([14-kicad](14-kicad.md)), never by editing the board file directly.

## Placement

- **PCB-001** [Decided] Switch footprints are placed at each key's stem centre (KEY-001), in nanometres (DIM-010).
- **PCB-047** [Decided] Switch footprints come from **marbastlib**, which `kicad/setup.sh` downloads at a fixed version and each project is given (KICAD-021, [Q21](../decisions/Q21-switch-footprints.md)). If it is missing, the update is refused with a message saying what to do.
- **PCB-051** [Decided] **Everything VintageMatrix puts on a board has an accurate 3D model** in KiCad: switches, keycaps, stabilisers, diodes, controllers and the PS/2 socket.
  - MX and Choc switches, MX stabilisers, the Pico and diodes use **real models**, from kiswitch and KiCad. `kicad/setup.sh` downloads them at fixed versions, listed in `kicad/models.sha256`. If any a design needs is missing, the update is refused with a message saying what to do.
  - The Pro Micro, Elite-C, PS/2 socket and keycaps are **drawn by VintageMatrix**, from the makers' drawings and published sizes. Nobody publishes where the Elite-C's parts are, so only its outline, height and USB socket are right.
  - Keycaps are **DSA**, whose rows are all the same shape, because a design doesn't record which row a key's cap is for. They are sized by the design's pitch (DIM-012).
  - The Alps switch, Choc stabilisers and Choc keycaps are **approximate**, as is how high a keycap sits on an Alps switch, until someone finds a model or measures real ones.
  - A diode whose footprint the user typed in (MAT-017) has a real model if it is a SOD-123, SOD-323, SMA, or a DO-35 or DO-41 lying flat. Any other keeps its library's.
  - They are STEP files, so they also appear in KiCad's STEP export. They go in the project's `vintagematrix.3dshapes` folder, so the project can be moved or shared, and are replaced on every update (PROV-001). Row angle, homing marks and legends are not shown (KEY-021).
- **PCB-002** [Decided] Per-key modules are placed relative to the stem centre (KEY-002).
- **PCB-003** [Decided] Connectivity of managed elements comes from the matrix (MAT-001). The PCB generator does not infer connectivity, and no netlist file is involved (PCB-016).
- **PCB-004** [Open, deferred] Automatic placement of parts other than switches, diodes, and canvas-placed controllers (e.g. connectors). Routing is decided: optional Freerouting (PCB-029). See [Q09](../decisions/Q09-autoplacement-routing.md).

- **PCB-006** [Decided] On a **new** board, the outline is drawn from the design's rectangle (KEY-007). After that VintageMatrix never draws, changes or removes anything on the board-edge layer: the PCB's outline wins (KEY-016, [Q20](../decisions/Q20-board-outline-owner.md)).
- ~~**PCB-041** The outline is locked in KiCad.~~ [Removed in 0.6]: the outline is the user's once drawn (PCB-006).
- ~~**PCB-042** The outline is delivered inside a tagged footprint.~~ [Removed in 0.5]: the outline is recognised as ours by PCB-044 instead.
- **PCB-044** [Decided] The starting outline is drawn as one rectangle on the board-edge layer, neither locked nor marked: it is the user's from then on, to change, replace or add cut-outs to in KiCad.
- ~~**PCB-043** Changing the outline rips up no tracks.~~ [Removed in 0.6]: the design no longer changes the board's outline (PCB-006).
- **PCB-019** [Decided] The PCB never requires a controller, and a `controller` section never requires the controller to be on the PCB (FW-012, PRIN-009). With a module off-board or no controller at all, the matrix nets join the user's schematic, e.g. at a connector, by name as usual (PCB-016).

## Controllers on the PCB

- **PCB-020** [Decided] A controller placed on the canvas (GUI-014) is placed on the board by the generator as a tagged element (PCB-007), with tag `controller:<module>/module`, and is reconciled like any other (PCB-009). Its footprint comes from the module definition (FW-014) or, for a discrete MCU, from the controller section.
- **PCB-050** [Proposed] The Pico's symbol and footprint come from KiCad's own libraries, and the Pro Micro's and Elite-C's from marbastlib. Their origins are at the centre. A row or column is connected to the symbol pin whose name matches the QMK pin (`GP26` is `GPIO26_ADC0`), so VintageMatrix holds no pinout (FW-002). A discrete MCU has no footprint in the design yet, so it is reported as a warning and not placed.
- **PCB-021** [Proposed] A controller is on the canvas when the `controller` section has `x` and `y`. It may also have `rot` (KEY-003).
- **PCB-026** [Decided] **Everything is placed by its footprint origin.** A position in the design is where the KiCad footprint's origin goes. For switches, the origin is the stem centre (KEY-009).
- **PCB-052** [Proposed] On a new board, the design is put **in the middle of the paper**, and the paper is the smallest from A4 to A0 that leaves room for the title block. The place of the design's origin is decided once and kept in the project's `VINTAGEMATRIX_ORIGIN` text variable, so later changes of size never move the parts. On a board that already exists, the paper is left as it is.
- **PCB-022** [Decided] **The generator only connects pins it knows about.** Today that is every pad of its own switches and diodes, the matrix row/column pins of a controller (MAT-006, FW-015), and, when there is a PS/2 socket (PCB-056), the controller's PS/2 pins, its VCC and one of its GND pins. It assigns no net to any other pin. More pin types may be supported in future ([Q17](../decisions/Q17-connecting-other-pins.md)).
- **PCB-023** [Decided] On a tagged controller, the generator owns the footprint, position, orientation, and the nets of the pins it knows about. Nets on its other pads are **not** reverted (an exception to PCB-010); their handling is [Q17](../decisions/Q17-connecting-other-pins.md). *Update PCB from Schematic* clears them, so the generator puts them back afterwards; if the user runs it themselves, they are lost until Q17 is decided.
- **PCB-056** [Decided] A design with a placed PS/2 socket (FW-043) gets a **CUI MD-60SM** right-angle socket, tagged `interface:ps2/socket`, and a **1N5817** Schottky diode, tagged `interface:ps2/diode`, already connected ([proposal 0009](../features/0009-ps2-socket.md)). Socket pin 1 goes to `PS2_DATA`, 3 to `GND`, 5 to `PS2_CLOCK`, and 4 through the diode to the controller's VCC, net `+5V`, with the stripe towards VCC. Pins 2 and 6 are unused. The diode stops a keyboard powered over USB from feeding 5V back into the computer's PS/2 port. [Proposed] The net between pin 4 and the diode is `PS2_5V`. The socket's metal shell, pads `SH`, isn't connected. The socket's position, and its footprint's origin, is the middle of its opening, which belongs on the edge of the board. With no rotation it faces the back of the board. The diode is always beside the socket, on the side of pin 4, and turns with it. Only the lowest-numbered GND pin is used: they are joined on the module, and its symbol fails KiCad's electrical check if they are joined again. The socket's footprint is in our own KiCad library, `VintageMatrix`, because KiCad has none.

## Diodes

- **PCB-034** [Decided] The generator **places and connects** every diode the design's scheme requires (MAT-005), as tagged elements: `key:<id>/diode`, `row:<net name>/diode`, or `col:<net name>/diode`.
- **PCB-035** [Decided] **Key diodes:** each key's switch and diode are wired in series between the key's row net and column net, with the diode oriented by `direction` (MAT-015). A key with Key diode set to No (KEY-018) has its switch wired directly between row and column.
- **PCB-048** [Decided] Key diodes are **surface mount, on the back** of the board.
- **PCB-049** [Proposed] The default `diode.offset` is 4 mm right and 4 mm down from the stem centre, which is clear of the holes and pads of the MX, Alps and Choc switches (PCB-047).
- **PCB-036** [Proposed] **Pad conventions**, insisted on as for KEY-009: switch footprints have pads `1` and `2`; diode footprints have pad `1` = cathode and pad `2` = anode, as in KiCad's standard libraries. Footprints that don't follow these conventions are not supported.
- **PCB-037** [Proposed] The net between a key's switch and its diode has no label, so KiCad names it, such as `Net-(D1-A)`. It is recognised by the parts it joins, not by its name.
- **PCB-038** [Decided] **Row/column diodes:** one diode per row (or column) line, in series between the matrix line and the controller pin or connector side, oriented by `direction`.
- **PCB-039** [Proposed] With row/column diodes, the controller/connector side keeps the shared net name (MAT-011), so the contract with the user's schematic is unchanged. The matrix side is named `VM_<name>`.
- **PCB-040** [Proposed] Row/column diodes are placed by the user on the canvas (GUI-017), and their position is stored in the design; the field is added when this is built. A row/column diode with no position is reported as a warning and is not placed.

## Completeness

- **PCB-024** [Decided] Keys, a controller, and the matrix rows/columns are sometimes enough for a complete design (e.g. a module that carries its own USB connector), but often they are not. Everything else comes from the user, e.g. through their schematic joined by net name (PCB-016). VintageMatrix never claims a board is complete.
- **PCB-025** [Proposed] After an update the generator reports, as information, which pins of a placed controller it left unconnected, so the user can see what remains to be done.

## Ownership: tagged elements

The board file is shared: it holds both elements VintageMatrix manages and the user's own work.

- **PCB-007** [Decided] Every footprint the generator adds carries a custom **VintageMatrix field** holding a reference to the design object it comes from. The tag is simply how the generator recognises its own footprints for PCB-005.
- **PCB-005** [Decided] **The generator only edits things that are its own.** It never adds to, modifies, or removes anything else on the board. Its own things are its tagged footprints (PCB-007). It also draws the starting outline on a new board (PCB-006) and sets the date in the title block (KICAD-017).
- **PCB-008** [Proposed] The field is named `VintageMatrix` and hidden on all layers. Its value is `<kind>:<id>/<role>`, built from stable design IDs (CON-010), e.g. `key:k_a/switch`, `key:k_a/diode`, `key:k_a/stab`. Each value is unique on the board.
- **PCB-011** [Decided] The generator creates only its own things (PCB-005). Apart from managing them, its only action on the board is ripping up tracks connected to its parts (PCB-027, PCB-028). The starting outline isn't its own once drawn (PCB-044), so it needs no mark.

## Updating the PCB

- **PCB-009** [Decided] An update **reconciles** the board with the design:
  - an element the design requires but the board lacks is **added**, even if the user deleted it (e.g. a deleted key's switch reappears);
  - a tagged element whose design object no longer exists is **removed**;
  - a tagged element that differs from what the design requires is **updated**.
- **PCB-010** [Decided] Changes the user makes in KiCad to tagged elements (e.g. moving a switch) are overwritten on the next update. To change a managed element, the user changes the design, through the UI or by editing the design file. These are the same thing, since the UI edits the design file (GUI-001). Every restore is reported so the user can see what was reverted.
- **PCB-027** [Decided] **The user's tracks are removed only when a part has to move.** When an update moves a tagged footprint (because the design changed, or to revert a user move, PCB-010), the tracks connected to it are ripped up using KiCad's own API call for this. No other routing is touched.
- **PCB-028** [Decided] When something other than position changes (e.g. a pad's net), only the connections affected are ripped up.
- **PCB-045** [Decided] Every footprint the generator places is **locked** in KiCad, to show the user it is managed from the design.
- **PCB-012** [Decided] The board file is user-owned: it lives in the user's KiCad project, is versioned by the user, and is not a disposable artifact. Disposability (PROV-001) applies to the tagged elements, not the file (PROV-008).
- **PCB-013** [Proposed] An update is a single API operation (`generate pcb`). It reports every added, updated, removed, and restored element, and every ripped-up connection, as diagnostics (CON-013), keyed by the tag value.
- **PCB-014** [Proposed] Two tagged elements with the same tag value is a **warning** (e.g. the user duplicated a switch). The generator keeps one, reconciles it, and removes the duplicate. If the user copies a generated *symbol* to their own sheet, the copy and its footprint are theirs, whatever the tag says (PCB-005).

## Joining the user's schematic

The matrix is drawn in generated schematic sheets (KICAD-006) and reaches the board through KiCad's own *Update PCB from Schematic*.

- ~~**PCB-015** Matrix footprints are marked **Not in schematic**.~~ [Removed in v0.6]: they are in the schematic (KICAD-006).
- **PCB-016** [Decided] Rows and columns join the user's schematic **by net name**, using the names from the matrix (MAT-011) as global labels. No netlist file is produced or imported.
- ~~**PCB-017** Check that every row/column net already exists on the board.~~ [Removed in v0.6]: KiCad's own ERC covers this once the matrix is in the schematic.
- ~~**PCB-018** PCB-015 to PCB-017 are replaced when schematic generation arrives.~~ [Removed in v0.6]: done.
- **PCB-046** [Proposed] *Update PCB from Schematic* covers the whole board, so it also brings across changes the user has made to their own schematic, just as when they run it themselves. VintageMatrix never uses its options to delete extra footprints or override locks, because those would change the user's parts (PCB-005). It removes its own tagged footprints itself.

## Autorouting (optional)

- **PCB-029** [Decided] The PCB can be routed automatically by calling **Freerouting** ([freerouting.app](https://www.freerouting.app/)). Autorouting is **optional**: everything else in VintageMatrix works without it. If Freerouting isn't available, the route operation fails with a clear diagnostic and changes nothing (ARCH-006).
- **PCB-030** [Decided] Autorouting runs only when the user (or a script) asks for it: through `route` (API-008), or by ticking **Autoroute on update**, which routes as part of Update KiCad and shows progress. The tick box is saved in the design and is **off by default**.
- **PCB-031** [Proposed] The board goes to Freerouting as a Specctra DSN file exported by KiCad, and the result comes back as a Specctra SES file imported by KiCad, both through the KiCad API (KICAD-001, KICAD-010). VintageMatrix passes these files along, and adds only the rule in PCB-055 to the DSN file.
- **PCB-032** [Proposed] Autorouted tracks are treated as **the user's tracks**: they are not tagged or reconciled, and are ripped up only under PCB-027 and PCB-028. This keeps tracks out of [Q15](../decisions/Q15-tagging-untaggable-pcb-items.md).
- **PCB-033** [Proposed] Freerouting runs **on the user's own computer**, with its usage reports turned off. The public service isn't used, because it would upload the board to a third party.
- **PCB-053** [Proposed] Autorouting **only adds** tracks and vias. Those already on the board are the user's (PCB-032), so they stay exactly as they are, and the router works around them. To route a board afresh, the user deletes its tracks in KiCad first. If some connections can't be made, the rest are kept and a warning says how many are left. If routing fails during Update KiCad, the rest of the update is kept.
- **PCB-054** [Proposed] The router is asked for **0.005 mm more clearance** than each net class has. KiCad exports curved pads as polygons that cut slightly inside the curve, so keeping exactly to the clearance would fail KiCad's own checks. The project's net classes don't change.
- **PCB-055** [Proposed] The router keeps tracks and vias as far from **slots and cut-outs** as from the edge of the board: the project's copper to edge clearance. KiCad exports them as keep-out areas, so the same distance applies to every keep-out area.

## Extension points

**Add a switch footprint mapping.** Map a `switch` value (KEY-005) to a KiCad footprint library reference. Reference footprints from upstream or standard KiCad libraries; do not copy footprint files in (UP-001). The footprint's origin must be the stem centre (KEY-009).

**Add a managed element type** (e.g. a per-key LED). Give it a `<role>` for PCB-008 and make sure it can carry the VintageMatrix field (PCB-011). It is then reconciled by PCB-009 like any other tagged element.
