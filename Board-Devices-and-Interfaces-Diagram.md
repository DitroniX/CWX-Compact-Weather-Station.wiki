# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Schematic-2204-106) provide the component-level wiring.

## CWX Compact Weather Station — 1.2409.101P

<a href="https://github.com/DitroniX/CWX-Compact-Weather-Station/blob/main/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — CWX Compact Weather Station — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/main/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/main/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/main/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2.png" alt="CWX Compact Weather Station board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- CWX3 / ESP32-C3 assembly shown.
- OneWire probes are external expansion devices.
- USB / DC → AMS1117; check battery selection.

Schematic source: **CWX3 ESP32C3 SDK v1.2409.101P.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 69 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/main/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/main/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| C5 | 100n 100V | 1 | Supporting circuitry and interconnect |
| FID1 | FIDUCIAL | 1 | Supporting circuitry and interconnect |
| FID2 | FIDUCIAL | 1 | Supporting circuitry and interconnect |
| FID3 | FIDUCIAL | 1 | Supporting circuitry and interconnect |
| R14 | 10K0 | 1 | Supporting circuitry and interconnect |
| C17 | 100n 100V | 1 | Supporting circuitry and interconnect |
| JP4 | 32A-TB | 1 | Supporting circuitry and interconnect |
| R11 | 1M0 | 1 | GPIO, analogue, and local control |
| R12 | DNP | 1 | GPIO, analogue, and local control |
| R17 | 1M0 | 1 | Supporting circuitry and interconnect |
| B1 | CR123A | 1 | Supporting circuitry and interconnect |
| PD1 | SFH2440 | 1 | GPIO, analogue, and local control |
| U1 | BME280 | 1 | I²C devices |
| U2 | ESP32-C3-MINI-1-N4 | 1 | Controller and host |
| S1 | TS6695TP  | 1 | Controller and host |
| S2 | TS6695TP  | 1 | Controller and host |
| C14 | 100n 100V | 1 | Serial interfaces and programming |
| !PGM | TP | 1 | Controller and host |
| !RST | TP | 1 | Controller and host |
| D2 | CUS08F30 | 1 | Supporting circuitry and interconnect |
| DTR | TP | 1 | Serial interfaces and programming |
| RTS | TP | 1 | Serial interfaces and programming |
| JP2 | PINHD-1X4R | 1 | I²C devices |
| C6 | 100n 100V | 1 | Supporting circuitry and interconnect |
| SJ1 | PAD-JUMPER-SMD-3 | 1 | Supporting circuitry and interconnect |
| SJ2 | PAD-JUMPER-SMD-3 | 1 | Supporting circuitry and interconnect |
| U4 | AT24C64 | 1 | I²C devices |
| C13 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C4 | 100n 100V | 1 | Supporting circuitry and interconnect |
| J1 | TYPE C | 1 | Serial interfaces and programming |
| C16 | 100n 100V | 1 | Controller and host |
| C15 | 100n 100V | 1 | Controller and host |
| R1 | 5K1 | 1 | Controller and host |
| R2 | 5K1 | 1 | Controller and host |
| R3 | 5K1 | 1 | Controller and host |
| R7 | 10K0 | 1 | I²C devices |
| R8 | 10K0 | 1 | I²C devices |
| R9 | 10K0 | 1 | Controller and host |
| R10 | 10K0 | 1 | Controller and host |
| R6 | DNP | 1 | Controller and host |
| R13 | 5K1 | 1 | Supporting circuitry and interconnect |
| R5 | 10K0 | 1 | Controller and host |
| C7 | 100n 100V | 1 | Controller and host |
| U7 | CH340K | 1 | Serial interfaces and programming |
| R15 | 5K1 | 1 | Supporting circuitry and interconnect |
| R16 | 5K1 | 1 | Supporting circuitry and interconnect |
| D1 | RGB-CC | 1 | Supporting circuitry and interconnect |
| C1 | 12pF | 1 | Supporting circuitry and interconnect |
| C3 | 12pF | 1 | Supporting circuitry and interconnect |
| X1 | 32.768kHz | 1 | Controller and host |
| R4 | 10K0 | 1 | Controller and host |
| U8 | UMH3N | 1 | Serial interfaces and programming |
| U6 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| JP3 | PINHD-1X3R | 1 | Controller and host |
| SJ3 | PAD-SJ1W-CLOSED | 1 | Controller and host |
| C18 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C20 | 10u | 1 | Supporting circuitry and interconnect |
| SJ4 | PAD-SJ1W | 1 | Serial interfaces and programming |
| U5 | AMS1117 3V3 | 1 | Supply and power distribution |
| C19 | 10u 16V | 1 | Supporting circuitry and interconnect |
| C12 | 100n 100V | 1 | GPIO, analogue, and local control |
| C21 | 100n 100V | 1 | Supporting circuitry and interconnect |
| JP1 | PINHD-1X4R | 1 | I²C devices |
| C2 | 100n 100V | 1 | Supporting circuitry and interconnect |
| 3V3 | TP | 1 | Supporting circuitry and interconnect |
| VBAT | TP | 1 | Supporting circuitry and interconnect |
| VIN | TP | 1 | Supporting circuitry and interconnect |
| D3 | CUS08F30 | 1 | Supporting circuitry and interconnect |
| SJ5 | PAD-SJ1W | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Schematic-2204-106)
