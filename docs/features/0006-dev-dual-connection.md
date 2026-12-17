# 0006: USB and PS/2 together, for development

| | |
|---|---|
| **Status** | Accepted 2026-12-09, and built without the parts listed under **As built**. Works on a real BBC Master 128 keyboard, with the [PS/2 to USB test adapter](../../tools/ps2-to-usb/README.md) |
| **Author(s)** | Simon Ellwood, Claude Opus 5.5 |
| **Spec areas** | 10-firmware |

## Summary

A development build of the firmware that is plugged into the same computer by USB and by PS/2 at the same time, powered from USB only. Both connections stay alive, but every key press goes to just one of them. The PC swaps between them over USB, or a key combination does, so PS/2 can be tested and compared with USB without unplugging anything.

## Motivation

USB and PS/2 both supply 5V, so FW-031's wiring must never have both plugged in (0005, firmware/README.md). That makes PS/2 development slow:

- loading new firmware means unplugging PS/2;
- QMK's console, which is over USB, can't be watched while testing PS/2;
- USB and PS/2 can't be compared on the same keys in one sitting.

PS/2 has only been tested in simulation so far. A computer with a PS/2 socket, used both ways at once, is the quickest way to test it on real hardware before trying a BBC Micro or BeebFpga.

This is a development feature only. A finished keyboard keeps FW-031.

## Design

### Wiring

| PS/2 plug | Connect to |
|---|---|
| Pin 4 (+5V) | **Nothing** |
| Pin 3 (GND) | GND |
| Pins 1 and 5 (data, clock) | The level shifter, as in 0005 |

The level shifter's HV side is fed from USB 5V instead of PS/2: VBUS on a Pico, VCC on a 5V Pro Micro. Both plugs go to the same computer, so they share its ground, and the computer's PS/2 pull-ups and the shifter's only meet through resistors. The keyboard is only on while that computer's USB is powered.

### Both connections stay alive

- USB stays set up as a keyboard all the time.
- PS/2 always answers the computer (reset, identify, lights, repeat rate, enable and disable, echo, send again, scan code set), in either mode. The BIOS and operating system look for a PS/2 keyboard when they start, and might not use the port if nothing answers then.
- Choosing a mode only decides where key presses go.

### One connection at a time

- **Key presses** (and PS/2 repeats) go only to the connection in use. The other connection gets none.
- **Lights** show the state from the connection in use. The other connection's light commands are still answered and remembered, so swapping shows the right lights straight away.
- **Shift Lock** keeps its mode across a swap (see the open questions).

### Swapping

At a swap the firmware:

1. releases every held key on the old connection: an empty report on USB, or the break code of each held key on PS/2 (sent whole, as FW-032);
2. changes the mode;
3. ignores every key still held on the new connection until it is released, so the new connection only sees fresh presses. The key combination that asked for the swap is one of these.

### Swapping from the PC

The firmware enables QMK's raw HID (`RAW_ENABLE = yes`), a second, vendor-defined HID interface beside the keyboard. Messages are 32 bytes. Byte 0 is the command, and the rest are zero:

| Byte 0 | Command | Reply (byte 0 echoed, byte 1 the mode) |
|---|---|---|
| `0x01` | Use USB | `0` = USB, `1` = PS/2 |
| `0x02` | Use PS/2 | as above |
| `0x03` | Which mode? | as above |

A raw HID message carries a command, not a key press, so the one-connection rule still holds.

`tools/dev_mode.py` sends these with `hidapi`: `dev_mode.py usb`, `dev_mode.py ps2`, `dev_mode.py` (shows the mode).

On Linux an ordinary user needs a udev rule to open the device, for example `/etc/udev/rules.d/70-vintagematrix.rules`:

```
KERNEL=="hidraw*", ATTRS{idVendor}=="<vid>", ATTRS{idProduct}=="<pid>", MODE="0660", TAG+="uaccess"
```

### Swapping from the keyboard

As a fallback when the script isn't to hand: holding **Left Ctrl + Left Shift + Right Shift** swaps between USB and PS/2. It is handled in the firmware and isn't a keycode, so it needs nothing in the design.

### Comparing USB with PS/2

`tools/compare_connections.py` (Linux, `evdev`) reads both input devices at once: "AT Translated Set 2 keyboard" for PS/2, and the keyboard's USB name. It:

1. swaps to USB and asks you to type a test sequence;
2. swaps to PS/2 and asks you to type it again;
3. reports any difference in the key events, including Shift Lock's behaviour in PC and BBC mode;
4. reports any key event that arrived on the connection not in use, which is a failure.

QMK's console (`CONSOLE_ENABLE`) is on in the development build, so `qmk console` can show the PS/2 traffic at the same time.

### How it is built

It is a firmware build option, not part of the design: the generator's `--dev-dual` flag (or `VM_DEV_DUAL` in `config.h`). It only applies to designs with `ps2` in `interfaces`. Without it, firmware is exactly as now.

### Left out

- Swapping by any automatic rule: in this build, the mode only changes when asked.
- Using two different computers. It would work electrically, but isn't what this is for, and the power and ground notes above assume one computer.
- Anything in the design file, the editor or KiCad.

## As built

Built on 2026-12-09, with the open questions answered as proposed: Shift Lock keeps its mode across a swap, and the build starts on USB. Where it differs from the design above:

- **No key combination yet.** On the BBC Micro and Master 128 designs, both Shift keys are one place in the matrix (row 0, column 0), so Left Shift + Right Shift can't be told apart. The swap is over raw HID only, until another combination is chosen.
- **The PS/2 computer can be the [PS/2 to USB test adapter](../../tools/ps2-to-usb/README.md)**, a Pico 2 wired straight to a Pico keyboard with three wires and no level shifter. A real PS/2 socket still needs the level shifter described above.
- **A raw HID message it doesn't know** gets `0xFF` in byte 1.
- **A fourth raw HID command**, `0x04`, restarts the keyboard ready for new firmware, as its BOOTSEL button would (`dev_mode.py boot`), so loading firmware needs no button.
- **Media and mouse keys** go nowhere while PS/2 has the key presses, as PS/2 has none.
- **Not built yet:** QMK's console, and `tools/compare_connections.py`. The adapter's own log shows the PS/2 traffic meanwhile.

## Spec changes

| Requirement | Change |
|---|---|
| `FW-034` (new) | A development build (`--dev-dual`) for designs with PS/2 is powered from USB only, keeps USB and PS/2 both alive, and sends every key press to just one of them. It starts in USB mode. |
| `FW-035` (new) | In the development build, a swap releases every held key on the old connection and ignores keys still held until they are released. It is asked for over raw HID (commands `0x01`, `0x02`, `0x03`) or with Left Ctrl + Left Shift + Right Shift. |
| `FW-031` (modified) | Adds: "except in the development build (FW-034)". |

## Schema changes

None.

## Affected modules

| Module | Change |
|---|---|
| `firmware/` | The development build option, raw HID handling, the swap, and console on |
| `firmware/README.md` | The development wiring and the udev rule |
| `tools/` | `dev_mode.py` and `compare_connections.py` |

No new dependency between modules (ARCH-001).

## Compatibility

Nothing changes unless the development build is asked for. Designs, schema and normal firmware are untouched.

## Open questions touched

- **Shift Lock mode on a swap.** FW-028 starts PS/2 in BBC mode and USB in its last mode. In the development build, should a swap keep the current mode (proposed, so the two connections can be compared in the same mode) or follow FW-028? If it keeps it, FW-035 says so, as an exception to FW-028.
- **Starting mode.** USB is proposed, so a new firmware can always be reached. PS/2 first would better match a real PS/2 start-up.
- **The key combination.** Is Left Ctrl + Left Shift + Right Shift free on every planned layout, including the BBC keyboards? In PC mode, `VM_SHIFT_LOCK` holds the right Shift down (FW-026), so the combination has to be read from the keys themselves, not from the Shifts the computer is told about.

## Test plan

- **Simulation:** with the existing PS/2 simulator, check that after a swap to USB no key codes reach PS/2 but commands are still answered, that held keys are released whole on the old connection, and that held keys are ignored on the new one (FW-034, FW-035, FW-032).
- **Raw HID:** check that each command changes the mode and gets the right reply.
- **Build:** the normal firmware is byte-for-byte the same with and without this change. The development build compiles for a Pro Micro and a Pico.
- **By hand:** the Master 128 keyboard on a PC with a PS/2 socket, using `compare_connections.py`.

## Reversibility

Easy. It is an optional build and two tools. Removing them changes nothing else.
