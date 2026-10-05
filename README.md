# 🏥 Automated IV Monitoring and Alert System

An IoT-based medical monitoring solution designed to track IV fluid levels across multiple beds in real-time, preventing dangerous backflow/empty bag situations and automating nurse alerts using an ESP32 microcontroller, load cells, and Firebase.

---

## ✨ Features
* **Real-Time Bed Monitoring:** Combines live sensor hardware tracking for Bed 1 with simulated channels for Beds 2–4.
* **Load Cell Precision:** Uses an HX711 amplifier and weight sensor to measure fluid weight accurately.
* **Automated Physical Alert:** Triggers an onboard Servo motor (actuator) whenever fluid levels drop below the defined safe threshold.
* **Cloud Integration:** Syncs live weight metrics and status flags instantly to a Firebase Realtime Database.
* **Wi-Fi Recovery:** Built-in connection loop with automated status checks.

---

## 🛠️ Hardware Components
* **Microcontroller:** ESP32 NodeMCU
* **Weight Sensor:** Load Cell with HX711 24-Bit Analog-to-Digital Converter
* **Actuator:** Standard Servo Motor (e.g., SG90 or MG996R)
* **Connectivity:** Onboard Wi-Fi (ESP32)

---

## 📂 Repository Structure
```text
iv-monitoring-alert-system/
├── firmware/
│   └── src/                # C++ Arduino source code (main.ino)
├── hardware/
│   ├── pcb/                # PCB design files & Gerber outputs
│   └── schematics/         # Circuit connection diagrams
├── dashboard/              # Frontend or monitoring UI configuration
├── docs/                   # Datasheets, images, and project reports
└── data/                   # Calibration logs and testing datasets