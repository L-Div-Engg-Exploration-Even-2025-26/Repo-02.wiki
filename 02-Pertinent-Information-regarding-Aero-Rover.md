# 2.0 GATHERING PERTINENT INFORMATION

## 2.1 Information Sources Searched

To understand the design and development of the **Army Autonomous Surveillance & Utility Bot**, multiple information sources were studied. These include:

- Engineering project platforms and robotics development websites
- Technical discussion forums related to embedded systems, drones, and autonomous robotics
- Research papers and journals related to surveillance robotics, autonomous navigation, and hybrid robotic systems
- Tutorials and demonstrations showcasing rover-drone integration
- Online electronic component suppliers and robotics marketplaces
- Robotics laboratories and workshops within the college

These sources helped in understanding the **working principles, components, communication systems, navigation techniques, and control architectures** used in modern hybrid robotic platforms.

---

## 2.2 Existing Solutions to the Problem

Several existing technologies address surveillance, reconnaissance, and utility-based robotic operations.

### 2.2.1 Ground Surveillance Robots

Ground robots move on wheels or tracks and carry sensors and cameras to monitor an area.

They are commonly used for:

- Security monitoring
- Military surveillance
- Border patrol
- Disaster response operations

### 2.2.2 Aerial Surveillance Drones

Drones equipped with cameras and navigation sensors are widely used for:

- Aerial reconnaissance
- Surveillance
- Mapping
- Inspection of inaccessible areas

### 2.2.3 Hybrid Robot–Drone Systems

Some advanced systems combine ground robots and drones, allowing both platforms to work together to provide enhanced situational awareness and operational flexibility.

These systems inspired the development of the **Army Autonomous Surveillance & Utility Bot**, which integrates both ground mobility and aerial surveillance capabilities.

---

## 2.3 DIY Projects and Web References

Several DIY and open-source robotics projects were studied. These include projects on:

- Autonomous rover vehicles
- Raspberry Pi based surveillance platforms
- ESP32 based wireless robotic systems
- Autonomous navigation and tracking systems
- Vision-based target detection and monitoring systems

These projects provided insights into mechanical design, communication systems, control algorithms, navigation methods, and sensor integration.

---

## 2.4 Component References

| Sl.No | Component | Description | Reference |
|--------|-----------|-------------|-----------|
| 1 | LiFePO4 Battery | High-cycle-life battery technology used for long-duration robotic operation | https://en.wikipedia.org/wiki/Lithium_iron_phosphate_battery |
| 2 | ESP-NOW Protocol | Low-latency wireless communication protocol for Bot–Drone communication | https://www.espressif.com/en/products/software/esp-now/overview |
| 3 | Planetary Geared Motors | High-torque DC motors suitable for rough terrain mobility | https://en.wikipedia.org/wiki/DC_motor |
| 4 | LVD Module | Battery protection system preventing excessive discharge | https://en.wikipedia.org/wiki/Battery_management_system |
| 5 | ArUco Markers | Visual fiducial markers used for localization and positioning | https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html |
| 6 | PIR Sensor | Motion detection sensor based on passive infrared technology | https://en.wikipedia.org/wiki/Passive_infrared_sensor |

---

## 2.5 Direct Solutions Related to the Need Statement

Direct solutions available in the market include:

- Security surveillance robots
- Autonomous reconnaissance drones
- Search and rescue robotic platforms
- Military surveillance and monitoring systems
- Remote inspection robots

However, most systems operate either as ground robots or aerial drones and do not provide seamless integration between both platforms.

The **Army Autonomous Surveillance & Utility Bot** aims to address this limitation by integrating:

- A ground rover platform for stable mobility
- An aerial drone for rapid reconnaissance
- Wireless Bot–Drone communication
- Real-time surveillance and monitoring capabilities
- Manual override and remote-control functionality

---

## 2.6 Observations from Market and Local Environment

The following observations were made during information gathering:

- Most surveillance robots rely heavily on camera-based monitoring systems
- Wireless communication is essential for remote operation and data transmission
- Night-vision systems are increasingly used for low-light surveillance
- High-capacity rechargeable batteries are preferred for extended operational duration
- Hybrid robotic platforms are gaining importance in surveillance, monitoring, and emergency response applications

---

## 2.7 Cost Estimation for Existing Solutions

Existing commercial systems combining aerial and ground robotic capabilities are expensive due to specialized hardware and proprietary software.

### 2.7.1 Typical Cost Range

| System | Cost Range |
|---------|-----------|
| Surveillance Drones | ₹25,000 – ₹1,50,000 |
| Ground Surveillance Robots | ₹20,000 – ₹2,00,000 |
| Hybrid Robotic Systems | ₹1,00,000 – ₹10,00,000+ |

The proposed **Army Autonomous Surveillance & Utility Bot prototype** aims to reduce cost through the use of commercially available components, open-source software, and modular system architecture, making it suitable for academic research and engineering development.

---

## 2.8 Basic Components of Army Autonomous Surveillance & Utility Bot

The system is a hybrid robotic platform that integrates a ground rover with an aerial drone system.

| Sl. No | Component | Category | Function / Description |
|---------|-----------|-----------|------------------------|
| 1 | ESP32 Microcontroller | Electronics | Primary controller managing sensors, communication, and system coordination |
| 2 | Raspberry Pi Zero 2W | Electronics | High-level processing, video streaming, and system management |
| 3 | NoIR Camera + IR LEDs | Sensor | Captures surveillance footage during day and night operations |
| 4 | PIR Sensor | Sensor | Detects motion and activates monitoring functions |
| 5 | ToF Sensor | Sensor | Measures precise distance for navigation and obstacle awareness |
| 6 | Optical Flow Sensor | Sensor | Assists drone stabilization and position estimation |
| 7 | Planetary Geared Motors | Actuator | Provide high-torque movement for the ground platform |
| 8 | 4WD Rover Chassis | Mechanical | Enables stable movement across rough terrain |
| 9 | Electromagnetic Dock | Mechanical | Electromagnetic attachment mechanism integrated into the platform |
| 10 | Pogo Pin Interface | Mechanical / Electrical | Electrical interface for auxiliary module connectivity |
| 11 | Drone Frame Assembly | Mechanical | Supports drone motors, electronics, and sensors |
| 12 | Flight Controller | Electronics | Stabilizes and controls drone flight operations |
| 13 | ESP-NOW Communication System | Communication | Enables low-latency communication between rover and drone |
| 14 | LiFePO4 Battery | Power Supply | Provides reliable and long-life power to the system |
| 15 | LVD Module | Power Management | Protects the battery from excessive discharge |
| 16 | ArUco Marker System | Navigation | Assists visual localization and positioning |