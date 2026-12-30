# Isolated bus interface: Perma-Proto half-size layout

![Isolated bus interface: Perma-Proto half-size layout](images/perma-proto-layout.png)

*Rows 1 to 30 left to right, column a at the bottom and j at the top. Coloured lines are jumper wires; dashed ones are best run on the underside. A dot on a resistor marks the end its body stands on.*

The tested breadboard circuit, rearranged to fit the **30 rows** of an Adafruit Perma-Proto half-sized board. The groove is still the isolation line, with one deliberate exception: the converter's input, on the bus side in **rows 29 and 30**. Every connection here was checked by script against the tested circuit.

**Built and tested, 30 December 2026.** Soldered to this layout and run on the aircon bus: frames received with 0 bad (carrier about 18,866 Hz, bits about 2,055 µs), controller temperature, filter, ECO and odour-wash status reading correctly, and a setpoint change from Home Assistant accepted by the CZ-RD513C wall controller.

- **a side:** + rail = 3V3, − rail = ESP32 ground
- **j side:** + rail = +V (bus), − rail = −V (bus)
- **Rails:** go by the + and − printed on your board; the order of the two rails may differ from this drawing

## What's different from the breadboard

- **ESP32 turned round, one pin row removed:** Its pins go in column c with the body over columns a–b and the rails. The unused pin row on the other side is clipped off, so that edge touches nothing. USB-C stays reachable off the row-30 end.
- **R\_TX is two 1 kΩ:** The 500 Ω that made transmit work on the tested system. A single 1 kΩ was echoed but ignored by the indoor unit.
- **Zener confirmed:** 1N5236B, 7.5 V, the part that decoded with 0 bad frames.
- **Upright parts:** Most resistors stand on end with their legs 2 or 3 holes apart, which is how this fits in 30 rows.

## Preparing the ESP32-C3

Its second pin row (the side without 5V, GND and 3V3) isn't used. Clip those pins off flush with the module using side cutters, one at a time, then slide or cut away the black plastic strip. Don't lever the pins out, which can lift the pads. Clipping is enough: the pads left on that edge sit above the rails, with tape underneath as insurance.

## Where each part goes

| Part | Pin or leg | Hole | Note |
|---|---|---|---|
| **ESP32 side (columns a–e)** | | | |
| ESP32-C3-Zero | GP5 (transmit) | `c22` | Turned round from the breadboard, other pin row removed: USB-C off the row-30 end, body over columns a–b and the rails |
|  | GP4 (receive) | `c23` |  |
|  | GP3 | `c24` |  |
|  | GP2 | `c25` |  |
|  | GP1 | `c26` |  |
|  | GP0 | `c27` |  |
|  | 3V3 | `c28` |  |
|  | GND | `c29` |  |
|  | 5V | `c30` |  |
| 220 Ω resistor | leg | `d22` | GP5 to the 6N137 LED; stand it upright |
|  | leg | `d19` |  |
| 6N137 optocoupler | 1 (not used) | `e18` | Notch towards row 1 |
|  | 2 LED anode | `e19` |  |
|  | 3 LED cathode | `e20` |  |
|  | 4 (not used) | `e21` |  |
|  | 5 ground (−V) | `f21` |  |
|  | 6 output | `f20` |  |
|  | 7 enable | `f19` |  |
|  | 8 supply | `f18` |  |
| H11L1 optocoupler | 4 output | `e8` | Notch towards row 30 |
|  | 5 ground | `e9` |  |
|  | 6 supply | `e10` |  |
|  | 3 (not used) | `f8` |  |
|  | 2 LED cathode | `f9` |  |
|  | 1 LED anode | `f10` |  |
| 4.7 kΩ resistor | leg | `a8` | H11L1 output pull-up |
|  | leg | `3V3 rail (near row 8)` |  |
| 100 nF capacitor | leg | `c9` | Across H11L1 pins 5 and 6 |
|  | leg | `c10` |  |
| **Bus side (columns f–j)** | | | |
| RBE-0505S converter | 1 +Vin | `j30` | Pin 1 at j30, so it runs towards row 25; row 28 has no pin |
|  | 2 −Vin | `j29` |  |
|  | 4 (no connection) | `j27` |  |
|  | 5 −Vout | `j26` |  |
|  | 6 +Vout | `j25` |  |
| 1 kΩ resistor | leg | `j18` | 6N137 output pull-up |
|  | leg | `j20` |  |
| 100 nF capacitor | leg | `i19` | Across the 6N137 supply |
|  | leg | `i21` |  |
| 4.7 kΩ resistor | leg | `g20` | To BC547 base |
|  | leg | `g22` |  |
| BC547 transistor | emitter | `h21` | Emitter towards row 21: turned round from the breadboard |
|  | base | `h22` |  |
|  | collector | `h23` |  |
| 4.7 kΩ resistor | leg | `g25` | BC547 collector pull-up |
|  | leg | `g23` |  |
| 2N7000 MOSFET | source | `h14` | Source towards row 14 |
|  | gate | `h15` |  |
|  | drain | `h16` |  |
| R_TX 1 kΩ (first) | leg | `i16` | Pulls the bus during transmit |
|  | leg | `+V rail (near row 16)` |  |
| R_TX 1 kΩ (second) | leg | `j16` | In parallel: 500 Ω total, as tested |
|  | leg | `+V rail (near row 17)` |  |
| Zener 1N5236B (7.5 V) | anode | `g10` | Band at g12; stand it upright |
|  | cathode (band) | `g12` |  |
| 1 kΩ resistor | leg | `j12` | Receive input from +V |
|  | leg | `+V rail (near row 12)` |  |
| W04MG bridge rectifier | − | `h3` | Bend the leads into one line, in this order |
|  | ~ | `h4` |  |
|  | + | `h5` |  |
|  | ~ | `h6` |  |
| Screw terminal | pin | `j4` | Wire entries facing the board edge |
|  | pin | `j6` |  |

## Jumper wires

| From | To | Purpose |
|---|---|---|
| **ESP32 side (columns a–e)** | | |
| `d23` | `b8` | GP4 to H11L1 pin 4 (can run underneath) |
| `a9` | `ESP32 ground rail (near row 9)` | H11L1 pin 5 to ground |
| `a10` | `3V3 rail (near row 10)` | H11L1 pin 6 to 3V3 |
| `a20` | `ESP32 ground rail (near row 20)` | 6N137 pin 3 to ground |
| `d28` | `3V3 rail (near row 19)` | C3 3V3 to the 3V3 rail (run it underneath) |
| `d29` | `ESP32 ground rail (near row 18)` | C3 GND to the ground rail (run it underneath) |
| **Crossing the groove (by design)** | | |
| `e30` | `f30` | C3 5V to converter +Vin (crosses the groove on purpose) |
| `e29` | `f29` | C3 GND to converter −Vin (crosses the groove on purpose) |
| **Bus side (columns f–j)** | | |
| `f25` | `g18` | +5 V isolated from the converter to the 6N137 (can run underneath) |
| `h18` | `h19` | Links 6N137 pins 8 and 7 |
| `h26` | `−V rail (near row 22)` | Converter −Vout to −V (run it underneath) |
| `j21` | `−V rail (near row 21)` | 6N137 pin 5 and BC547 emitter to −V |
| `f23` | `f15` | BC547 collector to 2N7000 gate (run it underneath) |
| `j14` | `−V rail (near row 14)` | 2N7000 source to −V |
| `j9` | `−V rail (near row 9)` | H11L1 pin 2 to −V |
| `g3` | `−V rail (near row 1)` | Bridge − to the −V rail (rail hole near row 1) |
| `g5` | `+V rail (near row 8)` | Bridge + to the +V rail (rail hole near row 8) |

## Easy mistakes, all made once during the first build

- **ESP32 one row out or turned round:** 5V must be in c30. On the breadboard, a misplaced module lit its LED steady red and did nothing.
- **BC547 facing the same way as the 2N7000:** they face opposite ways. 2N7000 flat face towards column A, BC547 flat face towards column J.
- **Zener reversed:** the band goes to g12. Reversed, the receiver sees nothing.
- **Bridge leads out of order:** − h3, ~ h4, + h5, ~ h6.
- **H11L1 in the wrong end of an 8-pin socket:** it goes in rows 8–10, leaving the row-7 contacts empty.
- **Easy links to forget:** a20 to ground and h18 to h19.

## Orientation checks

- **ESP32-C3:** read the pin labels on the module. **5V must land in c30** and GP5 in c22, with the USB-C past row 30 and the module body over columns a–b and the rails, not over d–e. Holes a and b in rows 22–30 end up under the module, so nothing goes there.
- **6N137:** notch towards **row 1**, so pin 1 is in e18 and pin 8 in f18.
- **H11L1:** notch towards **row 30**, so pin 1 is in f10 and pin 4 in e8.
- **RBE-0505S:** pin 1 (+Vin) in **j30**, running back towards row 25; row 28 has no pin. Find pin 1 from the case marking before soldering.
- **BC547:** emitter h21, base h22, collector h23. This is turned round from the breadboard, so place it by leg name from the datasheet, not by copying the flat side.
- **2N7000:** source h14, gate h15, drain h16.
- **Zener:** band (cathode) at g12; anode at g10, next to the H11L1.
- **W04MG:** bend the leads into one line in column h: − h3, ~ h4, + h5, ~ h6, following the marks on the body. Keep the leads apart.
- **Screw terminal:** pins j4 and j6, wire entries facing the board edge.

## Soldering order

1. Dry-fit the ESP32, both chips, the converter and the terminal first, to check nothing collides.
2. Underside jumpers (the dashed ones), then the other jumpers.
3. Resistors, capacitors and the zener. Sockets for the two chips are a good idea if you have them.
4. Transistors, then the two chips.
5. Bridge, terminal and converter.
6. The ESP32 last. Put a strip of insulating tape (Kapton or electrical) on the board under its far edge, over the rails, before soldering its column-c pins.

## Checks before it goes near the aircon

1. **Isolation:** nothing powered, continuity beeper between each a-side rail and each j-side rail. It must stay silent. Then check j30 and j29 (converter input) don't beep to either j-side rail.
2. **Converter:** USB power only. Black on the −V rail, red in a free hole in **row 25**: about 5–6 V.
3. **Gate:** with a GP5 test switch in the firmware, red in row 15: about 0 V off, about 5 V on, about 0 V while holding RESET.
4. **Drain:** add a temporary link from **h25** to the **+V rail**. Red in row 16: about 5 V off, near 0 V on. **Remove the link.**
5. **On the bus:** the normal firmware with transmit on. Expect frames with 0 bad, then a fan change from HA that the wall controller follows.

## Firmware settings that go with it

Unchanged from the tested setup: receive on GPIO4, transmit on GPIO5, `bit_time: 2060us` and `carrier_frequency: 18860Hz` (2000 µs and 19,300 Hz also worked).

Based on the isolated design in Hugo's repository (hugojm/panasonic-rd-bus, docs/hardware.md). Built on a breadboard and tested on a CS-F50MD1E5 with a CZ-RD513C controller on 30 December 2026: bus 11.25 V with the board connected, about 0.06 V of load, receive current about 1.5 mA, 0 bad frames, transmit working with R\_TX = 500 Ω. The soldered version was built to this layout and tested on the same system the same day.

---
*The same content as a single styled web page: [perma-proto-layout.html](perma-proto-layout.html). Download it and open it in a browser, e.g. to print.
