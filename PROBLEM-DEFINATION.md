# Need statement
ARMY SURVILLANCE AND UTILITY BOT 


## 3.1 Question and Answer

| Sl. No | Questions | Answers | Objective | Function | Constraint |
|------|-----------|---------|-----------|----------|------------|
| 1 | Should the machine be automatic? | Fully automatic | ✅ |  |  |
| 2 | What is the decided budget? | ₹20,000 | ✅ |  |  |
| 3 | Detection Method? | AI-based | ✅ |  |  |
| 4 | Surveillance time | 24/7 | ✅ |  |  |
| 5 | Drone Launch Trigger? | On confirmed suspicious activity | ✅ |  |  |
| 6 | Primary Power Source? | 12V SLA battery |  |  | ✅ |
| 7 | What holds the drone in place? | 12V High-force Electromagnet |  |  | ✅ |
| 8 | How does the drone take off? | ESP-NOW wireless "Release & Arm" command |  | ✅ |  |
| 9 | How is hover height fixed? | VL53L1X Time-of-Flight (ToF) Laser sensor |  | ✅ |  |
| 10 | How is data transmitted? | Real-time RTSP stream via Raspberry Pi Zero 2W | ✅ |  |  |
| 11 | Is the system weather-ready? | Semi-rugged enclosure for electronics protection |  |  | ✅ |
| 12 | How are obstacles avoided? | Ultrasonic sensors for 360° proximity mapping | ✅ |  |  |
| 13 | How is the video analyzed? | Laptop uses YOLO model for analysis | ✅ |  |  |
| 14 | How does it handle uneven floor? | High-clearance chassis with independent suspension | ✅ |  |  |
| 15 | How is the bot's speed controlled? | Controlled via ESP32 motor driver | ✅ |  |  |
| 16 | How is heat managed in the dock? | Passive heat sinks on voltage regulators | ✅ |  |  |
| 17 | Is the drone flight time limited? | Max 8–10 minutes per flight cycle |  |  | ✅ |
| 18 | How is the system started? | One-touch physical "Master Switch" on the bot |  | ✅ |  |
| 19 | How does it confirm docking? | Continuity check via the charging pads |  | ✅ |  |
| 20 | What is the maximum operating range? | Within 50 meters of the laptop |  |  | ✅ |

## 3.2 Basic survey and requirements

A basic survey was conducted to understand the current technologies used in military surveillance systems. Various sources such as robotics research papers, DIY robotics platforms, defense technology demonstrations, and online technical resources were studied. The survey revealed that most surveillance systems either use ground robots or aerial drones independently. Ground robots are useful for stable movement and long-duration operations, while drones provide aerial visibility and quick area scanning. However, very few systems integrate both capabilities into a single platform.

The proposed **Army Surveillance and Utility Bot (AeroRover)** aims to combine the advantages of both systems by integrating a ground rover with a drone docking and deployment mechanism. This hybrid system allows continuous ground monitoring while enabling aerial inspection when suspicious activity is detected.

### Identified System Requirements

| Sl. No | Requirement | Description |
|------|-------------|-------------|
| 1 | Autonomous Operation | The robot should operate automatically with minimal human intervention. |
| 2 | Ground Mobility | The system should move smoothly across uneven terrain using wheels and motors. |
| 3 | Aerial Surveillance | The integrated drone should provide aerial monitoring of surrounding areas. |
| 4 | Obstacle Detection | Sensors such as ultrasonic sensors should detect obstacles and prevent collisions. |
| 5 | Motion Detection | PIR sensors should detect movement of objects or humans in the environment. |
| 6 | Real-time Video Monitoring | Camera modules should transmit live video for surveillance purposes. |
| 7 | Wireless Communication | The robot should communicate with a laptop or control system via WiFi. |
| 8 | Reliable Power Supply | A rechargeable battery system should power all electronics and motors. |
| 9 | Secure Drone Docking | The drone must be safely held and released from the rover platform. |
| 10 | Lightweight Structure | The robot should be compact and lightweight for efficient movement. |

## 3.3 Identifying client's objectives

The client for the proposed **Army Surveillance and Utility Bot (AeroRover)** is assumed to be military or defense security personnel who require reliable surveillance systems for monitoring sensitive areas such as borders, restricted zones, and conflict regions. The main objective of the client is to improve situational awareness while minimizing the risk to human soldiers.

The following objectives were identified after analyzing the needs of military surveillance systems.

| Sl. No | Client Objective | Description |
|------|-----------------|-------------|
| 1 | Improve Surveillance Capability | The system should continuously monitor the surrounding environment and provide real-time information. |
| 2 | Reduce Risk to Soldiers | The robot should perform surveillance tasks in dangerous areas where human presence is risky. |
| 3 | Provide Real-time Video Monitoring | The system should transmit live video feed for remote monitoring and analysis. |
| 4 | Enable Aerial and Ground Observation | The robot should combine rover mobility with drone-based aerial surveillance. |
| 5 | Detect Suspicious Activity | Sensors and AI-based analysis should help identify unusual movements or threats. |
| 6 | Ensure Reliable Communication | The system should maintain stable wireless communication with the control station. |
| 7 | Operate in Different Terrains | The robot should move across uneven ground and rough environments. |
| 8 | Provide Autonomous Operation | The system should perform basic surveillance functions automatically with minimal human control. |

### Problem Definition Version 1.1
Design and develop an **Army Surveillance and Utility Robot** capable of performing ground and aerial monitoring to assist military personnel in surveillance tasks while reducing human exposure to dangerous environments.

## 3.4 Identifying Constraints

While designing the **Army Surveillance and Utility Bot (AeroRover)**, several limitations and constraints must be considered. These constraints affect the design, performance, and feasibility of the system. Identifying these constraints helps ensure that the final solution is practical, reliable, and achievable within the available resources.

| Sl. No | Constraint | Description |
|------|-------------|-------------|
| 1 | Budget | The total cost of the prototype should remain within approximately ₹20,000. |
| 2 | Power Availability | The system must operate using a limited battery capacity such as a 12V SLA battery. |
| 3 | Weight Limit | The robot should remain lightweight so that the rover and drone can function efficiently. |
| 4 | Communication Range | The system should operate within a limited wireless communication range (approximately 50 meters). |
| 5 | Environmental Conditions | The robot should withstand outdoor conditions such as dust, heat, and mild weather changes. |
| 6 | Drone Flight Time | The drone can only operate for a limited duration (around 8–10 minutes per flight). |
| 7 | Terrain Conditions | The rover must handle uneven ground and obstacles in real-world environments. |
| 8 | Hardware Limitations | Sensors, motors, and controllers have limited processing and operational capabilities. |

---

### Problem Definition Version 1.2
Design and develop a **cost-effective hybrid surveillance robot** that integrates ground mobility with aerial drone capability, capable of detecting obstacles, monitoring surroundings, and transmitting real-time data while operating within constraints such as limited budget, battery power, communication range, and environmental conditions.

## 3.5 Establishing the Functions

After defining the problem, objectives, and constraints, the next step is to identify the major functions that the **Army Surveillance and Utility Bot (AeroRover)** must perform. These functions describe how the system will operate and how each subsystem contributes to the overall mission of surveillance and security monitoring.

| Sl. No | Function | Description |
|------|-----------|-------------|
| 1 | Ground Mobility | The rover should move across terrain using wheels and DC geared motors. |
| 2 | Obstacle Detection | Ultrasonic sensors should detect obstacles and prevent collisions during movement. |
| 3 | Motion Detection | PIR sensors should detect human or object movement in the monitored area. |
| 4 | Real-time Surveillance | Camera modules should capture and transmit live video footage. |
| 5 | Data Processing | The system should process sensor and camera data using microcontrollers and computing units. |
| 6 | Wireless Communication | The robot should send data and receive commands through WiFi communication. |
| 7 | Drone Deployment | The rover should release the drone when suspicious activity is detected. |
| 8 | Aerial Monitoring | The drone should provide aerial surveillance of areas not reachable by the rover. |
| 9 | System Control | The ESP32 and Raspberry Pi should coordinate the operation of all subsystems. |
| 10 | Power Management | The battery and voltage regulators should supply stable power to all components. |

---

### Problem Definition Version 1.3
Design and develop a **hybrid Army Surveillance and Utility Robot (AeroRover)** capable of performing autonomous ground patrol, detecting obstacles and motion, transmitting real-time surveillance data, and deploying a drone for aerial monitoring, while operating efficiently within constraints such as limited budget, battery capacity, communication range, and environmental conditions.


 