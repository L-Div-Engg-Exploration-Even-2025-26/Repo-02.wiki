# 3.0 NEED STATEMENT
Army Surveillance and Utility Bot

## 3.1 Question and Answer

| Sl. No | Questions | Answers | Objective | Function | Constraint |
|---------|-----------|----------|-----------|----------|------------|
| 1 | Should the machine be automatic? | Fully automatic | ✅ |  |  |
| 2 | What is the decided budget? | ₹30,000 |  |  | ✅ |
| 3 | Detection method? | AI-based | ✅ |  |  |
| 4 | Surveillance time? | 24/7 | ✅ |  |  |
| 5 | Drone deployment trigger? | On confirmed suspicious activity |  | ✅ |  |
| 6 | What secures auxiliary modules? | Electromagnetic attachment mechanism |  |  | ✅ |
| 7 | How is the drone operated? | Autonomous and manual command modes |  | ✅ |  |
| 8 | How is data transmitted? | Real-time |  | ✅ |  |
| 9 | Is the system weather-ready? | Semi-rugged enclosure for electronics protection | ✅ |  |  |
| 10 | How does it handle uneven terrain? | High-clearance chassis with independent suspension | ✅ |  |  |
| 11 | Is the drone flight time limited? | Max 8–10 minutes per flight cycle |  |  | ✅ |
| 12 | How is the system started? | One-touch physical "Master Switch" on the bot |  | ✅ |  |
| 13 | How is positioning achieved? | Sensor fusion using ToF, Optical Flow, and visual markers |  | ✅ |  |
| 14 | What is the maximum operating range? | Within 50 meters of the laptop |  |  | ✅ |
| 15 | How does communication happen? | The robot sends data and receives commands through WiFi communication |  | ✅ |  |

---

## 3.2 Basic Survey and Requirements

A basic survey was conducted to understand the current technologies used in military surveillance systems. Various sources such as robotics research papers, DIY robotics platforms, defense technology demonstrations, and online technical resources were studied.

The survey revealed that most surveillance systems either use ground robots or aerial drones independently. Ground robots are useful for stable movement and long-duration operations, while drones provide aerial visibility and rapid area inspection. However, very few systems integrate both capabilities into a single platform.

The proposed **Army Surveillance and Utility Bot** aims to combine the advantages of both systems by integrating a ground rover with an aerial drone system. This hybrid architecture enables continuous ground monitoring while providing aerial reconnaissance when required.

### 3.2.1 Identified System Requirements

| Sl. No | Requirement |
|---------|-------------|
| 1 | The system should operate as a fully automatic machine |
| 2 | The system should use an AI-based detection method |
| 3 | The system should provide continuous 24/7 surveillance |
| 4 | The electronics should be protected using a semi-rugged enclosure |
| 5 | The robot should handle uneven terrain using a high-clearance chassis with independent suspension |
| 6 | The drone should be deployable when suspicious activity is confirmed |
| 7 | The drone should support autonomous and manual operation |
| 8 | The system should transmit data in real time |
| 9 | The system should start using a one-touch physical "Master Switch" |
| 10 | The system should utilize onboard sensors for positioning and navigation |
| 11 | The robot should communicate with the laptop using WiFi |
| 12 | The total project budget should not exceed ₹30,000 |
| 13 | The system should incorporate an electromagnetic attachment mechanism |
| 14 | The drone should be able to attack the confirmed suspicious personnel |
| 15 | The maximum operating range should be within 50 meters of the laptop |

---

## 3.3 Identifying Client Objectives

The client for the proposed **Army Surveillance and Utility Bot** is assumed to be military or defense security personnel who require reliable surveillance systems for monitoring sensitive areas such as borders, restricted zones, and conflict regions.

The main objective of the client is to improve situational awareness while minimizing the risk to human personnel.

The following objectives were identified after analyzing the needs of military surveillance systems.

| Sl. No | Objective |
|---------|-----------|
| 1 | Fully automatic machine operation |
| 2 | AI-based detection system |
| 3 | Continuous 24/7 surveillance |
| 4 | Semi-rugged enclosure for electronics protection |
| 5 | High-clearance chassis with independent suspension for uneven terrain |

---

### Problem Definition Version 1.1

Design and develop an **Army Surveillance and Utility Robot** capable of performing ground and aerial monitoring to assist military personnel in surveillance and attacking tasks while reducing human exposure to potentially dangerous environments.

---

## 3.4 Identifying Constraints

While designing the **Army Surveillance and Utility Bot**, several limitations and constraints must be considered. These constraints affect the design, performance, and feasibility of the system.

Identifying these constraints helps ensure that the final solution is practical, reliable, and achievable within the available resources.

| Sl. No | Constraint |
|---------|-----------|
| 1 | Maximum project budget: ₹30,000 |
| 2 | Electromagnetic attachment mechanism integrated into the system |
| 3 | Drone flight time limited to 8–10 minutes per cycle |
| 4 | Maximum operating range limited to 50 meters from the laptop |

---

### Problem Definition Version 1.2

Design and develop a **cost-effective hybrid surveillance robot** that integrates ground mobility with aerial reconnaissance capability, capable of detecting obstacles, monitoring surroundings, and transmitting real-time data while operating within constraints such as a **limited budget of approximately ₹30,000**, battery power limitations, communication range, and varying environmental conditions.

---

## 3.5 Establishing the Functions

After defining the problem, objectives, and constraints, the next step is to identify the major functions that the **Army Surveillance and Utility Bot** must perform.

These functions describe how the system will operate and how each subsystem contributes to the overall mission of surveillance and security monitoring.

| Sl. No | Function |
|---------|-----------|
| 1 | Drone deployment during reconnaissance operations |
| 2 | Autonomous and manual drone operation |
| 3 | Real-time data transmission |
| 4 | System starts using a one-touch physical "Master Switch" |
| 5 | Sensor-based positioning and navigation |
| 6 | Communication between robot and laptop through WiFi |

---

### Problem Definition Version 1.3

Design and develop a **hybrid Army Surveillance and Utility Robot** capable of autonomous ground patrol, obstacle and motion detection, AI-assisted surveillance, real-time data transmission, aerial reconnaissance support through an integrated drone system, and attacking capabilities while operating efficiently within constraints such as limited budget, battery capacity, communication range, and environmental conditions.