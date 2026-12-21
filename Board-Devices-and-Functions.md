# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/blob/24044850e9914939d30dfbc2ce4c07dac6add676/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.pdf?v=255bdc396a1bf389" target="_blank" rel="noopener noreferrer">Printable PDF — PGEZ — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/24044850e9914939d30dfbc2ce4c07dac6add676/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.png?v=3b6463ec586f77a5" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/24044850e9914939d30dfbc2ce4c07dac6add676/Datasheets%20and%20Information/Diagrams/pgez-Board-Devices-and-Interfaces-1.2505.104-r2.png?v=3b6463ec586f77a5" alt="PGEZ board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **PGEZ**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest schematic CAD reviewed for the diagram: **PGEZ PCA9671 GPIO Expander Zero 1.2505.104.sch**. The existing PDF export is revision 1.2504.103; use the stated revision when comparing files.

The Raspberry Pi or other I2C controller is the external host. The expander GPIOs, indicator LEDs, and address-selection switches do not constitute a separate programmable MCU.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| PCA9671 GPIO expander | Adds 16 GPIO lines accessed through I2C. Address selection and reset depend on the board configuration. | I2C; PCA9671 port transactions or compatible driver |
| WS2812B status LED | Provides an addressable RGB status indication. | LED data GPIO; use the LED driver selected by the example |
| GPIO indicator LED array | Shows the state of the connected Raspberry Pi header signals. | Direct electrical indication; no separately addressed peripheral or board firmware |

## Interface and component references

- [PCA9671 GPIO Expander](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/PCA9671-GPIO-Expander)
- [PCA9671 I2C Addresses](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/PCA9671-I2C-Addresses)
- [PGEZ GPIO Headers](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/PGEZ-GPIO-Headers)
- [PGEZ GPIO Status LEDs](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/PGEZ-GPIO-Status-LEDs)
- [PGEZ GPIO Voltage Select](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/wiki/PGEZ-GPIO-Voltage-Select)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
