## PUGH CHART

**Concept 3 (Thermal Surveillance Rover With Solar Assistance) is used as the datum (reference concept) for comparison.**

Concept Evaluation Table

| Design Objectives | Weightage | Concept 1 – Wheeled Robotic Surveillance Rover | Concept 2 – Tracked Autonomous Surveillance Rover | Concept 3 – Thermal Surveillance Rover With Solar Assistance | Concept 4 – Hexapod Surveillance Robot With Vision System | Concept 5 – Integrated Bot and Drone With Docking Mechanism |
|---|---|---|---|---|---|---|
| Safety and Reliability | 9 | - | + | Datum | - | ++ |
| Surveillance Capacity | 7 | - | + | Datum | + | + |
| Mobility and Terrain Adaptability | 8 | + | ++ | Datum | + | + |
| Portability | 8 | + | - | Datum | + | ++ |
| Detection Accuracy | 7 | - | ++ | Datum | + | + |

---

Result

| Result | Concept 1 | Concept 2 | Concept 3 | Concept 4 | Concept 5 |
|---|---|---|---|---|---|
| Score (+) | 16 | 46 | 0 | 30 | 64 |
| Score (-) | 26 | 8 | 0 | 9 | 0 |
| **Total** | **-10** | **38** | **0** | **21** | **64** |


Concept 5 achieves the highest score in the Pugh chart and therefore is selected as the final design. The integrated system combines ground mobility with aerial surveillance capability, improving detection accuracy, terrain adaptability, and overall surveillance performance.


### 5.1 Justifications for Score Given

| Concept   | Description | Justification |
|----------|------------|--------------|
| Concept 1 | Baseline system | Serves as the baseline with basic ground surveillance capability. |
| Concept 2 | AI-based monitoring | Improves monitoring with AI-based detection but increases system complexity. |
| Concept 3 | Drone integration | Introduces drone deployment, improving aerial surveillance capability. |
| Concept 4 | Enhanced sensing | Enhances sensing capability but does not significantly improve surveillance coverage. |
| Concept 5 | Integrated hybrid system | Combines ground mobility, obstacle detection, motion detection, and aerial surveillance, making it the most effective solution. Provides the best balance of performance, reliability, and system capability. |

Thus, Concept 5 provides the best balance of **performance, reliability, and system capability**.

---

###  5.2 Selected Design

The selected design is **Concept 5 – Hybrid AeroRover System**.

This design integrates a **ground rover with an aerial drone deployment system**, enabling both ground and aerial surveillance. The system uses sensors for obstacle detection and motion detection while transmitting real-time surveillance data through wireless communication.

Key features of the selected design include:

- Rover mobility using **DC geared motors and wheels**
- **Ultrasonic sensors** for obstacle detection
- **PIR sensors** for motion detection
- **Raspberry Pi Camera Module 3 NoIR** for surveillance
- **ESP32 and Raspberry Pi** for system control and processing
- **Electromagnet-based drone docking system**
- **WiFi communication for real-time monitoring**
- **12V SLA battery power supply**

---

###  5.3 Product Architecture

Product architecture defines how different components and subsystems of the robot are arranged and connected to perform the required functions.

The **AeroRover system architecture** consists of several interacting subsystems including mobility, sensing, processing, communication, drone deployment, and power management.

---

### 5.4 Function Clustering

Functions of the system are grouped into clusters based on their operational role.

| Function Cluster | Functions Included |
|------------------|-------------------|
| Mobility System | Rover movement, motor control |
| Sensing System | Obstacle detection, motion detection, surveillance |
| Processing System | Data processing and system control |
| Communication System | Wireless data transmission |
| Drone System | Drone docking and aerial monitoring |
| Power System | Battery power supply and voltage regulation |

---

###  5.5 Subsystem List

The AeroRover system is divided into the following subsystems.

| Subsystem | Components |
|----------|------------|
| Mobility Subsystem | DC motors, wheels, motor driver |
| Sensing Subsystem | Ultrasonic sensors, PIR sensors, camera module |
| Processing Subsystem | ESP32 microcontroller, Raspberry Pi |
| Communication Subsystem | WiFi module |
| Drone Subsystem | Drone frame, flight controller, docking mechanism |
| Power Subsystem | 12V SLA battery, voltage regulator |

---

### 5.6 Interaction Between Subsystems

Each subsystem interacts with others to ensure smooth operation of the robot.

- The **power subsystem** supplies electrical energy to all components.
- The **processing subsystem (ESP32 & Raspberry Pi)** acts as the central controller.
- The **sensing subsystem** collects environmental data and sends it to the controller.
- The **mobility subsystem** receives commands from the controller to move the rover.
- The **communication subsystem** transmits data and video to the monitoring system.
- The **drone subsystem** deploys the drone when suspicious activity is detected.

These interactions allow the system to perform **autonomous surveillance and aerial monitoring operations efficiently**.