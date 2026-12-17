# 02 — Dimension values

| | |
|---|---|
| **ID prefix** | `DIM` |
| **Owner** | Shared dimension library |
| **Depends on** | — |
| **Related questions** | — |

Every module uses dimension values, so this file is short and strict.

## Representation

- **DIM-001** [Decided] A physical length is stored as a **whole number of nanometres**, as a JSON integer: 0.75 in is `19050000`.
- **DIM-002** [Decided] Lengths MUST NOT be stored with a fractional part or an exponent, or in any other unit. One inch is exactly 25 400 000 nm and one millimetre exactly 1 000 000 nm, so both systems are held exactly, far inside the range where a JSON number is exact (2^53).
- ~~**DIM-003** The pattern for decimal text values.~~ [Removed in v0.6]: lengths are integers (DIM-001).
- ~~**DIM-004** No rational values.~~ [Removed in v0.6]: lengths are integers (DIM-001).
- ~~**DIM-005** Readers don't rewrite `value`.~~ [Removed in v0.6]: lengths are integers (DIM-001).

## Units

- **DIM-006** [Decided] Lengths can be typed and shown in these units:

| Unit | Meaning | Exact definition |
|---|---|---|
| `mm` | millimetre | 1 000 000 nm |
| `in` | inch | 25 400 000 nm |
| `mil` | thousandth of an inch | 25 400 nm |
| `k` (also `u`, `keys`) | key pitch | `pitch.x` across, `pitch.y` down (DIM-012) |

- **DIM-008** [Decided] **Units can be mixed freely on entry**: any length field accepts any unit. The file doesn't record which unit was typed. Neither imperial nor metric is the default system.

## Arithmetic and conversion

- **DIM-007** [Decided] Typed text is converted to nanometres with exact arithmetic, never through binary floating point. A result that isn't a whole number of nanometres (a fraction of a pitch, for example) is rounded once, to the nearest, when it is stored.
- ~~**DIM-009** An operation keeps the value's unit.~~ [Removed in v0.6]: there is only one stored unit (DIM-001).
- **DIM-010** [Decided] The nanometre is also KiCad's internal unit, so lengths reach KiCad unchanged.
- **DIM-011** [Proposed] An output with a coarser resolution rounds at export, using round-half-even. Rounding never feeds back into the stored design.

## Key pitch

- **DIM-012** [Decided] `pitch` holds the spacing of 1u keys, `x` across and `y` down, which can differ. The design's key type sets it, and it can be edited. Keycap sizes are multiples of it. Lengths typed in keys become nanometres on entry, so changing the pitch later doesn't move keys. If absent, it is the standard pitch of the design's key type.

## Implementation

- **DIM-013** [Proposed] Each language has one dimension library (`frontend/js/units.js` for the front end), and all code in that language uses it rather than parsing lengths itself.

## Extension points

**Add a unit.** It needs an exact definition in nanometres. Add a row to DIM-006 and conversion tests. The file format doesn't change.
