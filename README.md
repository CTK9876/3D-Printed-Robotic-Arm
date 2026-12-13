<div align="center">

# 3D-Printed Robotic Arm

### From CAD Design to a Functional Mechatronics Prototype

**Onshape** &nbsp;•&nbsp; **FDM 3D Printing** &nbsp;•&nbsp; **Arduino / C++** &nbsp;•&nbsp; **Servo Control**

A custom-designed, joystick-controlled robotic arm integrating 3D-printed mechanical structures, servo-driven joints, a gear-driven gripper, and embedded electronics.

<img src="Images/Final-Assembly/main-view.webp" alt="Assembled 3D-printed robotic arm with its separate joystick controller in the foreground" width="480" />

*Assembled prototype with the printed base, articulated links, geared gripper, and separate joystick controller.*

</div>

<table>
<tr>
<td align="center" width="33%"><img src="Images/Final-Assembly/side-view.webp" alt="Side view of the assembled arm with its links and attached controller" width="210" /><br /><sub>Side view of the arm and servo mounts</sub></td>
<td align="center" width="33%"><img src="Images/Final-Assembly/controller-view.webp" alt="Closed printed controller enclosure with both joystick controls visible" width="210" /><br /><sub>Closed dual-joystick control box</sub></td>
<td align="center" width="34%"><a href="Images/Final-Assembly/controller-inner-detail-1.webp"><img src="Images/Final-Assembly/controller-inner-detail-1.webp" alt="Inside the control box showing the microcontroller, servo driver, joystick module, and wiring" width="225" /></a><br /><sub>Control box interior</sub></td>
</tr>
</table>

[View all 13 prototype photos](Images/Final-Assembly/), including the gripper, base, and controller internals.

> **Project status:** Assembled physical prototype with manually controlled servo motion. The Onshape assembly, prototype photos, and original Arduino sketch document the build. Electrical measurements and quantitative performance results are pending.

## Documentation & Project Resources

**Start here:** This README is the project overview. Each link below opens a technical document, original source file, or engineering record **directly in GitHub**. The key design decisions and source-derived specifications are also summarized on this page, so a reviewer can understand the build without opening every file.

| Discipline | Open technical resource | What you will find |
| :--- | :--- | :--- |
| **Mechanical design & CAD** | [Mechanical Design Report](Documentation/MECHANICAL_DESIGN.md) · [CAD Design Gallery](#cad-design-gallery) | Onshape assembly, assembly drawing, and design decisions for the base, links, servo mounts, and geared gripper |
| **Electronics & wiring** | [Electronics Architecture](Documentation/ELECTRONICS_AND_CONTROL.md) · **[BOM & Procurement (part links)](Electronics/COMPONENTS.md)** | ELEGOO Mega 2560 R3, PCA9685, ANNIMOS / MG90S servos, 6 V power system, components and outstanding wiring checks |
| **Firmware & controls** | **[Original Arduino Code](Firmware/Robotic_Arm_Porject_2.ino)** · [Control Documentation](Documentation/FIRMWARE_AND_CONTROLS.md) · [Code Review](Documentation/CODE_REVIEW.md) | Full working-project sketch, joystick-to-servo mapping, limit logic, PWM calculations and startup-behavior review |
| **3D printing & assembly** | [Manufacturing & Assembly](Documentation/MANUFACTURING_AND_ASSEMBLY.md) · [Prototype Photos](Images/Final-Assembly/) | FDM design considerations, assembly sequence and authentic build imagery |
| **Engineering iterations** | [Design Challenges & Improvements](Documentation/DESIGN_ITERATIONS.md) | Joystick remapping, alignment, printed-part revisions and startup-motion investigation |
| **Testing & validation** | [Test Plan](Documentation/TESTING_AND_VALIDATION.md) · [Test Log (CSV)](Documentation/test-log.csv) | Test procedures, evidence requirements and recorded results (currently no published quantitative runs) |
| **Project specifications** | [Verified & Pending Facts](Documentation/PROJECT_FACTS.md) · **[Engineering Checklist (Excel)](Documentation/Robotic_Arm_Engineering_Information_Checklist.xlsx)** | Firmware facts, reported CAD dimensions, hardware and material details, and pending verification |
| **Career presentation** | [Résumé & Interview Summary](Documentation/PORTFOLIO_SUMMARY.md) | Concise engineering experience bullets and interview discussion topics |

> **For reviewers:** [See the real build photos](#3d-printed-robotic-arm) · [Inspect the original code](Firmware/Robotic_Arm_Porject_2.ino) · [Review the engineering challenges](#engineering-challenges-and-design-iterations) · [See outstanding verification work](#engineering-verification-status)

## Contents

- [Documentation & Project Resources](#documentation--project-resources)
- [Project Highlights](#project-highlights)
- [CAD Design Gallery](#cad-design-gallery)
- [System Architecture](#system-architecture)
- [Technical Specifications](#technical-specifications)
- [Mechanical Design](#mechanical-design)
- [Electronics and Firmware](#electronics-and-firmware)
- [Engineering Challenges and Design Iterations](#engineering-challenges-and-design-iterations)
- [Manufacturing and Testing](#manufacturing-and-testing)
- [Engineering Verification Status](#engineering-verification-status)
- [Repository Structure](#repository-structure)
- [Getting Started and Safety](#getting-started-and-safety)

## Project Highlights

I designed the robotic arm in **Onshape**, fabricated the mechanical components on a **Bambu Lab P1S**, and assembled the servo-driven mechanism. I also integrated the electronics and wrote the Arduino/C++ firmware for the dual-joystick controller.

| Engineering area | Implemented work |
| --- | --- |
| **Mechanical design** | Custom base, shoulder supports, articulated links, servo mounts, spacers and geared gripper |
| **Manufacturing** | FDM-printed components with consideration of part orientation, support material, fasteners and fit |
| **Electronics** | Arduino-based controller, PCA9685 PWM servo driver and analog joystick inputs |
| **Firmware** | C++ sketch with servo-channel assignments, joystick-to-position mapping, deadzones, command increments and software limits |
| **Engineering iteration** | Investigation of actuator alignment, joystick direction mapping, startup behavior and print-fit issues |

**Read the source:** [Arduino sketch](Firmware/Robotic_Arm_Porject_2.ino) · [Firmware walkthrough](Documentation/FIRMWARE_AND_CONTROLS.md) · [Source-code review](Documentation/CODE_REVIEW.md)

## CAD Design Gallery

[Open the 3D assembly in Onshape](https://cad.onshape.com/documents/f33f522996e0dfd9410443b2/w/e7d4a2d9cf9717bb76fad9cf/e/da32d2e6a1b89454c6939721?renderMode=0&uiState=6afa6ab0cf5d158f1eb5acda) to inspect the individual parts and their placement. The link opens the view-only assembly directly.

| Front oblique view | Side oblique view |
| :---: | :---: |
| <img src="Images/CAD/assembly-front-oblique.png" alt="Onshape assembly showing the base, shoulder bracket, paired arm plates, and gripper gears" width="290" /> | <img src="Images/CAD/assembly-side-oblique.png" alt="Onshape assembly showing the side of the arm, elbow servo mount, and geared gripper" width="290" /> |

### Assembly Drawing

[![Assembly drawing RA-ASM-001 with front and side views, numbered part callouts, and a parts table](CAD/Drawings/RA-ASM-001.jpg)](CAD/Drawings/RA-ASM-001.jpg)

Drawing RA-ASM-001 uses numbered callouts to identify the base, shoulder bracket, links, spacers, servo positions, and gripper components. [Open the full-size drawing](CAD/Drawings/RA-ASM-001.jpg).

## System Architecture

```mermaid
flowchart LR
    J["2 analog joysticks\n4 analog axes"] -->|"A0–A3"| MCU["Arduino-compatible\nmicrocontroller"]
    MCU -->|I²C| PWM["PCA9685\n50 Hz PWM"]
    PWM -->|"CH 0–3"| SERVO["4 servo outputs"]
    SERVO --> ARM["Base · Shoulder · Elbow\nGeared gripper"]
    PWR["SHNITPWR adapter\n6 V operator setting, 10 A rated"] -.->|"Servo power: verify as-built wiring"| SERVO
```

*Functional architecture derived from the source code and project description. This is not a verified pin-level power/wiring schematic.*

The firmware commands **three arm joints plus the gripper**: base rotation, shoulder, elbow and gripper. Servo output position is updated while the joystick is displaced from its center region. No inverse kinematics or autonomous path planning is claimed.

## Technical Specifications

### Confirmed from the uploaded firmware

| Actuator | PCA9685 channel | Nominal servo type in code | Startup command | Software angle limits | Joystick input | Deadzone | Max angle step per loop |
| --- | ---: | --- | ---: | --- | --- | ---: | ---: |
| **Base** | 1 | 270° | 135° | 10–260° | A1 (`joy1Y`) | 70 | 3° |
| **Shoulder** | 0 | 180° | 90° | 20–160° | A0 (`joy1X`) | 70 | 2° |
| **Elbow** | 2 | 180° | 90° | 20–160° | A3 (`joy2Y`) | 70 | 3° |
| **Gripper** | 3 | 180° | 90° | 30–120° | A2 (`joy2X`) | 50 | 5° |

Other code constants: **PCA9685 at 50 Hz**, joystick center **512**, servo pulse endpoints **100–650 driver counts**, serial output **9600 baud**, and nominal loop delay **10 ms**. The last column is a software *increment per loop*, **not a measured angular velocity**. Servo type labels and software limits are from the sketch, not independently measured hardware capabilities.

**Hardware identified from purchase records:** ELEGOO Mega 2560 R3, PCA9685, ANNIMOS 180° / 270° product variants, MG90S gripper servo, and a SHNITPWR adapter selected to **6 V DC** (advertised **10 A max**). Printed parts used **PLA** on a **Bambu Lab P1S**. Exact servo variant codes, verified as-built wiring, measured voltage/current, reach, payload, print settings and true motion ranges are still pending. See **[BOM & Procurement](Electronics/COMPONENTS.md)** and the [engineering information spreadsheet](Documentation/Robotic_Arm_Engineering_Information_Checklist.xlsx).

### Mechanical specifications

| Dimension | Inches | Millimeters | Basis |
| --- | ---: | ---: | --- |
| Base diameter | 7.5 | 190.50 | Owner-reported CAD |
| Total base height | 2.8 | 71.12 | Owner-reported CAD |
| Arm overall length, outside end to outside end | 9.175 | 233.05 | Owner-reported CAD |
| Forearm overall length, outside end to outside end | 7.1 | 180.34 | Owner-reported CAD |
| Maximum gripper opening | ≈ 4 | ≈ 101.6 | Physical estimate |
| Overall height in upright posture | ≈ 20.5 | ≈ 520.7 | Physical estimate |

The calculated end-circle center spacings are 7.0 in (177.8 mm) for the arm (L1) and 5.5 in (139.7 mm) for the forearm (L2). Using them as joint distances requires confirming the assumed end geometry and servo-axis locations. Maximum reach remains unverified.

[Full dimensions and calculations](Documentation/MECHANICAL_DESIGN.md#mechanical-specifications) · [Onshape assembly](https://cad.onshape.com/documents/f33f522996e0dfd9410443b2/w/e7d4a2d9cf9717bb76fad9cf/e/da32d2e6a1b89454c6939721?renderMode=0&uiState=6afa6ab0cf5d158f1eb5acda) · [Assembly drawing](CAD/Drawings/RA-ASM-001.jpg)

## Mechanical Design

The printed design consists of a rotational base and shoulder support, connected arm/forearm linkages, servo mounting interfaces and a **gear-driven two-finger end effector**. The separate controller includes a printed case/lid and two joystick modules.

| Subassembly | Engineering considerations |
| --- | --- |
| **Base & shoulder** | Stability, rotation clearance, actuator mounting and fastener access |
| **Arm & forearm** | Link geometry, stiffness, assembly spacing and print orientation |
| **Servo mounts** | Output shaft alignment, mechanical clearance and secure fastening |
| **Gripper** | Gear engagement, finger positioning and travel interference |
| **Controller enclosure** | Joystick access, electronic mounting, lid fit and serviceability |

### Design decisions and mechanical integration

**Modular printed construction.** The base, shoulder bracket, arm/forearm members, servo mounts, spacers and end effector were approached as individual CAD parts rather than an uneditable one-piece body. That made reprinting or revising a specific component possible without rebuilding the whole arm.

**Servo shaft alignment.** The servos must be positioned so their output shafts align with the intended joint axes while their bodies remain accessible for fastening. This was a recurring consideration when designing brackets and link attachment points. Actual shaft datum measurements and mounting tolerances have not yet been published.

**Geared gripper.** The gripper uses geared motion to open and close its fingers. Relevant design considerations include tooth meshing, finger mounting, servo-to-gear interface, and collision-free opening travel. Grip force, gear ratio and jaw travel have not been measured here.

**Controller housing.** A separate printed enclosure contains the dual-joystick interface; lid fit, mounting standoffs and accessible wiring were considered in the prototype.

**Design evidence:** [Mechanical design report](Documentation/MECHANICAL_DESIGN.md) · [CAD Design Gallery](#cad-design-gallery) · [Prototype photos](Images/Final-Assembly/)

Prototype close-ups of the [geared gripper](Images/Final-Assembly/gripper-detail.webp), [base assembly](Images/Final-Assembly/base-assembly.webp), and [base adapter](Images/Final-Assembly/base-adapter.webp).

## Electronics and Firmware

The uploaded [original Arduino sketch](Firmware/Robotic_Arm_Porject_2.ino) uses `Wire.h` and the `Adafruit_PWMServoDriver` library. The controller samples four analog channels (`A0`–`A3`), computes incremental servo commands using **per-axis deadzones and sensitivity settings**, clamps target angles and writes them to the PCA9685.

The code labels joystick 1 as the right stick and joystick 2 as the left stick, but the **physical orientation and movement direction still require a live verification**. The wiring is not established simply by reading the sketch.

Key control functions include `joystickToSpeed()`, `moveServo180()`, `moveServo270()`, `slowMove180()` and `slowMove270()`.

**Important technical finding:** `setup()` calls `slowMove...()` with equal start and end angles for each axis. As currently written, those calls send only one commanded starting position per servo; they do **not** guarantee gradual travel from the servo's actual power-on position. Similarly, the configured 100–650 PCA9685-count span at 50 Hz corresponds approximately to **488–3174 μs**; its suitability must be checked against the actual servo models before calibration changes or further testing.

### Controller I/O and component summary

| Signal path | Source / destination | Evidence |
| :--- | :--- | :--- |
| **Joystick 1** | `A0` shoulder, `A1` base | Original Arduino sketch |
| **Joystick 2** | `A2` gripper, `A3` elbow | Original Arduino sketch |
| **Servo driver** | PCA9685, channels **0 shoulder / 1 base / 2 elbow / 3 gripper** | Arduino channel definitions |
| **Firmware libraries** | `Wire.h` + `Adafruit_PWMServoDriver.h` | Source-code includes |
| **Actuators** | ANNIMOS 270° base, 180° shoulder/elbow; MG90S gripper | Owner-provided purchase selections; exact part variants TBD |
| **Power** | SHNITPWR adjustable supply set to **6 V**; advertised maximum **10 A** | Operator-reported setting; current and wiring **not measured/verified** |

This is the **software signal map**, not a complete circuit diagram. The microcontroller and purchased servo family have been identified; exact servo datasheets, model variants, as-built connector wiring and load measurements still need verification.

**Inspect in detail:** [Original firmware →](Firmware/Robotic_Arm_Porject_2.ino) · [Control logic and joystick mapping →](Documentation/FIRMWARE_AND_CONTROLS.md) · [Firmware review and startup analysis →](Documentation/CODE_REVIEW.md) · [Electronics wiring architecture →](Documentation/ELECTRONICS_AND_CONTROL.md) · [Component BOM →](Electronics/COMPONENTS.md).

[Controller enclosure and internal wiring photos](Images/Final-Assembly/README.md#control-box).

## Engineering Challenges and Design Iterations

| Challenge observed | Engineering response / next validation |
| --- | --- |
| Joystick axes initially controlled unintended movements | Remap joystick channels and test physical movement directions on the assembled prototype |
| Rapid movement on power-up affected stability | Inspect commanded initial positions; implement and validate a true staged ramp if necessary |
| Servo alignment and bracket fit | Compare shaft position and mating geometry against CAD and as-built dimensions |
| Printed-part orientation and fit | Adjust print setup or part geometry, then assess assembly after fabrication |
| Wiring near moving joints | Verify clearance and strain relief through the complete physical motion range |

Detailed [design iteration notes](Documentation/DESIGN_ITERATIONS.md) distinguish observations from changes that still need proof through test results or photos.

## Manufacturing and Testing

**Production equipment:** Bambu Lab P1S FDM 3D printer. Custom structures were modeled, printed, fit-checked and assembled in iterations.

### Manufacturing workflow

```mermaid
flowchart LR
    A["Onshape CAD"] --> B["STL export & slicing"]
    B --> C["Bambu Lab P1S printing"]
    C --> D["Part fit / shaft alignment"]
    D --> E["Mechanical + electrical assembly"]
    D -. "Revise as needed" .-> A
    E --> F["Joystick / motion checks"]
```

Practical DfAM considerations included print orientation, supports, fastening features, hole fit, layer direction under load and access to enclosed hardware. **PLA** was the material used; the supplier is unknown. Original slicer profiles have not yet been provided, so **layer height, wall count, infill and print times are not asserted**. The assembly uses an M3 fastener assortment and separate sheet-metal screws for control-box electronics.

**Read manufacturing details:** [Design for Printing & Assembly →](Documentation/MANUFACTURING_AND_ASSEMBLY.md) · [CAD source/export directories →](CAD/)

### Test coverage

The public documentation presently records **qualitative development observations**, not a completed, dated performance-validation campaign.

| Test category | What to measure or observe | Evidence status |
| :--- | :--- | :--- |
| **Startup & stability** | Initial movement, abrupt transitions and base stability | Test required |
| **Joystick mapping** | Intended direction versus actual base/shoulder/elbow/gripper response | Physical retest required |
| **Travel & collision clearance** | Safe usable joint ranges without hard-stop contact | Measurement required |
| **Gripper operation** | Repeated open/close cycles; gear slip or binding | Test required |
| **Repeatability / payload** | Repeated target pose and known-mass trials, if practical | Not measured |

**See the procedures and evidence log:** [Testing & Validation →](Documentation/TESTING_AND_VALIDATION.md) · [Test Log (CSV) →](Documentation/test-log.csv)

## Engineering Verification Status

A professional engineering portfolio must distinguish **implemented design**, **firmware-derived facts**, and **measured results**.

| Information | Status | Supporting resource |
| :--- | :--- | :--- |
| Custom printed arm and controller | **Built and photographed** | [Real prototype photos](Images/Final-Assembly/) |
| Arduino joystick control code | **Uploaded and statically reviewed** | [Original sketch](Firmware/Robotic_Arm_Porject_2.ino) · [Code review](Documentation/CODE_REVIEW.md) |
| Four PWM channel assignments and software angle clamps | **Verified from source** | [Firmware documentation](Documentation/FIRMWARE_AND_CONTROLS.md) |
| Hardware and procurement | **Main products identified; electrical ratings and variant details still need confirmation** | [BOM & Procurement](Electronics/COMPONENTS.md) |
| Onshape model and assembly drawing | **Available** | [CAD Design Gallery](#cad-design-gallery) |
| PLA material / print process | **PLA and Bambu Lab P1S reported; slicer settings and material brand pending** | [Manufacturing report](Documentation/MANUFACTURING_AND_ASSEMBLY.md) |
| Payload, repeatability, true joint limits and smooth-start behavior | **Not quantitatively validated** | [Test plan](Documentation/TESTING_AND_VALIDATION.md) |

**Complete the project record:** Download the **[Engineering Information Checklist (Excel)](Documentation/Robotic_Arm_Engineering_Information_Checklist.xlsx)** to provide verified models, dimensions, manufacturing profiles, electrical ratings and measurements. The matching [Project Facts](Documentation/PROJECT_FACTS.md) page explains what is already supported.

## Repository Structure

```text
3D-Printed-Robotic-Arm/
├── README.md                       ← project overview + real photos
├── CAD/                            ← Onshape source link, drawings, and STEP/STL export folders
├── Firmware/
│   └── Robotic_Arm_Porject_2.ino   ← original Arduino sketch
├── Electronics/
│   ├── COMPONENTS.md               ← BOM, procurement links, and installed parts
│   └── README.md
├── Images/
│   └── Final-Assembly/             ← prototype photo gallery and image files
├── Documentation/
│   ├── CODE_REVIEW.md
│   ├── MECHANICAL_DESIGN.md
│   ├── ELECTRONICS_AND_CONTROL.md
│   ├── FIRMWARE_AND_CONTROLS.md
│   ├── MANUFACTURING_AND_ASSEMBLY.md
│   ├── DESIGN_ITERATIONS.md
│   ├── TESTING_AND_VALIDATION.md
│   ├── PROJECT_FACTS.md
│   ├── PORTFOLIO_SUMMARY.md
│   ├── Robotic_Arm_Engineering_Information_Checklist.xlsx
│   └── test-log.csv
└── .gitignore
```

## Getting Started and Safety

1. Review the [original sketch](Firmware/Robotic_Arm_Porject_2.ino) and [documented control mapping](Documentation/FIRMWARE_AND_CONTROLS.md).
2. Install the **Adafruit PWM Servo Driver** library through Arduino IDE Library Manager (the sketch also uses `Wire.h`).
3. **Before powering the prototype**, verify the actual board, PCA9685 connections, ground arrangement, servo power capacity and the rated PWM pulse range for each servo. Do not assume the sketch's 100–650 count range is safe for every motor.
4. Keep the arm clear of people/obstacles and test unloaded at reduced demand. Validate servo direction and joint limits before attempting full travel.
5. Use the [checklist](Documentation/Robotic_Arm_Engineering_Information_Checklist.xlsx) and [test plan](Documentation/TESTING_AND_VALIDATION.md) to document the verified setup.

The repository is a record of an independently developed educational prototype, **not** a plug-and-play wiring kit. Exact pin-level and power documentation is pending as-built inspection.

---

**Mechanical Design • Rapid Prototyping • Embedded Control • System Integration**  
Technical claims intentionally distinguish **firmware settings**, **observed prototype work**, and **measurements not yet completed**.
