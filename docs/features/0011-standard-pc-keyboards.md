# 0011: Standard PC keyboards

| | |
|---|---|
| **Status** | Deferred. Open for anyone to take on |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 04-keys, 06-design-screen |

## Summary

Two additions that suit standard PC keyboards more than vintage ones: complete PC layouts as presets, and an ISO Enter drawn in its real shape on the design screen.

## Motivation

VintageMatrix is for nonstandard input devices, and PC keyboards are already well served by other tools. A PC keyboard can be designed today, from the existing sections and the parts bin, so this only saves time. It is written down so that somebody who wants it can build it without starting from nothing.

## Design

### Complete layouts

Each is a new entry in the preset list in `frontend/js/presets.js`, built from the sections already there. A preset places ordinary keys, so the design file doesn't change.

| Preset | Made of |
|---|---|
| 60% | The QWERTY section with its edge keys, and a full bottom row |
| Tenkeyless | The same, with the function row, editing block and cursor keys |
| Full size | The same, with the numeric keypad |

- **The bottom row** is new: seven 1.25u modifiers round the 6.25u space bar, 15 keys wide in all. JIS and ABNT2 keyboards have other bottom rows, which need looking up.
- **The function row** is new too: Esc, then F1 to F12 in fours, with the usual gaps, and Print Screen, Scroll Lock and Pause.
- **The shape** (ANSI, ISO, JIS or ABNT2) follows the design's layout, as it does for the QWERTY section (KEY-027).

### ISO Enter

It is drawn as a rectangle, 1.25 wide and 2 high. The real key is 1.5 wide in its upper half, reaching a quarter of a key further left. The 3D keycap already has this shape (`CAPS` in `kicad/models.py`), so this is only about the design screen:

- **Drawing:** the canvas and the preset preview draw the L shape.
- **Spacing:** touch placement and the overlap check use both halves, so that a key beside the upper half isn't placed under it. They use one rectangle for each key now.

The stem centre doesn't move, and the `iso-enter` keycap keeps its name.

## Spec changes

| Requirement | Change |
|---|---|
| Next free `KEY` number (new) | A keycap's shape can be more than one rectangle, and spacing uses all of it |
| Next free `GUI` number (new) | The complete layouts in the preset list |

## Schema changes

None.

## Affected modules

`frontend/` only. No module gains a dependency on another (ARCH-001).

## Compatibility

Existing designs load and generate the same output. One with a key too close to the upper half of an ISO Enter would get a new spacing warning.

## Open questions touched

None.

## Test plan

- Each preset has the right number of keys, with none overlapping, in every shape.
- A key dragged against the upper and lower halves of an ISO Enter stops at the edge of each, at every rotation.

## Reversibility

Easy. Nothing is stored in the design file.
