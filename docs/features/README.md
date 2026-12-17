# Feature proposals

A feature proposal is a short design note written **before** coding, for changes that are too big or too consequential to go straight into a PR.

## Proposals

| # | Proposal | Status |
|---|---|---|
| [0001](0001-adopt-front-end.md) | Adopt the plain JavaScript front end, in a Python desktop program | Built |
| [0002](0002-addressed-matrix.md) | Keyboards that choose the key by number, such as the BBC Micro's | Built |
| [0003](0003-shift-lock.md) | Shift Lock | Built |
| [0004](0004-shift-lock-modes.md) | Shift Lock for PCs and for BBC systems | Built |
| [0005](0005-ps2-output.md) | PS/2 output | Built |
| [0006](0006-dev-dual-connection.md) | USB and PS/2 together, for development | Built, except the parts it lists |
| [0007](0007-emulator-mode.md) | Emulator mode | Deferred |
| [0008](0008-work-with-open-kicad.md) | Work with an open KiCad | Built |
| [0009](0009-ps2-socket.md) | A PS/2 socket on the board | Built. The footprint and circuit still have to be checked by hand |
| [0010](0010-hot-swap-sockets.md) | Hot-swap sockets | Draft, undecided |
| [0011](0011-standard-pc-keyboards.md) | Standard PC keyboards | Deferred. **Open for anyone to take on** |

A new proposal, or a change of status, changes this table too. *Deferred* means put off on purpose, not rejected.

## When you need one

Write a proposal if your change:

- adds a new top-level config section, a new module, or a new generator;
- adds a new host interface or matrix topology;
- changes or removes a `[Decided]` requirement;
- depends on an `[Open]` question ([../decisions/](../decisions/README.md)); or
- would be expensive to reverse (contract shape, unit handling, ownership rules, licensing).

You **don't** need one for changes that fit an existing *extension point* in the spec: a new collection/preset, a new per-key module type, a new switch footprint mapping, a new field with a default, a new semantic check, or a new API operation. Go straight to a PR with spec + schema + tests.

## How

1. Copy [TEMPLATE.md](TEMPLATE.md) to `NNNN-short-name.md`, using the next free number, and add it to the table above.
2. Open a PR containing only the proposal. Discussion happens there.
3. Once accepted, implement it in one or more PRs that reference the proposal number. The implementing PRs update the spec, so the proposal stays as the historical record.

## Tips for AI-assisted proposals

- Give your AI tool [`AGENTS.md`](../../AGENTS.md), [`docs/spec/README.md`](../spec/README.md), and the spec files the reading map points to. That is usually enough context.
- Ask it to list every requirement ID the proposal touches. Reviewers check this list first.
- Ask it to state what happens to existing designs (do they still load and validate?).
