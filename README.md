# Smart Pill Box

An Arduino-based medication reminder system designed to help elderly users take their medication on time through automated alerts, visual indicators, and sensor-based detection.

## Project Description

The Smart Pill Box is designed to simplify medication management, particularly for elderly users who may have difficulty remembering their medication schedules.

The system follows a dual-user approach:
- **Caregivers:** Configure medication time intervals using a keypad.
- **Elderly Users:** Simply wait for the reminder and pick up their medication without needing to interact with the configuration settings.

By combining audio alerts, visual indicators, and an ultrasonic sensor, the system provides an accessible and user-friendly medication reminder experience.

## Project Demonstration

Explore the project through the following links:

- **YouTube Video:** https://youtu.be/wevJhDMo2_M
- **Wokwi Simulation:** https://wokwi.com/projects/461167741978820609

## Project Files

- `6722780895.pdf` – Arduino source code and project implementation documentation.
## Key Features

- **Customizable Medication Schedule:** Allows caregivers to configure time intervals for morning, afternoon, and evening doses.
- **Automated Alerts:** Uses a buzzer and LED indicators to notify users when it is time to take medication.
- **Dose Identification:** Displays the current medication period using a 7-segment display.
- **Automatic Alarm Control:** Uses an ultrasonic sensor to detect medication pickup and automatically stop the alarm.
- **Manual Confirmation:** Provides a keypad-based alternative for stopping the alarm when sensor detection is unavailable.
- **30-Day Operation:** Designed to support a 30-day medication reminder cycle.

## Hardware Components

| Component | Function |
|---|---|
| Arduino Board | Main controller of the system |
| 4x4 Matrix Keypad | Medication schedule configuration |
| 7-Segment Display | Displays the current medication period |
| LEDs | Provides visual reminders for each dose |
| Buzzer | Generates audio alerts |
| Ultrasonic Sensor | Detects medication pickup |

## System Operation

### 1. Schedule Configuration

Caregivers use the keypad to configure the time intervals between medication doses.

| Key | Function |
|---|---|
| A | Configure the interval between morning and afternoon doses |
| B | Configure the interval between afternoon and evening doses |
| C | Configure the interval between evening and the next morning doses |
| 0–9 | Enter numeric values |
| # | Confirm input |
| * | Clear input |
| D | Manual alarm confirmation |

### 2. Medication Reminder

When the configured time interval is reached:
1. The buzzer generates an audio alert.
2. The corresponding LED indicator turns on.
3. The 7-segment display indicates the current medication period.

### 3. Alarm Deactivation

The ultrasonic sensor detects when the medication is picked up and automatically stops the alarm.

A manual confirmation option is also available through the keypad.

## Design Considerations

- **Accessibility:** Uses numbers, colors, and sound instead of relying on text-based instructions, making the system easier for elderly users to understand.
- **User Experience:** Separates system configuration from daily usage, allowing caregivers to manage settings while elderly users interact with the device through simple actions.
- **Cost Efficiency:** Uses relatively simple and affordable electronic components to keep the system suitable for household use.
- **Simplicity:** Uses a single-digit 7-segment display to minimize interface complexity.




## Technologies & Tools

- Arduino / Embedded C/C++
- Electronic Components and Sensors
- Wokwi (Hardware Simulation)

---
*Developed as part of the CSS332 Microcontrollers and Applications course project.*
