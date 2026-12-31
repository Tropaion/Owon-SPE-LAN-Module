# LAN module for SPE-type lab power supplies

A replacement for the internal USB board of the AT6301 lab power supply (60 V, 10 A, 300 W). It has the same size, screw holes and cable connector, but a LAN port instead of USB. The supply's serial commands travel over a plain TCP connection.

> **Status: untested prototype (v0.5).** The design passes KiCad's checks, but no board has been built yet. Build it at your own risk.

| Top | Bottom |
|---|---|
| ![Top side](docs/images/board_top.png) | ![Bottom side](docs/images/board_bottom.png) |

## Safety
- The supply contains **mains voltage**. Unplug it and let its capacitors discharge before opening it. Opening it probably voids the warranty.
- The module's GND may be connected to the supply's **output**. The LAN transformer keeps it isolated from the network. Never connect GND to the LAN shield or the case.
- **Never connect a USB-serial adapter to the test pads while the module is in the supply.** That bypasses the isolation.
- The TCP port has **no password**. Anyone on the network can control the supply, so use a trusted network only.

## Does it fit your supply?
The original board is marked `SPE3051_USB_V1.0` and carries a CH340N and a π121U31. Other supplies may use the same board, but check all of this first:

- Board 45 x 24 mm, two 3.2 mm holes with centres 19.0 mm apart. Print [paper_test.pdf](hardware/paper_test.pdf) at 100 % and lay it on your board.
- 6-pin flat cable, 1 mm pitch, with its contacts facing away from the board.
- This pin order, counted from the left with the parts facing you and the USB socket pointing down:

| Pin | Function |
|---|---|
| 1, 2 | 3.3 V |
| 3 | unused |
| 4 | data into the supply |
| 5 | data out of the supply |
| 6 | GND |

**Test the 3.3 V supply before ordering.** With the supply on, put a 33 ohm, 0.5 W resistor between pins 1 and 6. The voltage should stay above about 3.15 V. The CH9120 is damaged above 4.0 V.

## Files
| Path | Content |
|---|---|
| `hardware/` | KiCad 10 project |
| `original/` | Schematic of the original USB board, redrawn from the PCB (may contain errors) |
| `manufacturing/spe_lan_module_gerbers.zip` | Gerber and drill files |
| `manufacturing/jlcpcb_bom.csv`, `jlcpcb_cpl.csv` | Only for assembly by JLCPCB |
| `bom/bom.html` | Parts list with links |
| `bom/mouser_import.csv` | Mouser import file: everything except U1 |
| `bom/lcsc_import.csv` | LCSC import file: everything except J2 |
| `docs/schematic.pdf`, `docs/design.md` | Schematic and design notes |

## Ordering
**Board:** upload the Gerber zip to JLCPCB. Use 2 layers, 1.6 mm, 1 oz copper. ENIG makes the fine-pitch CH9120 easier to solder; lead-free HASL is cheaper.

**Parts:** you need both Mouser and LCSC. Mouser doesn't sell the CH9120 (U1), and LCSC had no stock of the LAN jack (J2). Buy the other parts from either shop:

- **Most from Mouser:** import `bom/mouser_import.csv` in Mouser's BOM tool and buy only U1 from LCSC.
- **Most from LCSC:** import `bom/lcsc_import.csv` in LCSC's BOM tool and buy only J2 from Mouser.

Assign the part number and quantity columns if asked. Both files cover one board plus spares. Links to every part are in `bom/bom.html`.

**Assembly by JLCPCB (optional):** upload the BOM and CPL files too. In the preview, compare the position and rotation of every part with the picture above, especially U1, T1 and J1. The rotations have not been checked against JLCPCB's part library. The jack J2 is left out on purpose, because it must be modified first.

## Assembly
1. Solder U1 first with hot air or a hotplate. It has a ground pad underneath.
2. Solder the other small parts, then T1 and J1. Leave C7 and C8 empty.
3. **Cut off the shield tab of J2 that sits beside hole H2.** The board has no hole for it, and it would touch the metal post in the case. Then solder J2.
4. Check for shorts between 3V3 and GND, and between GND and the jack's shield.
5. Enlarge the rear cutout to at least 16.9 x 13.5 mm. Remove the board first and keep metal chips out of the supply.

## First-time setup
Do this **on the bench, with the module outside the supply**. The chip ships as a TCP client at 9600 baud and must become a TCP server.

You need a USB-serial adapter with **3.3 V logic levels** and a clean 3.3 V source that can deliver at least 100 mA.

| Test pad | Connect to |
|---|---|
| 3V3 | 3.3 V source |
| GND | GND of the source and the adapter |
| TXD | adapter RX |
| RXD | adapter TX |
| CFG0 | GND, only during setup |

Set the adapter to 9600 baud, 8N1, and send these bytes (hex). The chip answers each line with `AA`.

| Bytes | Meaning |
|---|---|
| `57 AB 10 00` | TCP server |
| `57 AB 33 01` | DHCP on |
| `57 AB 14 D0 07` | port 2000 |
| `57 AB 21 00 C2 01 00` | 115200 baud |
| `57 AB 0D` | save |
| `57 AB 0E` | apply and restart |

Then disconnect CFG0 from GND. **115200 baud is an assumption**: use the rate your supply uses over USB. For 9600 baud the line is `57 AB 21 80 25 00 00`.

The commands come from WCH's CH9120 instruction set and have not been tried on this board yet.

**Solder jumpers**, read at power-up: `FACT` closed restores the factory settings, `LOCK` closed blocks configuration over the network.

## Use
Look up the module's address in your router, then open a TCP connection to port 2000, for example:

```
nc 192.168.1.50 2000
*IDN?
```

This assumes your supply speaks SCPI, like the OWON SPE series it appears to be based on. Any command that works over USB should work here too.

## References
- [CH9120 datasheet](https://files.waveshare.com/wiki/common/CH9120DS1_EN.pdf)
- [Waveshare RP2040-ETH schematic](https://files.waveshare.com/upload/2/20/RP2040-ETH-SchDoc.pdf), the reference for the Ethernet circuit
