# Specifications & Mechanisms

## Overview

| Parameter | Value |
|------------|---------|
| System Mass | 4.5 kg |
| Rover Mass | 4.44 kg |
| Drone Mass | 62 g |
| Top Speed | 0.262 m/s |

---

## Hardware Specifications

| Component | Details |
|------------|------------|
| Drive | 4WD Skid-Steer |
| Wheels | 5 cm (4 wheels) |
| Drive Motors | 4 × 100 RPM DC |
| Servos | 2 × MG90S |
| Drivers | 2 × L298N |
| Controllers | RPi Zero 2W + ESP32 |
| Sensors | 2 × Ultrasonic, 2 × PIR |
| Actuators | Electromagnet, 2 × Relay |
| Drone Motors | 4 × 8524 Coreless |
| Drone FC | Litewing ESP32-S3 |

---

## Velocity & Thrust Analysis

### Rover Linear Speed

```text
C = π × d
  = π × 0.05
  = 0.1571 m

V = (RPM × C) / 60

V = (100 × 0.1571) / 60
  = 0.262 m/s
```

### Drone Thrust (Target 2:1 TWR)

```text
W = m × g
  = 0.062 × 9.81
  = 0.608 N

Ttotal = 2 × 62 g
       = 124 g

Tper motor = 124 / 4
           = 31 g/motor
```

> **Note:** 8524 coreless motors max out at approximately 25 g thrust each. At 62 g total drone mass, the achievable thrust-to-weight ratio is about 1.6:1, suitable for stable hover but not aggressive maneuvering. Consider lighter components or 8520 motors for a full 2:1 TWR.

---

# Rover Motor Sizing

## 1. Rolling Resistance (μr = 0.12)

```text
Fr = μr × m × g × cos(θ)

Fr = 0.12 × 4.44 × 9.81 × cos(25°)

Fr = 4.73 N
```

## 2. Gradient Resistance (25°)

```text
Fg = m × g × sin(θ)

Fg = 4.44 × 9.81 × sin(25°)

Fg = 18.39 N
```

## 3. Acceleration Force (0 → V in 3s)

```text
Fa = m × (v / t)

Fa = 4.44 × (0.262 / 3)

Fa = 0.39 N
```

## Total Tractive Force

```text
Ft = Fr + Fg + Fa

Ft = 4.73 + 18.39 + 0.39

Ft = 23.51 N
```

## 4. Torque Per Motor

```text
Tt = Ft × r

Tt = 23.51 × 0.025

Tt = 0.587 Nm

Tm = Tt / 4

Tm = 0.587 / 4

Tm = 0.146 Nm

Tm(required) = 0.146 × 1.5

Tm(required) = 0.22 Nm/motor
```

## 5. Power Per Motor

```text
Pt = Ft × V

Pt = 23.51 × 0.262

Pt = 6.16 W

Pm = Pt / 4

Pm = 6.16 / 4

Pm = 1.54 W

Pm(required) = 1.54 × 1.5

Pm(required) = 2.31 W/motor
```

---

# Battery Sizing & Final Summary

## Rover Battery (12V 7Ah SLA)

### Current Consumption

| Component | Current |
|------------|------------|
| 4 × DC Motors | 1200 mA |
| RPi Zero 2W + ESP32 | 500 mA |
| 2 × L298N | 100 mA |
| 2 × MG90S Servos | 300 mA |
| Sensors | 50 mA |
| Electromagnet | 300 mA |
| 2 × Relay | 160 mA |
| **Total** | **2.61 A** |

### Runtime Calculation

```text
T = Capacity / I

T = 7 / 2.61

T (100%) = 2.68 hrs

T (50% DoD safe) = 1.34 hrs
```

> **Note:** Upgrade to a 12V 9Ah SLA battery for approximately 3 hours of safe operation.

---

## Drone Battery (1S Li-Po)

### Capacity Calculation

```text
C = I × T

C = 2.2 × 0.133

C = 292 mAh

C(required) = 292 / 0.80

C(required) = 365 mAh
```

**Recommended:** 1S 400–500 mAh Li-Po (10–15 g), providing approximately 7–8 minutes of flight time.

---

## Final Summary

| Parameter | Rover | Drone |
|------------|------------|------------|
| Mass | 4.44 kg | 62 g |
| Speed / TWR | 0.262 m/s | 1.6:1 |
| Torque / Thrust | 0.22 Nm | 31 g |
| Power / Motor | 2.31 W | 0.6 W |
| Current | 2.61 A | 2.2 A |
| Battery | 12V 7Ah SLA | 1S 400–500 mAh |
| Runtime | 1.3–2.7 hrs | 7–8 min |

---

## Conclusion

The selected motors, servos, and battery systems are fully capable of meeting the AEROROVER design requirements. Upgrading the rover SLA battery to 9Ah is recommended for extended 3-hour continuous operation under full load.