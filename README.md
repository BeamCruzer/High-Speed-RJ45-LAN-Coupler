# High-Speed RJ45 LAN Coupler

A compact four-layer PCB for connecting two RJ45 Ethernet cables back-to-back. The design routes all four differential pairs across the board with a 100 Ω differential impedance target, short signal paths, and ground reference layers. Designed in EasyEDA Pro.

![Top copper layout of the RJ45 coupler](images/pcb-top.png)

## Design at a glance

| Feature | Specification |
| --- | --- |
| Connectors | Two opposing through-hole RJ45 jacks (U1 and U2) |
| Ethernet signals | Eight direct pin-to-pin paths forming four differential pairs |
| PCB | Four copper layers, 54.652 mm × 20.46 mm |
| Signal layers | Top and bottom copper |
| Reference layers | Two inner GND planes with stitching vias |
| Impedance target | 100 Ω differential |
| Manufacturing files | [Gerber and drill archive](hardware/gerber.zip) |

## Schematic

![RJ45 coupler schematic exported from the project PDF](images/schematic.png)

The image above is cropped directly from the [EasyEDA schematic PDF](hardware/schematic.pdf). U1 contacts 1–8 connect to the corresponding U2 contacts, carrying `LAN_DA_P/N`, `LAN_DB_P/N`, `LAN_DC_P/N`, and `LAN_DD_P/N`. The connector ground pins connect to GND. The PCB is a passive interconnect with no active circuitry or filter components.

## PCB layout

| Top copper | Bottom copper |
| --- | --- |
| ![Top layer routing](images/pcb-top.png) | ![Bottom layer routing](images/pcb-bottom.png) |

| Inner layer 1 | Inner layer 2 |
| --- | --- |
| ![First inner GND layer](images/pcb-inner-1.png) | ![Second inner GND layer](images/pcb-inner-2.png) |

The outer layers carry the paired routes between the connectors. Short meanders adjust pair lengths around the RJ45 pin breakouts, while the internal GND copper provides a reference for the signals. See the [PCB layout PDF](hardware/pcb-layout.pdf) for all four views and the [design notes](docs/design-notes.md) for dimensions and fabrication details.

## Differential impedance

![Impedance calculator configuration](images/impedance-calculator.png)

The calculator configuration targets **100 Ω differential** on a nominal 1.6 mm four-layer stackup. It specifies **8 mil pair spacing**, **8 mil trace-to-copper clearance**, and **8.02 mil trace width** for the selected top-layer geometry. The top copper Gerber includes a corresponding 0.20371 mm trace aperture. The target depends on the actual manufacturer stackup and has not been verified by impedance measurement.

## Project files

| File | Description |
| --- | --- |
| [Schematic PDF](hardware/schematic.pdf) | Electrical connections and RJ45 pinout |
| [PCB layout PDF](hardware/pcb-layout.pdf) | Four-layer routing and copper views |
| [Gerber ZIP](hardware/gerber.zip) | Copper, mask, silkscreen, outline, and drill data |
| [Design notes](docs/design-notes.md) | Layout and fabrication reference |
| [Impedance calculation image](images/impedance-calculator.png) | Stackup and trace geometry inputs |

## Fabrication notes

Verify the Gerber layers, drill files, 54.652 mm × 20.46 mm outline, and RJ45 footprint against the chosen connectors before fabrication. Confirm the manufacturer's four-layer stackup for controlled impedance. After assembly, check continuity for all eight contacts and check for shorts between neighboring pins.

## License

This project is available under the [MIT License](LICENSE).

## Star this project

If you like this project, please consider giving the repository a ⭐ on GitHub.
