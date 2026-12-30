# Fire Detection and Alarm System (Logic Gates)

A hardware-based **Fire Detection and Alarm System** built entirely with combinational Digital Logic Design (DLD) principles—no microcontroller required. The system uses a flame sensor and an MQ-2 smoke sensor interfaced with standard 74xx TTL logic gate ICs to trigger visual and audible warnings when fire or smoke is detected, as well as a dedicated "confirmed fire" signal when both hazards occur simultaneously.

---

## 📌 Features
- **Dual-Hazard Detection:** Monitors both infrared radiation (flame) and smoke/combustible gases.
- **Purely Combinational Logic:** Uses 7404 (NOT), 7432 (OR), and 7408 (AND) ICs for real-time decision-making.
- **Active-LOW to Active-HIGH Conversion:** Inverts raw sensor outputs so logic `1` represents a detected hazard.
- **Alarm & Confirmed Fire Signals:** 
  - **Alarm (`F + S`):** Activates a red LED and 5V active buzzer if *either* flame or smoke is detected.
  - **Confirmed Fire (`F · S`):** Activates a separate output when *both* flame and smoke are present together.
- **Adjustable Sensitivity:** Uses on-board sensor potentiometers to calibrate detection thresholds.

---

## 🛠️ Components Required

| Sr. No. | Component | Quantity | Purpose |
| :--- | :--- | :---: | :--- |
| 1 | Flame sensor module (5V, digital output) | 1 | Detects infrared radiation from a flame (`DO` = LOW when detected) |
| 2 | MQ-2 smoke sensor module | 1 | Detects smoke and combustible gas (`DO` = LOW above threshold) |
| 3 | 7404 Hex NOT gate IC | 1 | Inverts active-LOW sensor outputs into `F` and `S` |
| 4 | 7432 Quad OR gate IC | 1 | Generates `Alarm = F + S` |
| 5 | 7408 Quad AND gate IC | 1 | Generates `Confirmed Fire = F · S` |
| 6 | Red LED (5 mm) | 1 | Visual alarm indicator |
| 7 | 5V Active Buzzer | 1 | Audible alarm indicator |
| 8 | 220 Ω Resistor | 1 | Current-limiting resistor for the red LED |
| 9 | Solderless Breadboard (830 tie points) | 1 | Circuit assembly platform |
| 10 | Male-to-Male Jumper Wires | As needed | Interconnecting components |
| 11 | Regulated 5V DC Power Supply | 1 | Powers all sensors, ICs, and outputs |

---

## ⚙️ How It Works

### Boolean Expressions
Since the flame and MQ-2 sensor modules have on-board LM393 comparators that output **LOW (`0`)** when a hazard is detected, they are first inverted using a **7404 NOT gate**:
- `F = NOT(Flame DO)`
- `S = NOT(Smoke DO)`

The inverted active-HIGH signals (`F` and `S`) are then processed by the OR and AND gates:
- **Alarm** = `F + S` (7432 OR Gate)
- **Confirmed Fire** = `F · S` (7408 AND Gate)

### Pin Connections
- **Power:** All ICs (`7404`, `7408`, `7432`) share a regulated **+5V** supply on **Pin 14 (VCC)** and a common ground on **Pin 7 (GND)**.
- **7404 (NOT):**
  - `Flame DO` → Pin 1 | Output `F` ← Pin 2
  - `Smoke DO` → Pin 3 | Output `S` ← Pin 4
- **7432 (OR):**
  - `F` → Pin 1, `S` → Pin 2 | `Alarm` Output ← Pin 3 (drives the red LED via a 220 Ω resistor and the 5V active buzzer)
- **7408 (AND):**
  - `F` → Pin 1, `S` → Pin 2 | `Confirmed Fire` Output ← Pin 3

---

## 📊 Truth Table

| Flame DO | Smoke DO | `F` (NOT) | `S` (NOT) | Alarm (`F + S`) | Confirmed Fire (`F · S`) | Condition |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | 1 | 0 | 0 | 0 | 0 | Normal (no alarm) |
| 1 | 0 | 0 | 1 | 1 | 0 | Smoke only — Alarm ON |
| 0 | 1 | 1 | 0 | 1 | 0 | Flame only — Alarm ON |
| 0 | 0 | 1 | 1 | 1 | 1 | Flame + Smoke — Alarm & Confirmed Fire ON |

---

## ⚠️ Limitations
- Provides a digital yes/no output only (cannot measure temperature, gas concentration, or fire distance).
- No latching mechanism—the alarm turns off automatically once the hazard is removed.
- The MQ-2 sensor requires a brief warm-up time and may react to cooking fumes or other gases.
- Strong sunlight or external IR sources can trigger false alarms on the flame sensor.
- Breadboard prototype without battery backup or IoT/SMS notifications (not a certified safety device).

---

## 🚀 Future Enhancements
- Add a **flip-flop/latch** so the alarm remains ON until manually reset.
- Integrate a **temperature sensor**, a green "system normal" LED, and a **BC547 transistor driver** for a louder siren.
- Connect a **microcontroller/IoT module** for SMS or mobile alerts.
- Add a **relay** to automatically trigger an exhaust fan or water pump, and transfer the circuit to a **PCB** with battery backup.

---

## 📚 References
1. Texas Instruments, *SN7404, SN7408 and SN7432 TTL Logic Gates Datasheets*.
2. Hanwei Electronics, *MQ-2 Semiconductor Sensor for Combustible Gas – Technical Data Sheet*.
3. M. Morris Mano and Michael D. Ciletti, *Digital Design*, Pearson.
4. Digital Logic Design course lecture notes and lab manual, Ziauddin University.
