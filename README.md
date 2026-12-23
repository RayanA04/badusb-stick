# BadUSB Stick

### [View this board on my website (3D model, schematic, layers)](https://rayana04.github.io/Website/pcbs/board.html?id=badusb-stick)

A 43.6 x 22.5 mm USB-C board that shows up as a keyboard and types a stored script (HID keystroke injection), with a hardware ARM switch so it only types when you mean it to. Built around the ATmega32U4, which has USB built in.

**For security testing on machines you own or have written permission to test.**

![Board render](docs/images/render-angled.png)

## Status
Design complete, not manufactured or tested yet. Firmware is not written yet. ERC: 0 errors, 0 warnings. DRC: 0 errors, 0 unconnected, 2 cosmetic warnings (the USB-C connector's silkscreen outline runs off the board edge, where the connector sits).

## Spec
| Item | Value |
|---|---|
| MCU | ATmega32U4-AU, 16 MHz crystal, 5 V |
| Power | USB-C bus power, no regulator |
| Protection | 500 mA resettable fuse, USBLC6-2SC6 ESD array |
| Safety | ARM slide switch on PB4, active low |
| Controls | Reset button, status LED on PC7 |
| Programming | 2x3 ISP header (bootloader), then USB |
| Board | 2-layer, 1.6 mm, 25 parts, all on the top side |

## Design decisions
- **ATmega32U4.** It has a USB device controller built in, so it can be a keyboard with no USB-serial chip.
- **5 V straight from USB.** The chip runs at 16 MHz on 5 V, so there is no regulator. Everything after the fuse is one +5V net.
- **USB-C as a device.** A separate 5.1k pull-down on each CC pin tells a USB-C host to turn on 5 V, whichever way up the plug is.
- **ESD protection first.** The USBLC6-2SC6 is the first part the data lines reach after the connector, then 22 ohm series resistors, then the chip.
- **ARM switch.** It pulls PB4 to GND. Firmware reads it with the internal pull-up, so off or broken means "do not type".
- **Resettable fuse.** A short on the board trips the 500 mA fuse instead of pulling down the computer's port.

## Layout
| What | Goal | Result |
|---|---|---|
| Decoupling caps to supply pins | 3 mm or less | 1.1 to 2.3 mm (pin 2 shares a cap, see Rev 2) |
| Crystal tracks | 10 mm or less | 6.4 and 7.8 mm |
| USB data path | 30 mm or less | about 20 to 25 mm |
| Board size | 55 x 25 mm or less | 43.6 x 22.5 mm |

Signals run on the top. The bottom is a GND pour with only a few short jumps. Power tracks are 0.5 mm, signals 0.2 mm.

| Top | Bottom |
|---|---|
| ![Top layer](docs/images/layout-top.png) | ![Bottom layer](docs/images/layout-bottom.png) |

## Rev 2 ideas
- Route D+ and D- as a matched pair. D- is about 3 mm longer and has 4 more vias.
- Give UVCC (pin 2) its own 100 nF cap.
- Move the ARM switch so its slider reaches the board edge, and put every label next to its part.
- Add a GND pour on the top layer.

## Files
- `hardware/` KiCad 10 project
- `docs/schematic.pdf` schematic
- `docs/board.glb` 3D model
- `fab/BadUSB-Stick-gerbers.zip` Gerbers and drill files
- `fab/BadUSB-Stick-bom.csv`, `fab/BadUSB-Stick-cpl.csv` parts list and placement. If you order assembly, check part rotations in the fab's preview.
- `firmware/` empty for now

The USB-C connector in the 3D pictures is a GCT USB4105, because KiCad has no 3D model for the HRO TYPE-C-31-M-12 this board uses.
