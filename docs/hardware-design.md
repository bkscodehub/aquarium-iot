# Aquarium Lighting Controller — Circuit Explanation & Component Guide

This document explains how the Aquarium Lighting Controller hardware works end-to-end and details the purpose of every component on the 7×9 cm FR-4 perfboard.

![Aquarium Lighting Controller Schematic](./circuit-diagram.svg)

> **Firmware:** [`aquarium-lighting-controller`](https://github.com/bkscodehub/aquarium-lighting-controller) (ESP-12F / ESP8266, MQTT + EEPROM schedules)

---

## 1. How the Circuit Works (End-to-End)

The board operates in **four stages**:

1. **Input Protection (12V DC)**  
   A 12V DC power adapter feeds the board. A series Schottky diode (`D1`, `1N5819W`) blocks accidental reverse polarity with a low voltage drop (~0.3V–0.4V). Immediately downstream, a unidirectional TVS diode (`D2`, `SMAJ15A`) sits across `+12V` and `GND` to clamp transient voltage spikes above ~15V–16.7V before they reach the regulators.
2. **Two-Stage Power Regulation (12V → 5V → 3.3V)**  
   - **Stage 1 (`LM2596S-ADJ` Buck Converter):** Efficiently steps the ~12V rail down to **5.0V DC** with low heat dissipation. This 5V rail powers the Songle 5V relay coil and feeds the second regulator.
   - **Stage 2 (`HW-122` / `AMS1117-3.3` Linear Regulator):** Steps 5.0V down to a clean, low-ripple **3.3V DC** for the `ESP8266MOD` (ESP-12F). Stepping down from 5V instead of directly from 12V keeps the linear regulator's heat dissipation low: at 200 mA, $P = (5 - 3.3) \times 0.2 = 0.34\text{ W}$ instead of $(12 - 3.3) \times 0.2 = 1.74\text{ W}$.
3. **Microcontroller & Logic (`ESP8266MOD` / ESP-12F)**  
   The ESP-12F connects to Wi-Fi and MQTT (TLS port `8883`), tracks time via NTP, and evaluates either manual commands (`ON` / `OFF`) or persisted EEPROM schedules (`AUTO`). It controls the relay via **`GPIO5`** (`RELAY_PIN`, NodeMCU `D1`) and mirrors the light state on its onboard active-LOW blue LED (**`GPIO2`**, `STATUS_LED_PIN`).
   - At boot (`setup()`), `RELAY_PIN` is initialized `LOW` so the aquarium lights start **OFF**.
4. **NPN Transistor Driver Stage & Relay Switching**  
   Because ESP8266 GPIOs output 3.3V logic at limited current, `GPIO5` drives the base of an NPN transistor (`Q1`) through a `1 kΩ` current-limiting resistor (`R1`).
   - **Light OFF (`GPIO5 = LOW`):** `Q1` is OFF (open). The relay module's `IN` pin is not pulled low, so the relay coil stays de-energized and the `NO` contact remains open.
   - **Light ON (`GPIO5 = HIGH`):** Current flows through `R1` into `Q1`'s base, turning `Q1` ON (saturated). Its collector pulls the relay module's `IN` pin down to `GND` (active-LOW trigger), energizing the 5V coil. This closes the `COM`–`NO` screw terminals and switches `+12V` to the aquarium LED lights.

### Driver Stage Note (`R2` → `D3` → `D4` → `+5V`)
Physical inspection of the perfboard traced this exact branch from `Q1`'s Collector to `+5V`:

```text
Q1 Collector ──► R2 (10 kΩ) ──► D3 (1N5819W) ──► D4 (1N4007) ──► +5V (LM2596S Vout)
                                (cathode → +5V)  (cathode → +5V)
```

Because **both diode cathodes face `+5V`** (the silver ring on `D4` is connected to `+5V`), they are reverse-biased against normal DC current from `+5V` toward the collector. As a result:
- This branch does **not** act as a DC pull-up from `+5V`; the relay module's own internal `IN` circuitry provides its idle state.
- Instead, it acts as a **voltage clamp / snubber path** if the collector node spikes above `+5V` (plus the combined forward drops of `D3` and `D4`).
- There is **no** `10 kΩ` pull-down resistor between `Q1`'s Base and `GND` on this board.

---

## 2. Purpose of Each Component

### Integrated Modules & Active Devices

| Component | Part / Marking | Role in This Circuit |
|---|---|---|
| **ESP8266 Microcontroller** | `ESP8266MOD` (ESP-12F) on white breakout adapter | Runs the firmware, maintains Wi-Fi/MQTT TLS connection, stores schedules in EEPROM, and toggles `GPIO5` (`HIGH` = ON, `LOW` = OFF) and `GPIO2` (onboard status LED, active-LOW). Adapter includes onboard `R1`/`R3` (`10 kΩ`) and `R2` (`0 Ω`). |
| **Buck Converter** | `LM2596S-ADJ` module (`47 µH` inductor `470`, `SS14`/`SS34` diode, `W103` trimpot) | High-efficiency step-down switching regulator converting `12V DC` → `5.0V DC` to power the relay module and feed the `AMS1117-3.3`. |
| **Linear Regulator (LDO)** | `HW-122` (`AMS1117-3.3`) module | Steps `5.0V DC` → regulated, low-noise `3.3V DC` required by the ESP-12F (which is **not** 5V-tolerant and draws >200 mA peak bursts during Wi-Fi TX). |
| **NPN Transistor (`Q1`)** | TO-92 package (e.g., `2N2222` / `BC547` / `S8050`) | Low-side switch / level-shifting interface. Converts the ESP8266's `3.3V` `GPIO5` output into a clean sink-to-`GND` signal for the 5V relay module's active-LOW `IN` pin, isolating the ESP8266 from the 5V domain. |
| **5V Relay Module** | `Songle SRD-05VDC-SL-C` (`10A 250VAC / 10A 30VDC`) | Electromechanical switch isolating the low-voltage control electronics from the higher-current `12V DC` aquarium LED load. Uses `COM` (12V in) and `NO` (switched 12V out to LEDs) so the lights fail **OFF** when unpowered. Includes onboard red `PWR` LED, green trigger LED, `TY` SMD driver transistor, and `2.2 kΩ` (`222`) SMD resistors. |

### Diodes

| Designator | Part Number | Orientation & Purpose |
|---|---|---|
| **`D1`** | **KEXIN `1N5819W`** (`SOD-123` Schottky, 40V 1A, underside SMD) | **Series reverse-polarity protection** at the red `+12V` input wire. Prevents damage if the 12V supply is connected backward, while dropping only ~0.3V–0.4V (less heat/loss than a silicon diode). |
| **`D2`** | **Bourns `SMAJ15A`** (`DO-214AC` / SMA unidirectional TVS, 15V standoff / 24.4V clamp, underside SMD) | **Over-voltage transient clamp** across `+12V` and `GND` right after input. Absorbs short voltage spikes/surges above ~15V–16.7V to protect the `LM2596S`, `AMS1117`, and `ESP8266`. (Reads `OL` both ways on a standard multimeter in diode mode.) |
| **`D3`** | **KEXIN `1N5819W`** (`SOD-123` Schottky, 40V 1A, underside SMD) | **Series clamp/snubber diode** between `R2` (`10 kΩ`) and `D4` (`1N4007`) with **cathode facing `+5V`**. Fast-switching Schottky barrier in series with `D4` on the collector-to-`+5V` branch. |
| **`D4`** | **`1N4007`** (DO-41 axial, 1000V 1A, top-side near LM2596S 5V output) | **Series clamp/blocking diode** between `D3` and `+5V` with **silver cathode ring facing `+5V`**. Prevents DC current from `+5V` flowing back into `Q1`'s collector while allowing over-voltage transients above `+5V` to clamp into the 5V rail through `R2`. |

> **Why Schottky (`1N5819W`) vs. Silicon (`1N4007`) vs. TVS (`SMAJ15A`)?**
> - **Schottky (`1N5819W`):** Very low forward voltage drop (~0.3V–0.4V) and fast switching — ideal for series power protection and fast transient paths.
> - **Standard Silicon (`1N4007`):** High reverse-voltage rating (1000V), rugged general-purpose rectifier/clamp diode, higher forward drop (~0.7V).
> - **TVS (`SMAJ15A`):** Designed to sit *in parallel* across a power rail, stay off at normal `12V`, and avalanche/clamp rapidly if a voltage spike exceeds its breakdown threshold (~16.7V).

### Resistors

| Designator | Value & Package | Purpose |
|---|---|---|
| **`R1`** | **`1 kΩ`** (tan/grey axial carbon-film) | **Base current-limiting resistor** between `ESP8266 GPIO5` and `Q1` Base. Limits base current to $I_B \approx \frac{3.3 - 0.7}{1000} \approx 2.6\text{ mA}$ — safe for the ESP8266 GPIO pin while driving `Q1` solidly into saturation. |
| **`R2`** | **`10 kΩ`** (blue 5-band axial metal-film) | **Series current-limiting resistor** in the `Q1` Collector → `R2` → `D3` → `D4` → `+5V` branch. Limits current flowing through the diode clamp path during transient clamping. |

### Capacitors

| Designator | Value & Type | Location | Purpose |
|---|---|---|---|
| **`C1`** | **`10 µF`** radial electrolytic | Close to LM2596S `IN+` / `IN−` terminals (`12V`) | **Bulk input filtering:** Smooths low-frequency ripple from the 12V adapter and absorbs inrush/switching transients before the buck converter. *(Module also has onboard `100 µF 50V`.)* |
| **`C2`** | **`10 µF`** brown radial electrolytic | Close to LM2596S `OUT+` / `OUT−` terminals (`5V`) | **Bulk 5V reservoir:** Stabilizes the 5V rail when the relay coil energizes and feeds the `AMS1117`. *(Module also has onboard `220 µF 35V`.)* |
| **`C3`** | **`10 µF 50V`** brown radial electrolytic | Across `HW-122` (`AMS1117`) `VOUT` (`3.3V`) and `GND` | **Output bulk decoupling:** Supplies instantaneous current spikes (>200 mA) during ESP8266 Wi-Fi transmissions and prevents brownout resets. |
| **`C4`** | **`0.1 µF` (`104`) 50V X7R** (Murata `RDER71H104K0K1H03B`) | Close to `HW-122` (`AMS1117`) `VIN` (`5V`) and `GND` | **High-frequency decoupling:** Shunts switching noise from the `LM2596S` buck converter to `GND` before it enters the `AMS1117` linear regulator. |
| **`C5`** | **`0.1 µF` (`104`) 50V X7R** (Murata `RDER71H104K0K1H03B`) | Across `ESP-12F` `VCC` (`3.3V`) and `GND` | **Local MCU decoupling:** Placed close to the ESP8266 to suppress high-frequency digital/RF noise on the 3.3V pin. |

---

## 3. Firmware Pin Mapping Reference

From `aquarium-lighting-controller/firmware/include/config.h`:

| Macro | ESP8266 Pin | NodeMCU Label | Polarity | Function |
|---|---|---|---|---|
| `RELAY_PIN` | `GPIO5` | `D1` | `HIGH` = ON, `LOW` = OFF | Drives `R1` (`1 kΩ`) → `Q1` Base → pulls relay `IN` to `GND` |
| `STATUS_LED_PIN` | `GPIO2` | `D4` | `LOW` = ON, `HIGH` = OFF | Onboard ESP-12F blue status LED mirroring light state |

---

## 4. Physical Notes

- All capacitor and resistor values are confirmed (`C1` = `10 µF`, `C2` = `10 µF`, `C3` = `10 µF 50V`, `C4`/`C5` = `0.1 µF 50V X7R`, `R1` = `1 kΩ`, `R2` = `10 kΩ`).
- `Q1` is a TO-92 NPN transistor (common part such as `2N2222`, `BC547`, or `S8050`); exact flat-face marking is optional for reference if ever replacing it.
