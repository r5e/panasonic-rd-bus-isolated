# Isolated bus interface: breadboard layout

![Isolated bus interface: breadboard layout](images/breadboard-layout.png)

*Rows 1 to 63 left to right, column a at the bottom and j at the top. Coloured arcs are jumper wires; wires that cross are not connected.*

The isolated interface on one full-size breadboard, with the ESP32-C3-Zero's pins in **c1 to c9**. The centre groove is the isolation line: columns **a–e** are the ESP32 side, columns **f–j** the bus side.

- **Rails, column-a side:** red = 3V3, blue = ESP32 ground
- **Rails, column-j side:** red = +V (bus), blue = −V (bus)
- **Keep empty:** holes f–j in rows 1–9 (the C3's other pin row lands there) and a–e in rows 29–30

## Where each part goes

Every pin or leg, and the hole it goes in.

| Part | Pin or leg | Hole | Note |
|---|---|---|---|
| **ESP32 side (columns a–e)** | | | |
| ESP32-C3-Zero | 5V | `c1` | USB-C at the row-1 end; its other pin row sits in h1–h9, so keep f–j in rows 1–9 empty |
|  | GND | `c2` |  |
|  | 3V3 | `c3` |  |
|  | GP0 | `c4` |  |
|  | GP1 | `c5` |  |
|  | GP2 | `c6` |  |
|  | GP3 | `c7` |  |
|  | GP4 (receive) | `c8` |  |
|  | GP5 (transmit) | `c9` |  |
| 220 Ω resistor | leg | `b9` | GP5 to the 6N137 LED |
|  | leg | `b15` |  |
| 6N137 optocoupler | 1 (not used) | `e14` | Notch towards row 1 |
|  | 2 LED anode | `e15` |  |
|  | 3 LED cathode | `e16` |  |
|  | 4 (not used) | `e17` |  |
|  | 5 ground (−V) | `f17` |  |
|  | 6 output | `f16` |  |
|  | 7 enable | `f15` |  |
|  | 8 supply | `f14` |  |
| H11L1 optocoupler | 4 output | `e22` | Notch towards row 63 |
|  | 5 ground | `e23` |  |
|  | 6 supply | `e24` |  |
|  | 3 (not used) | `f22` |  |
|  | 2 LED cathode | `f23` |  |
|  | 1 LED anode | `f24` |  |
| 4.7 kΩ resistor | leg | `b22` | H11L1 output pull-up |
|  | leg | `3V3 rail` |  |
| 100 nF capacitor | leg | `b23` | Across H11L1 pins 5 and 6 |
|  | leg | `b24` |  |
| **Bus side (columns f–j)** | | | |
| Zener 1N5236B (7.5 V) | anode | `g24` | Band at g27, towards the 1 kΩ |
|  | cathode (band) | `g27` |  |
| 1 kΩ resistor | leg | `i27` | Receive input from +V |
|  | leg | `+V rail` |  |
| 100 nF capacitor | leg | `i14` | Across 6N137 pins 8 and 5 |
|  | leg | `i17` |  |
| RBE-0505S converter | 1 +Vin | `h29` | Row 31 has no pin |
|  | 2 −Vin | `h30` |  |
|  | 4 (no connection) | `h32` |  |
|  | 5 −Vout | `h33` |  |
|  | 6 +Vout | `h34` |  |
| 1 kΩ resistor | leg | `i34` | 6N137 output pull-up |
|  | leg | `i37` |  |
| 4.7 kΩ resistor | leg | `j37` | To BC547 base |
|  | leg | `j40` |  |
| BC547 transistor | collector | `h39` | Check legs on its datasheet |
|  | base | `h40` |  |
|  | emitter | `h41` |  |
| 4.7 kΩ resistor | leg | `f34` | BC547 collector pull-up |
|  | leg | `f39` |  |
| 2N7000 MOSFET | source | `h44` | Check legs on its datasheet |
|  | gate | `h45` |  |
|  | drain | `h46` |  |
| R_TX 1 kΩ (first) | leg | `i46` | Pulls the bus during transmit |
|  | leg | `+V rail` |  |
| R_TX 1 kΩ (second) | leg | `j46` | In parallel: 500 Ω total. One 1 kΩ was not enough on this unit |
|  | leg | `+V rail` |  |
| W04MG bridge rectifier | + | `h50` | Bend leads into four rows |
|  | ~ | `h52` |  |
|  | − | `h54` |  |
|  | ~ | `h56` |  |
| Screw terminal | pin | `h59` | Bus wires, either way round |
|  | pin | `h61` |  |

## Jumper wires

| From | To | Purpose |
|---|---|---|
| **ESP32 side (columns a–e)** | | |
| `a2` | `ESP32 ground rail` | C3 GND to the ESP32 ground rail |
| `a3` | `3V3 rail` | C3 3V3 to the 3V3 rail |
| `a16` | `ESP32 ground rail` | 6N137 pin 3 to ground |
| `a8` | `a22` | GP4 to H11L1 pin 4 |
| `a23` | `ESP32 ground rail` | H11L1 pin 5 to ground |
| `a24` | `3V3 rail` | H11L1 pin 6 to 3V3 |
| **Crossing the groove (by design)** | | |
| `a1` | `f29` | C3 5V to converter +Vin (crosses the groove on purpose) |
| `ESP32 ground rail` | `f30` | ESP32 ground to converter −Vin (crosses the groove on purpose) |
| **Bus side (columns f–j)** | | |
| `g14` | `g15` | Links 6N137 pins 8 and 7 |
| `h15` | `g34` | +5V iso from converter +Vout to the 6N137 |
| `j17` | `−V rail` | 6N137 pin 5 to −V |
| `g16` | `g37` | 6N137 output to the transmit driver |
| `j23` | `−V rail` | H11L1 pin 2 to −V |
| `j33` | `−V rail` | Converter −Vout to −V |
| `j41` | `−V rail` | BC547 emitter to −V |
| `g39` | `g45` | BC547 collector to 2N7000 gate |
| `j44` | `−V rail` | 2N7000 source to −V |
| `j50` | `+V rail` | Bridge + to the +V rail |
| `j54` | `−V rail` | Bridge − to the −V rail |
| `g52` | `g59` | Bridge ~ to screw terminal |
| `g56` | `g61` | Bridge ~ to screw terminal |

## Orientation checks

- **6N137:** notch pointing towards **row 1**, so pin 1 is in e14.
- **H11L1:** notch pointing towards **row 63**, so pin 1 is in f24. The two chips face opposite ways on purpose.
- **RBE-0505S converter:** pin 1 (+Vin) in h29. Its pins sit at positions 1, 2, 4, 5 and 6, so row 31 stays empty. Find pin 1 from the marking on the case and the datasheet drawing before inserting it.
- **Zener:** the banded end (cathode) in g27, towards the 1 kΩ and +V.
- **BC547 and 2N7000:** place by leg name, checked against each part's datasheet: BC547 collector h39, base h40, emitter h41; 2N7000 source h44, gate h45, drain h46.
- **W04MG bridge:** gently bend its four leads into h50, h52, h54 and h56, following the + and − marks on its body.

## Build order

1. ESP32 side: the rail jumpers, the 220 Ω and the 6N137, then the H11L1 with its resistor and capacitor.
2. Transmit driver on the bus side: 1 kΩ, 4.7 kΩ × 2, BC547, 2N7000, 100 nF and their jumpers. The two R\_TX resistors can wait.
3. Bench test (below), then remove the temporary link.
4. Then the converter, H11L1, zener, 1 kΩ receive resistor, bridge, screw terminal.
5. Isolation test, then receive-only on the bus with Hugo's sniffer, then one transmit test with both R\_TX resistors fitted.

## Bench test (converter fitted, nothing on the terminal)

With the converter in place, the bus side has its own power, so this test never joins the two sides. It uses one **temporary** link, and the board must not go near the aircon until that link is removed.

1. Flash the test config (GP5 as a switch that starts off, GP4 as an input), then power the C3 from USB.
2. Converter check: meter on DC volts, black on the **−V rail**, red in row 34 (+5V iso). Expect about 5–6 V; this converter isn't regulated, so a light load reads a little high.
3. Gate check: red in a free hole in **row 45**. GP5 off: about 0 V. GP5 on: about 5 V. Holding the C3's RESET button: about 0 V, so the transmitter stays off while the ESP32 restarts.
4. Drain check: add temporary link T1 from **j34** to the **+V rail**. Red in **j46**. GP5 off: about 5 V. GP5 on: close to 0 V.
5. **Remove T1.** Left in, it would connect the bus to the converter's output.

## Before it goes near the aircon

- **Isolation test:** nothing powered, continuity beeper between the ESP32 ground rail and each bus rail, then between the 3V3 rail and each bus rail. It must stay silent every time.
- **Tested values:** 7.5 V zener (1N5236B), and R\_TX = 500 Ω (two 1 kΩ in parallel). With a single 1 kΩ, frames were echoed correctly but the indoor unit ignored them.

Based on the isolated design in Hugo's repository (hugojm/panasonic-rd-bus, docs/hardware.md), using the GPIO4 receive and GPIO5 transmit pins from his ESP32-C3 config. Built and tested on a Panasonic CS-F50MD1E5 / CU-L50DBE5 with a CZ-RD513C wall controller, 30 December 2026: 0 bad frames, two-way control from Home Assistant.

---
*The same content as a single styled web page: [breadboard-layout.html](breadboard-layout.html). Download it and open it in a browser, e.g. to print.
