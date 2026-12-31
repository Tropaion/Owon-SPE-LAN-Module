# LAN module for the AT6301 power supply: design

**Goal:** replace the internal `SPE3051_USB_V1.0` board with one of the same size and mounting that offers LAN instead of USB.

**Function:** a TCP socket carries the same serial commands the USB port does. No web page, no password: use on a trusted LAN only.

## Approaches considered
| Approach | Result |
|---|---|
| CH9120 UART-to-Ethernet chip | **Chosen.** Low current (10-25 mA typical, 100 mA peak), no firmware |
| Microcontroller + W5500 | Rejected: more current, space and firmware |

## Decisions
- **Power:** 3.3 V from J1, supplied by the power supply itself.
- **Isolation:** a separate LAN transformer (H1102NL, 1500 Vrms) is the barrier. Module GND may sit at output potential, so SHIELD must stay separate from GND.
- **Jack:** short RJ45 without magnetics (Amphenol RJHSE-538x, 15.75 mm deep). A jack with built-in magnetics (HR911105A) was rejected: its pins would sit on the fixed metal post under hole 1, which must not be cut.
- **LEDs:** only the right jack LED (link) is used; tracks to the left one would cross the isolation gap.
- **Mounting:** both original screws. Hole 1 connects SHIELD to the chassis.
- **Isolation gap:** 2 mm between LAN/SHIELD and supply copper, enforced by `hardware/spe_lan_module.kicad_dru`. No supply copper near the post under hole 2.
- **CH9120 VCC pins (3, 4, 22):** internal rail, decoupling only.
- **Ethernet side:** no termination resistors, centre taps to 3.3 V, as in the Waveshare RP2040-ETH schematic.

## First-time setup
The chip ships as a TCP client at 192.168.1.200, 9600 baud. Set it to TCP server, DHCP and the supply's baud rate (probably 115200, to be confirmed).

## Open before PCB layout or ordering
- [x] J1 voltage: 3.3 V (reported by owner; the CH9120 is damaged above 4.0 V)
- [ ] J1 load test with 33 ohm, 0.5 W: stays above about 3.15 V
- [x] J1: 6 pins, about 1 mm pitch. Counted from the left with components up and panel edge down: 1, 2 = 3.3 V, 3 = unused, 4 = data into supply, 5 = data out of supply, 6 = GND
- [x] J1: cable contacts face away from the PCB, so a top-contact connector (TE 84953-6). Its footprint has reversed pin numbers so that pin 1 stays on the left. Distributors list it as ZIF with slide lock
- [x] Post under hole 2 is 5.5 mm wide: the board has no hole for the jack's shield tab beside it. **Cut that tab off before soldering**
- [x] Paper print fits the case and the old board
- [ ] R2 pull-up and values on the original board
- [x] Height about 27 mm free, screw heads about 5.4 mm, rear cutout can be enlarged (jack needs at least 16.9 x 13.5 mm)
- [x] Hole centre distance 19.0 mm confirmed
- [x] CH9120 footprint: 0.4 mm pitch and pin order match the LCSC/EasyEDA footprint

## References
- [CH9120 datasheet](https://files.waveshare.com/wiki/common/CH9120DS1_EN.pdf)
- [Waveshare RP2040-ETH schematic](https://files.waveshare.com/upload/2/20/RP2040-ETH-SchDoc.pdf)
- [H1102NL datasheet](https://www.zeuthen.desy.de/~sulanke/Projects/ICECUBE/mDOM/mainboard/datasheets/transformer_eth_H1102NL_+.pdf)
- [RJHSE-538x drawing](https://datasheet.lcsc.com/datasheet/pdf/a2fdda2b0b9e0ba1c4bb838bf269afb5.pdf)
