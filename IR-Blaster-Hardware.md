# IR Blaster Hardware (#42)

Breadboard circuit for the ESP32-S3 IR blaster add-on
([#42](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/42)):
an IR LED to **send** codes and a 38 kHz IR receiver to **learn** them from an
original remote. An optional temperature/humidity sensor can be added later.

> **Status:** breadboard design, not yet verified on hardware. Receiver pinout
> confirmed from the seller's datasheet (OUT–GND–VCC). Transistor pinout assumed
> E–B–C (no datasheet from the seller); see [Which leg is which](#4-which-leg-is-which).

**Build the circuit with USB unplugged.**

## Parts

| Ref | Part | Value / type | Notes |
|---|---|---|---|
| — | ESP32-S3 dev board | N16R8 (16 MB flash, 8 MB octal PSRAM) | two bought: one open for development, one to install |
| D1 | IR LED | 940 nm, 5 mm | generic, owned; TSAL6400 later if range isn't enough |
| Q1 | NPN transistor | 2N2222 (TO-92) | switches the LED current |
| R1 | resistor | **100 Ω** now, 47 Ω later | LED current limit |
| R2 | resistor | 1 kΩ | base resistor |
| R3 | resistor | 10 kΩ | base pull-down |
| C1 | electrolytic capacitor | 100 µF / 50 V | **polarised** |
| U1 | IR receiver | CHQ1838 (38 kHz, VS1838B class) | active-low output |
| R4 | resistor | 100 Ω | receiver supply filter |
| C2 | ceramic capacitor | 100 nF | receiver supply filter, no polarity |
| U2 | GY-SHT21 module | I²C temperature/humidity | **optional**, auto-detected at start |

Colours in the drawings: **red** = 5V, **orange** = 3.3V, **blue** = GND,
**green** = signal to/from the ESP32, **black** = wire between parts.

## 1. Transmitter: IR LED on GPIO4

![Transmitter schematic](images/ir-42/transmitter.svg)

1. **Current path:** 5V → R1 → LED (+ to −) → Q1 collector → Q1 emitter →
   GND. The LED lights only while Q1 is switched on.
2. **GPIO4 → R2 → Q1 base** switches Q1. GPIO4 HIGH = LED on, LOW = LED off.
   The firmware (RMT peripheral) toggles it 38,000 times a second, the carrier
   the TV's receiver listens for.
3. **Why a transistor:** a GPIO gives 3.3 V and only a few tens of mA. The LED
   needs 30–70 mA pulses, so the GPIO only switches Q1 and the current comes
   from the **5V pin** (USB power). It doesn't go through the board's 3.3 V
   regulator, so the pulses don't disturb the ESP32's supply.
4. **R1** limits the LED current:

   ```
   I = (5 V − LED ≈1.4 V − Q1 ≈0.2 V) / R1
     100 Ω → ≈34 mA   safe even if a bug leaves the LED on (R1 ≈0.12 W)
      47 Ω → ≈69 mA   more range, fine for pulses; stuck-on ≈0.22 W, too close to a 0.25 W resistor
   ```

   Start with 100 Ω. Switch to 47 Ω once the firmware is checked.
5. **R2 (1 kΩ)** limits the base current to (3.3 − 0.7) / 1000 ≈ 2.6 mA. The
   2N2222 has a gain of at least ~75 here, so 69 mA needs only ~1 mA. 2.6 mA
   is about 3× that, so Q1 switches fully on (saturates) and stays cool. 38 kHz
   is slow for this transistor.
6. **R3 (10 kΩ, base to GND)** keeps the LED off while the ESP32 boots or is
   being flashed, when GPIO4 isn't set up yet and floats. It takes only
   ~0.07 mA from the base current.
7. **C1 (100 µF)** stores charge for the LED pulses so they don't dip the USB
   supply. Polarised: **+ (long leg) to 5V, striped side (−) to GND.**

## 2. Receiver: CHQ1838 on GPIO5

![Receiver schematic](images/ir-42/receiver.svg)

> ⚠️ **Power the receiver from 3V3, never 5V.** Its OUT pin rises to its supply
> voltage, and ESP32 pins are **not 5 V tolerant**. On 3V3, OUT connects
> straight to GPIO5 with no resistor or level shifter. The part runs on
> 2.7–5.5 V, so 3.3 V is within spec.

1. **OUT** sits HIGH at rest (internal pull-up) and goes LOW while it sees a
   38 kHz IR burst. The firmware times those pulses; that is a "learned code".
2. **R4 + C2** filter supply noise, as the Vishay TSOP382 datasheet
   recommends. The receiver amplifies very weak signals and the LED pulses are
   nearby. The receiver draws ~1 mA, so R4 drops only ~0.1 V. Place C2 close
   to the receiver's pins.
3. The drawing shows pin **names** only. The physical leg order is in section 4.

## 3. Every connection

| From | Through | To |
|---|---|---|
| `5V` pin | R1 100 Ω | IR LED + (long leg) |
| IR LED − (flat side) | wire | Q1 collector |
| Q1 emitter | wire | `GND` |
| `GPIO4` | R2 1 kΩ | Q1 base (middle leg) |
| Q1 base | R3 10 kΩ | `GND` |
| C1 + (long leg) | — | `5V` |
| C1 − (striped side) | — | `GND` |
| `3V3` pin | R4 100 Ω | CHQ1838 VCC |
| CHQ1838 VCC | C2 100 nF | `GND` |
| CHQ1838 GND | wire | `GND` |
| CHQ1838 OUT | wire | `GPIO5` |
| GY-SHT21 VIN / GND / SDA / SCL *(optional, later)* | wires | `3V3` / `GND` / `GPIO8` / `GPIO9` |

**The SHT21 goes on 3V3 too.** Some GY-21 modules pull SDA/SCL up to their VIN
pin; on 5V that would put 5 V on the ESP32's pins.

### Why these GPIOs

On the N16R8 board these pins are **off-limits**:

| Pins | Why |
|---|---|
| GPIO 26–37 | wired to the flash and the octal PSRAM inside the module; using them crashes the board |
| GPIO 0, 3, 45, 46 | strapping pins, read at reset to choose the boot mode |
| GPIO 19, 20 | USB |
| GPIO 43, 44 | serial console (UART0) |

GPIO 4, 5, 8 and 9 have no special function. Use the pins **printed** `4`,
`5`, `8`, `9` on the board (sometimes `IO4` / `GPIO4`). Don't count positions
along the header.

## 4. Which leg is which

![Part pinouts](images/ir-42/parts.svg)

| Part | How to tell |
|---|---|
| **IR LED** | Long leg = **+** (to R1). Short leg and the flat edge of the rim = **−** (to Q1). |
| **2N2222** | Flat face toward you, legs down. The **middle leg is always the base**. Optimus's `2N2222 331` has no datasheet; we use **E – B – C**, the most common order for generic parts. The outer two depend on the maker: `PN2222A` (Fairchild/onsemi) = **E B C**, `P2N2222A` (onsemi) = **C B E**, unbranded `2N2222` comes both ways. Read the marking and check the seller's datasheet. If E and C end up swapped nothing is damaged at 5 V; the LED is just very weak. To check: temporarily feed the base through 10 kΩ from 3V3 (no pull-down). Correct way round, ~3–3.5 V across R1; reversed, under ~0.5 V. |
| **CHQ1838** | Lens toward you, legs down: **OUT – GND – VCC**, confirmed from the [Optimus datasheet](https://www.optimusdigital.ro/ro/index.php?controller=attachment&id_attachment=4) ("TL1838", drawing marked CHQ 1838). The GND–OUT–VCC drawing on the product page is only a block diagram. Its example powers the receiver from 5V, which is fine for an Arduino but **not for the ESP32**: use 3V3. |
| **100 µF** | Striped side = **−** (to GND), long leg = **+** (to 5V). Reversed, it can bulge or pop. |

**IR LED vs photodiode:** a 940 nm photodiode looks almost the same as an IR
LED. To tell them apart:
- Multimeter in diode mode, red probe on the long leg: an IR LED reads about
  **1.0–1.3 V**.
- Or connect it from 3V3 through 100 Ω to GND and look at it through a phone's
  **front** camera, which usually has no IR filter. An IR LED shows a faint
  purple glow; a photodiode shows nothing.

## 5. Before plugging in USB

- [ ] Transistor placed E–B–C (optionally checked with the 10 kΩ test above).
- [ ] CHQ1838 placed OUT–GND–VCC, lens toward you.
- [ ] The 5 mm part is an IR LED, not the photodiode.
- [ ] Receiver VCC goes to **3V3**, not 5V.
- [ ] C1's stripe goes to GND.
- [ ] Multimeter: `5V`→`GND` and `3V3`→`GND` are not 0 Ω (no short).
- [ ] Every GND (board, Q1 emitter, R3, C1, C2, receiver) meets on one rail.

**Breadboard tip:** a DevKitC-sized ESP32-S3 is wide and covers almost all the
holes of an 830 breadboard. Placing it across the gap between two breadboards
leaves free holes on both sides.

## Related

- [[Device-Catalog]]: where IR fits among all the ways the hub reaches devices
- [[Device-Templates]]: the add-device wizard the blaster will appear in
- [#42](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/42): the full Definition of Done (firmware, pairing, code library, AC protocols)
