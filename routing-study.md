# BaldWave routing study

## Selectable Abracon and U.FL antennas

The 60.80 × 22.86 mm board extends 10.00 mm beyond the Feather at the end opposite USB. Abracon’s 15.00 × 15.30 mm antenna clearance occupies x = 145.80 to 160.80 and y = 100.00 to 115.30 in PCB coordinates. The only copper there is the antenna feed, AE1’s two lands and the 0.50 × 4.00 mm extension of the isolated land. The adjacent strip carries the matching network and stitched ground. [Abracon evaluation board, p. 3](https://abracon.com/datasheets/ACAG1204-915-EVB.pdf#page=3)

The last pad of J4 ends 0.50 mm before the clearance. H2, an unplated hole inside it, takes nonmetallic hardware only. The pad keepout on the inner and back layers has a small opening for the drill. The plane outlines leave the entire area clear. A full-size Wing overlaps 5.00 mm of the clearance and can affect antenna tuning.

The front-layer RF feed runs 13.21 mm from U1.3 to the common port U7.5. The chip path runs 7.48 mm from U7.3 to L1.1. The external path runs straight for 2.32 mm from U7.1 to J5.1. Each trace is 0.35 mm wide with a short 0.15 mm section at the switch pad. In1 ground covers the full width of all three paths. R21 pulls PC09 low to select the chip path. A high level selects J5. C17 and L1 start at the evaluation-board values, with C18 open. Check the match and range on the assembled board. [Radio and mechanical details](README.md#power-usb-and-radio)

U7’s project footprint follows the [package drawing](https://www.omnivision-group.com/files/product/files/file_1615346647940.pdf#page=5). The center ground contact and side terminal share pin 2. The land pattern is derived from the nominal package dimensions and needs first-article inspection. A local via grounds pin 2. C19 bypasses the 3.3 V feed near pin 6. The control trace crosses under the RF feed on B.Cu with In1 ground between them.

J5 uses the KiCad Hirose land pattern with a shared solder-mask opening allowed only within this footprint. The project copy retains the top-layer copper keepout under the jack. Two ground vias flank each shell pad. The plug and coax can exit toward the adjacent long edge.

### Checks on the shorter board

Compared with `cfd3051`, both USB data paths from D1 to U2 shortened by 0.73 mm. The paired diagonals retain their spacing and ground reference. U1 and Y1 moved 2.54 mm toward USB together. J6 moved 2.12 mm in the same direction. Two short SWO segments near J6 use 0.15 mm tracks. The charge LED and its CHG label now sit beside the USB shell.

After refilling the zones, KiCad found zero opens, shorts or schematic parity differences. The four existing U1 corner-pad gaps measure 0.1414 mm against the 0.15 mm rule. The nine existing DRC exclusions are unchanged. The actual courtyard polygons have no new overlaps. Rectangular bounds alone flag D3 at the round H3 courtyard and U5 and C13 at the stepped J2 courtyard.

The studies below record earlier board revisions with an external antenna.

## Probe pads and top-side SWD header

J6 uses the ten-contact Samtec header on the component side. Pin 1 is the 3.3 V reference. TP1 and TP2 are exposed 1 mm square lands on module pins 18 and 24. J5's mating center is at x = 147.0475 mm, halfway between U1's courtyard at 143.295 mm and the right edge at 150.800 mm. Ground is on In1.Cu beneath the 2.8225 mm straight RF feed.

| Front-layer section | Finished-layout geometry | Estimated impedance |
|---|---|---:|
| RF to U.FL | 0.35 mm wide, about 0.625 mm clearance to the side pour along the feed | 50.1 Ω single-ended |
| USB D+/D− paired approach to U2 | 0.25 mm wide, about 0.167 mm edge gap on the parallel diagonal | 92.6 Ω differential |
| USB through D1 | 0.41 and 0.42 mm wide, 1.6225 mm edge gap across the wide middle section | About 89–92 Ω differential |

The estimates use a two-dimensional quasi-static field calculation with 0.2104 mm prepreg (Dk 4.4), 35 µm outer copper and the adjacent ground plane. The model assumes mask Dk 3.8, 15.24 µm of mask above copper, 30.48 µm between traces and a 17.78 µm top-to-bottom etch-width difference. A nearby VBUS trace comes within 0.293 mm of the widened D− copper. Modeling it as continuous AC ground gives the low end of the D1 range. The connector launches, TVS pads, bends and crossover vias have local discontinuities. Production impedance depends on the finished copper and dielectric geometry. [JLCPCB impedance calculator guidance](https://jlcpcb.com/help/article/user-guide-to-the-jlcpcb-impedance-calculator)

Samples taken every 0.025 mm along the center and edges of the rerouted copper found ground under all 342 RF samples and all 1,284 D+ samples. On D−, 123 of 1,416 samples fall within the via-antipad region at the USB-C crossover. The saved board passes schematic parity with zero opens, shorts and dangling copper. The 15 existing footprint geometry errors remain in the DRC report.

## Four-layer stack and design rules

The four-layer study starts from `17e5629`. The layer order is front signal, GND, +3V3 and back signal. USB VBUS, VBAT and VSYS remain separate from the +3V3 plane. The USB-C socket, battery socket, Feather headers and four mounting holes retain their mechanical datums.

The stack uses JLCPCB’s nominal 1.6 mm JLC04161H-7628 option. From the front down, the copper is 35 / 15.2 / 15.2 / 35 µm. Each outer dielectric is 0.2104 mm of 7628 prepreg (Dk 4.4). The central dielectric is 1.065 mm of FR-4 core (Dk 4.6). KiCad reports 1.61668 mm including both 0.01524 mm mask layers. [JLCPCB controlled-impedance stackups](https://jlcpcb.com/impedance)

| Fabrication check | Project limit |
|---|---:|
| Minimum track width / copper spacing | 0.09 / 0.09 mm |
| Via drill / land, fabrication minimum | 0.15 / 0.25 mm |
| Via drill / land, routing default | 0.25 / 0.50 mm |
| Copper to routed edge | 0.20 mm |
| Via-hole to copper / inner PTH-hole to copper | 0.20 / 0.30 mm |
| Outer PTH-hole to track | 0.28 mm |
| Via-hole to via-hole / component-hole to component-hole | 0.20 / 0.45 mm |
| Different-net SMD land spacing / PTH annular ring | 0.15 / 0.15 mm |
| Green mask expansion / minimum web / mask-to-copper | 0 / 0.10 / 0.09 mm |
| Silkscreen text height / stroke / clearance | 1.0 / 0.15 / 0.15 mm |

Routing classes retain their wider preferred geometries and at least 0.15 mm clearance, exceeding JLCPCB’s 0.10 mm pad-to-track minimum. The custom DRC also checks slot widths and prevents tracks on the two plane layers. With the previous copper still in place, the new profile reported one open and 15 errors: five footprint courtyard overlaps, four U1 land spacings, four J1 locating-hole clearances and two J5 solder-mask findings. [JLCPCB rigid PCB capabilities](https://jlcpcb.com/capabilities/pcb-capabilities)

### Four-layer routing trials

The three trials in each loop start from the same placement. They share the critical RF and USB routing and vary the routing seed, fanout and additional protected connections. The table records the raw trials before local repairs. KiCad measured each board with the zones refilled. Track length sums copper centerlines on both outer layers and excludes via barrels.

| Loop | Trial | Opens | Vias | Track length (mm) |
|---|---:|---:|---:|---:|
| 1 | 1 | 1 | 125 | 995.18 |
| 1 | 2 | 5 | 114 | 879.80 |
| 1 | 3 | 3 | 121 | 936.69 |
| 2 | 1 | 5 | 122 | 865.51 |
| 2 | 2 | 5 | 122 | 918.10 |
| 2 | 3 | 5 | 118 | 910.56 |
| 3 | 1 | 1 | 119 | 978.43 |
| 3 | 2 | 2 | 113 | 958.81 |
| 3 | 3 | 2 | 122 | 908.12 |

**Loop 1.** The previous placement gained dedicated ground and +3V3 planes with local via access. Trial 1 connected A0. Moving its AREF via 0.005 mm cleared the inner-layer spacing to the adjacent header hole. At this checkpoint, D1 pad 5 still needed VBUS. The saved board had one continuous filled polygon on each inner layer and the same 15 DRC errors as the four-layer baseline.

**Loop 2.** D1 moved 0.08 mm left and 0.35 mm toward the USB-C VBUS contact. R5 moved 0.25 mm to clear D1. All three raw trials connected D1 and left five other opens. The retained layout reused loop 1’s completed data routing with the new placements. D1 now has a 0.40 mm VBUS branch from J1.A9 and a ground via on the opposite side of the package. Moving the duplicated D− contact’s via and adjusting the adjoining VBUS run cleared the USB breakout. The saved board had zero opens, 127 vias and 998.47 mm of track. Its 15 remaining DRC errors matched the baseline by item.

**Loop 3.** Rotating D2 by 180° and moving it 2.87 mm toward USB-C put its VBUS land closer to the charger and its VSYS land beside the regulator input. R12, the charge-LED resistor, moved into the freed space. R11 shifted 0.10 mm right and 0.60 mm down to clear D2’s courtyard. The three trials left DBG_TX, D12/D13, or A3/AREF open. The retained board combines the fully connected data routing with the revised power placement. The 0.40 mm charger-to-diode trace runs entirely on the front. Two extra vias serve the relocated LED branch.

| Routed power path | Loop 2 length / vias | Loop 3 length / vias |
|---|---:|---:|
| USB-C VBUS to D2 input | 26.02 mm / 0 | 20.56 mm / 0 |
| Charger VBUS (U5.4) to D2 input | 26.85 mm / 2 | 6.43 mm / 0 |
| D2 output to regulator input (U6.1) | 2.35 mm / 0 | 2.17 mm / 0 |
| Battery connector to power MOSFET (Q1.3) | 12.45 mm / 2 | 12.45 mm / 2 |

Lengths follow the shortest connected copper centerline between pad centers and exclude via barrels. The USB-C measurement starts at the nearest connected VBUS contact. Compared with loop 2, the final board adds two vias and 10.54 mm of total track to shorten the supply paths above.

### Final four-layer checks

- KiCad reported **zero opens, zero shorts and zero schematic parity findings** after saving the zone fills and reopening the board. The layout has 54 front-side footprints, 129 through-vias and 1,009.02 mm of signal and power tracks, all on the outer layers. No via center falls in an SMD land.
- Each inner plane fills as one continuous polygon. The 1.975 mm RF feed is one 0.35 mm front-layer track with no vias. The filled ground plane covered all 500 sample points across a 0.50 mm strip beneath it. Its 50 Ω target still requires an impedance check against the fabrication geometry.
- The 15 remaining DRC errors match the four-layer baseline by item: five courtyard overlaps, four U1 pad-spacing errors, four J1 locating-hole clearances and two J5 solder-mask bridges. Two courtyard overlaps follow the requested JST placement. The other three involve the mounting holes and headers. KiCad also reported 221 warnings, including 72 silkscreen overlaps and 43 footprint-library differences. The new placement added three silkscreen-overlap warnings relative to the 218-warning baseline.

## Earlier two-layer study

The study started from the two-layer floorplan at `6f8a1f8`. Each trial started with the previous trial’s routing removed. All 54 footprints stayed on the front. The USB-C receptacle, JST socket, Feather headers, U.FL jack, Tag-Connect footprint and mounting holes kept their positions and rotations.

### Six routing trials

KiCad measured these results after importing each Freerouting session and before adding ground pours. An open is a missing connection reported by KiCad. Copper length is the sum of track centerlines on both layers and excludes via barrels. Both sets used routing seeds 17, 67 and 131 in order. Pass limits and fanout settings varied. All three revised trials shared the same prerouted RF, USB and VBUS-sense connections, the restored J5 and J6 footprint keepouts, and the back-layer RF reserve. The comparison therefore measures placement and routing constraints together.

| Floorplan | Trial | Opens | Vias | Track length (mm) | Width violations |
|---|---|---:|---:|---:|---:|
| Original | A1 | 8 | 98 | 1,052.38 | 0 |
| Original | A2 | 3 | 90 | 1,172.53 | 0 |
| Original | A3 | 6 | 84 | 1,145.24 | 0 |
| Revised | B1 | 6 | 68 | 1,051.80 | 5 |
| Revised | B2 | 8 | 78 | 996.08 | 3 |
| Revised | B3 | 6 | 73 | 1,090.38 | 2 |

Every trial had zero copper shorts and zero schematic parity errors. A2 had the fewest opens. B1 used the fewest vias and kept both crystal traces on the front. B2 was shortest but left both SWD signals open. The revised placement reduced via count in every trial. It did not consistently reduce opens.

### Placement decisions

- **RF.** U1 and J5 already had a direct 1.975 mm path. The original runs narrowed part of the feed to 0.2498 mm. A1 and A2 crossed underneath it with bottom-layer signals. The revised runs reserved a 2.35 × 1.10 mm area on the back and held the front trace at 0.35 mm throughout. The target is 50 Ω. The manufacturer’s dielectric thickness and coplanar geometry determine the actual impedance. [ZGM230S data sheet, section 7](https://www.silabs.com/documents/public/data-sheets/zgm230s-datasheet.pdf)
- **Power.** U2 and its five bypass capacitors C4–C8 moved 2.65 mm toward USB. R7 and R8 moved beside the bridge’s VBUS-sense input, which had remained open in all three original trials. The charger, regulator and their local passives kept their positions.
- **USB and data.** D1 moved 2.65 mm toward the USB centerline and 0.25 mm toward the receptacle. R4–R6 moved to clear the connector breakout and serve U2. The main USB data paths from the receptacle through D1 to U2 stay on the front. The duplicated D− contact uses two vias. Across the six trials, aggregate D− copper fell from 24.82–26.01 mm to 16.08 mm. These lengths include the receptacle branches and do not measure differential skew.

### Retained two-layer board

The cleanup pass routed the adjacent U2 reset and VBUS-sense pins together. It kept the crystal traces on the front at 2.03 and 2.98 mm. VBAT and VSYS are 0.40 mm throughout. VBUS and 3V3 use narrower sections at pin escapes.

Both RF-adjacent module ground pads have a ground via 0.60 mm from the pad center. The two U.FL ground pads each have one 0.80 mm away. KiCad’s saved back-layer fill covers the full length of the feed across a 0.50 mm-wide strip. The front pour clears the U.FL mask opening. J3 pad 4 has a local solid back-layer connection where the thermal relief could only form one spoke.

KiCad reports **one open**, A0 between U1 pad 11 and J3 pad 5. The retained two-layer board has 730 track segments, 91 vias and 1,145.03 mm of track. All ground and power connections are complete. There are zero copper shorts, unassigned tracks, dangling traces, dangling vias, track-width errors or schematic parity differences. No via center falls inside an SMD pad.

A candidate A0 path crossed A5 beneath R16 and violated A2 clearance farther along the back layer. A placement test freed the R16 area and its nearby connections. A0 still had no clear two-layer path through the existing copper, so R16 kept its original position.

The 45 geometric DRC errors match the starting floorplan item for item. They comprise 30 copper-to-edge, five courtyard, four hole-clearance, four pad-clearance and two U.FL solder-mask findings. There are also 155 warnings. The open analog input and existing geometry findings remain visible in KiCad.
