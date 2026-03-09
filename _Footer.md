# Army Autonomous Surveillance & Utility Bot  
## Project Documentation

---
-[[[Pertinent Information about Army Autonomous Surveillance & Utility Bot]]

## 0.1 Project Overview & Motion Control

### Problem Definition

Design an automatic, lightweight, efficient, ruggedized, economical, eco-friendly, and portable surveillance system consisting of a ground patrol bot and an aerial scout drone capable of autonomously monitoring, verifying, and documenting situational data in real-time.

---

### Coordinate Systems & Movement Logic

The system utilizes a hybrid motion control strategy to navigate complex environments:

#### Ground Bot (Cartesian / Differential Drive)
The 4WD ground platform operates on a Cartesian plane (X, Y) using differential drive logic. It is powered by high-torque DC motors to ensure reliable straight-line patrol and precise 90-degree turning.

#### Aerial Drone (6-DOF / Polar Coordinates)
The docked micro-drone utilizes a 6-Degree of Freedom (6-DOF) motion system. For mission execution (Takeoff → Rotate → Land), it relies on:
- Height sensing (Z-axis)
- Rotational coordinate control
- Optical flow stabilization

#### Docking Alignment (Mechanical Precision)
The recovery phase uses:
- IR-based homing assistance
- Mechanical V-guides
- Electromagnetic locking

This ensures a smooth transition from flight coordinates back to a fixed mechanical docking position.

---

## 0.2 Component Analysis & Specifications

## Basic System Components

| Sl.No | Components | Description | Function | Objective | Constraint |
|-------|------------|------------|----------|-----------|------------|
| 1 | Electromagnetic Dock | A 12V high-force magnet used to secure the drone to the ground bot during rugged movement. |  | ✅ | |
| 2 | NoIR Camera + IR LEDs | 8MP Night-vision camera paired with 850nm IR illuminators for 24/7 stealth monitoring. |  | ✅ |  |
| 3 | ToF & Optical Flow | Laser-based distance sensors and ground-tracking cameras to ensure CM-level landing precision. | ✅ |  |  |
| 4 | Pogo Pin Interface | Spring-loaded physical contact points for automatic power transfer from Bot to Drone. | | ✅ |  |
| 5 | RPi Zero 2W | The "High-Level Brain" responsible for RTSP video streaming and AI communication. | ✅ |  | |

## 0.2.1 Pertinent Information Gathering

| Sl.No | Component | Description | Reference |
|-------|-----------|------------|-----------|
| 1 | **LiFePO4 Battery** | 12V high-density, eco-friendly battery with 3000+ charge cycles | https://en.wikipedia.org/wiki/Lithium_iron_phosphate_battery |
| 2 | **ESP-NOW Protocol** | Low-latency, connectionless Wi-Fi protocol for Bot-Drone communication | https://www.espressif.com/en/products/software/esp-now/overview |
| 3 | **Planetary Geared Motors** | High-torque DC motors for rough terrain mobility | https://en.wikipedia.org/wiki/DC_motor |
| 4 | **LVD Module** | Low Voltage Disconnect system to prevent battery over-discharge below 10.5V | https://en.wikipedia.org/wiki/Battery_management_system |
| 5 | **ArUco Markers** | Binary markers for drone visual precision landing alignment | https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html |
| 6 | **PIR Sensor** | Passive Infrared sensor used for motion-based wake-up triggering | https://en.wikipedia.org/wiki/Passive_infrared_sensor |

---

## 0.3 Design & Requirement Matrix (Army Utility Application)

| Sl.No | Question | Answer | Function | Objective | Constraint |
|-------|----------|--------|----------|-----------|------------|
| 1 | Should the machine be automatic? | Fully automatic patrol and docking except mission data upload | Yes |  |  |
| 2 | What is the decided budget? | Engineered within ₹25,000 |  |  | Yes |
| 3 | Is there a status indicator? | No — Blackout Mode for tactical stealth |  | Yes |  |
| 4 | What power source is used? | 12V LiFePO4 / Solar Hybrid |  |  | Yes |
| 5 | What is the target weight? | Under 5 kg for rucksack portability |  | Yes |  |
| 6 | How is it controlled? | Laptop-based AI verification via encrypted Wi-Fi | Yes |  |  |
| 7 | How does it land? | Centimeter-level precision using ToF and IR homing | Yes | Yes |  |

---

## Source References

- Real-Time Streaming: Raspberry Pi Documentation  
- Drone Control: LiteWing ESP32-S3 Open Source Firmware  