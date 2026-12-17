# 0004: Shift Lock for PCs and for BBC systems

| | |
|---|---|
| **Status** | Accepted 2026-12-08. Built, with rule 1 as part of [proposal 0005](0005-ps2-output.md) |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 03-matrix, 10-firmware |

## Summary

Gives the Shift Lock key (`VM_SHIFT_LOCK`, [proposal 0003](0003-shift-lock.md)) two ways of working: one for PCs, and one for FPGA systems and emulators that have a Shift Lock of their own. The keyboard picks the second by itself on PS/2. **Ctrl+Shift Lock** swaps them at any time. It also adds a Scroll Lock light, which is the BBC Micro's cassette motor light.

## Motivation

A PC has no Shift Lock, so the keyboard has to do the locking. A BBC Micro does its own locking, and so do the systems that imitate it: they need to see the key itself, and they decide when its light is on.

BeebFpga already works that way over PS/2. It takes the left Alt as Shift Lock, and sends back all three of the BBC's lights:

| BBC Micro light | Sent as |
|---|---|
| Caps Lock | Caps Lock |
| Shift Lock | Num Lock |
| Cassette motor | Scroll Lock |

b-em also takes Alt as Shift Lock. This proposal follows BeebFpga, so it works with a system that exists.

## Design

### The two modes

| | PC mode | BBC mode |
|---|---|---|
| Shift Lock key | Latches the right Shift, as now | Is the left Alt, down for as long as the key is |
| Shift Lock light | On while the right Shift is down, as now | On when the computer turns on Num Lock's light |

Everything else on the keyboard is the same in both.

BBC mode never latches Alt. If it did, f4 would be Alt+F4, which closes programs.

### Which mode it is in

1. **On PS/2, it starts in BBC mode.**
2. **On USB, it starts in the mode it was last in on USB.** A new keyboard is in PC mode, which works with every program and emulator.
3. **Ctrl+Shift Lock swaps modes**, and releases the latch if it was on. On PS/2 the swap lasts until the keyboard is unplugged, so it always starts the same way.

The keyboard can't do better than this by itself. An old PC and an FPGA system start a PS/2 keyboard in much the same way, and over USB an emulator and a word processor are the same computer. Someone using PS/2 with an old PC, or USB with a system that takes Alt, presses Ctrl+Shift Lock.

Rule 1 needs PS/2 output, which doesn't exist yet. Rules 2 and 3 can be built now.

### Scroll Lock light

`SCROLL_LOCK` in `controller.pins` is a light that the computer controls, in either mode. Like the others it is optional, lit when the pin is low, and a reserved name. On a BBC Micro keyboard it is LED 3, connector pin 13.

### What to expect

- In BBC mode on a PC, the Shift Lock light shows the PC's Num Lock, which is often on. An emulator can only change that if the operating system lets it, and a web page can't.
- jsbeeb's default layout doesn't take Alt as Shift Lock today, so PC mode is the one to use with it.
- The computer sees Ctrl pressed and released during a swap, but nothing else.

### Left out

- **Choosing with the start-up option switches.** They are inside the case, and not fitted to every keyboard.
- **A different key map for each mode**, such as typing what is printed on every key on a PC. Layers could do that, and it can be proposed separately.
- **A setting for which key or light BBC mode uses.** If a standard is agreed for BBC systems and it differs, this changes to match it.

## Spec changes

| Requirement | Change |
|---|---|
| `FW-026` (modified, Decided) | `VM_SHIFT_LOCK` latches the right Shift → it does that in PC mode, and is the left Alt in BBC mode |
| `FW-027` (modified, Decided) | The light follows the right Shift → it does that in PC mode, and follows the computer's Num Lock light in BBC mode |
| `FW-028` (new) | The three rules for which mode it is in |
| `FW-029` (new) | `SCROLL_LOCK` in `controller.pins` is the Scroll Lock light |
| `MAT-024` (modified) | `SCROLL_LOCK` joins the reserved names |

## Schema changes

None to the structure. The description of `controller.pins` mentions `SCROLL_LOCK`.

## Affected modules

| Module | Change |
|---|---|
| `core/` | The new light's name and pin checks |
| `firmware/` | `shift_lock.c` gets the modes, kept in QMK's saved settings. The light uses QMK's `indicators.scroll_lock` |
| `frontend/` | The new light in the pin table, and the same checks |
| `frontend/examples/bbc-micro.json` | Uses the new light |

QMK isn't changed. A trial build of the BBC Micro design with both modes and the light worked, and was 146 bytes bigger. There is no new dependency between modules (ARCH-001).

## Compatibility

Designs load as before, and a Shift Lock key still latches until Ctrl is pressed with it. A row or column called `SCROLL_LOCK` becomes an error. `version` stays 1.

## Open questions touched

None. Rule 1 waits for PS/2 output (FW-007).

## Test plan

- **Behaviour:** the test of `shift_lock.c` from proposal 0003 is extended. It covers both modes, the light in each, swapping while latched, letting go of the keys in either order, and the mode being remembered (FW-026 to FW-028).
- **Checks:** a repeated pin and the reserved name are reported, the same way in the editor and in `core/` (MAT-024, FW-029, TEST-009).
- **Firmware:** the BBC Micro design builds for a Pro Micro, and designs without a Shift Lock give the same files as before (FW-001).
- **By hand:** on the real keyboard over USB, in a text editor, jsbeeb and b-em. Once there is PS/2 output, with BeebFpga and with a PC.

## Reversibility

Easy. The design file gains one optional pin name. What people would notice is the key combination and the starting modes, so those are best settled before many keyboards use them.
