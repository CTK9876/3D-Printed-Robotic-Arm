# 3D-Printed Robotic Arm

I designed and built a joystick-controlled robotic arm as my first robotics project. The prototype has three servo-driven joints and a separate dual-joystick controller.

[Prototype photos](Images/Final-Assembly/) · [Onshape assembly](https://cad.onshape.com/documents/f33f522996e0dfd9410443b2/w/e7d4a2d9cf9717bb76fad9cf/e/da32d2e6a1b89454c6939721?renderMode=0&uiState=6afa6ab0cf5d158f1eb5acda) · [Arduino sketch](Firmware/Robotic_Arm_Porject_2.ino)

<img src="Images/Final-Assembly/main-view.webp" alt="Assembled robotic arm with a single moving gripper finger and a separate dual-joystick controller" width="480" />

## My Contributions

- **Mechanical design:** Modeled the base, shoulder bracket, arm links, servo mounts, geared gripper, and controller enclosure in Onshape.
- **Fabrication and assembly:** Printed the custom parts in PLA on a Bambu Lab P1S and assembled the mechanisms and electronics. Separate printed parts made it possible to reprint individual components during fit checks.
- **Embedded control:** Wrote Arduino/C++ firmware that maps four joystick axes to the base, shoulder, elbow, and gripper through a PCA9685 servo driver. Each axis has its own deadzone and software angle limits.

## Prototype Iterations

- **Joystick mapping:** Early joystick inputs moved unintended axes. I reviewed the mappings and direction signs in the control code.
- **Startup motion:** An early power-up caused the arm to move abruptly and strike nearby objects, breaking one gripper finger. The CAD shows the original two-finger design. The [prototype close-up](Images/Final-Assembly/gripper-detail.webp) shows the remaining moving finger.
- **Cable clearance:** I found that servo cables could obstruct large rotations depending on the arm's starting position and how the cables were routed.

[Design iteration notes](Documentation/DESIGN_ITERATIONS.md) · [Prototype checks](Documentation/TESTING_AND_VALIDATION.md)

## CAD Design Gallery

| Front oblique view | Side oblique view |
| :---: | :---: |
| <img src="Images/CAD/assembly-front-oblique.png" alt="Onshape assembly showing the base, shoulder bracket, paired arm plates, and gripper gears" width="290" /> | <img src="Images/CAD/assembly-side-oblique.png" alt="Onshape assembly showing the side of the arm, elbow servo mount, and geared gripper" width="290" /> |

### Assembly Drawing

[Assembly drawing RA-ASM-001](CAD/Drawings/RA-ASM-001.jpg) identifies the base, brackets, links, servos, and gripper components.

## Mechanical Specifications

| Dimension | Inches | Millimeters | Basis |
| --- | ---: | ---: | --- |
| Base diameter | 7.5 | 190.50 | CAD dimension |
| Total base height | 2.8 | 71.12 | CAD dimension |
| Arm overall length, outside end to outside end | 9.175 | 233.05 | CAD dimension |
| Forearm overall length, outside end to outside end | 7.1 | 180.34 | CAD dimension |
| Overall height in upright posture | ≈ 20.5 | ≈ 520.7 | Physical estimate |

[Full dimensions and joint-spacing calculations](Documentation/MECHANICAL_DESIGN.md#mechanical-specifications)

## Technical Documentation

| Topic | Resource |
| --- | --- |
| Mechanical design | [Dimensions, geometry, and assembly decisions](Documentation/MECHANICAL_DESIGN.md) |
| Manufacturing | [PLA fabrication and forearm print profile](Documentation/MANUFACTURING_AND_ASSEMBLY.md) |
| Electronics | [Control architecture](Documentation/ELECTRONICS_AND_CONTROL.md) · [Bill of materials](Electronics/COMPONENTS.md) |
| Firmware | [Control mapping](Documentation/FIRMWARE_AND_CONTROLS.md) · [Startup and PWM analysis](Documentation/CODE_REVIEW.md) |
| Portfolio | [Project summary and résumé entry](Documentation/PORTFOLIO_SUMMARY.md) |
