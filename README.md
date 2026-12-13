# 🏥 IoT-Based IV Fluid Monitoring and Alert System

An affordable, ESP32-based intravenous (IV) infusion monitoring solution designed to track fluid levels across multiple beds in real time, prevent blood backflow and empty-bag complications, actuate an automatic local tube clamp, and alert nursing staff via a centralized web dashboard and mobile app.

> **Disclaimer:** This is an academic engineering prototype developed for educational and research purposes (Community Engagement Project 3, Semester V). It is **not** a certified medical device and must not be used for clinical patient care without regulatory approval and clinical validation.

---

## 📋 Problem Statement & Community Need

In busy and resource-constrained hospital wards, IV infusions are still monitored via periodic visual checks. If an empty IV bag goes unnoticed, blood backflow, clotting, phlebitis, or air entry into the tubing can occur.

A voluntary healthcare needs assessment survey conducted across **23 nursing professionals** (March–April 2026) in Mumbai hospitals revealed:
- **48%** experienced an IV bag running dry before replacement at least once a week.
- **52%** identified monitoring multiple patients simultaneously as a primary daily stressor.
- **87%** rated an automated low-bag alert as *extremely* or *very useful*.
- **63.6%** preferred a centralized **Nurse Station display** showing all beds, alongside local bedside audio/visual warnings.

---

## ✨ Key Features

- **Continuous Non-Invasive Weight Sensing:** Uses a 10 kg parallel-beam load cell and 24-bit HX711 ADC to track fluid weight without contacting the sterile saline pathway.
- **Real-Time Multi-Bed Monitoring:** Combines live sensor hardware tracking for **Bed 1** with simulated infusion channels for **Beds 2–4** to demonstrate ward-level scalability.
- **Two-Stage Threshold Control & Local Failsafe Clamping:**
  - **Low-Bag Threshold (`55 g` / ~45 mL remaining):** Triggers local buzzer/LED alerts, dispatches a Blynk IoT mobile push notification, updates the dashboard status, and actuates an **SG90 servo pinch clamp** on the IV tubing's slide clamp.
  - **Bag-Empty Threshold (`40 g` / ~30 mL remaining):** Escalates to a critical empty-bag alarm.
  - **Offline Resilience:** Clamping decisions run locally on the ESP32—the tube clamps reliably even if Wi-Fi or cloud connectivity drops.
- **Nurse Station Web Dashboard:** HTML/CSS/JS interface synced via Firebase Realtime Database displaying colour-coded bed statuses (`Normal`, `Low`, `Completed`, `Vacant`), estimated flow rate (`g/min`), time remaining, live weight trend graphs, and an acknowledgeable event log.
- **Mobile Push Alerts:** Remote status monitoring and smartphone alerts via the **Blynk IoT** mobile app.

---

## 🛠️ Hardware Components & Wiring Pinout

![System Block Diagram](docs/images/block_diagram.png)

### ESP32 DevKit Pin Connections

| Module | Module Pin | ESP32 Pin | Notes |
| :--- | :--- | :--- | :--- |
| **HX711 Amplifier** | `VCC` | `3.3V` | Load cell wired to `E+` (Red), `E-` (Black), `A+` (Green), `A-` (White) |
| **HX711 Amplifier** | `GND` | `GND` | Common ground |
| **HX711 Amplifier** | `DT` | `GPIO 4` | Serial data out (`DT_PIN` in `main.ino`) |
| **HX711 Amplifier** | `SCK` | `GPIO 5` | Serial clock (`SCK_PIN` in `main.ino`) |
| **SG90 Servo Clamp** | `VCC` | `5V` | External/USB 5V rail |
| **SG90 Servo Clamp** | `GND` | `GND` | Common ground |
| **SG90 Servo Clamp** | `PWM` | `GPIO 18` | Moves to `150°` to pinch slide clamp (`SERVO_PIN` in `main.ino`) |
| **Active Buzzer** | `+` | `GPIO 19` | Local audible warning |
| **Active Buzzer** | `-` | `GND` | Common ground |

---

## 💰 Bill of Materials (BOM)

Total prototype hardware cost is approximately **₹1,000 INR (~$12 USD)**, making it accessible for low-resource healthcare facilities:

| Sr. No. | Component | Qty | Approx. Cost (INR) | Purpose |
| :---: | :--- | :---: | :---: | :--- |
| 1 | ESP32 Development Board | 1 | ₹450 | Main microcontroller with built-in Wi-Fi |
| 2 | TAL220 Load Cell (10 kg) | 1 | ₹210 | Measures IV bag weight |
| 3 | HX711 24-Bit ADC Amplifier | 1 | ₹90 | Amplifies & digitizes strain-gauge signal |
| 4 | TowerPro SG90 Micro Servo | 1 | ₹150 | Actuates external IV tube slide clamp |
| 5 | Piezo Buzzer & Status LED | 1 | ₹5 | Local bedside audio/visual alert |
| 6 | Jumper Wires & USB Cable | 1 set | ₹95 | Interfacing and 5V power supply |
| 7 | Mechanical IV Stand | 1 | ₹0 | Fabricated in college mechanical workshop |
| **Total** | | | **₹1,000** | |

---

## 📊 Performance & Calibration Results

- **Calibration Linearity:** Calibrated across `65 g`, `100 g`, and `200 g` reference weights (`scale factor = 186 counts/g`), achieving a linear fit slope of **1.02** with measurement errors of **3.1%**, **1.0%**, and **2.0%** respectively.
- **Signal Filtering:** 10-sample moving average filter mitigates weight oscillations caused by IV bag swinging.
- **Clamping & Latency:**
  - Local servo clamp response time: **~5 seconds** from threshold crossing (`7/10` successful bench clamp trials).
  - Nurse Station dashboard refresh rate: **3–4 seconds**.
  - Blynk mobile push notification latency: **~6 seconds**.

---

## 📸 Prototype & Dashboard Preview

| Complete Prototype Setup | Servo Pinch Clamp |
| :---: | :---: |
| ![Assembled Prototype](docs/images/prototype_assembled.jpg) | ![Servo Clamp](docs/images/servo_clamp.jpg) |

| Nurse Station Web Dashboard | Blynk IoT Mobile Interface |
| :---: | :---: |
| ![Nurse Dashboard](docs/images/dashboard_preview.png) | ![Blynk Mobile App](docs/images/blynk_mobile_ui.jpg) |

---

## 📂 Repository Structure

```text
iv-monitoring-alert-system/
├── firmware/
│   └── src/
│       └── main.ino                    # C++ Arduino source code for ESP32
├── dashboard/                          # Nurse Station web UI (HTML, CSS, JS)
├── docs/
│   └── images/                         # Final report, IEEE paper, survey & figures
└── data/                               # Calibration logs & bench test datasets
