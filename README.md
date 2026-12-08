# Real-Time Color Recognition (Arduino & TCS3200)

An **Arduino Uno** project using a **TCS3200** frequency-output color sensor with a two-stage calibration workflow, displaying detected RGB values on a **16×2 I2C LCD** and reproducing the color on a **PWM-driven RGB LED**.

---

## Project Overview

The firmware consists of two sketches under `Arduino_Code/`:
1. **`Calibration.ino`:** Measures raw pulse widths across the red, green, and blue photodiode filters to establish min/max calibration bounds for the ambient lighting environment.
2. **`Color_Picker.ino`:** Maps live sensor readings against the calibrated bounds to `0–255` RGB values, displays them on the I2C LCD, and drives the RGB LED via PWM to reproduce the detected color.

---

## Components Used

* Arduino Uno
* TCS3200 Color Sensor
* 16×2 I2C LCD
* Common-cathode/anode RGB LED
* Push Button
* Breadboard & jumper wires

---

## Pin Configuration

| Component | Arduino Uno Pins |
| :--- | :--- |
| **TCS3200** | `S0 = D2`, `S1 = D3`, `S2 = D4`, `S3 = D5`, `OUT = D6` |
| **RGB LED (PWM)** | `R = D9`, `G = D10`, `B = D11` |
| **Push Button** | `D8` |
| **16×2 LCD (I2C)** | `SDA = A4`, `SCL = A5` |

---

## Circuit Diagram & Hardware Setup

![Circuit Diagram](Images/Circuit_Diagram.jpg)

![System Setup](Images/System_Setup.jpg)

---

## How to Run

1. Flash `Arduino_Code/Calibration.ino` and record the min and max pulse widths for Red, Green, and Blue in Serial Monitor.
2. Enter those calibrated bounds in `Arduino_Code/Color_Picker.ino`.
3. Flash `Arduino_Code/Color_Picker.ino` and press the push button (`D8`) to sample and display colors.

### Example LCD Output
```text
R: 120  G: 90
B: 45
```

---

## Author

Developed by **Abdelaziz Hassan**
