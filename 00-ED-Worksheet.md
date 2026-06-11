[ED Worksheet](https://docs.google.com/spreadsheets/d/1iV53MUfzDUkbBmr2MroYgfllnnOjXaYl/edit?usp=sharing&ouid=116667346395918667487&rtpof=true&sd=true)

# 0.1 Pertinent Information about Army Autonomous Surveillance & Utility Bot

## 0.1.1 Coordinate Systems & Movement Logic

The system utilizes a **hybrid motion control architecture** designed to navigate complex environments and support seamless cooperation between the ground platform and the aerial unit.

---

### 0.1.1.1 Ground Bot (Cartesian / Differential Drive)

**New Capability Additions:**
- Manual override interface for direct control
- Ethical engagement protocol integration

#### Key Characteristics
- Powered by high-torque DC motors
- Supports reliable straight-line patrol
- Enables precise 90° directional turning
- Optimized for rough terrain mobility and stability

---

### 0.1.1.2 Aerial Drone (6-DOF / Polar Coordinates)

**Operational Modes**

#### 1. Non-Lethal Response Mode
- Requires dual human confirmation
- Limited to 500m operational radius

#### 2. Manual Control Protocol
- Secure RF link with hardware kill switch
- Geo-fenced movement constraints

---

# 0.2 Component Analysis & Specifications

## 0.2.1 Basic System Components

| Sl.No | Components | Description | Function | Objective | Constraint |
|--------|------------|-------------|----------|-----------|------------|
| 1 | Electromagnetic Dock | A 12V high-force magnet | ✅ | Secure docking | |
| 2 | NoIR Camera + IR LEDs | 8MP Night-vision system | ✅ | Surveillance | |
| 3 | ToF & Optical Flow | Precision landing system | ✅ | Navigation | |
| 4 | RPi Zero 2W | Main controller | ✅ | Processing | |

---

## 0.2.2 Pertinent Information Gathering

| Sl.No | Component | Description | Reference |
|--------|-----------|-------------|-----------|
| 1 | **LiFePO4 Battery** | 12V high-density, eco-friendly battery with 3000+ charge cycles | https://en.wikipedia.org/wiki/Lithium_iron_phosphate_battery |
| 2 | **ESP-NOW Protocol** | Low-latency, connectionless Wi-Fi protocol for Bot-Drone communication | https://www.espressif.com/en/products/software/esp-now/overview |
| 3 | **Planetary Geared Motors** | High-torque DC motors for rough terrain mobility | https://en.wikipedia.org/wiki/DC_motor |
| 4 | **LVD Module** | Low Voltage Disconnect system to prevent battery over-discharge below 10.5V | https://en.wikipedia.org/wiki/Battery_management_system |
| 5 | **ArUco Markers** | Binary markers for drone visual precision landing alignment | https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html |
| 6 | **PIR Sensor** | Passive Infrared sensor used for motion-based wake-up triggering | https://en.wikipedia.org/wiki/Passive_infrared_sensor |

---

# 0.3 Operational Logic

## 0.3.1 Threat Response Protocol

```mermaid
graph TD
    A[Patrol] --> B{Threat Detected?}
    B -->|Yes| C[Request User Confirmation]
    C --> D{2FA Received?}
    D -->|Yes| E[Engage Non-Lethal Protocol]
    D -->|No| A
    E --> F[Confirm Target]
    F --> G[Execute Response]