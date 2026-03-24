# Precision Clock Mk IV

Source code for the [Precision Clock Mk IV](https://mitxela.com/projects/precision_clock_mk_iv)

## Projects

There are three firmware projects, all compiled with **STM32CubeIDE**:

| Project | MCU | Flash | Role |
|---|---|---|---|
| `mk4-time` | STM32L476RG | 192 KB | Main clock — GPS parsing, timezone lookup, time display |
| `mk4-date` | STM32L010C6 | 32 KB | Secondary display — receives date over UART from mk4-time |
| `mk4-bootloader` | STM32L476RG | 64 KB | Bootloader — performs mk4-time firmware updates from QSPI flash |

## Hardware requirements

- GPS/GNSS receiver outputting NMEA 0183 with PPS signal (tested with u-blox NEO-M8Q)
- External 16 MB QSPI flash chip (formatted FAT12/FAT16 with 4096-byte sectors)
- LSE 32.768 kHz crystal for RTC
- 7-segment multiplexed display matrices (5+5 digits for time, date shown on secondary board)

## Building

1. Open STM32CubeIDE and import each project (`mk4-time`, `mk4-date`, `mk4-bootloader`) as existing projects.
2. Build each in **Release** configuration.
3. Flash `mk4-bootloader` to the lower 64 KB of the STM32L476, then `mk4-time` starts at 0x08010000.

To produce CRC-stamped firmware images for over-the-air updates, use the scripts in `qspi/`:

```sh
# Wrap a binary with a CRC trailer
./qspi/fw-crc.sh mk4-time/Release/mk4-time.bin > fwt.bin
./qspi/fw-crc.sh mk4-date/Release/mk4-date.bin > fwd.bin
```

See [`qspi/qspi.md`](qspi/qspi.md) for full instructions including timezone data generation and disk image creation.

## QSPI flash layout

The 16 MB external flash is exposed as a USB Mass Storage device. It holds:

| File | Description |
|---|---|
| `config.txt` | User configuration (key=value, see example in `qspi/config.txt`) |
| `tzmap.bin` | ~12 MB ZoneDetect geographic timezone database |
| `tzrules.bin` | ~174 KB binary timezone rules up to year 2100 |
| `fwt.bin` | *(optional)* mk4-time firmware image — applied then ignored on next boot |
| `fwd.bin` | *(optional)* mk4-date firmware image — applied by mk4-time via UART |

## Display modes

The clock cycles through up to 19 display modes (configurable via `config.txt`):

- ISO 8601 date, ordinal date, ISO week date, DD-MM-YYYY
- Unix timestamp, Julian Date, Modified Julian Date
- Day of week, timezone offset, GPS satellite count
- Countdown/count-up timer
- Brightness debug, RTC calibration debug, battery voltage
- Custom text overlay, standby (display off)

## Timezone detection

Timezone detection is ported from [ZoneDetect](https://github.com/BertoldVdb/ZoneDetect) by Bertold Van den Bergh and uses shapefile data from [Timezone Boundary Builder](https://github.com/evansiroky/timezone-boundary-builder) by Evan Siroky.

The GPS position is used to look up the local timezone automatically. A manual override can be set in `config.txt` with `zone_override=Region/City`.

## Credits

- [ZoneDetect](https://github.com/BertoldVdb/ZoneDetect) — Bertold Van den Bergh
- [Timezone Boundary Builder](https://github.com/evansiroky/timezone-boundary-builder) — Evan Siroky
- STM32 HAL / FatFS — STMicroelectronics
