# Current design notes: High-Speed RJ45 LAN Coupler

## Revision authority

These notes describe the **August 2026 schematic, PCB layout, and Gerber export** in this repository. The July technical report covers an earlier version. Where they differ, use the current schematic and PCB manufacturing files. The older report remains in `technical-report-legacy.pdf` for design history.

## Electrical connection

The board is a passive eight-contact RJ45-to-RJ45 interconnect. The current schematic connects U1 and U2 contacts 1–8 directly, preserving four pairs labeled `LAN_DA_P/N`, `LAN_DB_P/N`, `LAN_DC_P/N`, and `LAN_DD_P/N`. Connector ground connections are on a **single GND net**. There is no `CHASSIS_GND` net and no series, parallel, or RC filter between a chassis net and system ground. There are no resistors or capacitors in the current circuit.

The specific shield/tab configuration depends on the actual RJ45 connector; compare its mechanical and electrical datasheet with the schematic and footprint before fabrication or assembly.

## Board and routing

- **Outline:** 54.652 mm × 20.46 mm, read from the board-outline Gerber rectangle.
- **Layers:** four copper layers in the Gerber package: top, inner 1, inner 2, and bottom.
- **Signal paths:** paired top/bottom outer-layer traces between U1 and U2, with short serpentine sections for local length compensation. The connector's through-hole contacts provide transitions; the routed signal artwork does not use intermediate signal vias.
- **Reference copper:** inner ground layers and localized copper around the connectors; edge and local ground stitching vias appear in the PCB views.
- **Ground topology:** the current copper is assigned to GND. Do not reproduce the old isolated chassis pour, discharge bus, 1 MΩ resistor, or 2 kV capacitor from the earlier report.

The exported artwork is the final geometry reference. The PDF renders are useful for inspection, while the Gerbers and Excellon files are the manufacturing inputs.

## Impedance calculation and limits

The included JLCPCB calculator screenshot selects a nominal 1.6 mm four-layer stackup, 1 oz outer copper, 0.5 oz inner copper, L2 as the top reference, an 8 mil intra-pair gap, an 8 mil trace-to-copper gap, and a 100 Ω differential target. It returns 8.0200 mil width. The top copper Gerber defines an approximately 0.20371 mm (8.02 mil) aperture. This matches the nominal width, but it does not establish the impedance of every trace segment or any finished PCB.

The historical report states different inner copper weight and dielectric height values in places, and its assertion of 10G compliance is not substantiated by test data here. Request the manufacturer's actual stackup and controlled-impedance review. If the stackup differs, update the routing widths and clearances before ordering. Connector performance, pair skew, insertion loss, return loss, and crosstalk need appropriate measurement for any claimed data rate.

## Manufacturing package

`hardware/gerber.zip` includes top, bottom, and two inner copper layers, top/bottom solder mask and silkscreen, board outline, plated and non-plated drills, and via drills. Review the full import in a Gerber viewer, including connector hole placement, board size, solder mask openings, and net-related drill assumptions. The archive is not a native EasyEDA editable project; the supplied schematic and layout are PDFs.

## Revision differences from the historical report

| Topic | Current schematic/layout | Historical report |
| --- | --- | --- |
| Ground | One common GND net at connector ground pins | Isolated `CHASSIS_GND` and system GND |
| Filter parts | None | 1 MΩ resistor and 2 kV capacitor bridge |
| Discharge bus | No separate chassis-ground bus | Chassis-ground discharge bus described |
| Stackup evidence | Calculator screenshot: 1 oz outer, 0.5 oz inner; manufacturing stackup still to confirm | Describes 1 oz on all layers and conflicting dielectric values |

This comparison concerns the provided design artifacts. It does not claim a fabricated board has passed Ethernet compliance tests.
