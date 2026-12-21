# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Schematic-Diagrams) provide the component-level wiring.

## PGEZ — 1.2505.104

<a href="https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/blob/24044850e9914939d30dfbc2ce4c07dac6add676/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.pdf?v=255bdc396a1bf389" target="_blank" rel="noopener noreferrer">Printable PDF — PGEZ — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/24044850e9914939d30dfbc2ce4c07dac6add676/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.svg?v=16401af3b9f18f51" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/24044850e9914939d30dfbc2ce4c07dac6add676/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.png?v=3b6463ec586f77a5" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/24044850e9914939d30dfbc2ce4c07dac6add676/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.png?v=3b6463ec586f77a5" alt="PGEZ board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- External I²C host controls PCA9671 ports.
- WS2812B is host-driven, not a PCA9671 port.
- 5 V → NCP167 → 3.3 V; VCC selection matters.


## Related references

- [Board devices and functions](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Schematic-Diagrams)
