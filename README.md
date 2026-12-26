<img width="2916" height="3418" alt="WhatsApp Image 2026-12-26 at 1 02 04 PM" src="https://github.com/user-attachments/assets/30f15803-b4aa-4bb6-977d-715d9a1b15c1" />
# Smart Door Lock System (Arduino)

An embedded security system built with Arduino that controls a door lock using **RFID authentication** and a **4x4 Matrix Keypad**, providing real-time feedback via an **I2C LCD** and audio alerts.

## Features
- **Dual Authentication:** Unlock/Lock using a registered RFID card/tag or a 4-digit PIN.
- **360° Continuous Servo Control:** Timed rotation with auto-detach to prevent jitter and save power.
- **Visual & Audio Feedback:** 16x2 I2C LCD status messages and custom-frequency buzzer tones for valid/invalid attempts.
- **Auto-Recovery:** Built-in RFID module health check and auto-reinitialization.

## Hardware Components
- Arduino Uno / Nano
- MFRC522 RFID Reader & Tag
- 4x4 Matrix Keypad
- 16x2 LCD Display (I2C)
- 360° Continuous Rotation Servo Motor
- Active/Passive Buzzer

## Pin Configuration
| Component | Arduino Pin |
| :--- | :--- |
| **RFID (SDA / SS)** | D10 |
| **RFID (RST)** | D9 |
| **RFID (MOSI / MISO / SCK)** | D11 / D12 / D13 |
| **Keypad Rows (R1–R4)** | D8, D7, D6, D5 |
| **Keypad Cols (C1–C4)** | D4, D3, D2, A0 |
| **Servo Signal** | A1 |
| **Buzzer (+ / -)** | A2, A3 |
| **LCD I2C (SDA / SCL)** | A4, A5 |
# Smart--Door--Lock--Arduino
Arduino Smart Door Lock using RFID and Keypad
