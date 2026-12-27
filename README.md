# bootloader

## Overview

A bare-metal A/B bootloader for the NUCLEO-F767ZI (STM32F767ZI). It keeps two application slots, takes signed images over the ST-LINK virtual COM port with HWLINK, boots new images on trial and rolls back if they are not confirmed.

## How it fits

![How bootloader fits in](docs/diagrams/system.drawio.svg)

The five demo applications, `factory-firmware` and `validation-firmware` run under it and use its host tools. `bootloader-gui` builds and flashes it, `factory-station` uses `bootctl.py`, and `validation-gui` updates firmware through it over HWLINK.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
