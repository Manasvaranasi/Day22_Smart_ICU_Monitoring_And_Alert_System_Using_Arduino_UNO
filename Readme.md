# 🏥 Smart ICU Patient Monitoring & Alert System

## 📌 Project Overview

The Smart ICU Patient Monitoring & Alert System is an Arduino UNO-based healthcare automation project designed to continuously monitor a patient's condition and alert healthcare staff when abnormal situations occur.

The system monitors patient temperature and saline bottle level, providing real-time alerts through LEDs, buzzer notifications, and an LCD display. This helps nurses and doctors respond quickly to critical situations, especially when patients are unconscious or unable to call for help.

---

## 🎯 Objectives

- Monitor patient body temperature.
- Monitor saline bottle level automatically.
- Detect critical patient conditions.
- Provide real-time visual and audible alerts.
- Reduce manual monitoring workload.
- Improve patient safety in hospital environments.

---

## 🛠 Components Used

- Arduino UNO
- TMP36 Temperature Sensor
- HC-SR04 Ultrasonic Sensor
- LCD 16×2 Display
- Piezo Buzzer
- Green LED
- Yellow LED
- Red LED
- Breadboard
- Jumper Wires
- 220Ω Resistors

---

## ⚙️ Working Principle

The system continuously monitors:

### 🌡 Patient Temperature

The TMP36 sensor simulates patient body temperature.

### 💉 Saline Bottle Level

The HC-SR04 ultrasonic sensor measures the saline level inside the bottle.

### 🚨 Alert System

If abnormal conditions are detected:

- LEDs indicate status.
- Buzzer alerts nurses.
- LCD displays warning messages.

---

## 🏥 Patient Status Conditions

### ✅ Normal Condition

Conditions:

```text
Temperature ≤ 38°C
Saline Level Normal
```

LCD:

```text
PATIENT SAFE
T:36C S:OK
```

Green LED ON

Buzzer OFF

---

### ⚠️ High Fever

Conditions:

```text
Temperature > 38°C
```

LCD:

```text
HIGH FEVER
39 C
```

Yellow LED ON

Buzzer ON

---

### 💉 Saline Low

Conditions:

```text
Saline Distance > 20 cm
```

LCD:

```text
SALINE LOW
REPLACE NOW
```

Red LED ON

Buzzer ON

---

### 🚨 Critical Condition

Conditions:

```text
Temperature > 38°C
AND
Saline Distance > 20 cm
```

LCD:

```text
CRITICAL ALERT
CALL NURSE
```

Red LED ON

Continuous Buzzer

---

## 🔌 Circuit Connections

### TMP36 Temperature Sensor

| TMP36 Pin | Arduino UNO |
|-----------|-------------|
| Left | 5V |
| Middle | A0 |
| Right | GND |

---

### HC-SR04 Ultrasonic Sensor

| HC-SR04 Pin | Arduino UNO |
|-------------|-------------|
| VCC | 5V |
| GND | GND |
| TRIG | D9 |
| ECHO | D10 |

---

### Green LED

| LED Pin | Arduino UNO |
|----------|-------------|
| Anode (+) | D2 |
| Cathode (-) | 220Ω → GND |

---

### Yellow LED

| LED Pin | Arduino UNO |
|----------|-------------|
| Anode (+) | D3 |
| Cathode (-) | 220Ω → GND |

---

### Red LED

| LED Pin | Arduino UNO |
|----------|-------------|
| Anode (+) | D4 |
| Cathode (-) | 220Ω → GND |

---

### Piezo Buzzer

| Pin | Arduino UNO |
|------|-------------|
| Positive (+) | D5 |
| Negative (-) | GND |

---

### LCD 16×2 Display

| LCD Pin | Arduino UNO |
|----------|-------------|
| VSS | GND |
| VDD | 5V |
| VO | GND |
| RS | D12 |
| RW | GND |
| E | D11 |
| D4 | A1 |
| D5 | A2 |
| D6 | A3 |
| D7 | A4 |
| LED+ | 5V |
| LED- | GND |

---

## 🚀 Features

- Real-Time Patient Monitoring
- Temperature Monitoring
- Saline Level Monitoring
- Automatic Alert System
- LCD Status Dashboard
- Visual Status Indicators
- Audible Emergency Alerts
- Hospital Automation Concept

---

## 🌍 Applications

- Hospitals
- ICU Monitoring Systems
- Patient Care Units
- Healthcare Automation
- Smart Medical Devices
- Remote Patient Monitoring Systems
- Medical IoT Applications

---

## 📊 System Workflow

1. Read patient temperature.
2. Measure saline bottle level.
3. Analyze patient condition.
4. Display status on LCD.
5. Generate alerts if abnormalities are detected.
6. Notify healthcare staff through buzzer and LEDs.
7. Repeat continuously.

---

## 📈 Learning Outcomes

- Arduino Programming
- Healthcare Monitoring Systems
- Sensor Interfacing
- LCD Display Programming
- Embedded Systems Design
- Real-Time Monitoring
- Medical Automation Concepts

---

## 🔮 Future Enhancements

- Heart Rate Monitoring Sensor
- SpO₂ Monitoring
- ECG Monitoring
- ESP32 IoT Integration
- Cloud Data Logging
- Mobile App Notifications
- Nurse Station Dashboard
- AI-Based Patient Analysis
- CCTV-Based Patient Monitoring

---

## 👨‍💻 Author

**MANAS VARANASI**

### 🚀 45 Days Embedded & Electronics Challenge

### 📅 Day 22 of 45

### 🏥 Project: Smart ICU Patient Monitoring & Alert System

*One Project Every Day | Learning • Building • Innovating • Growing*