# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Schematic-Diagrams) provide the component-level wiring.

## PGEZ — 1.2505.104

<a href="https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/blob/main/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — PGEZ — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/main/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/main/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/main/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.png" alt="PGEZ board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- External I²C host controls PCA9671 ports.
- WS2812B is host-driven, not a PCA9671 port.
- 5 V → NCP167 → 3.3 V; VCC selection matters.

Schematic source: **PGEZ PCA9671 GPIO Expander Zero 1.2505.104.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 68 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/main/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/main/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| PCB1 | Pi Header | 1 | I²C devices |
| C9 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C5 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C7 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U1 | PCA9671 | 1 | I²C devices |
| D17 | Orange | 1 | Supporting circuitry and interconnect |
| R17 | 5K1 | 1 | Supporting circuitry and interconnect |
| C6 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D20 | Orange | 1 | Supporting circuitry and interconnect |
| R19 | 5K1 | 1 | Supporting circuitry and interconnect |
| C10 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D19 | WS2812B | 1 | GPIO, analogue, and local control |
| C4 | 100n 10V | 1 | Supporting circuitry and interconnect |
| J1 | Grove HY-4A | 1 | I²C devices |
| C2 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R18 | 5K1 | 1 | Supporting circuitry and interconnect |
| H4 | DNP | 1 | Supporting circuitry and interconnect |
| H3 | DNP | 1 | Supporting circuitry and interconnect |
| H2 | DNP | 1 | Supporting circuitry and interconnect |
| H1 | DNP | 1 | Supporting circuitry and interconnect |
| U2 | NCP167BMX330 | 1 | Supply and power distribution |
| SW1 | DIP04 | 1 | I²C devices |
| SW2 | DIP04 | 1 | I²C devices |
| SW3 | DIP04 | 1 | I²C devices |
| JP3 | 3P | 1 | Supporting circuitry and interconnect |
| R21 | 5K1 | 1 | I²C devices |
| R20 | 5K1 | 1 | I²C devices |
| D1 | Orange | 1 | Supporting circuitry and interconnect |
| D2 | Orange | 1 | Supporting circuitry and interconnect |
| D3 | Orange | 1 | Supporting circuitry and interconnect |
| D4 | Orange | 1 | Supporting circuitry and interconnect |
| D5 | Orange | 1 | Supporting circuitry and interconnect |
| D6 | Orange | 1 | Supporting circuitry and interconnect |
| D7 | Orange | 1 | Supporting circuitry and interconnect |
| D8 | Orange | 1 | Supporting circuitry and interconnect |
| D9 | Orange | 1 | Supporting circuitry and interconnect |
| D10 | Orange | 1 | Supporting circuitry and interconnect |
| D11 | Orange | 1 | Supporting circuitry and interconnect |
| D12 | Orange | 1 | Supporting circuitry and interconnect |
| D13 | Orange | 1 | Supporting circuitry and interconnect |
| D14 | Orange | 1 | Supporting circuitry and interconnect |
| D15 | Orange | 1 | Supporting circuitry and interconnect |
| D16 | Orange | 1 | Supporting circuitry and interconnect |
| R1 | 5K1 | 1 | I²C devices |
| R2 | 5K1 | 1 | I²C devices |
| R3 | 5K1 | 1 | I²C devices |
| R4 | 5K1 | 1 | I²C devices |
| R5 | 5K1 | 1 | I²C devices |
| R6 | 5K1 | 1 | I²C devices |
| R7 | 5K1 | 1 | I²C devices |
| R8 | 5K1 | 1 | I²C devices |
| R9 | 5K1 | 1 | I²C devices |
| R10 | 5K1 | 1 | I²C devices |
| R11 | 5K1 | 1 | I²C devices |
| R12 | 5K1 | 1 | I²C devices |
| R13 | 5K1 | 1 | I²C devices |
| R14 | 5K1 | 1 | I²C devices |
| R15 | 5K1 | 1 | I²C devices |
| R16 | 5K1 | 1 | I²C devices |
| JP1 | 2P | 1 | Supporting circuitry and interconnect |
| C3 | 22u 10V | 1 | Supporting circuitry and interconnect |
| S1 | TS-1010 | 1 | I²C devices |
| D18 | Orange | 1 | I²C devices |
| C8 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C1 | 100n 10V | 1 | I²C devices |
| JP2 | 3x16P | 1 | I²C devices |
| SJ2 | PAD-SJ1W | 1 | I²C devices |
| C11 | 100n 10V | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Schematic-Diagrams)
