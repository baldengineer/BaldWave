# BaldWave

![Angled view of the assembled BaldWave board with USB-C on the left, Feather header pins underneath, and the 915 MHz chip antenna and U.FL connector on the right](images/baldwave.jpg)

BaldWave is a Feather-format mainboard built around the Silicon Labs **ZGM230SB27HGN3**. The module runs the application and Z-Wave stack. FeatherWings get a dedicated UART, SPI, I²C, six analog inputs and seven digital pins. The USB console uses a separate UART. [Feather specification](https://learn.adafruit.com/adafruit-feather/feather-specification) · [ZGM230S data sheet](https://www.silabs.com/documents/public/data-sheets/zgm230s-datasheet.pdf)

Open the [KiCad project](kicad/BaldWave.kicad_pro) with KiCad 10. The local [radio and headers](design/BaldWave-schematic.png), [USB interface](design/USB-schematic.png), [power circuit](design/Power-schematic.png) and [BOM](design/BaldWave-BOM.csv) are earlier snapshots kept outside Git. [Module pin-to-pad verification](design/ZGM230S-library.md)

## Feather header assignments

Component side facing you, USB at the top. Pad numbers in parentheses are **ZGM230S package pads**. The four-row offset between the headers is intentional. GPIO uses the board's nominal 3.3 V rail. Fit female or stacking headers on top to receive a FeatherWing with male pins. The BOM's straight male strips suit breadboard mounting with the pins pointing down. [Pinout drawing](design/Feather-pinout.svg) · [Adafruit mechanical reference](https://github.com/adafruit/Adafruit-Feather-M0-Basic-Proto-PCB/blob/master/Adafruit%20Feather%20M0%20Basic%20rev%20C.brd)

| Long header | Module or board function | Short header | Module or board function |
|---|---|---|---|
| RST | RESETn (1) |  |  |
| 3V3 | 3.3 V rail |  |  |
| AREF | PA00 (12) |  |  |
| GND | Ground |  |  |
| A0 | PB00 (11) | BAT | Battery + |
| A1 | PB01 (10) | EN | Regulator enable |
| A2 | PB02 (9) | USB | VBUS |
| A3 | PB03 (8) | D13 | PD05 (28) |
| A4 | PB04 (7) | D12 | PD04 (29) |
| A5 | PD02 (31) | D11 | PD03 (30) |
| SCK | PC01 (35) | D10 | PC00 (34) |
| MOSI | PC02 (36) | D9 | PC06 (40) |
| MISO | PC03 (37) | D6 | PC07 (41) |
| RX | PC04 (38) | D5 | PC08 (42) |
| TX | PC05 (39) | SCL | PB05 (6) |
| GND | Ground | SDA | PB06 (5) |

A0 and A1 also expose the two main VDAC outputs. AREF is the external IADC reference input. When firmware selects it, drive it between 1.1 V and the actual analog supply, which follows the board rail. D13 shares the user LED. I²C pull-ups belong on the Wing or external peripheral. The last position on the long header is a second ground. [EFR32ZG23 electrical specifications, IADC table](https://www.silabs.com/documents/public/data-sheets/efr32zg23-datasheet.pdf)

## Power, USB and radio

The four-layer board carries signals on the outer layers, GND on In1 and +3V3 on In2. [Stackup, JLCPCB design rules and routing trials](routing-study.md)

- **Power** comes from 5 V USB-C or a protected single-cell 4.2 V LiPo with Adafruit JST-PH polarity. The charge target is 100 mA. USB supplies the system while charging, allowing the charger to sense battery current independently of the Wing load. Pull EN low to turn off the regulated board and Wing rail. BAT and USB remain accessible on the header. The LDO output follows the cell below regulation as the battery discharges.
- **USB current budget.** Use a 5 V source rated for the board, Wing and up to 100 mA of charging together. Charging starts whenever VBUS is present. The circuit does not implement the pre-enumeration and suspend power limits of a legacy USB data port. Use a dedicated charging supply for a depleted battery. [MCP73831 data sheet](https://ww1.microchip.com/downloads/en/DeviceDoc/20001984g.pdf) · [Microchip USB charging guide, table 2-2](https://ww1.microchip.com/downloads/en/AppNotes/AN19.7-Application-Note-DS00002950A.pdf)
- **First programming** uses J6, a ten-contact Samtec `FTSH-105-01-L-DV-TR` SWD header. Power BaldWave separately, connect the J-Link EDU Mini ribbon cable and select `ZGM230SB27HGN` with the SWD interface. Pin 1 senses 3.3 V, pin 2 is SWDIO (PA02), pin 4 is SWCLK (PA01), pin 6 is SWO (PA03) and pin 10 is RESETn. Pins 3 and 5 are ground. Pins 7, 8 and 9 are populated and electrically open. Align the ribbon cable with the pin 1 mark. [SEGGER connector pinout](https://kb.segger.com/9-pin_JTAG/SWD_connector)
- **Serial bootloader.** The module ships without a bootloader. A board-specific serial bootloader can use PA08 as module TX, PA09 as module RX and PA05 as an active-low entry button sampled at reset. The Feather RX and TX pins remain available to a Wing. [Silicon Labs module data sheet, §§2 and 5](https://www.silabs.com/documents/public/data-sheets/zgm230s-datasheet.pdf) · [Gecko bootloader configuration](https://docs.silabs.com/mcu-bootloader/3.2.1/bootloader-user-guide-gsdk-4/07-configuring-the-gecko-bootloader)
- **Radio** uses U7, a [Will Semiconductor WS7872DE-6/TR](https://www.omnivision-group.com/files/product/files/file_1615346647940.pdf#page=4) SPDT RF switch. U1 drives `ANT_EXT` on PC09 (pad 43). R21 pulls the control low at reset. Change paths only while the radio is idle. Cable insertion does not change the selection.

| PC09 | U7 path | Antenna |
|---|---|---|
| Low or high impedance (default) | ANT to RF2 | Abracon ACAG1204-915-T, US Z-Wave |
| High | ANT to RF1 | 50 Ω external antenna on J5 (U.FL) |

RF2 feeds C17 (3.9 pF to ground), then L1 (4.7 nH in series) and AE1. Leave C18 open for tuning. These are [Abracon’s evaluation-board starting values](https://abracon.com/datasheets/ACAG1204-915-EVB.pdf#page=3). AE1’s schematic fields include JLCPCB `C3284804`, Mouser `815-G1204-915-T` and DigiKey cut tape `535-14492-1-ND`. RF1 bypasses the matching network. Attach a suitable antenna before selecting J5 and transmitting. Route the coax off the long edge beside J5 and away from AE1. Check match and range on both paths at 908.42, 912, 916 and 920 MHz with the intended FeatherWing and enclosure installed.

## JLCPCB Standard assembly

Fit U7 ([C2939864](https://jlcpcb.com/partdetail/C2939864)), its 100 pF supply bypass C19 and the 47.5 kΩ pull-down R21. Check U7’s pin 1 against the silkscreen dot in the placement preview. Leave C18 unpopulated.

Buy U1 separately for hand installation. It remains in the purchasing BOM with an `Assembly` note and is excluded from KiCad position files. Remove U1 from JLC’s parts-to-place BOM. Request pre-reflow solder on all 48 U1 pads and confirm the stencil preview with JLC before approval. The front paste artwork retains 48 individual openings. Paste artwork alone does not order this service. Supply the U1 location separately if requested.

## Mechanical reference

With USB on the **left** and the component side up, take the upper-left corner of the **60.80 × 22.86 mm** outline as (0, 0), x increasing right and y increasing down. The antenna end extends 10.00 mm beyond the standard 50.80 mm Feather.

**Use nylon hardware at H2 or leave it empty.** This unplated hole sits inside the antenna clearance. Keep metal fasteners, wiring and the battery out of that area. A full-size FeatherWing overlaps the first 5.00 mm of the clearance. Copper on the Wing can detune the antenna. Check the match and range with the actual Wing installed.

| Feature | Position in mm |
|---|---|
| 16-position row, starting at RST | (6.35, 21.59) then +2.54 in x |
| 12-position row, starting at BAT | (16.51, 1.27) then +2.54 in x |
| Four mounting-hole centers | x = 2.54 and 48.26, y = 2.54 and 20.32 |
| Corner radius | 2.54 at the USB end, 1.27 at the antenna end |
| AE1 antenna clearance | x = 45.80 to 60.80, y = 0 to 15.30 |
| H2, nonmetallic hardware only | (48.26, 2.54) |
| USB-C, opening toward the left edge | Centerline y = 11.43, shell overhang 1.19 |
| JST-PH, opening toward the top edge | Centerline x = 10.922, housing mouth 0.556 in from the edge |

The USB-C shell overhang follows the 1.21 mm overhang on Adafruit’s USB Host Feather. The battery socket matches Adafruit’s centerline and mating-face position. Its nominal housing clears the USB-C shell by 0.81 mm and the 12-pin header body by 0.37 mm. The two courtyard overlaps are intentional. The JST mounting pads sit 0.356 mm from the board edge, exceeding the four-layer project’s 0.20 mm minimum. [Adafruit USB Host PCB](https://github.com/adafruit/Adafruit-Feather-RP2040-USB-Host-PCB/blob/main/Adafruit%20Feather%20RP2040%20USB%20Host.brd)

The Adafruit reference uses the left battery contact for GND and the right contact for BAT in this view. With the selected KiCad horizontal JST-PH footprint rotated 180°, this corresponds to pad 2 GND and pad 1 BAT. Confirm polarity with a meter at the first power-up. [Adafruit Rev C PCB](https://github.com/adafruit/Adafruit-Feather-M0-Basic-Proto-PCB/blob/master/Adafruit%20Feather%20M0%20Basic%20rev%20C.brd)
