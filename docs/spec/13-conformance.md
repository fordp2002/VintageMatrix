# 13 — Conformance and testing

| | |
|---|---|
| **ID prefix** | `TEST` |
| **Owner** | All modules |
| **Depends on** | All |
| **Related questions** | [Q05](../decisions/Q05-provenance-contents.md) |

## Traceability

- **TEST-001** [Proposed] Every test states the requirement IDs it covers (in its name, docstring, or a `Covers:` comment). A requirement with no covering test is reported as uncovered.
- **TEST-002** [Proposed] Test fixtures are design files under each module's `tests/fixtures/`. Fixtures shared across modules live in `tests/fixtures/` at the root.

## Required conformance suites

An implementation conforms when it passes:

- **TEST-003** **Round-trip**: load → save of any valid design, including unknown and `x-` fields, gives semantically identical JSON with member order preserved (CON-005, CON-006).
- **TEST-004** **Precision**: imperial and metric lengths convert to whole nanometres exactly and survive load/save/move, including accumulated 0.1 in steps over long runs (DIM-001 to DIM-011).
- **TEST-005** **Mixed units**: every length field accepts `in`, `mm`, `mil`, and keys (DIM-006, DIM-008).
- **TEST-006** **Ownership**: regenerating a schematic containing user-authored sheets leaves those sheets byte-identical (SCH-003, SCH-005).
- **TEST-007** **Headless parity**: every check and output can be run without the GUI (API-001).
- **TEST-008** **Determinism**: generating twice from one design gives identical output (PROV-007).
- **TEST-009** [Proposed] **Matching checks**: where the front end and back end both implement a design check, both are tested against the same fixtures and give the same results (PRIN-004).

## Extension points

**Adding any requirement** means adding at least one test that covers it, or noting in the PR why it cannot be tested automatically.
