## 4.0 Establishing Functions

In the concept generation stage, the first step is to identify the main functions that the system must perform. These functions describe how the **Army Surveillance and Utility Bot (AeroRover)** will operate and what capabilities are required to achieve its objectives.

To better understand the system requirements, the functions are viewed from two perspectives:

- **User Perspective** – What the end user (military personnel) expects the system to do.  
- **Designer Perspective** – The internal technical functions required to achieve those user expectations.

---

### 4.0.1 User Perspective Functions

| Sl. No | Main Function |
|--------|--------------|
| 1 | Autonomous ground surveillance of the area |
| 2 | Detection of suspicious activity or movement |
| 3 | Aerial monitoring using a deployable drone |
| 4 | Real-time transmission of surveillance information |
| 5 | Reliable operation in outdoor and uneven environments |

---

### 4.0.2 Designer Perspective Functions

| Sl. No | Main Function |
|--------|--------------|
| 1 | Ground mobility for rover movement across terrain |
| 2 | Surveillance through camera-based video and image capture |
| 3 | Obstacle detection using sensors |
| 4 | Motion detection for identifying suspicious activity |
| 5 | Sensor and camera data processing |
| 6 | Wireless communication for sending and receiving information |
| 7 | Drone deployment from the rover platform |
| 8 | Aerial monitoring using the onboard drone |
| 9 | Power supply and energy distribution for all components |
| 10 | System control and coordination of hardware and software modules |

---

## Function Tree – Army Surveillance & Utility Bot (Aero Rover)

**MAIN FUNCTION:**  
Perform Autonomous Surveillance & Utility Operations
│
├── 1. Deploy Drone
│ ├── Enable drone launch from ground bot
│ └── Secure docking and storage mechanism
│
├── 2. Perform Surveillance
│ ├── Capture visual data
│ │ ├── Real-time video streaming
│ │ └── Data recording & storage
│ ├── Enable night vision
│ │ └── NoIR camera with IR LEDs
│ ├── Detect heat signatures
│ │ └── Thermal camera
│ └── Provide camera mobility
│ └── 360° rotating camera system
│
├── 3. Enable Mobility
│ ├── Traverse different terrains
│ │ └── Tracked / all-terrain wheels
│ └── Avoid obstacles
│ └── Autonomous obstacle avoidance algorithm
│
├── 4. Detect Environment & Threats
│ ├── Detect motion
│ │ └── PIR sensors
│ ├── Detect obstacles
│ │ └── Ultrasonic sensors
│ └── Monitor environment
│ └── Temperature & gas sensors
│
├── 5. Communicate Information
│ ├── Transmit video data
│ │ └── Wireless transmission module
│ ├── Enable long-range communication
│ │ └── RF communication system
│ └── Send alerts & notifications
│ └── Threat alert system
│
├── 6. Navigate & Track Location
│ ├── Track position
│ │ └── GPS module
│ └── Return to base
│ └── Auto return (low battery)
│
├── 7. Control System Operations
│ ├── Process data
│ │ └── Microcontroller (Arduino/Raspberry Pi)
│ └── Enable user control
│ └── Remote control interface
│
├── 8. Manage Power
│ ├── Supply power
│ │ └── Rechargeable battery
│ └── Regulate power usage
│ └── Power management system
│
├── 9. Provide Structural Support
│ └── Protect internal components
│ └── Aluminium chassis & body
│
└── 10. Ensure Continuous Operation
└── Enable 24/7 surveillance capability

---

## 4.1 Morphological Chart

The morphological chart is used to generate multiple design solutions by listing different possible methods to perform each function of the system.

---

## 4.2 Concept Generation

### Concept 1
![1](https://github.com/user-attachments/assets/59238e0c-8790-4f1a-9137-e586e9cf71ee)

### Concept 2
![2](https://github.com/user-attachments/assets/e31370ca-1527-49b4-b537-e3c0229dbdbe)

### Concept 3
![3](https://github.com/user-attachments/assets/dafbc02f-6e54-4491-ac36-a6e90bfbb04e)

### Concept 4
![4](https://github.com/user-attachments/assets/12420580-a891-4583-92d1-b452f623e8d1)

### Concept 5
![5](https://github.com/user-attachments/assets/8935308f-444f-482f-ae77-666e87a504ce)