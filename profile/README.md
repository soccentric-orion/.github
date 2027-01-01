# Orion

Open-source embedded Linux platform for **ST STM32MP1**, from [SOCCENTRIC](https://github.com/Soccentric).

Orion-OS builds the device image from meta-orion. On the device, Orion-Client uses Orion-HAL to check the hardware and reports to Orion-Server, which Orion-Dashboard displays. Orion-Configuration and Orion-Instrumentation manage the device, and Orion-HQ manages a fleet.

Start with [Orion-OS](https://github.com/soccentric-orion/Orion-OS), which builds and flashes the image. Its README lists the known gaps.

Project site: https://soccentric-orion.github.io/

## Repositories

| Repository | Purpose |
|---|---|
| [Orion-OS](https://github.com/soccentric-orion/Orion-OS) | Builds the Linux image, SDKs and update packages (Yocto, kas) |
| [meta-orion](https://github.com/soccentric-orion/meta-orion) | Yocto layer with the image recipes and board configuration |
| [Orion-HAL](https://github.com/soccentric-orion/Orion-HAL) | Hardware abstraction library and gRPC definitions (C++) |
| [Orion-Client](https://github.com/soccentric-orion/Orion-Client) | On-device client that runs hardware checks (C++) |
| [Orion-Server](https://github.com/soccentric-orion/Orion-Server) | Collects and manages test data (C++, PostgreSQL) |
| [Orion-Dashboard](https://github.com/soccentric-orion/Orion-Dashboard) | Web console for the server |
| [Orion-PySDK](https://github.com/soccentric-orion/Orion-PySDK) | Python SDK for the client |
| [Orion-Configuration](https://github.com/soccentric-orion/Orion-Configuration) | WebConfig, the on-device configuration service |
| [Orion-Instrumentation](https://github.com/soccentric-orion/Orion-Instrumentation) | On-device management and observability services |
| [Orion-HQ](https://github.com/soccentric-orion/Orion-HQ) | Fleet management |
| [Orion-Hardware-Reference-Design](https://github.com/soccentric-orion/Orion-Hardware-Reference-Design) | Reference board and enclosure |

## Licensing

Free under AGPL-3.0 for personal use, education, research and prototyping. For closed-source products, contact info@soccentric.com for a production license.

Contributions are welcome: see the [contributing guide](https://github.com/soccentric-orion/.github/blob/master/CONTRIBUTING.md). Report security problems as described in the [security policy](https://github.com/soccentric-orion/.github/blob/master/SECURITY.md), not in a public issue.
