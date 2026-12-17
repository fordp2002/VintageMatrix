# Q21: Which switch footprints to use

| | |
|---|---|
| **Status** | Decided |
| **Affects** | [04-keys.md](../spec/04-keys.md), [09-pcb.md](../spec/09-pcb.md) |
| **Decided** | 2026-12-07 |

## Context

Every switch footprint must have its origin at the stem centre, with no offsets (KEY-009). The plan was to start with KiCad's own `Button_Switch_Keyboard` library, but the origin of its Cherry MX footprints is **pin 1**. The stem is 2.54 mm to the left of it and 5.08 mm below. The library also has no Kailh Choc footprints.

## Known constraints

- KEY-009, PCB-026: footprints are placed by their origin, which is the stem centre.
- UP-001: footprints are not copied into this repository.
- The footprints must suit `mx`, `alps` and `choc`, in every keycap size that needs a stabiliser.

## Options

1. **Use a library with stem-centred footprints**, which the user installs through KiCad's Plugin and Content Manager. marbastlib is the first to check.
2. **Allow an offset for each footprint**, so that KiCad's own library works. This reverses KEY-009.
3. **Generate footprints** in the user's project. This is more to build and maintain.

## Discussion

Option 1 is recommended, because it keeps KEY-009's one simple rule. marbastlib 2026.03.22 was checked on 2026-12-07:

- Every MX and Choc switch footprint has its stem hole at the origin, and the Alps ones are centred on the switch.
- All use pads `1` and `2` (PCB-036).
- Stabilisers are separate footprints with the same origin, so they can be placed as per-key modules (KEY-002).
- It has no Alps stabilisers, and only 2u and 6.25u ones for Choc.
- It is made for KiCad 10, and its licence is CERN-OHL-P-2.0.

## Decision

**Option 1: stem-centred footprints, from marbastlib** (PCB-047). `kicad/setup.sh` downloads it, so nothing is copied into this repository (UP-001). Until 2026-12-16 the user installed it through KiCad's Plugin and Content Manager (KICAD-021).
