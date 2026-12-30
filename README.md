# Panasonic ducted AC in Home Assistant: isolated R1/R2 bus interface

An isolated ESP32-C3 interface that lets Home Assistant read and control an older Panasonic ducted air conditioner over its two-wire wall-controller bus (R1/R2, also called A/B), alongside the existing wall controller.

This repo is a **build log and set of build documents**. The protocol work and the ESPHome component come from Hugo's project, **[hugojm/panasonic-rd-bus](https://github.com/hugojm/panasonic-rd-bus)**. Start there for how the bus works. What this repo adds:

- The isolated design from Hugo's `docs/hardware.md`, **built and tested** for the first time, on a breadboard and then soldered on an Adafruit Perma-Proto half-size board, with hole-by-hole layouts for both.
- **Measurements** from a second unit family (CS-F50MD1E5 / CU-L50DBE5 with a CZ-RD513C controller).
- **Component additions:** controller temperature, a filter-status fix for this unit, and ECO, odour-wash and indoor-status sensors. These are offered upstream to Hugo, and are included here until merged.

![Breadboard prototype and finished soldered board](photos/both-builds.jpg)

## Status

| | |
|---|---|
| Receive | ✅ 0 bad frames over hours of logs |
| Transmit | ✅ temperature, fan and power commands from Home Assistant, accepted by the wall controller |
| Wall controller | stays on **MASTER**; the ESP32 answers bus slot `0x81` |
| Power | 5 V USB supply (bus power isn't practical on this unit, see below) |

Tested 30 December 2026.

![The soldered board installed](photos/installed.jpg)

## Tested system

- Indoor unit **CS-F50MD1E5**, outdoor **CU-L50DBE5** (ducted, about 2009)
- Wall controller **CZ-RD513C**, wired to the indoor unit's CN-REM header, MASTER/SLAVE switch on MASTER
- ESP32-C3-Zero (Waveshare), ESPHome 2026.12.3

![Back of the CZ-RD513C wall controller: R1/R2 terminals and MASTER/SLAVE switch](photos/wall-controller-terminals.jpg)

Another owner has reported the same results with a **CS-F50DD1E5** indoor unit and the same outdoor unit ([hugojm/panasonic-rd-bus#1](https://github.com/hugojm/panasonic-rd-bus/issues/1)).

## The circuit

Hugo's isolated design, with the values that worked here:

- **Receive:** bridge rectifier → 1 kΩ → **7.5 V zener (1N5236B)** → H11L1 LED. H11L1 output to GPIO4 with a 4.7 kΩ pull-up to 3V3.
- **Transmit:** GPIO5 → 220 Ω → 6N137 → BC547 → 2N7000 → **R_TX = 500 Ω (two 1 kΩ in parallel)** across the bus.
- **Isolation:** the RECOM RBE-0505S powers the bus side; the two optocouplers carry the signals. The only connections across the isolation gap are the converter and the optocouplers.

| Part | Value |
|---|---|
| Optocouplers | H11L1 (receive), 6N137 (transmit) |
| DC-DC | RECOM RBE-0505S |
| Bridge | W04MG |
| Zener | 1N5236B, 7.5 V |
| Transistors | BC547, 2N7000 |
| R_TX | 2 × 1 kΩ in parallel |
| Others | 220 Ω, 1 kΩ × 2, 4.7 kΩ × 3, 100 nF × 2 |

## Build documents

| Layout | Read on GitHub | Image |
|---|---|---|
| Full-size breadboard (prototype) | [docs/breadboard-layout.md](docs/breadboard-layout.md) | ![breadboard](docs/images/breadboard-layout.png) |
| Perma-Proto half-size (soldered) | [docs/perma-proto-layout.md](docs/perma-proto-layout.md) | ![perma-proto](docs/images/perma-proto-layout.png) |

Each page has the full part and jumper tables, orientation checks, build order and tests. The same content is also available as single styled web pages ([breadboard](docs/breadboard-layout.html), [Perma-Proto](docs/perma-proto-layout.html)) to download and print. Every hole in the Perma-Proto layout was checked by script against the tested circuit.

| Breadboard prototype | Soldered, top | Soldered, underside |
|---|---|---|
| ![Breadboard prototype](photos/breadboard-top.jpg) | ![Soldered board, top](photos/soldered-top.jpg) | ![Soldered board, underside](photos/soldered-underside.jpg) |

The ESP32-C3's unused pin row was clipped so it sits flat on the Perma-Proto:

![ESP32-C3 with its unused pin row clipped](photos/esp32-pin-clipping.jpg)

### Easy mistakes (all made once)

- **ESP32 placed one row out:** its LED lit steady red and it did nothing. Check that 5V lands where the layout says.
- **BC547 and 2N7000 facing the same way:** their leg orders differ, so on the Perma-Proto they face opposite ways.
- **Zener reversed:** the band goes towards the 1 kΩ. Reversed, the receiver sees nothing.
- **Bridge leads out of order.**
- **H11L1 (6 pins) in the wrong end of an 8-pin socket.**

## Firmware

[esphome/esp32-c3-aircon.yaml](esphome/esp32-c3-aircon.yaml) is the working config. It uses the component in [esphome/components](esphome/components) (Hugo's `panasonic_rd` plus the additions below). Copy `secrets.example.yaml` to `secrets.yaml` and fill it in.

First flash over USB from [web.esphome.io](https://web.esphome.io) (Chrome or Edge), then over Wi-Fi after that.

| Climate card | Device entities |
|---|---|
| ![Home Assistant climate card](photos/ha-climate-card.png) | ![ESPHome device page in Home Assistant](photos/ha-device-page.png) |

The logs show every frame, the 15-second bus statistics and each transmitted command:

![ESPHome logs: frames, stats with 0 bad, and an echoed command](photos/esphome-logs.png)

### Component additions

| Option | What it does |
|---|---|
| `room_temperature` | The wall controller's own temperature reading (register `0x48`), also shown as the climate card's current temperature. `room_temperature_scale` and `room_temperature_offset` adjust it if needed. |
| `eco`, `odour_wash` | Read-only status from register `0x4B` (bit 0 and bit 3) |
| `indoor_status` | First byte of indoor-unit register `0x70` (diagnostic; meaning not yet known) |
| filter fix | The indoor unit's `E1` status frame has an odd length on this unit, so the stock parser skipped it and the filter sensor stayed Unknown. |

Details in [docs/findings.md](docs/findings.md).

## Measurements

All voltages are **multimeter** readings, which average the 19 kHz carrier. A scope shows a higher idle level (see Hugo's notes).

| | |
|---|---|
| Bus, aircon off, controller only | 11.56 V |
| Bus, aircon running, controller only | 11.31 V |
| Bus, aircon running, controller + this board | 11.25 V (board adds about 0.06 V of load) |
| Bus, open circuit (controller disconnected) | 21.2 V |
| Controller current | 7–9 mA idle, 14–16 mA running, about 22 mA at switch-on |
| H11L1 LED current (volts across the 1 kΩ) | about 1.5 mA average |
| Carrier / bit time measured by the ESP32 | 18,860 Hz / 2,060 µs |
| Poll cycle | `80 81 90 … 9F`, about 2.7 s; slot `81` unused by the existing devices |

### Findings worth knowing

- **R_TX:** with 1 kΩ, frames were echoed correctly but the indoor unit ignored them. With 500 Ω, commands work. This matches Hugo's advice to start at 1 kΩ and go lower, and [ItsAbishak's result (680 Ω)](https://github.com/hugojm/panasonic-rd-bus/issues/1).
- **Timing:** this unit family runs about 2–3% slower than Hugo's W18BD3P. Both the measured values and Hugo's defaults (19,300 Hz, 2,000 µs) worked for transmit.
- **Bus power:** the bus supply is weak (21 V open circuit, pulled down to about 11.5 V by the controller's 8 mA). An ESP32 on Wi-Fi needs tens of mA continuously, so use a 5 V supply.

## Safety

The bus is low-voltage, but it comes from the indoor unit's control board. Turn the aircon off at the breaker while changing wiring, never short R1 and R2 together, and keep the original wall controller connected. Use at your own risk.

## Credits

- **Hugo** ([hugojm/panasonic-rd-bus](https://github.com/hugojm/panasonic-rd-bus)): protocol decode, ESPHome component and the isolated design.
- **majid2** (Home Assistant community forum): logic-analyser captures from his CS-F50DD1E5 and early decoding work on this unit family. We were comparing notes and waiting on oscilloscope measurements when Hugo published his decode, which reached the same conclusions.
- Earlier decoding work and discussion on the Home Assistant community forum.

MIT licensed. See [LICENSE](LICENSE).
