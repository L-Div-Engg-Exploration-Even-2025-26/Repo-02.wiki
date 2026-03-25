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

![5 0](https://github.com/user-attachments/assets/8935308f-444f-482f-ae77-666e87a504ce)

This design integrates a **ground rover with an aerial drone deployment system**, enabling both ground and aerial surveillance. The system uses sensors for obstacle detection and motion detection while transmitting real-time surveillance data through wireless communication.

---

###  5.3 Product Architecture

Product architecture defines how different components and subsystems of the robot are arranged and connected to perform the required functions.

The **AeroRover system architecture** consists of several interacting subsystems including mobility, sensing, processing, communication, drone  deployment, and power management.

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

### 5.5 Subsystem List

| **Subsystem** | **Components** |
|--------------|----------------|
| **Deploy Drone Subsystem** | Drone module (quadcopter), Launch platform, Locking & release mechanism, Docking station, Motor drivers, Control interface |
| **Perform Surveillance Subsystem** | HD/NoIR camera, Image processing unit (Raspberry Pi/Jetson), Wireless communication module (Wi-Fi/Telemetry), Antenna, Data transmission system, Storage unit |
| **Detect Environment & Threats Subsystem** | Ultrasonic/IR sensors, Motion detection sensor (PIR), Environmental sensors (temperature, gas), Obstacle detection module, Alert system (buzzer/LED), Control microcontroller |

---

### 5.6 Subsystem Interaction

| **Subsystem** | **Deploy Drone** | **Perform Surveillance** | **Detect Environment & Threats** |
|--------------|------------------|--------------------------|----------------------------------|
| **Deploy Drone Subsystem** | — | Yes | Yes |
| **Perform Surveillance Subsystem** | Yes | — | Yes |
| **Detect Environment & Threats Subsystem** | Yes | Yes | — |


## Subsystem 1: Drone Deployment System

| Type | Subsystem 2 (Surveillance System) | Subsystem 3 (Detection System) |
|------|----------------------------------|--------------------------------|
| Spatial | Camera mounted on robot body near drone area | Sensors placed around docking & launch zone |
| Data | Sends visual data for monitoring drone launch | Sends trigger signal for drone deployment |
| Material | Camera frame integrated with robot chassis | Sensor mounts connected to robot structure |

## Subsystem 2: Surveillance System

| Type | Subsystem 1 (Drone Deployment) | Subsystem 3 (Detection System) |
|------|--------------------------------|--------------------------------|
| Spatial | Camera aligned with drone launch direction | Sensors positioned to assist camera coverage |
| Data | Receives drone status and activation signal | Receives obstacle/threat data for monitoring |
| Material | Camera module fixed on robot frame | Sensors integrated with surveillance unit |

## Subsystem 3: Detection System

| Type | Subsystem 1 (Drone Deployment) | Subsystem 2 (Surveillance System) |
|------|--------------------------------|----------------------------------|
| Spatial | Sensors placed near drone launch platform | Sensors positioned around camera field |
| Data | Sends detection signals for drone triggering | Sends alerts and environmental data |
| Material | Detection sensors connected to docking system | Sensors connected to control and camera system |
