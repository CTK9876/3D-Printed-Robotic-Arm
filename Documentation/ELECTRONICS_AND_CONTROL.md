# Electronics Architecture and Wiring Verification

## System overview

Four analog channels from two joystick modules are read by an **ELEGOO Mega 2560 R3** (model identified by the project owner). I²C control is sent to a PCA9685 PWM board, which generates command pulses on channels 0–3 for four servos (three arm axes and the gripper).

```mermaid
flowchart TD
    J1["Joystick 1 (A0, A1)"] --> MCU["ELEGOO Mega 2560 R3"]
    J2["Joystick 2 (A2, A3)"] --> MCU
    MCU -->|"I²C: SDA / SCL (pin numbers depend on board)"| PWM["PCA9685 @ 50 Hz"]
    PWM --> C0["CH 0 · Shoulder"]
    PWM --> C1["CH 1 · Base"]
    PWM --> C2["CH 2 · Elbow"]
    PWM --> C3["CH 3 · Gripper"]
    SUPPLY["SHNITPWR adapter\n6 V operator setting, 10 A max advertised"] -.-> PWM
```

**Warning:** This is a firmware-derived *functional* diagram, **not** a verified electrical schematic or permission to wire untested hardware.

## Pin map confirmed by the code

| MCU analog input | Code name | Actuator |
| --- | --- | --- |
| A0 | `joy1X` | Shoulder |
| A1 | `joy1Y` | Base |
| A2 | `joy2X` | Gripper |
| A3 | `joy2Y` | Elbow |

PCA9685 servo channels: **0 shoulder, 1 base, 2 elbow, 3 gripper**. The source uses `Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver();`, with no explicit alternate I²C address. Board-specific SDA/SCL pins are not stated in the source.

## Identified hardware and selected power setting

| Equipment | Owner-identified model | Status |
| --- | --- | --- |
| Microcontroller | ELEGOO Mega 2560 R3 | Product model identified; exact wired I²C pins still need inspection |
| PWM driver | PCA9685 16-channel / 12-bit | Sketch confirms four used PWM channels |
| Main servos | ANNIMOS 270° base, ANNIMOS 180° shoulder and elbow | Commercial variants identified; specific datasheets/limits TBD |
| Gripper servo | MG90S micro servo, 180° variant | Model identified; true travel/current TBD |
| Joystick input | Two Teyleten Robot dual-axis XY joystick modules | Four analog axes; physical direction tests pending |
| Servo supply | SHNITPWR adjustable adapter, operator-selected **6 V DC** | Listing max **10 A / 120 W**; voltage under load and actual current unmeasured |
| Distribution | JAMHER terminal block, DC barrel jack and signal jumper wires | Circuit continuity and actual wiring topology require verification |

The driver and servos are **not proven safe** merely because the adapter is set to 6 V; confirm servo manufacturer voltage and pulse-width specifications before further operation. Distinguish rated supply capacity from measured draw.

## Details requiring physical inspection

- Exact MCU-to-PCA9685 SDA/SCL physical pin connections.
- VCC (logic) and V+ (servo supply) operating voltages **as wired and measured**.
- Distribution topology, connector polarity, terminal bridges and shared ground reference.
- Servo exact variant numbers, peak/stall-current ratings, connectors and wire directions.
- Whether protection (fuse, switch, etc.) exists.
- Correct PCA9685 terminal labeling and cable strain relief.

**Servo power note:** A hobby-servo supply must support expected peak current. Never assume a microcontroller's logic pin or USB connection is suitable for powering all servos.

See the [BOM with purchasing links](../Electronics/COMPONENTS.md) and [engineering checklist](Robotic_Arm_Engineering_Information_Checklist.xlsx).