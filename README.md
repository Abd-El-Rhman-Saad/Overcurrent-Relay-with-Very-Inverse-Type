# Microcontroller-Based Overcurrent Relay: IEC Very Inverse Time Characteristic

<p align="left">
  <img src="https://img.shields.io/badge/Microcontroller-ATmega328P%20%2F%20Arduino%20Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="MCU" />
  <img src="https://img.shields.io/badge/Language-Embedded%20C%2FC%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="Language" />
  <img src="https://img.shields.io/badge/Curve-IEC%20Very%20Inverse%20equation-red?style=for-the-badge" alt="IEC Very Inverse equation" />
  <img src="https://img.shields.io/badge/Institution-Alexandria%20University-003366?style=for-the-badge" alt="Alexandria University" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

**Evidence level:** Bench-built prototype with qualitative trip observations; trip times are Calculated and were not measured.

<p align="left">
  <a href="https://linkedin.com/in/Abd-El-Rhman-Saad"><img src="https://img.shields.io/badge/LinkedIn-Abd_El--Rhman_Saad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/Abd-El-Rhman-Saad"><img src="https://img.shields.io/badge/GitHub-Abd--El--Rhman--Saad-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="mailto:abdelrhmanmsaad22@gmail.com"><img src="https://img.shields.io/badge/Email-abdelrhmanmsaad22@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

> **Author:** Abd El-Rhman Muhammad Saad — designed, built, programmed and bench-tested qualitatively; trip times not measured (course project, Power System Protection).  
> **Academic Institution:** Course Project — Electrical Engineering Department, Alexandria University  
> **Course / Specialization:** Power System Protection  
> **Core Focus:** Microcontroller-Based Overcurrent Relay, IEC 60255-151 Very Inverse Curve, ZMCT103C Signal Conditioning & Relay Trip Automation  
> **Academic Documentation:** [Full Project Technical Report (PDF)](Docs/overcurrent-relay-very-inverse.pdf) | [Embedded Firmware Source](Code/Protection_Proj.ino)

## Table of Contents
- [1. Executive Summary & Engineering Architecture](#1-executive-summary--engineering-architecture)
- [2. IEC 60255-151 IDMT Mathematical Foundation](#2-iec-60255-151-idmt-mathematical-foundation)
- [3. Signal Processing & RMS Estimation Methodology](#3-signal-processing--rms-estimation-methodology)
- [4. Protection Automation & Trip Logic Execution](#4-protection-automation--trip-logic-execution)
- [5. Calculated Operating Times](#5-calculated-operating-times)
- [6. Hardware Implementation & Bench Observations](#6-hardware-implementation--bench-observations)
- [7. Complete Embedded Firmware Listing](#7-complete-embedded-firmware-listing)
- [8. Benchtop Test Setup, Procedure & Observations](#8-benchtop-test-setup-procedure--observations)
- [9. Engineering Scope, Limitations & Future Enhancements](#9-engineering-scope-limitations--future-enhancements)
- [10. Repository File Structure](#10-repository-file-structure)
- [11. Author & Academic Attribution](#11-author--academic-attribution)

---

## 1. Executive Summary & Engineering Architecture

This project presents the complete hardware design, mathematical modeling, and firmware implementation of an educational benchtop **Inverse Definite Minimum Time (IDMT) Digital Overcurrent Relay** that **implements the IEC Very Inverse equation**. **Not a certified protection device; IEC 60255-151 accuracy compliance was not tested.** Designed as an educational bench prototype for a $12.0\text{ V AC} / 2.0\text{ A}$ transformer-fed test circuit, the relay executes real-time sinusoidal current measurement, dynamic Inverse-Time curve calculation, timer reset when current falls below pickup, and electromechanical relay contact tripping.

The hardware architecture couples an **Arduino Uno (Microchip ATmega328P)** microcontroller with a **ZMCT103C** micro-current transformer module. The current sensor incorporates galvanic isolation and active operational-amplifier conditioning with a mid-rail $2.5\text{ V}$ DC offset, mapping bipolar AC waveforms onto the $0 - 5.0\text{ V}$ unipolar input span of the internal 10-bit Successive Approximation Register (SAR) ADC. Real-time telemetry, trip status, and fault duration are rendered on an $I^2C$-interfaced $16 \times 2$ character LCD alongside discrete status LEDs, with manual lockout-reset functionality.

<p align="center">
  <img src="images/block_diagram.png" alt="System Block Diagram" width="780" />
</p>

The system operates across two galvanically isolated, coordinated electrical domains:
1. **Primary AC Power Path:** Consists of an external $230\text{ V} \to 12.0\text{ V AC}$ step-down transformer (shown as the `12 V AC transformer` supply in the block diagram) feeding an adjustable ceramic power resistor load bank through the primary toroidal winding of the ZMCT103C sensor and the Normally Closed (N.C.) mechanical contacts of a $5.0\text{ V}$ electromechanical relay module (`Songle JQC-3FF-S-Z`).
2. **Secondary Measurement & Control Subsystem:** Operates at $5.0\text{ V DC}$, executing analog sampling at pin `A0`, algorithmic inverse-time threshold evaluations, active-LOW latching trip actuation on digital pin `D8`, polled pushbutton reset with internal pull-up on pin `D2`, and synchronized status telemetry over the two-wire $I^2C$ bus (`A4/A5`).

---

## 2. IEC 60255-151 IDMT Mathematical Foundation

### 2.1 General Tripping Characteristic Formulation
The international standard **IEC 60255-151** (Functional Requirements for Over/Under Current Protection) defines the theoretical operating time $t$ of an inverse-time relay via the standardized parametric formulation:

$$t = TMS \cdot \frac{\beta}{\left(\dfrac{I}{I_s}\right)^\alpha - 1}$$

Where:
* $t$: Relay theoretical operating time $[\text{seconds}]$.
* $TMS$: Time Multiplier Setting (time dial), enabling vertical translation of the curve family.
* $I$: Estimated root-mean-square (RMS) secondary current $[\text{amperes}]$.
* $I_s$: Pickup current threshold setting $[\text{amperes}]$ below which the relay remains in normal operation.
* $PSM = \dfrac{I}{I_s}$: Plug Setting Multiplier, representing the normalized fault severity.
* $\alpha, \beta$: Curve parameters defining the degree of inverse steepness and timing scale.

### 2.2 Standard IEC Curve Classifications
The IEC standard defines four fundamental inverse curve families:

| Characteristic Curve Family | $\beta$ | $\alpha$ | Mathematical Characteristic Description |
| :--- | :---: | :---: | :--- |
| **Standard (Normal) Inverse** | $0.14$ | $0.02$ | Moderate slope; general-purpose feeder protection. |
| **Very Inverse (Implemented)** | $\mathbf{13.5}$ | $\mathbf{1.0}$ | **Steep slope; optimized for radial feeders with rapid fault current decay.** |
| **Extremely Inverse** | $80.0$ | $2.00$ | Very steep slope ($I^2 t$ profile); coordination with power fuses. |
| **Long-Time Inverse** | $120.0$ | $1.00$ | Long-time characteristic ($\beta = 120.0, \alpha = 1.0$). |

### 2.3 Rationale for the IEC Very Inverse Selection
The **Very Inverse** characteristic ($\alpha = 1.0, \beta = 13.5$) is selected for this implementation because its steeper slope provides superior grading margins in radial distribution topologies where fault impedance increases significantly with line length. Compared to standard inverse curves, operating time decreases substantially faster as fault proximity to the source increases, allowing downstream relays to clear distant faults with sufficient intentional delay while clearing severe bus faults rapidly. *(Note: No multi-relay coordination study was performed in this single-relay bench prototype.)*

### 2.4 Prototype Operating Curve Parameterization
For the $12.0\text{ V AC} / 2.0\text{ A}$ transformer-fed bench prototype, operating parameters are configured in embedded firmware as:
* **Nominal System Frequency:** $f_{\text{grid}} = 50.0\text{ Hz}$ ($T_{\text{cycle}} = 20.0\text{ ms}$)
* **Pickup Current Setting ($I_s$):** $0.40\text{ A}$ (accommodating normal continuous bench load while detecting overload)
* **Time Multiplier Setting ($TMS$):** $0.05$ (scaling operating delay into the sub-second to $3\text{ s}$ range)
* **Curve Constants:** $\alpha = 1.0$, $\beta = 13.5$

Substituting these parameters simplifies Eq. (1) into the operational expression executed on the microcontroller:

$$t = 0.05 \cdot \frac{13.5}{\left(\dfrac{I}{0.40}\right)^{1.0} - 1.0} = \frac{0.675}{\left(\dfrac{I}{0.40}\right) - 1.0}\quad [\text{seconds}]$$

---

## 3. Signal Processing & RMS Estimation Methodology

<p align="center">
  <img src="images/ZMCT103C.jpg" alt="ZMCT103C Current Transformer Module" width="380" />
</p>

### 3.1 Analog Conditioning & DC Bias Topology
The ZMCT103C module employs an on-board high-permeability micro-current transformer ($1000:1$ turns ratio) combined with an active operational amplifier conditioning circuit. Because the Arduino ATmega328P analog-to-digital converter accepts unipolar input voltages within $0.0\text{ V} \le V_{\text{ADC}} \le 5.0\text{ V}$, an onboard voltage divider biases the AC signal around a mid-supply reference:

$$V_{\text{offset}} \approx \frac{V_{\text{CC}}}{2} = 2.50\text{ V DC}$$

This enables symmetrical bi-directional sampling of the positive and negative half-cycles without clipping or reverse-voltage degradation.

### 3.2 Peak-to-Peak Sampling Algorithm
The firmware implements a **Two-Cycle Peak-to-Peak Windowing Algorithm**:
1. **Sampling Window Duration:** The ADC continuously samples analog input `A0` for a duration of $T_{\text{sample}} = 40\text{ ms}$, corresponding to two full cycles of a fundamental $50\text{ Hz}$ AC waveform ($T_{\text{grid}} = 20\text{ ms}$).
2. **Extrema Detection:** The maximum ADC count ($ADC_{\max}$) and minimum ADC count ($ADC_{\min}$) are tracked dynamically across the 40 ms window:
   $$ADC_{\text{swing}} = ADC_{\max} - ADC_{\min}$$
3. **DC Bias Cancellation:** Because the DC offset voltage $V_{\text{offset}}$ shifts both the crest and the trough equally, subtracting $ADC_{\min}$ from $ADC_{\max}$ cancels the DC offset natively:
   $$(V_{\text{peak}} + V_{\text{offset}}) - (-V_{\text{peak}} + V_{\text{offset}}) = 2 \cdot V_{\text{peak}} = V_{pp}$$
4. **Voltage Swing Scaling:**
   $$V_{pp} = \left(\frac{ADC_{\max} - ADC_{\min}}{1023}\right) \times 5.00\text{ V}$$
5. **RMS Conversion for Pure Sinusoids:**
   $$V_{\text{RMS}} = \frac{V_{pp} / 2}{\sqrt{2}} = \frac{V_{pp}}{2\sqrt{2}} \approx \frac{V_{pp}}{2.8284}$$
6. **Current Calibration Factor ($K_{\text{cal}}$):** Set by a single-point check against a UT89X DMM; the calibration reading was not recorded and depends on the module gain setting (trimpot position).
   $$I_{\text{RMS}} = V_{\text{RMS}} \times K_{\text{cal}} = V_{\text{RMS}} \times 5.0\quad [\text{A}]$$
7. **Noise Deadband Threshold:** Low-level EMI and ADC noise are rejected by applying a hard threshold:
   $$I_{\text{RMS}} = \begin{cases} 0.00\text{ A}, & \text{if } I_{\text{RMS}} < 0.08\text{ A} \\ I_{\text{RMS}}, & \text{if } I_{\text{RMS}} \ge 0.08\text{ A} \end{cases}$$

### 3.3 Measurement Quantization Resolution
The quantization step of the 10-bit ADC is $\Delta V = \frac{5.00\text{ V}}{1023} \approx 4.887\text{ mV}$. Translating this through the RMS transformation and calibration constant yields the system current measurement resolution:

$$\Delta I = \frac{4.887\text{ mV}}{2.8284} \times 5.0\text{ A/V} \approx 8.64\text{ mA / LSB}$$

This represents a quantization resolution of $\approx 8.64\text{ mA}$ per ADC step (resolution metric, not an overall system accuracy claim).

---

## 4. Protection Automation & Trip Logic Execution

```
             +-----------------------------------------+
             |            System Startup               |
             |   Relay: HIGH (Closed), Green LED: ON   |
             +-----------------------------------------+
                                  |
                                  v
+-------------------> /-----------------------\
|                     | Is System Tripped?    | --- YES ---> /-----------------------\
|                     \-----------------------/              | Reset Button Pressed? |
|                                 | NO                       \-----------------------/
|                                 v                               | YES         | NO
|                     +-----------------------+                   v             v
|                     | Read AC Current (40ms)|              [Reset Logic]   [Return]
|                     | Update LCD Telemetry  |
|                     +-----------------------+
|                                 |
|                                 v
|                     /-----------------------\
|                     |      I > Is ?         | --- NO ----> +-----------------------+
|                     \-----------------------/              | Clear Fault Timer     |
|                                 | YES                      | Status: NORMAL        |
|                                 v                          +-----------------------+
|                     +-----------------------+                          |
|                     | Start Timer (if new)  |                          |
|                     | Compute t_trip(I)     |                          |
|                     +-----------------------+                          |
|                                 |                                      |
|                                 v                                      |
|                     /-----------------------\                          |
|                     | (t_now - t_0) >= t?   | --- NO ------------------+
|                     \-----------------------/                          |
|                                 | YES                                  |
|                                 v                                      |
|                     +-----------------------+                          |
|                     |   EXECUTE TRIP        |                          |
|                     |   Relay: LOW (Open)   |                          |
|                     |   Red LED: ON         |                          |
|                     |   Latch Tripped State |                          |
|                     +-----------------------+                          |
|                                 |                                      |
+---------------------------------+--------------------------------------+
```

### 4.1 Elapsed-Time Evaluation (Non-Integrating Logic)
The firmware evaluates overcurrent onset and monitors elapsed fault duration:
* When $I > I_s$, if `faultActive` is false, the relay marks the timestamp $t_0 = \text{millis()}$ and computes $t_{\text{calc}}(I)$.
* If the fault persists continuously such that $(t_{\text{now}} - t_0) \ge t_{\text{calc}}$, the trip sequence executes.
* If load current drops back below $I_s$ prior to elapsed expiration, `faultActive` resets to false and the timer is cleared, preventing spurious tripping on short transient current disturbances.

### 4.2 Latching Tripping Sequence & Lockout
Upon confirmation of an actionable fault duration:
1. **Relay Actuation:** Pin `D8` is driven LOW. Because the relay module is active-LOW, driving `D8` LOW energizes the relay coil, opening the Normally Closed (N.C.) mechanical contacts in series with the AC load.
2. **Optical Annunciation:** Green LED (`D7`) is extinguished; Red LED (`D6`) illuminates.
3. **Telemetry Lockout:** The LCD is cleared and displays:
   ```text
   Line 0: SYSTEM TRIPPED!
   Line 1: Press to Reset
   ```
4. **Software Lockout:** Variable `isTripped` latches to `true`. Main loop execution halts measurement polling and continuously scans pushbutton `D2`. Depressing `D2` resets state variables, de-energizes the relay coil (re-closing N.C. contacts), and restores normal monitoring.

---

## 5. Calculated Operating Times

Evaluating the deterministic characteristic equation with $I_s = 0.40\text{ A}$ and $TMS = 0.05$ across the operational envelope of the test bench ($0.40\text{ A} \le I \le 1.00\text{ A}$) yields the calculated operating timetable:

| Load Current ($I$) | Multiplier ($PSM = I/I_s$) | Calculated Operating Time ($t$) | Theoretical Curve Formula |
| :---: | :---: | :---: | :---: |
| **$0.40\text{ A}$** | $1.00$ | $\infty$ (Asymptotic boundary) | Continuous operation (No Trip) |
| **$0.50\text{ A}$** | $1.25$ | **$2.700\text{ s}$** | $t = 0.675 / (1.25 - 1.0) = 2.70\text{ s}$ |
| **$0.60\text{ A}$** | $1.50$ | **$1.350\text{ s}$** | $t = 0.675 / (1.50 - 1.0) = 1.35\text{ s}$ |
| **$0.70\text{ A}$** | $1.75$ | **$0.900\text{ s}$** | $t = 0.675 / (1.75 - 1.0) = 0.90\text{ s}$ |
| **$0.80\text{ A}$** | $2.00$ | **$0.675\text{ s}$** | $t = 0.675 / (2.00 - 1.0) = 0.675\text{ s}$ |
| **$0.90\text{ A}$** | $2.25$ | **$0.540\text{ s}$** | $t = 0.675 / (2.25 - 1.0) = 0.54\text{ s}$ |
| **$1.00\text{ A}$** | $2.50$ | **$0.450\text{ s}$** | $t = 0.675 / (2.50 - 1.0) = 0.45\text{ s}$ |

### 5.1 Program Timing Resolution & Deterministic Latency
The complete execution loop cycle consists of:
* ADC Sampling Window: $40.0\text{ ms}$
* Loop Pause Interval: $50.0\text{ ms}$
* $I^2C$ LCD Bus Communication & Arithmetic Overhead: $\approx 10.0\text{ ms}$
* **Total Loop Execution Period ($T_{\text{loop}}$):** $\approx 100.0\text{ ms}\ (0.10\text{ s})$

Because the firmware evaluates trip conditions once every loop cycle, the **`0.10 s`** polling bound applies **from the moment the fault is detected only**. Accounting for up to one loop cycle to detect the fault before starting the timer plus up to one cycle at the trip decision, the total latency from actual fault onset can reach approximately **`0.2 s (Estimated)`** (not timestamp-measured). Across the $0.45 - 2.70\text{ s}$ operating range, the single-cycle `$0.10\text{ s}$` bound corresponds to **$3.70\% - 22.22\%$** of the calculated trip time ($3.70\%$ at $2.70\text{ s}$, $7.41\%$ at $1.35\text{ s}$, $11.11\%$ at $0.90\text{ s}$, $14.81\%$ at $0.675\text{ s}$, $18.52\%$ at $0.54\text{ s}$, and $22.22\%$ at $0.45\text{ s}$).

---

## 6. Hardware Implementation & Bench Observations

### 6.1 Assembled Hardware Prototype & Experimental Bench

<p align="center">
  <img src="images/prototype_bench_overview.jpg" alt="Assembled Prototype Benchtop Setup" width="780" />
  <br />
  <em>Figure 6.1: Complete experimental benchtop setup showing step-down transformer, ceramic cement load resistors, Arduino Uno, sensing and switching modules, and I2C LCD.</em>
</p>

<p align="center">
  <img src="images/prototype_zmct103c_relay.jpg" alt="ZMCT103C Sensor and Relay Switching Stage" width="780" />
  <br />
  <em>Figure 6.2: Close-up view of the ZMCT103C micro-current transformer module (primary conductor routed through the toroidal core) and the 1-channel electromechanical relay module.</em>
</p>

<p align="center">
  <img src="images/lcd_normal_telemetry.jpg" alt="LCD Telemetry Normal State" width="380" />
  &nbsp;&nbsp;
  <img src="images/lcd_tripped_state.jpg" alt="LCD Telemetry Tripped State" width="380" />
  <br />
  <em>Figure 6.3: 16x2 character LCD telemetry in normal operating condition displaying measured load current (0.13 A, from an external low-current load below the 0.40 A pickup) [Left], and following an overcurrent trip displaying SYSTEM TRIPPED! lockout annunciation [Right].</em>
</p>

<p align="center">
  <img src="images/trip_led_indicator.jpg" alt="Trip Status LED Indicator" width="500" />
  <br />
  <em>Figure 6.4: Breadboard status-LED stage with the trip LED lit (relay-module indicator also lit, top right).</em>
</p>

### 6.2 Component Reference

> *Illustrative catalog images of individual component modules used; see Section 6.1 above for photographs of the physical assembled prototype. Load bank: eight wire-wound ceramic resistors ($4 \times 3\,\Omega$ and $4 \times 4\,\Omega$) combined in series/parallel configurations.*

<p align="center">
  <img src="images/Arduino.jpg" alt="Arduino Uno Development Board" width="240" />
  &nbsp;&nbsp;
  <img src="images/ZMCT103C.jpg" alt="ZMCT103C Current Transformer" width="240" />
  &nbsp;&nbsp;
  <img src="images/Relay.jpg" alt="1-Channel 5V Relay Module" width="240" />
</p>
<p align="center">
  <img src="images/LCD.jpg" alt="16x2 I2C LCD Display" width="240" />
  &nbsp;&nbsp;
  <img src="images/Transformer.jpg" alt="Step-Down Transformer" width="240" />
  &nbsp;&nbsp;
  <img src="images/Resistors.jpg" alt="Load Resistors" width="240" />
</p>

### 6.3 Microcontroller Pin Allocation Table

| Arduino Uno Pin | Peripheral Destination | Signal Description | Electrical Characteristics |
| :---: | :---: | :--- | :--- |
| **`A0`** | ZMCT103C Output | Conditioned analog AC voltage proportional to primary current | $0.0 - 5.0\text{ V}$ ($2.5\text{ V DC}$ mid-rail bias) |
| **`D8`** | Relay Module Input | Digital trip command line | Active-LOW; drives relay coil |
| **`D7`** | Green LED Anode | Normal system status indicator | Active-HIGH through current-limiting resistor |
| **`D6`** | Red LED Anode | Fault / Tripped status indicator | Active-HIGH through current-limiting resistor |
| **`D2`** | Push Button | Manual lockout reset input | Polled digital input with internal pull-up (`INPUT_PULLUP`) |
| **`A4`** | PCF8574 Backpack | $I^2C$ Serial Data (`SDA`) | Open-drain bidirectional data line with pull-up |
| **`A5`** | PCF8574 Backpack | $I^2C$ Serial Clock (`SCL`) | Synchronous clock line |
| **`5V` / `GND`** | System VCC / Ground | DC power distribution rails | Regulated $5.0\text{ V DC}$ from USB / onboard regulator |

> **Bench Testing Note (`D2`):** A jumper wire replaced the reset pushbutton during bench tests for easier wiring; the pushbutton was restored for the final presentation.

---

## 7. Complete Embedded Firmware Listing

The complete, unabridged embedded C/C++ source code deployed onto the ATmega328P microcontroller (`Code/Protection_Proj.ino`):

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// ==========================================
// 1. PIN DEFINITIONS & HARDWARE SETUP
// ==========================================
#define SENSOR_PIN A0    // Analog input from ZMCT103C
#define RELAY_PIN 8      // Digital output to Relay IN
#define GREEN_LED 7      // Digital output for Normal Status LED
#define RED_LED 6        // Digital output for Fault/Trip Status LED
#define RESET_BTN 2      // Digital input for Reset Button

LiquidCrystal_I2C lcd(0x27, 16, 2);

// ==========================================
// 2. PROTECTION SYSTEM PARAMETERS
// ==========================================
const float ALPHA = 1.0;
const float BETA = 13.5;

// Relay Settings optimized for 12V AC / 2A Transformer Prototype
const float Is = 0.4;       // Pick-up current (A)
const float TMS = 0.05;     // Time Multiplier Setting
const float CALIBRATION_FACTOR = 5.0; 

// ==========================================
// 3. SYSTEM STATE VARIABLES
// ==========================================
bool isTripped = false;           
bool faultActive = false;         
unsigned long faultStartTime = 0; 

void setup() {
  Serial.begin(9600);
  pinMode(RELAY_PIN, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  pinMode(RESET_BTN, INPUT_PULLUP);

  digitalWrite(RELAY_PIN, HIGH); 
  digitalWrite(GREEN_LED, HIGH);
  digitalWrite(RED_LED, LOW);

  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("OCR System Ready");
  lcd.setCursor(0, 1);
  lcd.print("12V AC Prototype");
  delay(2000);
  lcd.clear();
}

void loop() {
  if (isTripped && digitalRead(RESET_BTN) == LOW) {
    resetSystem();
    delay(200);
  }

  if (isTripped) return; 

  float current = readACCurrent();

  lcd.setCursor(0, 0);
  lcd.print("Current: ");
  lcd.print(current, 2);
  lcd.print(" A  ");

  if (current > Is) {
    if (!faultActive) {
      faultActive = true;
      faultStartTime = millis(); 
    }

    float tripTimeSeconds = (BETA * TMS) / (pow((current / Is), ALPHA) - 1.0);
    unsigned long tripTimeMillis = tripTimeSeconds * 1000;

    lcd.setCursor(0, 1);
    lcd.print("Fault! t:");
    lcd.print(tripTimeSeconds, 2);
    lcd.print("s  ");

    if ((millis() - faultStartTime) >= tripTimeMillis) {
      triggerRelay();
    }
  } 
  else {
    faultActive = false;
    lcd.setCursor(0, 1);
    lcd.print("Status: NORMAL  ");
  }
  delay(50);
}

// ==========================================
// 4. CUSTOM FUNCTIONS
// ==========================================
float readACCurrent() {
  uint32_t samplePeriod = 40; 
  uint32_t t_start = millis();
  int max_val = 0;
  int min_val = 1023; 
  
  while (millis() - t_start < samplePeriod) {
    int adc_val = analogRead(SENSOR_PIN);
    if (adc_val > max_val) max_val = adc_val;
    if (adc_val < min_val) min_val = adc_val;
  }
  
  float v_swing = ((max_val - min_val) / 1023.0) * 5.0; 
  float v_rms = v_swing / 2.8284; 
  float calculated_current = v_rms * CALIBRATION_FACTOR; 
  if(calculated_current < 0.08) calculated_current = 0.0;
  
  return calculated_current;
}

void triggerRelay() {
  isTripped = true;
  digitalWrite(RELAY_PIN, LOW);    
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(RED_LED, HIGH);  

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("SYSTEM TRIPPED!");
  lcd.setCursor(0, 1);
  lcd.print("Press to Reset");
}

void resetSystem() {
  isTripped = false;
  faultActive = false;
  digitalWrite(RELAY_PIN, HIGH);   
  digitalWrite(RED_LED, LOW);
  digitalWrite(GREEN_LED, HIGH);

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("System Reset...");
  delay(1000);
  lcd.clear();
}
```

---

## 8. Benchtop Test Setup, Procedure & Observations

### 8.1 Toolchain & Library Setup
To compile and flash the firmware using the **Arduino IDE** or **PlatformIO**:
1. Install the official **Arduino AVR Boards** core package.
2. Install the **LiquidCrystal_I2C** library via the Library Manager.
3. Configure the $I^2C$ backpack address (`0x27` or `0x3F`).

### 8.2 Step-by-Step Bench Analysis Procedure
1. **Nominal Load Analysis ($I < I_s$):**
   * With no load connected (or an external load keeping $I < 0.40\text{ A}$), verify that the LCD indicates `Status: NORMAL`, the Green LED illuminates continuously, and relay contacts remain closed. *(Note: the bench load bank of $4 \times 3\,\Omega + 4 \times 4\,\Omega$ resistors produces only overload currents at $12\text{ V}$—the lowest reachable current, with all eight resistors in series at $28\,\Omega$, is $\approx 0.43\text{ A}$, above the $0.40\text{ A}$ pickup.)*
2. **Controlled Overcurrent Testing ($I > I_s$):**
   * Combine the ceramic power load resistors ($4 \times 3\,\Omega$ and $4 \times 4\,\Omega$) to generate test overload currents above $I_s$ (e.g. $0.60\text{ A}$ at $20\,\Omega$, $0.80\text{ A}$ at $15\,\Omega$, $1.00\text{ A}$ at $12\,\Omega$ at $12\text{ V}$).
   * Observe the calculated trip time `t(I)` on the LCD (`Fault! t:...s` — recomputed each loop, not a countdown timer) and verify that mechanical contact opening occurs with the delay varying inversely with the load current.
3. **Short-transient test (timer-reset behaviour):**
   * Introduce a transient overload and return below $I_s$ prior to the calculated trip time expiration.
   * Verify that the relay suppresses tripping, resets `faultActive`, and maintains system continuity.
4. **Post-Trip Lockout & Reset Results:**
   * Allow the fault to persist until `SYSTEM TRIPPED!` is annunciated and the red trip LED illuminates.
   * Verify that the circuit remains locked out indefinitely.
   * Trigger the reset input on `D2` (jumper wire during bench tests; pushbutton on the final presentation) and confirm that nominal load conduction is restored.

> **Operational Note:** During bench testing, the eight load resistors ($4 \times 3\,\Omega$ and $4 \times 4\,\Omega$) were connected in every series/parallel combination the bench allowed, up to the $12\text{ V} / 2\text{ A}$ transformer's rating. In the combinations tested the relay tripped and locked out, with the delay varying inversely with load current, and no incorrect operation was observed in the combinations tested (qualitative observation). Load currents were measured with a UNI-T UT89X digital multimeter; trip times were not formally recorded.

### 8.3 Results Summary (Calculated vs. Measured)

| Load Current ($I$) | Multiplier ($PSM = I/I_s$) | Calculated Operating Time ($t$) | Measured Trip Time | Polling Bound ($+0.10\text{ s}$ after detection; up to $\approx 0.2\text{ s}$ total, Estimated) |
| :---: | :---: | :---: | :---: | :---: |
| $0.50\text{ A}$ | $1.25$ | $2.700\text{ s}$ | Not recorded | $3.70\%$ |
| $0.60\text{ A}$ | $1.50$ | $1.350\text{ s}$ | Not recorded | $7.41\%$ |
| $0.70\text{ A}$ | $1.75$ | $0.900\text{ s}$ | Not recorded | $11.11\%$ |
| $0.80\text{ A}$ | $2.00$ | $0.675\text{ s}$ | Not recorded | $14.81\%$ |
| $0.90\text{ A}$ | $2.25$ | $0.540\text{ s}$ | Not recorded | $18.52\%$ |
| $1.00\text{ A}$ | $2.50$ | $0.450\text{ s}$ | Not recorded | $22.22\%$ |

---

## 9. Engineering Scope, Limitations & Future Enhancements

### 9.1 Technical Boundaries of the Bench Prototype
* **Sinusoidal Approximation:** The peak-to-peak voltage calculation assumes pure sinusoidal current waveforms ($V_{\text{RMS}} = V_{pp} / 2\sqrt{2}$). Non-linear loads or saturated CT outputs containing high harmonic content (THD) introduce measurement inaccuracies.
* **Discrete Re-evaluation vs. True Mathematical Integration:** The firmware calculates trip time based on the instantaneous current reading. Commercial numerical relays continuously integrate the fractional thermal accumulation index:
  $$M = \int_0^t \frac{dt}{t(I)} \ge 1.0$$
* **High-Set Instantaneous Overcurrent ($50$ Element):** The prototype focuses purely on time-overcurrent ($51$ element) protection. Industrial relays combine inverse curves with an instantaneous trip threshold ($I_{\text{fault}} \ge 8 - 10 \cdot I_s$) operating within $10 - 20\text{ ms}$.
* **No pickup hysteresis:** There is no hysteresis band around the `0.40 A` pickup threshold (`Protection_Proj.ino:69`), so measurement jitter near pickup resets `faultActive` and clears the timer.
* **Peak-detect noise sensitivity:** The 40 ms `max - min` peak-detect window (`readACCurrent()`) is sensitive to single-sample noise spikes.
* **Not fail-safe on MCU power loss:** Driving `D8` active-LOW energizes the relay coil to open the Normally Closed (N.C.) contacts; if the Arduino loses power, the N.C. contacts remain closed.
* **Library version requirement:** `lcd.init()` (`Protection_Proj.ino:44`) requires `LiquidCrystal_I2C` (`>= 1.1.2`).
* **Standard compliance:** Not a certified protection device; IEC 60255-151 accuracy compliance was not tested.

### 9.2 Future Enhancements
1. **True RMS DSP Implementation:** Upgrading to recursive discrete-time RMS computation ($\sqrt{\frac{1}{N} \sum_{k=1}^N v_k^2}$) using an onboard hardware timer interrupt (e.g., Timer1 at $1.0\text{ kHz}$ sampling frequency).
2. **Fractional Energy Accumulator:** Implementing numerical integration $\sum \frac{\Delta t}{t(I)}$ to accurately track time-varying fault magnitudes.
3. **EEPROM Parameter Storage:** Incorporating rotary encoders or pushbuttons to dynamically modify $I_s$, $TMS$, and select between IEC Normal, Very, and Extremely Inverse curves without recompiling firmware.
4. **Current Transformer Saturation Mitigation:** Integrating Rogowski coils or active flux compensation to prevent CT core saturation during deep short circuits.
5. **Multi-Relay Coordination / Selectivity Study:** Testing upstream/downstream IDMT grading with two or more relays to validate selectivity margins under radial feeder faults.

---

## 10. Repository File Structure

```
Overcurrent-Relay-with-Very-Inverse-Type/
├── images/                                # Engineering diagrams, prototype photos, and component references
│   ├── block_diagram.png                  # System block diagram and power circuit
│   ├── prototype_bench_overview.jpg       # Assembled physical prototype and test bench overview
│   ├── prototype_zmct103c_relay.jpg       # ZMCT103C CT sensor and relay module close-up
│   ├── lcd_normal_telemetry.jpg           # 16x2 LCD display during normal load conduction (0.13 A)
│   ├── lcd_tripped_state.jpg              # 16x2 LCD display during latched trip condition
│   ├── trip_led_indicator.jpg             # Physical breadboard status indicator in tripped state
│   ├── Arduino.jpg                        # Component reference: Microchip ATmega328P development board
│   ├── ZMCT103C.jpg                       # Component reference: ZMCT103C current transformer module
│   ├── Relay.jpg                          # Component reference: 1-channel 5V electromechanical relay module
│   ├── LCD.jpg                            # Component reference: 16x2 I2C character LCD display
│   ├── Transformer.jpg                    # Component reference: 12V AC step-down bench transformer
│   └── Resistors.jpg                      # Component reference: Ceramic power load resistors
├── Code/                                  # Embedded microcontroller source code
│   └── Protection_Proj.ino                # Complete Arduino firmware implementation
├── Docs/                                  # Academic documentation and reports
│   ├── overcurrent-relay-very-inverse.pdf # Full formal technical report (PDF)
│   └── LaTeX_Source/                      # Complete LaTeX source files and TikZ assets
│       ├── overcurrent-relay-very-inverse.tex
│       └── Images/                        # Standalone LaTeX mirror: 12 image copies + logo.png (for independent/Overleaf builds)
├── .gitignore                             # Build, LaTeX, and IDE ignore rules
├── LICENSE                                # MIT License
└── README.md                              # Master repository engineering documentation
```

> **Asset Layout Note:** `Docs/LaTeX_Source/Images/` intentionally retains a byte-identical copy of the 12 images in `images/` (plus `logo.png`) so the LaTeX report builds standalone (e.g., on Overleaf) without relative path adjustments.

---

## 11. Author & Academic Attribution

```
Abd El-Rhman Muhammad Saad
Course Project — Electrical Engineering Department, Alexandria University
Alexandria, Egypt
```
