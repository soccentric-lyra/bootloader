# bootloader

A/B bootloader for the STM32F767ZI on the NUCLEO-F767ZI board.

It keeps two application slots, one in each flash bank. New images arrive over the ST-LINK virtual COM port, are checked against a signing key, and start on trial. If an image does not confirm itself within three starts, the bootloader returns to the last confirmed one. All Lyra firmware runs under it, and the host tools here sign and upload that firmware.

## Features

- Two 976 KB slots; the same application binary runs from either one through the bank swap
- Images signed with ECDSA P-256; the signed header is checked before an update erases the slot
- SHA-256 of the image is checked against the signed header
- Anti-rollback counter in the signed header
- Trial start with watchdog, and automatic rollback after three unconfirmed starts
- Append-only metadata records, so an interrupted update does not lose the working slot
- Updates over the HWLINK serial protocol at 115200 or 921600 baud
- Host tools to sign images, update boards, build a factory image and provision a blank board
- Build fails if the bootloader is larger than 32 KB

## Status

A debug log recorded from a board is in the [overview](docs/overview.md). It shows version 0.1.0 checking both slots and starting a confirmed application. The host C tests, the Python tests and the contract check pass on Linux. No other bench results are recorded.

Known limits:

- **The default build trusts a published development key.** Replace it before you ship anything.
- Signing protects updates and the start-up check. It does not stop someone with debug (SWD) access from replacing the bootloader, because read-out protection is not set.

## Requirements

- NUCLEO-F767ZI board with its on-board ST-LINK
- A Linux host with Docker (usable without `sudo`), GNU Make and Git
- Python 3 with `pyserial` and `cryptography` for the host tools
- A C compiler and `pytest` for `make test`, or use `make docker-test`

## Quick start

```bash
git clone https://github.com/soccentric-lyra/bootloader.git
cd bootloader
make setup    # check Docker; installs it if it is missing
make build    # the first run creates the container image
```

Prepare a new board once. **This erases its whole flash** and sets the dual-bank option bytes that the bootloader needs:

```bash
tools/provision.sh
```

On a board that is already provisioned, `make flash` writes only the bootloader and verifies it.

Then sign an application image and install it:

```bash
python3 -m pip install -r tools/requirements.txt
tools/mkimage.py --sign app.img --key keys/dev-signing-key.pem \
    --security-counter 3 --output app-signed.img
tools/bootctl.py update app-signed.img --activate --wait
tools/bootctl.py info
```

`make flash` in each application repository does the signing and upload for you.

## Usage

### Start-up

At reset the bootloader listens for a host for 500 ms, then starts the active slot. Hold the blue user button B1 during reset to stay in update mode.

| Port | Setting | Content |
|---|---|---|
| ST-LINK virtual COM port (USART3) | 115200 8N1 | HWLINK, a binary protocol used by the host tools |
| PG14, Arduino pin D1 (USART6) | 115200 8N1 | Readable debug log; needs a USB serial adapter |

### Flash layout

| Address | Size | Content |
|---|---|---|
| `0x08000000` | 32 KB | Bootloader |
| `0x08008000` | 16 KB | Slot A metadata |
| `0x0800C000` | 976 KB | Slot A |
| `0x08104000` | 16 KB | Identity and factory data |
| `0x08108000` | 16 KB | Slot B metadata |
| `0x0810C000` | 976 KB | Slot B |

Applications are always linked for `0x0800C000`.

### Signing key

Create a product key outside this repository and build the bootloader with its public half. [keys/README.md](keys/README.md) gives the commands. Keep the private key out of Git. Once an image with a higher security counter is confirmed, images with a lower counter are refused, so raise it only for security fixes.

### Build options

| CMake option | Default | Purpose |
|---|---|---|
| `BOOT_SIGNING_KEY_SOURCE` | `keys/dev_pubkey.c` | Public key that the bootloader trusts |
| `BOOT_SIGNED_IMAGES` | `ON` | `OFF` also accepts unsigned images; bench use only |
| `BOOT_DEBUG_UART` | `ON` | Debug log on USART6 |

### Host tools

| Tool | Purpose |
|---|---|
| `tools/bootctl.py` | `info`, `update`, `activate`, `enter`, `wait`, `catch`, `reset` and `set-baud` over serial |
| `tools/mkimage.py` | Wrap, sign and inspect images, create keys, build a factory HEX file |
| `tools/provision.sh` | Set option bytes, erase the flash and write the bootloader over SWD |

[tools/README.md](tools/README.md) has more examples.

## Commands

| Command | Purpose |
|---|---|
| `make build` | Build `build/boot.elf` and check the host tools |
| `make rebuild` | Clean, then build |
| `make flash` | Build, write the bootloader over SWD, verify and reset |
| `make erase` | Erase the whole flash, **without asking** |
| `make reset` | Reset the board |
| `make probe` | Detect the ST-LINK and the chip |
| `make debug` | Build, load and open GDB at reset |
| `make serial` | Open the ST-LINK serial port |
| `make lint` | Run clang-tidy; `make lint-strict` fails on any finding |
| `make size` | Show the firmware size |
| `make package-hwlink` | Package the protocol files for other repositories |
| `make image` | Build the container image again |
| `make help` | List the main targets |

Set `NATIVE=1` to run OpenOCD and GDB on the host, or `BUILD_TYPE=Debug` for a debug build. On Windows with Docker Desktop, commands that need the ST-LINK over USB do not work in the container.

## Testing

```bash
make test          # host C tests, Python tests and contract check
make docker-test   # the same in the container
```

The C tests run the image, metadata, slot selection and update code against a simulated flash. The Python tests run `bootctl.py` against a simulated bootloader. The contract check compares the flash layout and protocol across the code and tools.

The container image name `stm32-dev` is shared with other Lyra repositories, and some of them build it without `pytest`. If `make docker-test` reports it missing, run `make image` here.

## Repository layout

| Path | Contents |
|---|---|
| `src/app/` | Start-up flow, slot selection, update and hand-over |
| `src/bsp/` | Clock, flash, serial ports, watchdog and fault handler |
| `src/common/` | Flash layout, image and metadata code, CRC-32 and SHA-256 |
| `src/protocol/` | HWLINK framing and message handling |
| `protocol/` | HWLINK message schema |
| `tools/` | Host tools |
| `keys/` | Development signing key and instructions |
| `tests/` | Host C tests and Python tests |
| `docker/`, `scripts/`, `ci/` | Build container, build scripts, release packaging |

## How it fits

![How bootloader fits in](docs/diagrams/system.drawio.svg)

The five demo applications, `factory-firmware` and `validation-firmware` run under it and use its host tools. `bootloader-gui` builds and flashes it, `factory-station` uses `bootctl.py`, and `validation-gui` updates firmware through it over HWLINK.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [Signing keys](keys/README.md)
- [Host tools](tools/README.md)
- [Source layout](src/README.md)
- [HWLINK schema](protocol/README.md)
- [Build container](docker/README.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
