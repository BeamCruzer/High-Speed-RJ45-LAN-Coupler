# High-Speed RJ45 LAN Coupler — Design Notes

## Circuit

The passive coupler connects U1 to U2 contact-for-contact across all eight Ethernet signal pins. The four routed pairs are labeled `LAN_DA_P/N`, `LAN_DB_P/N`, `LAN_DC_P/N`, and `LAN_DD_P/N` in the [schematic](../hardware/schematic.pdf). RJ45 connector ground pins connect to GND. The schematic contains no resistors, capacitors, magnetics, or active devices.

## PCB geometry and routing

- **Board outline:** 54.652 mm × 20.46 mm, defined by the outline Gerber.
- **Copper:** four layers, with signal routes on the top and bottom and GND reference copper on the inner layers.
- **Differential pairs:** routed across the center, with short length-adjustment meanders around the connector breakouts.
- **Ground copper:** stitched with vias near the edges and around connector mounting regions.
- **Connectors:** two opposing through-hole RJ45 footprints. Confirm pin assignments, shield tabs, and mechanical fit against the selected connector datasheet.

The [PCB layout PDF](../hardware/pcb-layout.pdf) shows the four layer views. The [Gerber package](../hardware/gerber.zip) contains the precise copper and drill geometry for manufacturing.

## Differential impedance design

The included [calculator screenshot](../images/impedance-calculator.png) uses a nominal 1.6 mm four-layer stackup with 1 oz outer copper, 0.5 oz inner copper, L2 as the top reference, 8 mil spacing between paired tracks, and 8 mil track-to-copper clearance. For a 100 Ω differential target, the calculator returns 8.02 mil (approximately 0.2037 mm) track width. The exported top Gerber defines a 0.20371 mm aperture among its track apertures.

These figures describe design inputs. Finished differential impedance and Ethernet data-rate performance require the manufacturer's actual stackup and suitable measurement. Confirm the controlled-impedance specification before ordering; adjust routing if the selected stackup needs a different geometry.

## Fabrication and inspection

`hardware/gerber.zip` contains top, bottom, and two inner copper layers; solder mask and silkscreen layers; the board outline; and plated, non-plated, and via drill files. Import the complete archive into a Gerber viewer to check the outline, layers, hole positions, and mask openings. The provided schematic and layout are PDF exports; no editable EasyEDA project file is included.

After assembly, verify continuity from U1 to U2 on contacts 1–8, inspect for shorts to adjacent pins and GND, and test link negotiation with the intended cables and equipment. Signal integrity compliance requires separate test equipment.
