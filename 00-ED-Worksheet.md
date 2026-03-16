[ED Worksheet](https://docs.google.com/spreadsheets/d/1iV53MUfzDUkbBmr2MroYgfllnnOjXaYl/edit?usp=drive_link&ouid=115435965445104098124&rtpof=true&sd=true)

---

# 0.1 Pertinent Information about Army Autonomous Surveillance & Utility Bot

## 0.1.1 Coordinate Systems & Movement Logic

The system utilizes a **hybrid motion control architecture** designed to navigate complex environments and support seamless cooperation between the ground platform and the aerial unit.

---

### 0.1.1.1 Ground Bot (Cartesian / Differential Drive)

The **4WD ground platform** operates on a **Cartesian plane (X, Y)** using **differential drive logic**.

#### Key Characteristics

- Powered by **high-torque DC motors**
- Supports **reliable straight-line patrol**
- Enables **precise 90° directional turning**
- Optimized for **rough terrain mobility and stability**

This motion model allows the bot to perform **controlled ground patrols while maintaining navigation simplicity**.

---

### 0.1.1.2 Aerial Drone (6-DOF / Polar Coordinates)

The **docked micro-drone** operates using a **6-Degree of Freedom (6-DOF)** flight system.

For mission execution (**Takeoff → Rotate → Land**) it relies on:

- **Height sensing (Z-axis control)**
- **Rotational coordinate control**
- **Optical flow stabilization**

These mechanisms allow the drone to perform **stable autonomous flight and controlled landing operations**.

---

### 0.1.1.3 Docking Alignment (Mechanical Precision)

The **recovery and docking phase** combines sensor assistance and mechanical alignment to ensure safe landing and attachment.

#### Docking System Components

- **IR-based homing assistance**
- **Mechanical V-guides**
- **Electromagnetic locking**

This ensures a **smooth transition from flight coordinates back to a fixed mechanical docking position**, allowing the drone to safely reattach to the ground bot.

---

# 0.2 Component Analysis & Specifications

## 0.2.1 Basic System Components

| Sl.No | Components | Description | Function | Objective | Constraint |
|------|------------|------------|----------|-----------|------------|
| 1 | Electromagnetic Dock | A 12V high-force magnet used to secure the drone to the ground bot during rugged movement. |  | ✅ |  |
| 2 | NoIR Camera + IR LEDs | 8MP Night-vision camera paired with 850nm IR illuminators for 24/7 stealth monitoring. |  | ✅ |  |
| 3 | ToF & Optical Flow | Laser-based distance sensors and ground-tracking cameras to ensure CM-level landing precision. | ✅ |  |  |
| 4 | Pogo Pin Interface | Spring-loaded physical contact points for automatic power transfer from Bot to Drone. |  | ✅ |  |
| 5 | RPi Zero 2W | The "High-Level Brain" responsible for RTSP video streaming and AI communication. | ✅ |  |  |

---

## 0.2.2 Pertinent Information Gathering

| Sl.No | Component | Description | Reference |
|------|-----------|------------|-----------|
| 1 | **LiFePO4 Battery** | 12V high-density, eco-friendly battery with 3000+ charge cycles | https://en.wikipedia.org/wiki/Lithium_iron_phosphate_battery |
| 2 | **ESP-NOW Protocol** | Low-latency, connectionless Wi-Fi protocol for Bot-Drone communication | https://www.espressif.com/en/products/software/esp-now/overview |
| 3 | **Planetary Geared Motors** | High-torque DC motors for rough terrain mobility | https://en.wikipedia.org/wiki/DC_motor |
| 4 | **LVD Module** | Low Voltage Disconnect system to prevent battery over-discharge below 10.5V | https://en.wikipedia.org/wiki/Battery_management_system |
| 5 | **ArUco Markers** | Binary markers for drone visual precision landing alignment | https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html |
| 6 | **PIR Sensor** | Passive Infrared sensor used for motion-based wake-up triggering | https://en.wikipedia.org/wiki/Passive_infrared_sensor |