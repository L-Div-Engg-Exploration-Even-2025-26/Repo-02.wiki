# GATHERING PERTINENT INFORMATION

## 1. Information Sources Searched

To understand the design and development of the **AeroRover Hybrid Surveillance System**, multiple information sources were studied. These include:

- Engineering project platforms such as **Instructables**, **EngineersGarage**, and **Mechatronics portals**
- Technical discussion forums such as **Arduino Forum** and **Adafruit Forum**
- Research papers and journals related to **robotics and autonomous systems**
- **YouTube tutorials** demonstrating autonomous rover and drone integration
- **Online electronic component stores and robotics marketplaces**
- **Robotics laboratories and workshops within the college**

These sources helped in understanding the **working principles, components, control systems, and integration techniques** used in mobile robots and drones.

---

# EXISTING SOLUTIONS TO THE PROBLEM

Several existing technologies address **surveillance and exploration requirements**.

## 1. Ground Surveillance Robots

Ground robots move on **wheels or tracks** and carry **sensors and cameras** to monitor an area.  
They are commonly used for:

- Security monitoring
- Military surveillance
- Disaster rescue operations

## 2. Aerial Surveillance Drones

Drones equipped with cameras are widely used for:

- Mapping
- Surveillance
- Agricultural monitoring
- Disaster inspection

## 3. Hybrid Robot–Drone Systems

Some advanced systems combine **ground robots and drones**, where the **drone launches from the rover** to explore difficult terrains or inaccessible areas.

These systems inspired the development of **AeroRover**, which integrates both **ground mobility and aerial surveillance**.

---

# DIY PROJECTS AND WEB REFERENCES

Several **DIY and open-source robotics projects** were studied. These include projects on:

- Autonomous rover vehicles
- Drone docking mechanisms
- Raspberry Pi based surveillance robots
- ESP32 based IoT robotics systems
- Ultrasonic sensor obstacle detection robots

These projects provided insights into **mechanical design, control algorithms, and sensor integration**.

---

## COMPONENT REFERENCES

| Sl.No | Component | Description | Reference |
|------|-----------|-------------|-----------|
| 1 | ESP32 Microcontroller | Tactical controller that manages motor signals and sensor data via WiFi communication | https://forum.arduino.cc |
| 2 | Raspberry Pi Zero 2W + Camera | System brain responsible for AI image processing and remote surveillance | https://www.engineersgarage.com |
| 3 | Ultrasonic Sensor (HC-SR04) | Measures distance using 40 kHz ultrasonic waves for obstacle detection | https://www.instructables.com |
| 4 | PIR Sensor | Detects motion using passive infrared radiation for intruder monitoring | https://forums.adafruit.com |
| 5 | Motor Driver (L298N) | Controls speed and direction of DC motors for rover movement | https://howtomechatronics.com |
| 6 | WiFi Module (ESP32 Built-in) | Provides wireless communication for control and data transmission | https://docs.arduino.cc |
| 7 | 12V 7Ah Li-ion / SLA Battery | Main power source supplying energy to the robotic system | https://www.robotics.org |
| 8 | Drone Flight Controller | Stabilizes drone flight and enables aerial reconnaissance | https://diydrones.com |
| 9 | Electromagnet + Hall Sensor | Magnetic docking system used to secure the drone and confirm landing | Project Reference |

---

# DIRECT SOLUTIONS RELATED TO THE NEED STATEMENT

Direct solutions available in the market include:

- Security surveillance robots
- Search and rescue drones
- Autonomous inspection robots
- Military reconnaissance robots

However, most systems operate **either as ground robots or aerial drones**, but not both together.

The **AeroRover system** aims to solve this limitation by integrating:

- A **rover platform** for stable ground movement
- A **drone docking system** for aerial exploration
- **Autonomous sensors** for obstacle detection and surveillance

---

# OBSERVATIONS FROM MARKET AND LOCAL ENVIRONMENT

The following observations were made during information gathering:

- Most surveillance robots use **camera modules and wireless communication**
- **Ultrasonic sensors** are commonly used for obstacle detection
- **Li-ion or SLA batteries** are used for long-duration power supply
- **Aluminum chassis** are preferred due to their lightweight and durability
- Hybrid robotic systems are increasingly used in **disaster management and security monitoring**

---

# COST ESTIMATION FOR EXISTING SOLUTIONS

Existing commercial systems combining **drones and robots** are expensive due to advanced hardware and proprietary software.

### Typical Cost Range

| System | Cost Range |
|------|-----------|
| Surveillance Drones | ₹25,000 – ₹1,50,000 |
| Ground Robots | ₹20,000 – ₹2,00,000 |

The proposed **AeroRover prototype** aims to reduce cost by using **open-source hardware like ESP32 and Raspberry Pi**, making it suitable for **academic and research applications**.

---

# BASIC COMPONENTS OF AEROROVER

The **AeroRover system** is a hybrid robotic platform that integrates a **ground rover with an aerial drone system**.

| Sl. No | Component | Category | Function / Description |
|------|-----------|-----------|------------------------|
| 1 | ESP32 Microcontroller | Electronics | Primary controller managing sensors, motor control, and wireless communication |
| 2 | Raspberry Pi | Electronics | Handles advanced processing such as camera management and image processing |
| 3 | Raspberry Pi Camera Module 3 NoIR | Sensor | Captures images and videos for surveillance, especially in low-light conditions |
| 4 | Ultrasonic Sensors | Sensor | Detect obstacles and measure distance to prevent collisions |
| 5 | PIR Motion Sensor | Sensor | Detects motion through infrared radiation changes |
| 6 | L298N Motor Driver | Electronics | Controls speed and direction of DC motors |
| 7 | DC Geared Motors | Actuator | Provide movement to rover wheels |
| 8 | Rover Wheels | Mechanical | Enable mobility across various terrains |
| 9 | Aluminum Chassis | Mechanical | Structural base supporting all robot components |
| 10 | Drone Frame | Mechanical | Structure holding drone motors, propellers, and controller |
| 11 | Drone Flight Controller | Electronics | Stabilizes and controls drone flight |
| 12 | Docking Mechanism | Mechanical | Allows drone deployment and secure landing on rover |
| 13 | WiFi Communication System | Communication | Enables remote monitoring and control |
| 14 | 12V 7Ah SLA Battery | Power Supply | Supplies electrical power to the robotic system |
| 15 | Voltage Regulator / Power Module | Electronics | Regulates voltage for safe component operation |

---