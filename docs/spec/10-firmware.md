# 10 — Firmware generator (QMK) and interfaces

| | |
|---|---|
| **ID prefix** | `FW` |
| **Owner** | Firmware generator |
| **Depends on** | [01-contract](01-contract.md), [03-matrix](03-matrix.md), [04-keys](04-keys.md), [11-provenance](11-provenance.md) |
| **Related questions** | [Q09](../decisions/Q09-autoplacement-routing.md), [Q10](../decisions/Q10-qmk-board-selection.md) |

Licensing: the whole project is GPL-2.0-or-later, mirroring QMK (LIC-001).

## Firmware

- **FW-001** [Proposed] Output is a QMK keyboard definition (data-driven `keyboard.json` plus a keymap), generated from `matrix`, `keys`, `controller`, and `interfaces`. For an `addressed` matrix (MAT-024) it also has the scanning code, `matrix.c`, for a Shift Lock (FW-026, FW-027) `shift_lock.c`, and for PS/2 (FW-007) `ps2_output.c`. Any of these comes with `config.h` and `rules.mk`.
- **FW-002** [Decided] **Any QMK-supported microcontroller** can be targeted. The upstream RP2040 demo is a reference config, not a constraint. No pinout is hard-coded in VintageMatrix (MAT-006).
- **FW-003** [Decided] The controller is selected by QMK's `development_board` name when one exists, otherwise by QMK's `processor` and `bootloader` identifiers ([Q10](../decisions/Q10-qmk-board-selection.md)).
- **FW-004** [Proposed] Keycodes in the design are QMK keycode names, or one of our own (FW-026). The generator passes them through and does not translate them.
- **FW-020** [Proposed] Every row and column, or every signal of an `addressed` matrix (MAT-024), and both PS/2 lines if the design has PS/2 (FW-030), needs a controller pin before firmware can be generated (error `PIN_MISSING`).
- **FW-021** [Proposed] A design's firmware goes in the folder `<design>-firmware` beside the design file: `keyboard.json`, `keymaps/default/keymap.json`, and the built firmware, named after the design (`.uf2` for an RP2040). The built file is removed before a new build, so a failed build never leaves an old one behind.
- **FW-022** [Proposed] The firmware is built by QMK itself, on the user's computer. `firmware/setup.sh` gets QMK at one pinned release (UP-002).
- **FW-023** [Proposed] Keycodes and pin names are checked by QMK when it builds. A name QMK doesn't know is reported against the keys or the pin that use it (CON-013). Before that, VintageMatrix checks only that a keycode is a single one, with nothing in it but names, numbers and brackets, because it goes into C source.
- **FW-024** [Proposed] The USB vendor and product IDs are `0xFEED` and `0x0000`, which hobby QMK keyboards commonly use. They are not registered to anybody, so they aren't suitable for a product that is sold.
- **FW-025** [Decided] `CAPS_LOCK` in `controller.pins` is the pin of a Caps Lock light, lit when the pin is low. It is optional, and works with any type of matrix.
- **FW-026** [Decided] **Keycodes of our own** start with `VM_`, and exist only where QMK has no equivalent ([proposal 0003](../features/0003-shift-lock.md)). The only one is `VM_SHIFT_LOCK`. In **PC mode** it presses the right Shift if it is up and releases it if it is down, so the lock is on exactly when the right Shift is down. In **BBC mode**, for systems with a Shift Lock of their own, it is the left Alt, and never latches ([proposal 0004](../features/0004-shift-lock-modes.md)). It is used by itself, never inside another keycode. Any other `VM_` name is an **error**.
- **FW-027** [Decided] `SHIFT_LOCK` in `controller.pins` is the pin of a Shift Lock light, lit when the pin is low. In PC mode it is lit while the right Shift is down, and in BBC mode when the computer turns on Num Lock's light. It is optional, and works with any type of matrix.
- **FW-028** [Decided] On PS/2 the keyboard starts in BBC mode. On USB it starts in the mode it was last in on USB, and a new keyboard is in PC mode. **Ctrl+Shift Lock** swaps modes and releases the latch. On PS/2 a swap lasts until the keyboard is unplugged.
- **FW-029** [Decided] `SCROLL_LOCK` in `controller.pins` is the pin of a Scroll Lock light, lit when the pin is low, which the computer controls. It is optional, and works with any type of matrix. On a BBC Micro keyboard it is the cassette motor light.
- **FW-033** [Decided] `firmware.oldSwitches` (default `false`) is for old or worn switches, whose contacts flicker. A key is then pressed as soon as its switch closes, and released once the switch has been open for 30 ms. Otherwise QMK's own default is used. There is no setting for the time.
- **FW-010** [Decided] A design targets firmware when, and only when, it has a controller: `controller.kind` is `module` or `mcu`. A design without one (`none`, the default) is a keyboard without firmware (PRIN-009): the firmware generator does nothing and reports that, and no firmware-only validation (e.g. keycodes, pin counts) applies.

- **FW-017** [Decided] QMK's `diode_direction` is taken from `matrix.direction` (MAT-015) for every diode scheme, including `none`.
- **FW-018** [Decided] If any key has no keycode when firmware is generated, the user is **prompted before generation**, with the list of those keys. The API returns error `KEYCODES_MISSING` unless the call passes `allowMissingKeycodes: true`; the prompt is the user's answer to that error ([Q12](../decisions/Q12-unassigned-keycode.md)).
- **FW-019** [Proposed] Keys generated without a keycode become `KC_NO`.

## Controllers

- **FW-011** [Decided] Two kinds of controller are supported:
  - **module**: a ready-made board carrying the MCU (e.g. a Pro Micro or Raspberry Pi Pico style board), fitted to or wired to the keyboard;
  - **discrete**: a bare MCU chip designed into the keyboard's own PCB.
- **FW-012** [Decided] **Firmware never depends on the PCB.** Firmware is generated from `controller`, `matrix`, `keys`, and `interfaces` alone. A controller need not be placed on the PCB, nor need a PCB exist at all (e.g. a hand-wired keyboard, or a module on a separate board connected by cable).
- **FW-013** [Decided] `controller.kind` is `none`, `module` or `mcu` (a discrete MCU). A module design names a module definition in `controller.module`. A discrete design names the MCU in `controller.mcu` (QMK's identifier, e.g. `atmega32u4`, `RP2040`) and its bootloader in `controller.bootloader` (FW-003).
- **FW-014** [Proposed] **Module definitions** live in `controllers/`, one file per module, each giving: the module's name, the MCU it carries, QMK's `development_board` name if one exists, and optionally a KiCad footprint reference for when it is placed on a PCB. A module definition contains no pin map (FW-015).
- **FW-015** [Decided] **Pin names MUST be exactly what QMK expects** for the MCU, for both modules and discrete MCUs (e.g. `GP6` on an RP2040, `D3` on an ATmega32U4), never the labels printed on a module. VintageMatrix does no pin translation; pin names pass straight through to the QMK configuration. A pin name QMK does not recognise for the selected MCU is a semantic **error**.
- **FW-016** [Decided] A controller MAY be placed on the canvas (GUI-014), in which case the PCB generator places it on the board (PCB-020). Otherwise it appears on the PCB only if the user puts it there through their own schematic, or not at all (FW-012). Placement never affects the generated firmware.

## Interfaces

- **FW-005** [Proposed] `interfaces` is an array of `{ "type": "<type>", … }` objects. A design MAY enable several (e.g. USB and PS/2), and the keyboard uses one at a time (FW-031).
- **FW-006** [Decided] **USB HID** (`type: "usb-hid"`): standard QMK. The firmware always has it, whether or not the design lists it. An interface that the firmware can't use yet gives a warning.
- **FW-007** [Decided] **PS/2** (`type: "ps2"`): a keyboard using Scan Code Set 2, which both sends keys and obeys the computer's commands, including those for its lights and repeat rate ([proposal 0005](../features/0005-ps2-output.md)). QMK has no PS/2 output, so the code is ours, kept in a form that can be offered to QMK. Media and mouse keys do nothing over PS/2.
- **FW-030** [Decided] `PS2_CLOCK` and `PS2_DATA` in `controller.pins` are the pins of the PS/2 lines. A design with PS/2 needs both, and they are ignored without it. The firmware only pulls the lines low or lets them go, and never drives them high. PS/2 is 5V, so a 3.3V controller needs a level shifter.
- **FW-031** [Decided] A keyboard with PS/2 uses it until a computer sets the keyboard up over USB, and then uses USB until it loses power. Having USB power alone changes nothing. The development build is the exception (FW-034).
- **FW-032** [Decided] If the computer interrupts a key's PS/2 code, the whole code is sent again, so that a computer which decodes simply never takes a release for a press.
- **FW-034** [Decided] The **development build** (`python -m firmware --dev-dual`, named `<design>-dev`) is for testing PS/2 with USB plugged in, powered from USB only ([proposal 0006](../features/0006-dev-dual-connection.md)). USB and PS/2 both stay working, and PS/2 always answers the computer's commands, but each key press goes to just one of them, starting with USB. Media and mouse keys go nowhere while PS/2 has the key presses. The lights are those of the connection that has them. A design without PS/2 can't have it. Without it, the firmware is as before.
- **FW-035** [Decided] In the development build, the PC chooses where key presses go over QMK's raw HID: 32-byte messages, whose byte 0 is `0x01` (USB), `0x02` (PS/2) or `0x03` (which?). The reply echoes byte 0, and byte 1 is `0` for USB, `1` for PS/2, or `0xFF` for a message it doesn't know. `0x04` gets the same reply, then restarts the keyboard ready for new firmware, as its BOOTSEL button would. A swap releases every held key on the old connection, and keys still held then never reach the new one. Shift Lock has one mode, USB's, kept across a swap, instead of FW-028's mode for each connection.
- **FW-043** [Decided] `x`, `y` and, optionally, `rot` on the `ps2` interface place a **PS/2 socket** on the board ([proposal 0009](../features/0009-ps2-socket.md)). Without them there is none, and PS/2 works as before. Only 5V modules can have it so far: the Pro Micro, which has to be the 5V version, and the Elite-C. For any other controller the warning `PS2_SOCKET_UNSUPPORTED` is given and the socket is left off. The firmware ignores the position.
- **FW-044** [Decided] Keys with a keycode that PS/2 doesn't have (media, system and mouse keys) give one warning, `NOT_ON_PS2`, that lists them. It isn't an error, as they still work over USB.
- **FW-008** [Decided] **Serial** (`type: "serial"`) supports serial-terminal-style devices.
- **FW-009** [Proposed] Serial parameters: `baud`, `dataBits`, `parity` (`none`/`even`/`odd`/`mark`/`space`), `stopBits`, `level` (`ttl` or `rs232`), and `charMap` (keycode → byte sequence, e.g. ASCII or VT escape sequences). Numeric serial parameters are plain integers; they are not physical dimensions, so DIM-002 does not apply.

## Extension points

**Add a host interface** (e.g. a vintage machine's native keyboard protocol). Add a `type` value with its own requirement subsection here: its parameters and the upstream code it builds on. Then add its schema, the firmware support, and the schematic sheet it needs ([08](08-schematic.md#extension-points)). This usually warrants a [feature proposal](../features/README.md).

**Add a controller module.** Add one module definition file to `controllers/` (FW-014) plus a test that validates it. Like a key collection, this needs no spec change.

**Add a discrete MCU.** Any MCU QMK supports can be named directly (FW-002, FW-013). If VintageMatrix needs per-MCU data (e.g. which pins are usable for a matrix), propose the data format first.
