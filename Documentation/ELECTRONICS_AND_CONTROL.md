# Electronics Architecture

## System overview

Four analog channels from two joystick modules are read by an **ELEGOO Mega 2560 R3**. The Arduino sends servo commands to the PCA9685 over I²C. The PCA9685 generates PWM signals on channels 0–3 for three arm axes and the gripper.

```mermaid
flowchart TD
    J1["Joystick 1 (A0, A1)"] --> MCU["ELEGOO Mega 2560 R3"]
    J2["Joystick 2 (A2, A3)"] --> MCU
    MCU -->|"I²C: SDA / SCL (pin numbers depend on board)"| PWM["PCA9685 @ 50 Hz"]
    PWM --> C0["CH 0 · Shoulder"]
    PWM --> C1["CH 1 · Base"]
    PWM --> C2["CH 2 · Elbow"]
    PWM --> C3["CH 3 · Gripper"]
    SUPPLY["SHNITPWR adapter\n6 V setting, 10 A max advertised"] -.-> PWM
```

This functional diagram shows the signal path described by the firmware.

## Pin map confirmed by the code

| MCU analog input | Code name | Actuator |
| --- | --- | --- |
| A0 | `joy1X` | Shoulder |
| A1 | `joy1Y` | Base |
| A2 | `joy2X` | Gripper |
| A3 | `joy2Y` | Elbow |

PCA9685 servo channels: **0 shoulder, 1 base, 2 elbow, 3 gripper**. The source uses `Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver();`, with no explicit alternate I²C address. Board-specific SDA/SCL pins are not stated in the source.

## Hardware and power

| Equipment | Model | Details |
| --- | --- | --- |
| Microcontroller | ELEGOO Mega 2560 R3 | Microcontroller |
| PWM driver | PCA9685 16-channel / 12-bit | Sketch confirms four used PWM channels |
| Main servos | ANNIMOS 270° base, ANNIMOS 180° shoulder and elbow | Commercial servo variants |
| Gripper servo | MG90S micro servo, 180° variant | Gripper actuation |
| Joystick input | Two Teyleten Robot dual-axis XY joystick modules | Four analog axes |
| Servo supply | SHNITPWR adjustable adapter, set to **6 V DC** | Advertised maximum **10 A / 120 W** |
| Distribution | JAMHER terminal block, DC barrel jack and signal jumper wires | Power and signal interconnects |

[Bill of materials and purchase links](../Electronics/COMPONENTS.md)
