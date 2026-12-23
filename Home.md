# CWX Compact Weather Station

<!-- ditronix-project-overview -->
CWX combines environmental sensing and an ESP32-C3 for compact weather and home-automation monitoring.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Code docs](https://docs.ditronix.net/code/CWX-Compact-Weather-Station/) · [FAQ](https://docs.ditronix.net/projects/cwx/FAQ) · [Board devices](https://docs.ditronix.net/projects/cwx/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/cwx/Updates) · [Discussions](https://github.com/DitroniX/CWX-Compact-Weather-Station/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Measurements | BME280 temperature, humidity and barometric pressure. |
| Additional sensing | Ambient light sensing and a OneWire interface. |
| Controller | ESP32-C3 with Wi-Fi and Bluetooth. |
| Power | CR123 battery or external DC, as documented for the board revision. |
| Expansion | I²C display and peripheral connections. |
<!-- /ditronix-project-at-a-glance -->

CWX is a compact environmental sensing board for workshops, greenhouses and connected projects. The current CWX3 uses an ESP32-C3 with a BME280 for temperature, humidity and pressure, and an SFH2440 ambient-light sensor.



![CWX3 compact weather station board](https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/main/Datasheets%20and%20Information/CWX3%20ESP32C3-1%20SDK%20Board.jpg)

[CWX product brochure](https://ditronix.github.io/projects/cwx/brochure/) · [Repository and firmware](https://github.com/DitroniX/CWX-Compact-Weather-Station/tree/main/Code) · [DitroniX Shop](https://ditronix.net/products/cwx)

## Start here

1. Identify your board revision. See the [[CWX3 specification|Specification-v3]], [[CWX2 specification|Specification-v2]] or [[CWX1 specification|Specification-v1]].
2. For CWX3, check the [[ESP32-C3 pin mapping|CWX3-ESP32-C3-Pin-Mapping]] and the schematic for your revision before connecting accessories.
3. Start with the [[basic sensor test|Basic-v1-Bring-Up-Test-Code]]. Confirm readings locally before setting up telemetry. Check the example against your board revision.

## Firmware examples

| Example | Purpose |
| --- | --- |
| [[Basic sensor test|Basic-v1-Bring-Up-Test-Code]] | Read sensors during bring-up. |
| [[MQTT example|Basic-v1-Bring-Up-Code---MQTT]] | Publish readings to a compatible MQTT broker. |
| [[ThingSpeak example|Basic-v1-Bring-Up-Code---ThingSpeak]] | Send readings to a ThingSpeak channel. |

MQTT and ThingSpeak are separate examples for CWX. Each requires its own configuration and credentials.

## Hardware references

- [[BME280 sensor module|Sensor-Module-BME280]]
- [[External DS18B20 temperature probe|External-DS18B20-Temperature-Sensor]]
- [[Schematic 2212-202|Schematic-2212-202]] · [[Schematic 2204-106|Schematic-2204-106]]
- [[Frequently asked questions|FAQ]]

![CWX3 compact weather station kit](https://raw.githubusercontent.com/DitroniX/CWX-Compact-Weather-Station/main/Datasheets%20and%20Information/CWX3%20ESP32C3-1%20SDK%20Kit.jpg)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.


[Graphical board diagram and printable PDF](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Board-Devices-and-Interfaces-Diagram) · [Schematic diagrams](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki/Schematic-2204-106)
