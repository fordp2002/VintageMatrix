# PS/2 to USB test adapter

A Raspberry Pi Pico 2 that stands in for a computer with a PS/2 socket, so a keyboard made with VintageMatrix can be tried over PS/2 on a PC that has none. It is a test tool, not part of the generated firmware.

When it starts, it does what BeebFpga and PCs do: it resets the keyboard, asks what it is, sets its lights and turns it on. After that, the keys the keyboard sends over PS/2 reach the PC as an ordinary USB keyboard. Caps Lock, Num Lock and Scroll Lock on the PC are sent back to the keyboard's lights.

Everything that crosses the PS/2 lead is also written to a USB serial port, as in this example:

```text
Resetting the keyboard
adapter: FF
keyboard: FA (understood)
keyboard: AA (self test passed)
Asking what it is
adapter: F2
keyboard: FA (understood)
keyboard: AB (a keyboard)
keyboard: 83 (a standard one)
Setting its lights
...
Keyboard ready
1C down
F0 1C up
```

## Wiring

Both Picos work at 3.3V, so they connect directly, with no level shifter and no resistors. The pull-ups inside both Picos hold the lines high. The pin numbers are the same on a Pico, Pico W and Pico 2.

| Pin | Adapter (Pico 2) | Keyboard's Pico | What it is |
|---|---|---|---|
| 31 | GP26 | `PS2_CLOCK` (GP26 on the Master 128) | Clock |
| 32 | GP27 | `PS2_DATA` (GP27 on the Master 128) | Data |
| 33 | GND | GND | 0V |

The three pins are side by side: with the board face up and its USB at the top, they are the 9th, 10th and 11th down the right-hand side. Their names are printed underneath.

The keyboard needs power that won't make it choose USB (FW-031). Either:

- load the keyboard's [development build](../../firmware/README.md#usb-and-ps2-together-for-development) and plug its USB into the same PC. It keeps answering on PS/2, and `tools/dev_mode.py ps2` sends its key presses there. This is how it was first tested; or
- with the normal build, power the keyboard from a USB charger, or join VSYS (pin 39) on both boards and plug in only the adapter.

Keep the wires short, under about 30 cm. The pull-ups inside the Picos are weak.

## Building and installing

```sh
tools/ps2-to-usb/build.sh
```

It uses the Pico SDK that the Raspberry Pi Pico extension for VS Code installs in `~/.pico-sdk`, or the one `PICO_SDK_PATH` names. Hold BOOTSEL while plugging the Pico 2 in, and copy `build/ps2_to_usb.uf2` to the drive that appears. After that, opening its serial port at 1200 baud restarts it ready for new firmware, without the button.

## Using it

The Pico 2's light comes on when the keyboard has answered. To read the log on Linux:

```sh
screen /dev/ttyACM0 115200
```

The serial port may have another number if there are others. Opening it sets the keyboard up again, so that the whole exchange can be seen. The adapter also sets it up again whenever the keyboard restarts, which it shows by sending `AA`.

If the light stays off, the log says why. "The keyboard didn't take it" means that the keyboard never collected a command: check the clock and data wires, and that the keyboard's firmware was built with PS/2.
