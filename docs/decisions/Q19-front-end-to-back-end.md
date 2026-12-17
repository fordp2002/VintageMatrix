# Q19: How the front end starts the back end

| | |
|---|---|
| **Status** | Decided |
| **Affects** | [06-design-screen.md](../spec/06-design-screen.md), [07-api.md](../spec/07-api.md), [12-architecture.md](../spec/12-architecture.md) |
| **Decided** | 2026-12-06 |

## Context

The front end is a web page. **Update KiCad** and **Generate firmware** need the Python back end, and a page can't start a program.

## Known constraints

- Designing must work with no server running (GUI-002).
- Every output can also be run without the GUI (API-001).
- Other web pages must not be able to drive the back end.

## Options

1. A small local service, started by the user, that the page calls
2. No direct link: the user saves the design and runs `vmx`
3. A desktop program around the same page

These candidates are not exhaustive and are not recommendations.

## Decision

**Option 3.** The desktop program (GUI-002) is written in Python, so it calls the back end directly in the same process. The web version has no outputs (GUI-029).

Until the back end exists, the output buttons stay in place and do nothing.
