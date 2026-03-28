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
| Display | 1 set | Current thought: Green background I²C 1602 (See below) |
| (4P Female Header) | 1 | 2.54mm, 90°, for display, if I really decided using an 1602 |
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

## Features

### Calculator

It's very obvious, nothing to talk about. Just a very basic calculator.  
But need to support continuous calculation tho. (For example: `1` `+` `2` `+` `3` `=` should output 6 rather than 5 (2+3).)

This will be the first function that will be implement. Any other functions will be added after this function has been implanted.

### Resistor calculation

Black, Brown, Red, Orange, Yellow, Green, Blue, Violet, Gray and White maps to 0 to 9 respectively.  
Gold, Silver and None can map to the right side of keyboard.  
The first two bands are the significant digits of resistance value, third band is multiplier, fourth band is tolerance.

Four band resistors are those to be develop first. Five band resistors will come later if I needed. Welcome PR.

### Number base conversion

Convert between binary, octal, decimal and hexadecimal number system.  
Negative numbers support depends on the difficulty of implementation.

Button mapping strategy is something need to think deeply about.
Current thought:
- (0, 0) for 300ms: Change direction
- (0, 1) change base
- (4, 2) for 300ms: Equal
- Hexadecimal number
  - (1..4, 3): A~D
  - (4, 2..1): E, F

### Ceramic capacitor conversion

Convert the code labeled on the ceramic capacitor to its value.  
The code is in three digits, first two are significant digit and third one is multiplier.  
Tolerance supports J (±5%), K (±10%), M (±20%), and Z (+80% / -20%), map these to the right side of keyboard.

## Mode display method

### If 7-seg

#### Resistor calculation

`4r` / `4≡` | `5r` / `5≡` || 1 ﾋ(k)/n̅

| Color | | Color | |
| - | - | - | - |
| Black | 0 | Violet | 7 |
| Brown | 1 | Gray | 8 |
| Red | 2 | White | 9 |
| Orange | 3 | Gold | -5 |
| Yellow | 4 | Silver | -10 |
| Green | 5 | None | -20 |
| Blue | 6 |

Ex.

```
5≡1002-1
   [=]
     10ﾋ
≡1002-20
   [=]
     10ﾋ
```

#### Number base conversion

`b` | `o` | `H` | `db` | `do` | `dH`

#### Ceramic capacitor conversion

`C`

K = ﾋ, M = n̅, Z = 2 without the center segment

Ex.

```
12345678     12345678
C   104J [=] 100nF -5
C   104K [=] 100nF-10
C   104Z [=] 100nF -Z
```
### If 1602

#### Basic calculation

- × → x
- ÷ → /

#### Resistor calculation

4R | 5R

| Color | | Color | |
| - | - | - | - |
| Black | Bl | Violet | P |
| Brown | Br | Gray | Gr |
| Red | R | White | W |
| Orange | O | Gold | /5 |
| Yellow | Y | Silver | /10 |
| Green | G | None | /20 |
| Blue | Blu | | |

Ex. `BrBlR±5 = 1k`

#### Number base conversion

First line: 0[b/o/x]  
Second line: →[B / O / D / H]

Display on the second line

#### Ceramic capacitor conversion

`C`

#### All display configuration in thought

```
- 0123456789ABCDEF
0 21384x65536
1       1401421824
- 0..3..6..9..C..F
0 BluBlBluBlu/20
1 5R      606M/20%
- 0..3..6..9..C..F
0 0x 3F594E42
1 →D    1062817346
- 0..3..6..9..C..F
0 0b 101101000011
1 →H           B83
- 0..3..6..9..C..F
0   104J
1 C       100nF/5%
- 0..3..6..9..C..F
0   226Z
1 C   10μF/+80-20%
```

## Keymap in thought

| (↓, →) | 0 | 1 | 2 | 3 |
| ------ | - | - | - | - |
|  **0** | Mode<br>`⇔` | √<br>`Base` | ←<br>`AC` | |
|  **1** | `7` | `8` | `9` | `÷ A J` |
|  **2** | `4` | `5` | `6` | `× B K` |
|  **3** | `1` | `2` | `3` | `- C M` |
|  **4** | `0` | `. F` | `= E` | `+ D Z` |

---

## My own note

### ESP32-C3

- **Strapping pins**: 2, 8, 9 (Probably can use as output)
- **ADC Pins**: GPIO 0..5 → A0..A5

---

This project will follow a Vibe Coding workflow. I will manually architect the hardware (PCB & GPIO), while the firmware will be primarily written by AI. Every line of code will be audited and tested by me.
