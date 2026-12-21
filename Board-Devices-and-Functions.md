# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/CWX-Compact-Weather-Station/blob/75e76823fb19f54132d5e61c52663b6c6dbbbb75/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2.pdf?v=54705f056b75b866" target="_blank" rel="noopener noreferrer">Printable PDF — CWX Compact Weather Station — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/75e76823fb19f54132d5e61c52663b6c6dbbbb75/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2.png?v=4d302659b84862c6" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/75e76823fb19f54132d5e61c52663b6c6dbbbb75/Datasheets%20and%20Information/Diagrams/cwx-Board-Devices-and-Interfaces-1.2409.101P-r2.png?v=4d302659b84862c6" alt="CWX Compact Weather Station board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **CWX Compact Weather Station**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **CWX3 ESP32C3 SDK v1.2409.101P Schematic.pdf** (1 sheet).

This reference describes CWX3. Earlier ESP8266 CWX revisions have separate schematics and pin mappings. A sensor named in an example is not automatically fitted to the CWX3 board.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C3 | Runs the application and reads the board sensors. | ESP32-C3 framework; peripheral GPIO, I2C, and UART APIs |
| BME280 | Measures relative humidity, barometric pressure, and local sensor temperature. | I2C; BME280 driver |
| SFH2440 light sensor | Converts incident light into the analogue light-sensing signal. | MCU ADC input; application scaling and calibration rather than an I2C library |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| Discrete RGB/status LEDs | Provide local firmware and power indications. | Individual GPIO levels or PWM for software-controlled channels; supply LEDs need no driver |

## Interface and component references

- [CWX3 ESP32‐C3 Pin Mapping](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/CWX3-ESP32%E2%80%90C3-Pin-Mapping)
- [External DS18B20 Temperature Sensor](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/External-DS18B20-Temperature-Sensor)
- [Schematic 2204 106](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Schematic-2204-106)
- [Schematic 2212 202](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Schematic-2212-202)
- [Sensor Module BME280](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Sensor-Module-BME280)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/CWX-Compact-Weather-Station/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
