# 14 — KiCad integration

| | |
|---|---|
| **ID prefix** | `KICAD` |
| **Owner** | KiCad adapter (used by schematic and PCB generators) |
| **Depends on** | [08-schematic](08-schematic.md), [09-pcb](09-pcb.md), [11-provenance](11-provenance.md) |
| **Related questions** | [Q14](../decisions/Q14-kicad-api-schematic.md), [Q15](../decisions/Q15-tagging-untaggable-pcb-items.md), [Q16](../decisions/Q16-minimum-kicad-version.md), [Q20](../decisions/Q20-board-outline-owner.md) |

## How VintageMatrix talks to KiCad

- **KICAD-001** [Decided] VintageMatrix **never reads or writes KiCad file formats directly**. All interaction with KiCad goes through KiCad's own Python API. There is **one exception**: a project's lists of libraries (KICAD-021).
- **KICAD-002** [Decided] Why:
  1. KiCad's file formats change between releases. The Python API is expected to be more stable, so the project doesn't have to track format changes.
  2. The scripts are meant to be first-class for both humans and AI. Scripts that act the way a human would in the editor are much easier to read, review, and extend.
- **KICAD-003** [Decided] Scripts express KiCad work as **human-like steps** ("place footprint SW1 at (x, y)", "set its VintageMatrix field", "connect pad 1 to net ROW0"), not as bulk data transforms. Prefer clarity over cleverness: a reader should be able to follow a script as if watching someone use the editor.
- **KICAD-004** [Proposed] The API used is KiCad's **IPC API** through the official `kicad-python` binding. The older SWIG `pcbnew` bindings are deprecated by KiCad and are not used. `kicad-python` is an ordinary Python package, so VintageMatrix runs in its own Python and never needs the one KiCad was built with.
- **KICAD-005** [Proposed] All KiCad API calls go through one **KiCad adapter** module. Its functions are the human-like steps of KICAD-003. Generators call the adapter and never call `kicad-python` directly, so a KiCad API change is fixed in one place.

## Limits of the KiCad API

- **KICAD-006** [Decided] **The matrix goes into generated schematic sheets**, and the board is updated from the schematic with KiCad's own *Update PCB from Schematic*. KiCad 11's API can do this (KICAD-010, check 8), so the board-only route in [Q14](../decisions/Q14-kicad-api-schematic.md) is not built. No netlist file is produced.
- **KICAD-007** [Decided] **The target is KiCad 11. KiCad 10 and earlier are not supported**, and nothing is built to work around their limits ([Q16](../decisions/Q16-minimum-kicad-version.md)). Until KiCad 11 is released, work uses its nightly builds or release candidates.
- **KICAD-008** [Decided] **Running KiCad.** If the project is open in the user's KiCad, VintageMatrix works in that KiCad, and neither starts nor stops anything. Otherwise it starts KiCad without its window (`kicad-cli api-server`) and stops it afterwards, so KiCad output is headless too (PRIN-003). KiCad 11 must be installed. Either way the steps and the ownership rules are the same. The open KiCad is recognised by its project's folder and name, so another open project is never changed.
- **KICAD-015** [Proposed] In an open KiCad the **board** must be open, with the KiCad API turned on in KiCad's preferences. VintageMatrix opens the schematic from it if needed; KiCad offers no way to do the reverse. If the project is open but its board can't be reached, the update is refused with a message saying what to do, because two programs would be changing the same files.
- **KICAD-016** [Proposed] A design's KiCad project is `<name>-kicad/<name>.kicad_pro` beside the design file, where `<name>` is the design's file name without its extension. Each design has a folder of its own, so two designs never share a generated sheet. A script may give another path.
- **KICAD-017** [Decided] The **date in the title block** of the generated sheet and of the board is when the design was last saved (`modified`). Sheets that belong to the user, including the root sheet, are left alone. [Proposed] It is written in UTC, such as `2026-12-07 16:32 UTC`, so the same design always gives the same date. If the design doesn't say, the date is left alone. The rest of the title block is the user's.
- **KICAD-018** [Decided] A design with an `addressed` matrix (MAT-024) is refused with the error `MATRIX_TYPE_UNSUPPORTED`. It describes a keyboard that already has its own board and chips.
- **KICAD-019** [Proposed] After an update without errors in an open KiCad, the desktop program brings KiCad's **board window to the front**. Where that can't be done (so far it works on Linux only, with KiCad in English), the result says to switch to KiCad.
- **KICAD-020** [Decided] An update in an open KiCad **saves the schematic and board before and after** it. If it fails partway, both go back to the first save, so the user's work is kept and the update leaves nothing behind. KiCad can't make the changes one undo step (KICAD-010, check 11), so undo isn't the way back.
- **KICAD-021** [Decided] **Users don't install libraries.** Before it opens a project, Update KiCad puts the libraries our parts come from (marbastlib and our own) in the project's lists, `fp-lib-table` and `sym-lib-table`, by writing those two files itself. It is the only exception to KICAD-001, made because KiCad 11 defines an API command for this (`AddLibraryTableEntry`) but hasn't built it. Once KiCad has, VintageMatrix uses that instead and the exception ends. The user's own KiCad settings are never changed. Our rows are marked `Added by VintageMatrix` and only they are changed; the user's rows stay, and win if they have the same name. A list that can't be read is left alone and the update is refused. [Proposed] The lists hold paths on this computer, so on another one they are put right at the next update. KiCad reads them when it opens a project, so if it is already open, the first update asks the user to close and reopen it.
- **KICAD-009** [Proposed] When KiCad is not reachable, KiCad-dependent operations fail with a clear diagnostic (CON-013) and never fall back to writing files.
- **KICAD-010** [Decided] **Verify before building on it.** The KiCad behaviours the rules assume are tested against the real KiCad, in [`kicad/tests/`](../../kicad/README.md#tests). Results on KiCad 10.99.0-7253-g1849c92858 (the nightly of 2026-12-07), and for checks 10 to 12 on 10.99.0-f29c404733 (2026-12-14), where the others still pass:

| Check | What is assumed | Result |
|---|---|---|
| 1 to 4 | Board-only parts joined to the user's schematic by net name | Not needed (KICAD-006) |
| 5 | The tracks connected to a footprint can be ripped up (PCB-027, PCB-028) | **Passes**, but there is no single call: the adapter lists what is joined to a pad and deletes the tracks that end on it |
| 6 | Specctra DSN export and SES import (PCB-031) | **Passes.** Import deletes every unlocked track first |
| 7 | Drawing the starting outline on a new board (PCB-006) | **Passes** (`test_outline_on_a_new_board_only`). Reading lines, arcs, circles, polygons and rounded rectangles back (KEY-029) **passes** (`test_outline_read_back`) |
| 8 | Creating a sheet, placing symbols with custom fields, connecting them by label, and updating the board from them | **Passes** |
| 9 | Working without KiCad's window | **Passes** |
| 10 | Making the same changes in the KiCad the user has open, *Update PCB from Schematic* included (KICAD-008) | **Passes** once the board editor is open. With only the project manager open, the API reaches no documents and can't open any |
| 11 | Making the changes one step in KiCad's undo | **Fails.** Inside a commit, a symbol that was just placed can't be changed, and moved footprints can be duplicated. So the adapter doesn't use commits |
| 12 | Going back to the saved schematic and board in an open KiCad (KICAD-020) | **Passes** |

  If a check fails on a later KiCad, raise it against [Q14](../decisions/Q14-kicad-api-schematic.md) before working around it.

## Supported versions

- **KICAD-011** [Decided] The KiCad adapter keeps **one list of the API elements it uses**, each with the earliest KiCad version known to provide it. The supported minimum is the latest of those versions, and is stated in the table below.
- **KICAD-012** [Decided] A change that makes the adapter use a new API element MUST update that list, and MUST say in its PR (and in the spec changelog) if it raises the minimum version.
- **KICAD-013** [Proposed] On connecting, the adapter checks the running KiCad's version against the minimum, and where possible probes the API elements it needs. If they are not available, it fails with a diagnostic naming the missing element and the required version (KICAD-009), rather than failing partway through an update.
- **KICAD-014** [Proposed] Automated KiCad tests run against KiCad 11.

| Supported minimum | Determined by | Verified |
|---|---|---|
| **KiCad 11** | KICAD-007 | Nightlies of 2026-12-07 and 2026-12-14; to be repeated on the release |

## Extension points

**Add a KiCad operation.** Add a function to the KiCad adapter (KICAD-005), named and written as a human-like step (KICAD-003), with a test against a real KiCad instance where possible. If the API lacks what you need, raise it as a question rather than working around KICAD-001.
