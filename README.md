# BadUSB Stick

A small USB-C board that shows up as a keyboard and types a pre-written script (HID keystroke injection). It is built around the ATmega32U4, which has USB built in.

For security testing on machines you own or have written permission to test.

## Spec
| Item | Target |
|---|---|
| MCU | ATmega32U4-AU, 16 MHz crystal, 5 V |
| Power | USB-C bus power, no regulator |
| Protection | 500 mA resettable fuse, USBLC6-2SC6 ESD |
| Safety | ARM slide switch, only types when armed |
| Controls | Reset button, status LED |
| Programming | 2x3 ISP header (bootloader), then USB |
| Board | 2-layer, 1.6 mm |

## Layout
- `hardware/` KiCad project
- `firmware/` Arduino sketch
- `fab/` Gerbers and drill files
- `docs/images/` renders
