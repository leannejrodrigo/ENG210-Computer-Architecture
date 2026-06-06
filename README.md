# 🛗 Solar-Powered Smart Elevator — Arduino

> ENG 210 – Computer Architecture | Canadian University Dubai | Spring 2024–25  
> Group Members: Yasmin Akram Issa, Aysha Ejaz, Leanne Jessica Rodrigo, Rufaid Omar  
> Instructor: Dr. Kuljeet Kaur

---

## Overview

A 3-floor smart elevator system powered by solar energy, built with an Arduino UNO. The system simulates real-world elevator behaviour including directional floor scheduling, automatic door control, motion-based door safety, and a full LCD status display — all powered by a solar panel and rechargeable batteries.

The project was first prototyped on **TinkerCad**, then implemented on physical hardware.

---

## Features

- **Solar-powered** — solar panel charges 6 × AA 1.2V batteries that run the entire system
- **3-floor operation** — floor call buttons (up/down) at each floor + internal floor selection buttons inside the elevator
- **Direction-aware scheduling** — serves floors in the current direction of travel before reversing (SCAN algorithm style)
- **Automatic door control** — per-floor DC motors open and close doors independently
- **PIR motion sensor safety** — holds doors open if motion is detected during closing
- **Accessibility features**:
  - LED indicators on each floor and inside the elevator for the hearing impaired
  - Buzzer inside the elevator for the visually impaired
  - LCD screen (16×2 I2C) showing current floor, direction, and door status
- **I2C expander (PCF8574)** — extends digital I/O pins beyond the Arduino's limit

---

## Hardware Components

| Component | Quantity | Purpose |
|---|---|---|
| Arduino UNO | 1 | Main microcontroller |
| Breadboard | 1 | Circuit extension |
| DC Motor (L298D driver) | 4 | 3 door motors + 1 lift motor |
| L298D Motor Driver | 2 | Motor power control (2 motors each) |
| PCF8574 I2C Expander | 1 | Additional digital I/O pins |
| LCD I2C 16×2 (0x27) | 1 | Floor and status display |
| PIR Motion Sensor | 1 | Door safety — reopens if motion detected |
| Solar Panel | 1 | Charges the battery pack |
| AA 1.2V Batteries | 6 | Powers the system |
| LEDs | 4 | Floor arrival indicators |
| Buzzer | 1 | Auditory alert for visually impaired |
| Resistors + 1 Diode | Various | Overcurrent protection + solar circuit |

---

## Software & Libraries

**Arduino IDE** was used for the final hardware deployment. TinkerCad was used for initial prototyping.

**Libraries required:**

```
Wire.h
LiquidCrystal_I2C.h
Adafruit_PCF8574.h
```

Install via Arduino Library Manager:
- Search **LiquidCrystal I2C** by Frank de Brabander
- Search **Adafruit PCF8574** by Adafruit

---

## Pin Configuration

| Pin(s) | Connected To |
|---|---|
| 13, 12, 11 | Internal lift buttons (floors 1, 2, 3) |
| 10, 9 | External UP buttons (floors 1, 2) |
| 7, 8 | External DOWN buttons (floors 2, 3) |
| 6, 5 | Door motor 1 (Floor 1) |
| 4, 3 | Door motor 2 (Floor 2) |
| A0, A1 | Door motor 3 (Floor 3) |
| A2, A3 | Lift motor |
| 2 | PIR motion sensor |
| PCF8574 pins 4–7 | LEDs (floors 1–3 + inside elevator) |
| PCF8574 pin 3 | Buzzer |

---

## Elevator State Machine

The system runs on a finite state machine with five states:

```
IDLE → MOVING → OPENING_DOOR → WAITING_DOOR_OPEN → CLOSING_DOOR → IDLE
```

| State | Description |
|---|---|
| `IDLE` | Waiting for a floor request |
| `MOVING` | Lift motor running; ~2 seconds per floor |
| `OPENING_DOOR` | Door motor opens for 1 second |
| `WAITING_DOOR_OPEN` | Holds open 2 seconds; resets timer if PIR detects motion |
| `CLOSING_DOOR` | Door motor closes for 1 second, then returns to IDLE |

---

## How to Run

### TinkerCad (Simulation)
1. Open [TinkerCad](https://www.tinkercad.com/)
2. Create a new circuit and replicate the schematic from the circuit diagram in `/docs/`
3. Paste the code from `elevator.ino` into the code editor
4. Click **Start Simulation**

> Note: TinkerCad only supports L293D motor drivers and up to 4 batteries — the physical build uses L298D and 6 batteries.

### Physical Hardware
1. Wire up components according to the pin configuration table above
2. Install the required libraries in Arduino IDE
3. Open `elevator.ino` and upload to the Arduino UNO
4. Power the circuit via the solar-charged battery pack

---

## Repository Structure

```
solar-elevator/
│
├── elevator.ino          # Main Arduino sketch
├── README.md             # This file
│
├── docs/
│   ├── circuit_diagram.png     # Full wiring schematic
│   ├── project_report.pdf      # Final project report (ENG 210)
│   └── tinkercad_screenshot.png
│
└── media/
    ├── demo.mp4          # Physical build demo video (if available)
    └── photos/           # Build photos
```

---

## Future Work

- **ML-based scheduling** — reinforcement learning or fuzzy logic to optimize floor dispatch during peak hours
- **Regenerative braking** — recover energy when the cabin descends
- **Better battery management** — explore supercapacitors for rapid charge/discharge cycles
- **Wireless connectivity** — app or web interface to call the elevator remotely
- **Lifecycle & carbon footprint analysis** — quantify environmental impact of components

---

## References

- [AlieksieievYurii/Elevator (GitHub)](https://github.com/AlieksieievYurii/Elevator/blob/master/Elevator/Elevator.ino)
- [DC Motor control with Arduino (YouTube)](https://www.youtube.com/watch?v=Ey4xoG970Go&t=27s)
- [Motor driver tutorial (YouTube)](https://www.youtube.com/watch?v=FKekzzj5844)
- [Solar panel with Arduino (YouTube)](https://www.youtube.com/watch?v=_w3epRP0FjM)
- University lab materials — Canadian University Dubai, ENG 210

---

## License

This project was submitted as an academic assignment. Feel free to use it for learning purposes with attribution.
