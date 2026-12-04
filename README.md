# High-Speed RJ45 LAN Coupler

A compact, passive, back-to-back RJ45 coupler PCB designed to join two Ethernet cables. The four-layer board routes all four differential pairs between the two connectors and uses matched pair geometry and ground reference planes to support high-speed signal routing. Designed in EasyEDA Pro.

![Top-layer PCB layout of the RJ45 coupler](images/pcb-top.png)

## Project overview

| Item | Current design |
| --- | --- |
| Connectors | Two opposing through-hole RJ45 jacks, U1 and U2 |
| Signal paths | Eight direct, corresponding pin-to-pin connections (four differential pairs) |
| PCB | Four layers, 54.652 mm × 20.46 mm outline in the manufacturing files |
| Outer layers | Top and bottom signal routing with copper around connector mounting areas |
| Inner layers | Ground reference copper and stitching vias |
| Ground scheme | Connector ground pins connect directly to the common GND net; **no separate chassis ground or RC filter** |
| Design files | [Schematic](hardware/schematic.pdf), [PCB layout](hardware/pcb-layout.pdf), [Gerber and drill package](hardware/gerber.zip) |

The two RJ45 ports are wired directly: `LAN_DA_P/N`, `LAN_DB_P/N`, `LAN_DC_P/N`, and `LAN_DD_P/N` pass between the matching contacts. There are no active devices, magnetics, or signal-conditioning parts on the coupler PCB. The connector footprints and shield/ground connection must be checked against the exact jacks selected for assembly.

## Schematic

![Current schematic with direct RJ45 connections and common GND](images/schematic.png)

The **current schematic and PCB layout are the source of truth**. An earlier technical report describes an isolated `CHASSIS_GND` domain joined to system ground by a resistor and capacitor. That network was removed from this revision. The included [legacy technical report](docs/technical-report-legacy.pdf) records the earlier design process and should not be used as an assembly or fabrication description of the current board. The [current design notes](docs/design-notes.md) describe the files in this repository and the differences from that report.

## Four-layer layout

| Top signal layer | Bottom signal layer |
| --- | --- |
| ![Top signal routing and connector copper](images/pcb-top.png) | ![Bottom signal routing and connector copper](images/pcb-bottom.png) |

| Inner ground layer 1 | Inner ground layer 2 |
| --- | --- |
| ![First inner ground layer](images/pcb-inner-1.png) | ![Second inner ground layer](images/pcb-inner-2.png) |

The signal pairs travel across the center on the outer copper layers, using the through-hole RJ45 contacts for the layer transitions. Meanders help balance the two traces within a pair. Ground stitching vias run near the board edges. The exact physical routing and clearances can be inspected in the [PCB layout PDF](hardware/pcb-layout.pdf) or the [manufacturing archive](hardware/gerber.zip).

## Impedance planning

![JLCPCB differential-pair impedance calculator inputs and result](images/impedance-calculator.png)

The calculator screenshot records a **100 Ω differential target** for a 1.6 mm, four-layer reference stackup. Its selected configuration shows an **8.02 mil** trace width, **8 mil** pair spacing, **8 mil** trace-to-copper gap, and L2 as the top-layer reference. The top Gerber includes a 0.20371 mm (~8.02 mil) trace aperture. These are design inputs and artwork dimensions, **not a measured impedance or a verified 10 Gb/s performance result**. Actual impedance depends on the fabricator's stackup, materials, copper thickness, solder mask, and finished geometry. Confirm the stackup and impedance requirement with the PCB manufacturer before ordering.

## Files

| Path | Contents |
| --- | --- |
| [`hardware/schematic.pdf`](hardware/schematic.pdf) | Latest circuit connectivity |
| [`hardware/pcb-layout.pdf`](hardware/pcb-layout.pdf) | Four-layer layout views |
| [`hardware/gerber.zip`](hardware/gerber.zip) | Gerber artwork, board outline, plated and non-plated drill files |
| [`docs/design-notes.md`](docs/design-notes.md) | Current revision, routing, ground scheme, and fabrication notes |
| [`docs/technical-report-legacy.pdf`](docs/technical-report-legacy.pdf) | Historical report with obsolete chassis-ground/filter details |
| [`images/impedance-calculator.png`](images/impedance-calculator.png) | Reference calculator screenshot |

## Fabrication and verification

Import the Gerber and drill ZIP into a PCB viewer before ordering to check all four copper layers, board outline, holes, and solder mask. Specify a stackup compatible with the intended differential impedance, and confirm the connector footprint against the purchased RJ45 part. After assembly, check each of the eight contacts for continuity and shorts to adjacent contacts or ground. A working link at a negotiated speed and formal signal-integrity compliance require separate testing; no such result is included here.

Built by **Spandan Choudhury**.

## License

This project is available under the [MIT License](LICENSE).

## Star this project

If you like this project, please consider giving the repository a ⭐ on GitHub.
