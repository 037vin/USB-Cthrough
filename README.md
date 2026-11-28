# USB Cthrough

## Notes

- Pin headers are arranged in a way that this board can be plugged into a breadboard.
- Signal names are silkscreened on the board, top and bottom layers (J7's OUT and IN on the bottom only).
- This repository also includes files for manufacturing a 2x3 panel.
- I recommend a stencil for assembling this board.

## Measuring power with a Nordic PPK2

J7 is the five-pin header at the receptacle end of the top row. White squares mark its ground pins.

| J7 pin | Net | PPK2 |
|---|---|---|
| 1 | GND | GND |
| 2 | GND | GND |
| 3 (OUT) | VBUS to the device (receptacle) | VOUT |
| 4 (IN) | VBUS from the host (plug) | VIN |
| 5 | GND | GND |

- **Pass-through:** a jumper across pins 3 and 4, or the two breadboard strips bridged. Without it the device gets
  no VBUS. R1 (1210, not fitted) can take a 0 Ω to make pass-through permanent; never fit it while a PPK2 is
  connected.
- **Source Meter (the safe way):** jumper off; PPK2 VOUT to pin 3, PPK2 GND to a GND pin. The PPK2 powers the
  device at 0.8 to 5.0 V. The host's VBUS ends at pin 4, so a USB-PD source can never reach the PPK2. D+/D−,
  SuperSpeed, CC and SBU still pass through.
- **Ampere Meter:** jumper off; PPK2 VIN to pin 4, VOUT to pin 3, GND to a GND pin. The host powers the device
  through the PPK2. VIN takes at most 5.0 V: use it only with a 5 V-only source measured at 5.0 V or less, and
  a device that does not negotiate USB-PD (CC passes straight through, so the device could ask for 9 to 20 V).
- Nothing else on the board draws from VBUS, so the PPK2 measures only the device.
- The inner-layer copper to pins 3 and 4 is sized for the PPK2's 1 A.
- **CC and SBU taps:** each pin pair on J3 (CC1, CC2) and J8 (SBU1, SBU2) is one device-side pin and one
  host-side pin, joined by an exposed link on the bottom. Device side: J3 pins 2 (CC1) and 5 (CC2), J8 pins 5
  (SBU1) and 2 (SBU2). Cut a link to separate the device's line from the host's. With the links intact,
  CC and SBU pass straight through.

Source Meter suits a device that asks only for 5 V (5.1 kΩ on CC, no USB-PD) and feeds VBUS to a linear
regulator: its current at the PPK2's 5.0 V is what a host's 5.1 to 5.25 V would give, and lowering the PPK2's
voltage shows the regulator's dropout under load.

## Info

- Software: KiCad 10
- Version: 4 (v3's 10 mΩ shunt with its sense header and the 1/11 VBUS divider replaced by the PPK2 header)
- PCB size: 16.4mmx28mm
- Layer count: 6
- Recommended thickness: 0.8mm (for the USB-C plug)
