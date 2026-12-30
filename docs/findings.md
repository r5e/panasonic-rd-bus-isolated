# Bus findings on a CS-F50MD1E5 + CZ-RD513C

All from logs of this unit, decoded by the `panasonic_rd` component. Frame format, checksums and polling follow Hugo's [protocol notes](https://github.com/hugojm/panasonic-rd-bus/blob/main/docs/protocol.md).

## Frames seen

| Frame | From | When | Example |
|---|---|---|---|
| `E3 0A 6B 30 30 30 30 48 hi lo 4B 2x cs` | wall controller | every 60 s, sent 3× | `E3 0A 6B 30 30 30 30 48 03 05 4B 20 2D` |
| `E3 0C 60 2x 61 2x 62 2x 63 28 64 2x 49 20 cs` | wall controller | after the record above, sent 3× | `E3 0C 60 21 61 22 62 28 63 28 64 26 49 20 05` |
| `E3 0C 65 20 61 2x 62 2x 64 2x 63 28 4B 2x cs` | indoor unit | about every 3 min | `E3 0C 65 20 61 22 62 29 64 26 63 28 4B 20 7E` |
| `E1 07 66 2x 53 04 70 hh ll cs` | indoor unit | about every 3 min | `E1 07 66 20 53 04 70 00 00 4B` |
| `E3 02 rr vv cs` | wall controller (button) or the ESP32 | on change, controller sends 3× | `E3 02 62 03 36` |

In periodic frames, values are offset by `0x20` (`21` = 1). Single-register frames (`E3 02 …`) use raw values.

## Registers

| Reg | Meaning | Values on this unit |
|---|---|---|
| `60` | power | `00` off, `01` on |
| `61` | mode | `01` heat, `02` cool, `03` fan, `04` dry, `08` auto |
| `62` | fan | `01` high, `02` medium, `03` low, `08` auto. The indoor unit reports auto with the running speed in the low bits (`29` = auto, running high) |
| `63` | vane | always `28` (8); no swing on this ducted unit |
| `64` | setpoint | °C = 16 + value, `00`–`0F` (16–31 °C) |
| `48` | **wall controller temperature** | two half-bytes: `(hi << 4 | lo) × 0.5 °C` |
| `4B` | **flags** | bit 0 = ECO, bit 3 = odour wash |
| `66` | filter | `20` = clean (in the `E1` frame) |
| `70` | **indoor status**, two bytes | `00 00` normally; `04 00` seen a few seconds after Heat was selected (perhaps a hot-start flag, unconfirmed) |
| `49` | unknown | always `20` |
| `53` | unknown | always `04` |

### Register 48: temperature

Confirmed by heating the wall controller with a hair dryer while a reference sensor sat next to it:

| Bytes | Reading | Reference sensor |
|---|---|---|
| `03 05` | 26.5 °C | 24.9–25.3 °C (at rest) |
| `03 0C` | 30.0 °C | 26.9 °C |
| `05 01` | 40.5 °C | 30.2 °C |
| `06 08` | 52.0 °C (peak, direct heat) | 36.3 °C |
| `04 0E` | 39.0 °C | 33.5 °C (cooling) |

The second byte never exceeded `0F`, which confirms the half-byte format. At rest the reading is about 1–1.5 °C above room temperature, as expected from the controller's own warmth. The wall controller on this system sits under the return-air grille, so it reads roughly return-air temperature.

### The odd-length E1 frame

`E1 07 66 20 53 04 70 00 00` carries register `70` with **two** value bytes, giving an odd length. The stock parser expects register/value pairs, so it skips the frame. On this unit that left the filter sensor permanently Unknown. The component additions walk this frame separately.

## Buttons with no bus traffic

Swing (manual and auto, shown as "not available"), Check, Ventilation (not available), Test Run, Filter Reset (with no filter warning active) and the timer and clock buttons sent nothing on the bus.

## Polling and timing

- The controller polls `80 81 90 91 … 9F` in a cycle of about 2.7 s.
- `80` (wall controller) and `90` (indoor unit) answer `A6` within 33–50 ms. Nobody answers `81`, so the ESP32 uses it, replying 44 ms after the poll.
- A command from Home Assistant reaches the bus within one cycle (up to about 3 s).
- Measured carrier about 18,860 Hz and bit time about 2,060 µs, about 2–3% slower than Hugo's W18BD3P.
