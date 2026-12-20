# Project specifications

## Source-verified firmware facts

- Four PCA9685 output channels: 0 shoulder, 1 base, 2 elbow, 3 gripper.
- Arduino analog inputs: A0 shoulder, A1 base, A2 gripper, A3 elbow.
- PWM frequency: 50 Hz; pulse mapping window: 100–650 driver counts.
- Start commands: base 135°, shoulder 90°, elbow 90°, gripper 90°.
- Software clamps: base 10–260°, shoulder 20–160°, elbow 20–160°, gripper 30–120°.
- Deadzones: 70 ADC counts for arm axes, 50 for gripper.
- Loop `delay(10)`; `Serial.begin(9600)`.
- Current startup `slowMove...()` calls do **not** create a multi-step ramp (start equals target).

## Prototype

- Custom CAD developed in Onshape. The [CAD Design Gallery](../README.md#cad-design-gallery) includes the assembly link, views, and drawing.
- Printed components produced using a Bambu Lab P1S.
- Assembled physical robotic arm with base, mechanical links, gripper, and separate two-joystick controller.
- Real assembled-prototype photos are in [`Images/Final-Assembly`](../Images/Final-Assembly/).

## Hardware and materials

- **Microcontroller:** ELEGOO Mega 2560 R3, one unit.
- **PWM driver:** PCA9685 16-channel / 12-bit board, one unit.
- **Main actuators:** ANNIMOS 270° servo (base); ANNIMOS 180° servos (shoulder and elbow).
- **Gripper actuator:** MG90S micro servo, one unit installed; purchased as a two-piece pack.
- **Manual input:** Two Teyleten Robot dual-axis XY joysticks.
- **Power:** SHNITPWR adjustable supply set to **6 V DC**; product listed for **10 A / 120 W maximum**.
- **Power distribution/interconnects:** JAMHER terminal blocks, 5.5 × 2.1 mm DC jack and ELEGOO Dupont jumper-wire kit.
- **Fasteners:** Fgruh M3 assortment; Hillman Phillips pan-head 1/2 in sheet-metal screws for internal controller mounting.
- **Printed material:** PLA, manufacturer unknown. **Printer:** Bambu Lab P1S (used but not purchased for this build).
- **Inspection tool:** Esydon digital caliper (not installed on robot).

All procurement links and component roles are recorded in [BOM & Procurement](../Electronics/COMPONENTS.md).

## Mechanical specifications

- CAD dimensions cover the base, shoulder bracket, arm, forearm, and gripper.
- L1 and L2 are calculated from the end-circle geometry. They represent joint distances only if the servo axes pass through the corresponding end-circle centers.
- The maximum opening of the two-finger gripper (≈ 4 in / 101.6 mm) and upright height (≈ 20.5 in / 520.7 mm) are physical estimates.

[Mechanical specifications and calculations](MECHANICAL_DESIGN.md#mechanical-specifications) · [CAD Design Gallery](../README.md#cad-design-gallery)

