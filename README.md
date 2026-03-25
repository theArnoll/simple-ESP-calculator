# This project is still a concept, haven't implented, so not tested, neither does it have code

---

# A simplest calculator with hot-swappable mechanical switch matrix keyboard

Driven by ESP32-S3 SuperMini, supports nothing more than basic calculation, resistor value conversion and number system conversion, and power by lithium battery

## BOM

### THT components you need to buy on your own

Everything shown below are not pre-assembled, you need to buy them and assemble yourself

| Component | Quantity | Info |
| --- | --- | --- |
| ESP32-S3 SuperMini | 1 | Well actually it's mounted with SMD technique, but it's easy to solider |
| 74HCT238 | 1 | 3×8 Decoder (Place 180° rotated) |
| DIP-16 IC Socket | 1 | Place 180° rotated (For decoder) |
| Any kind of display | - | See below |
| Mechanical switch | 19 | (4×5)-1, -1 for power switch |
| Resistor 10kΩ | 1 | For charging IC |
| Capacitor 10μF | 2 | For charging IC |
| LED | 1 | Charging indicator |
| 1N5819 Diode | 1 | Charging protection (Battery + → Power Switch → Diode → 5V Pin) |
| Resistor 1kΩ | 1 | For charging indicator |
| Slide or Latching switch | 1 | Power Switch |
| Lithium Battery | 1 | Ex. Nokia BL-5C |
| (Battery Holder) | 1 | Incase the project actually need |
| (PCB Board) | 1 | There will definitely a Gerber in this repo when development finished |
| (Case) | 1 | If I actually designed one |

I haven't decide the way to display yet. I may choose an I²C LCD, two 4 digits 7-seg display, the 8-seg display I designed, or any other.

### SMD components that could be pre-assembled

Everything shown below can be pre-assembled, you can also choose to not letting the PCB manufacturers assemble them for you

| Component | Quantity | Note |
| --- | --- | --- |
| TP4054 | 1 | Charging IC |
| Mechanical switch hot-swap socket | 19 | (4×5)-1, -1 for power switch |
| USB Type-C female | 1 | For charging. Use SMD component if we don't have enough room, which is very possible |
