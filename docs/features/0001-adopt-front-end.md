# 0001: Adopt the plain JavaScript front end, in a Python desktop program

| | |
|---|---|
| **Status** | Accepted (direction agreed 2026-12-06; wording to be reviewed in the PR) |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 00-overview, 01-contract, 02-dimensions, 04-keys, 06-design-screen, 07-api, 09-pcb, 12-architecture, 13-conformance |

## Summary

Bring the working front end (version 0.17, written after spec v0.5) into this repo as `frontend/`, show it in a desktop program written in Python (`desktop/`), and settle the places where it and the spec disagree. The spec follows the front end on lengths, selection, snapping, legends and application structure. The front end follows the spec on unknown fields, the reference image and autorouting.

## Motivation

The front end already does the design job: keys, matrix, presets, 588 national layouts and tracing over a reference image. Using it showed that several v0.5 rules made vintage layouts harder to enter, and that the planned three-language application was more than the job needs (PRIN-010).

## Design

| Topic | v0.5 | Now | Why |
|---|---|---|---|
| Lengths | Decimal text plus unit | Whole nanometres | One integer per length, exact for inches and millimetres, and the same unit KiCad uses. |
| Structure | TypeScript in Tauri, with a Python engine doing every calculation | A desktop program in Python (pywebview) showing a plain HTML/JS front end; the web version is secondary | The front end exists and works, and one language covers the program and the outputs. Whole nanometres remove the reason to keep arithmetic out of JavaScript. |
| Headless use | Every GUI action has an API operation | The design file is the interface; checks and outputs run headlessly | Anything the editor can produce can also be written as JSON. |
| Selection | One object | Several, by Shift+click or box | Sections of a keyboard are moved as a unit. |
| Snapping | Always on the grid | On the grid, against a neighbouring key, or free with Alt | Keys of mixed widths have to touch, which a grid can't always give. |
| Legends | From the keycode only | From the keycode and the design's national layout | `KC_3` is `£` on a UK keyboard and `#` on a US one. |
| Autoroute | A separate request | A tick box on Update KiCad, **off by default** | Ticking it is the request. It's off by default because it can upload the board (PCB-033). |
| Reference image | A path, not embedded | A file name, looked for beside the design file | Embedded images made design files large. |

### What is given up

- The file no longer records the unit a length was typed in, or its trailing zeros.
- A length typed in keys becomes nanometres straight away, so changing the key pitch later doesn't move keys.
- Values finer than 1 nm are rounded. KiCad can't hold them either.
- The design checks will exist twice, in JavaScript and in Python. Shared test designs have to keep the two in step (TEST-009).

## Spec changes

| Requirement | Change |
|---|---|
| `DIM-001`, `DIM-002`, `DIM-006` to `DIM-008`, `DIM-010` to `DIM-013` | Rewritten for whole nanometres |
| `DIM-003`, `DIM-004`, `DIM-005`, `DIM-009` | Removed |
| `PRIN-003`, `PRIN-007`, `API-001`, `API-005`, `API-009`, `ARCH-002`, `ARCH-005` | The design file is the interface; the new structure |
| `GUI-001`, `GUI-002`, `GUI-004`, `GUI-006` to `GUI-008`, `GUI-010` to `GUI-013` | Match the front end |
| `GUI-027` to `GUI-029` (new) | Touch placement; finding the reference image; the web version |
| `KICAD-004` | Runs in an ordinary Python |
| `KEY-015`, `KEY-025`, `KEY-026` | Whole nanometres; legends follow the layout |
| `KEY-027` (new) | `layout` |
| `PCB-001`, `PCB-010`, `PCB-030` | Wording; autoroute tick box |
| `TEST-004`, `TEST-005`, `TEST-007` | Match the above |
| `TEST-009` (new) | Shared check fixtures |

## Schema changes

None yet: `schema/` waits for [Q18](../decisions/Q18-file-format-reconciliation.md).

## Affected modules

The front end depends on no other module (ARCH-001). The desktop program depends on the front end, and later on the back end.

## Compatibility

> **Superseded 2026-12-07:** there is no backwards compatibility before version 1.0 (CON-017), so support for embedded images has been removed.

Front end files from 0.17 and earlier still open. An image embedded in one stays embedded until the user has saved it as a separate file, so it can't be lost. A file with no autoroute setting now means off; a file that says on stays on. No design files in the v0.5 spec format are known to exist.

## Open questions touched

- [Q02](../decisions/Q02-app-stack.md) is amended.
- [Q18](../decisions/Q18-file-format-reconciliation.md) (new): the remaining file format differences. **Neither side has been changed for these.**
- [Q19](../decisions/Q19-front-end-to-back-end.md) (new, decided): the desktop program calls the back end directly.

## Test plan

`frontend/tests/smoke.js` covers CON-005, DIM-001, DIM-006, DIM-008, GUI-010, GUI-029 and PCB-030. `desktop/tests` covers GUI-002, GUI-010 and GUI-028 in a real window.

## Reversibility

Lengths are the hardest to undo, because every saved design depends on them. Converting nanometres to text plus a unit would be mechanical, but the units originally typed can't be recovered. The desktop program is small, and only `frontend/js/desktop.js` knows about it, so it could be replaced by another shell.
