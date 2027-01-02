# Orion

Open-source embedded Linux platform for **STM32MP1**, from [SOCCENTRIC](https://github.com/Soccentric). It covers the whole path from board to fleet: Yocto image, hardware abstraction layer, on-device services, test server, dashboard, Python SDK and cloud management.

**Project site:** https://soccentric-orion.github.io/ · **Target:** STMicroelectronics STM32MP1; the default board is the STM32MP157F-DK2

## Start here

| If you want to | Go to |
|---|---|
| Build and flash an image | [Orion-OS: getting started](https://github.com/soccentric-orion/Orion-OS/blob/master/docs/getting-started.md) |
| Use or extend the hardware APIs | [Orion-HAL: getting started](https://github.com/soccentric-orion/Orion-HAL/blob/master/docs/getting-started.md) |
| Collect and view test results | [Orion-Server: getting started](https://github.com/soccentric-orion/Orion-Server/blob/master/docs/getting-started.md) |
| Script a board from Python | [Orion-PySDK: getting started](https://github.com/soccentric-orion/Orion-PySDK/blob/master/docs/getting-started.md) |
| Look at the board design | [Orion-Hardware-Reference-Design](https://github.com/soccentric-orion/Orion-Hardware-Reference-Design) |

## How it fits together

```mermaid
flowchart LR
  PySDK["Orion-PySDK"] -->|gRPC| Client["Orion-Client"]
  Client["Orion-Client"] -->|gRPC results| Server["Orion-Server"]
  Dashboard["Orion-Dashboard"] -->|REST| Server["Orion-Server"]
  Client["Orion-Client"] -->|built on| HAL["Orion-HAL"]
```

Only connections confirmed in the code are drawn. Server and PySDK generate their gRPC code from the HAL `protos/`, and `Orion-OS` builds the image through `meta-orion`.

## Repositories

### Image build

| Repository | What it does |
|---|---|
| [Orion-OS](https://github.com/soccentric-orion/Orion-OS) | Yocto/kas build that produces the Linux image, SDK and SWUpdate (OTA) packages |
| [meta-orion](https://github.com/soccentric-orion/meta-orion) | Yocto layer with the Orion recipes and images. It builds HAL, Client, Configuration |

### On the device

| Repository | What it does |
|---|---|
| [Orion-HAL](https://github.com/soccentric-orion/Orion-HAL) | C++ hardware abstraction and validation library; holds the Protobuf/gRPC contracts (`protos/`) |
| [Orion-Client](https://github.com/soccentric-orion/Orion-Client) | C++ daemon on the board: runs hardware tests through the HAL, streams results to the server and serves `HalService` |
| [Orion-Configuration](https://github.com/soccentric-orion/Orion-Configuration) | WebConfig: on-device configuration daemon (`webconfigd`) with a web UI |
| [Orion-Instrumentation](https://github.com/soccentric-orion/Orion-Instrumentation) | On-device management and observability: the `istate` hub and its spoke daemons |

### Server, tools and fleet

| Repository | What it does |
|---|---|
| [Orion-Server](https://github.com/soccentric-orion/Orion-Server) | C++ backend that collects results from devices and stores them in PostgreSQL |
| [Orion-Dashboard](https://github.com/soccentric-orion/Orion-Dashboard) | Next.js operator console for runs, results, logs and reports |
| [Orion-PySDK](https://github.com/soccentric-orion/Orion-PySDK) | Typed Python client (`orion-sdk`) for running hardware tests from your own machine |
| [Orion-HQ](https://github.com/soccentric-orion/Orion-HQ) | Fleet management: API, agent gateway and web app |

### Hardware

| Repository | What it is |
|---|---|
| [Orion-Hardware-Reference-Design](https://github.com/soccentric-orion/Orion-Hardware-Reference-Design) | STM32MP157F panel HMI and industrial gateway with enclosure, revision A (KiCad, FreeCAD) |

### Website

| Repository | What it is |
|---|---|
| [soccentric-orion.github.io](https://github.com/soccentric-orion/soccentric-orion.github.io) | Source of the project site |

## Current status

- No device-side client for Orion-HQ has been confirmed yet.
- Orion-OS includes the Orion-Instrumentation layer but does not yet add the package to an image.

## Contributing and support

- **Bugs and ideas:** open an issue in the repository concerned, before starting significant work.
- **Pull requests:** fork, branch from `master`, keep each one to a single change, and say how you tested it. See the [contributing guide](https://github.com/soccentric-orion/.github/blob/master/CONTRIBUTING.md). SOCCENTRIC may ask you to sign a contributor license agreement before merging.
- **Security problems:** do not open a public issue. Follow the [security policy](https://github.com/soccentric-orion/.github/blob/master/SECURITY.md).
- **Contact:** hello@soccentric.com

## License

Free under AGPL-3.0 for personal use, education, research and prototyping; for closed-source products, contact info@soccentric.com for a production license. Software is dual licensed: [AGPL-3.0-only](https://github.com/soccentric-orion/.github/blob/master/LICENSE), or a [proprietary license](https://github.com/soccentric-orion/.github/blob/master/LICENSE-PROPRIETARY.md) for use on other terms, such as keeping your source closed. The hardware design repositories state their own license. Third-party code keeps its own license.
