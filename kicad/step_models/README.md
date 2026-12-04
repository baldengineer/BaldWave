# Component STEP models

KiCad resolves these files from `${KIPRJMOD}/step_models/`. Offsets are in millimetres, rotations are in degrees, and all models use unit scale on every axis.

| Ref | Filename | KiCad XYZ offset | KiCad XYZ rotation | Model and source |
|---|---|---|---|---|
| U7 | `WillSemi_WS7872DE-6_TR_clanker.step` | (0, 0, 0) | (0, 0, 0) | Project-generated nominal 1.00 × 1.00 × 0.50 mm DFN with a pin-one dot and six contacts at Z = 0. The T-shaped contact is ground (pin 2). Colors, contact corners and marker geometry are illustrative. [Will Semiconductor pinout and package drawing, pp. 2 and 5](https://www.omnivision-group.com/files/product/files/file_1615346647940.pdf#page=5) |
| AE1 | `Abracon_ACAG1204-915-T_clanker.step` | (0, 0, 0) | (0, 0, 0) | Project-generated nominal 12.0 × 4.0 × 1.6 mm antenna with 0.85 mm underside terminations. The seating plane is Z = 0 and the top mark identifies the feed at footprint-local +X. Terminal thickness, marker size and colors are illustrative. [Abracon evaluation board drawing, p. 4](https://abracon.com/datasheets/ACAG1204-915-EVB.pdf#page=4) |
| U1 | `SiliconLabs_ZGM230SB27HGN3_clanker.step` | (0, 0, 0) | (0, 0, 0) | Project-generated 6.50 × 6.50 × 1.18 mm nominal package with 48 underside contacts and a pin-one mark. [Silicon Labs package drawings, §8](https://www.silabs.com/documents/public/data-sheets/zgm230s-datasheet.pdf#page=41) |
| J2 | `JST_S2B-PH-SM4-TB.step` | (0, −4.4, 0) | (−90, 0, 0) | Original Adafruit STEP for the JST side-entry SMT header. Download `JST-PH-2.step` and save it under the filename shown. The two signal tails and two retaining tabs sit on the PCB with the mouth at footprint-local Y = +4.4 mm. [Download STEP](https://raw.githubusercontent.com/adafruit/pcb-parts/master/JST-PH-2.step) · [JST PH drawing](https://www.jst-mfg.com/product/pdf/eng/ePH.pdf) |
| J6 | `Samtec_FTSH-105-01-L-DV-TR_clanker.step` | (0, 0, 0) | (0, 0, 0) | Project-generated ten-contact SMT header with 1.27 mm pitch, 3.05 mm mating posts and 5.97 mm overall height. [Samtec mechanical drawing, Fig. 1](https://suddendocs.samtec.com/prints/ftsh-1xx-xx-xxx-dv-xxx-xxx-x-xx-mkt.pdf) |

Git tracks the three generated models. The J2 download is gitignored. Its SHA-256 is `168fa7ffc26541ea318c0094deecf26dc8c0d973aaa1b9c5ee99c65e3d2bc217`.

The assembly view shows the BOM’s J3 and J4 straight male headers with their long pins facing down for breadboard use. A 180° rotation about each footprint’s local Y axis and a Z offset of −1.61668 mm place the system STEP model’s insulator against the underside of the board.
