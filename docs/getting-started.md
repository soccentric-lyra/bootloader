# Getting started

## Prerequisites

- Docker and GNU make
- A NUCLEO-F767ZI board
- A native C compiler and Python 3 with pytest for `make test` (or use `make docker-test`)

## Build

```bash
scripts/build.sh   # build inside the stm32-dev container
```

## Run

```bash
make flash    # flash build/boot.elf over SWD
make serial
```

## Test

```bash
make test          # host, Python and contract tests
make docker-test   # the same inside the dev image
```

## Troubleshooting

- The default build trusts the published development signing key; generate a product key before shipping.
- On Windows with Docker Desktop, targets that need the ST-LINK over USB (flashing over SWD, debug, serial) cannot run in the container.
- On Windows `make test-python` needs a pseudo-terminal, so it runs on Linux or macOS only.
