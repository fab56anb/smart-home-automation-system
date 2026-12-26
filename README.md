# Smart Home Automation System Using Arduino

## Project Overview

This project implements a sensor-based smart home automation system using Arduino, a Passive Infrared (PIR) motion sensor, a Light Dependent Resistor (LDR), and relay modules.

The system automates fan and lighting control based on human motion and ambient light conditions. It is designed to reduce unnecessary electricity consumption by operating electrical appliances according to the surrounding environment.

## System Features

- **Automatic Motion Detection:** Uses a PIR sensor to detect human movement within the monitored area.
- **Motion-Based Fan Control:** Automatically switches the fan ON when motion is detected.
- **Light-Dependent LED Control:** Activates the LED only when motion is detected and the surrounding environment is sufficiently dark.
- **Automatic Shutdown:** Turns OFF the fan and LED after three seconds without further motion detection.
- **Relay-Based Switching:** Uses relay modules to control connected electrical appliances.

## Hardware Components

- Arduino microcontroller
- PIR motion sensor
- Light Dependent Resistor (LDR)
- Relay module
- LED
- Fan
- Connecting wires
- Power supply

## Working Principle

The system operates using two sensor inputs:

### 1. Motion Detection Using PIR Sensor

The PIR sensor monitors movement in the surrounding area.

- When motion is detected, the fan is switched ON.
- The system updates the last motion detection timestamp.
- The fan remains ON while motion continues to be detected.

### 2. Ambient Light Detection Using LDR

The LDR measures the surrounding light intensity through an analog input.

- When motion is detected and the light level is below the predefined threshold, the LED is switched ON.
- When sufficient ambient light is available, the LED remains OFF.

### 3. Automatic Appliance Shutdown

The system uses Arduino's `millis()` function to track the time elapsed since the last motion detection.

When no motion is detected for three seconds:

- The fan is switched OFF.
- The LED is switched OFF.
- The relay power control is deactivated.

## Control Logic

| Motion Detected | Ambient Condition | Fan | LED |
|---|---|---|---|
| Yes | Dark | ON | ON |
| Yes | Bright | ON | OFF |
| No, within timeout | Any | Remains in previous state | Remains in previous state |
| No, after timeout | Any | OFF | OFF |

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| PIR Sensor Output | Digital Pin 3 |
| LDR Analog Output | Analog Pin A0 |
| Relay Power Control | Digital Pin 6 |
| Fan Relay | Digital Pin 7 |
| LED Relay | Digital Pin 8 |

## Software Implementation

The system was programmed using Arduino C/C++.

Key programming functions and concepts include:

- `digitalRead()` – Reads the PIR sensor output.
- `analogRead()` – Reads ambient light intensity from the LDR.
- `digitalWrite()` – Controls the relay modules.
- `millis()` – Tracks elapsed time for automatic shutdown.
- Conditional statements – Implement sensor-based appliance control.
- Serial communication – Monitors sensor readings through the Serial Monitor.

The relay channels use active-low switching logic, where a LOW signal activates the connected relay.

## Technologies and Concepts

- Arduino Programming
- Embedded Systems
- Sensor Interfacing
- PIR Motion Detection
- Analog Signal Reading
- Light-Dependent Control
- Relay-Based Appliance Control
- Automation Logic
- Real-Time Embedded Control


## My Contributions

- **Code Debugging:** Assisted in identifying and resolving errors in the Arduino code to improve the functionality of the automation system.
- **Future System Enhancement:** Contributed to planning a potential extension of the project to distinguish human motion from animal movement, allowing the system to avoid unnecessarily activating the LED when an animal is detected.
- **System Development Planning:** Participated in discussions about improving the automation logic to make the system more intelligent and energy-efficient.

## Future Development

A proposed extension of the system is to incorporate animal detection capabilities. This would allow the automation system to distinguish between human and animal movement and activate lighting only when necessary.

This feature would require additional sensing or classification capabilities beyond the current PIR-based motion detection system.

## Academic Context

- **Project:** Smart Home Automation System
- **Platform:** Arduino
- **Project Type:** Academic/Engineering Project

## Repository Structure

```text
smart-home-automation-system/
│
├── README.md
│
├── smart_home_automation.ino
│
└── images/  (Optional: project setup and circuit diagrams)
```

## Future Improvements

- Integration with Wi-Fi for remote appliance control.
- Mobile application-based monitoring and control.
- Adjustable motion timeout and ambient light thresholds.
- Energy consumption monitoring.
- Integration with additional sensors for expanded home automation.


