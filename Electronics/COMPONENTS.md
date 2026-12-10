# Bill of Materials & Procurement

**Project:** 3D-Printed Robotic Arm · **Status:** Parts identified from the builder's purchasing links and build notes; measured specifications and remaining installation counts are still being verified.

This document records the components used in the assembled prototype. **Used quantity** refers to units installed in the robot; **package quantity** describes a purchased kit and must not be mistaken for the installed count. Product URLs identify the specific purchased listing, not necessarily its current price or availability.

## A. Electronics & Actuation

| Function | Manufacturer / model | Used qty | Procurement reference |
| --- | --- | ---: | --- |
| Microcontroller | **ELEGOO Mega 2560 R3** (Arduino-compatible) | 1 | [Amazon · B01H4ZDYCE](https://www.amazon.com/dp/B01H4ZDYCE) |
| PWM servo controller | **PCA9685**, 16-channel, 12-bit PWM module | 1 | [Amazon · B07ZNJRVHL](https://www.amazon.com/dp/B07ZNJRVHL) |
| Base rotation | **ANNIMOS 40KG-class servo**, 270° product variant | 1 | [Amazon · B0GMGWGQ6N](https://www.amazon.com/dp/B0GMGWGQ6N) |
| Shoulder | **ANNIMOS 40KG-class servo**, 180° product variant | 1 | [Amazon · B0GMGWGQ6N](https://www.amazon.com/dp/B0GMGWGQ6N) |
| Elbow | **ANNIMOS 40KG-class servo**, 180° product variant | 1 | [Amazon · B0GMGWGQ6N](https://www.amazon.com/dp/B0GMGWGQ6N) |
| Gripper | **MG90S 9g micro servo**, 180° product variant | 1 | [Amazon · B0CNL755KP](https://www.amazon.com/dp/B0CNL755KP) |
| Manual control | **Teyleten Robot dual-axis XY joystick modules** | 2 | [Amazon · B0CPFDKWZF](https://www.amazon.com/dp/B0CPFDKWZF) |

**Selection notes:** The 180° and 270° ANNIMOS servos came from different variants of the *same product listing*. “40KG” is a commercial product designation and is **not** a measured load or torque capability of this robot. The exact manufacturer's variant part numbers, safe control-pulse range, and servo stall-current ratings remain to be verified. The MG90S listing was a **2-piece purchase**; only one unit was installed in the gripper. The joystick kit may contain more modules than the two installed.

## B. Power, Wiring & Interconnects

| Function | Product | Used qty / status | Procurement |
| --- | --- | --- | --- |
| Adjustable servo supply | **SHNITPWR**, advertised adjustable **3.5–12 V**, **10 A / 120 W max** | 1; operator-selected setting **6 V DC** | [Amazon · B08N4FB7MF](https://www.amazon.com/dp/B08N4FB7MF) |
| Screw-terminal distribution | **JAMHER 5-circuit dual-row terminal blocks** | Exact number installed not recorded; kit sold as 5 pieces | [Amazon · B0DCZFZ8BC](https://www.amazon.com/dp/B0DCZFZ8BC) |
| DC input jack | **lkelyonewy 5.5 × 2.1 mm DC power connector** | Quantity installed to confirm | [Amazon · B08SJM2G52](https://www.amazon.com/dp/B08SJM2G52) |
| Signal jumpers | **ELEGOO 120-piece Dupont jumper-wire kit** | Number of individual wires installed not recorded | [Amazon · B01EV70C78](https://www.amazon.com/dp/B01EV70C78) |

**Electrical note:** **6 V** is the user-reported adapter setting for servo operation, **not** a multimeter-verified voltage at each servo under load. **10 A** is the advertised maximum adapter rating, **not** a measured system current. The Mega is connected via USB in the reported test setup; the actual shared-ground, connector polarity and power distribution must be inspected before presenting an as-built schematic.

Do not assume that separate terminal positions are internally bridged. High-current servo supply wiring and current limits require physical verification; the Dupont leads should be described as **signal wiring**, not as the demonstrated high-current distribution path.

## C. Mechanical Components & Consumables

| Item | Product / specification | Quantity clarification | Source |
| --- | --- | --- | --- |
| Machine screws / nuts / washers | **Fgruh 750-piece M3 assortment kit** | One kit purchased; lengths and individual installed quantities TBD | [Amazon · B0FGV5FCBN](https://www.amazon.com/dp/B0FGV5FCBN) |
| Controller mounting screws | **Hillman steel Phillips pan-head sheet-metal screws**, **1/2 in (12.7 mm) long** | A 25-piece retail pack; actual screws used TBD; thread diameter illegible in source photo | Retail pack photographed by project owner |
| Structural components | Custom printed base, shoulder bracket, arm/forearm links, gripper gears/fingers, spacers and controller box/lid | Piece count and final revisions TBD | [Onshape CAD and drawing](../README.md#cad-design-gallery) |
| Print material | **PLA filament**; brand/model unknown | Material consumption TBD | Filament available for fabrication; no confirmed purchase link |

**Fastener distinction:** M3 machine screws and Hillman self-tapping sheet-metal screws are different hardware categories. Do not substitute one for the other without confirming mounting geometry, material and engagement.

## D. Tools & Manufacturing Equipment (Not Installed on the Robot)

| Tool or equipment | Model / software | Project use | Procurement / ownership |
| --- | --- | --- | --- |
| 3D printer | **Bambu Lab P1S**, FDM/FFF | Fabrication of printed structures | Used equipment; **not purchased for this project** |
| CAD | **Onshape** | Mechanical part and assembly design | [Assembly and drawings](../README.md#cad-design-gallery) |
| Slicer | **Bambu Studio** | Preparing print jobs | Software used during printing |
| Caliper | **Esydon Upgraded Digital Caliper** | Dimensional measurement and fit checks | [Amazon · B0C86NSBDK](https://www.amazon.com/dp/B0C86NSBDK) |

The caliper is a measurement tool, not an installed arm component. Any claimed tolerance or dimensional accuracy needs the actual measurement record, not just the caliper's advertised accuracy.

## Component-to-firmware traceability

| Axis | Installed actuator described by owner | PCA9685 channel | Arduino analog input | Source |
| --- | --- | ---: | --- | --- |
| Base | ANNIMOS 270° | **1** | **A1** (`joy1Y`) | [Firmware](../Firmware/Robotic_Arm_Porject_2.ino) |
| Shoulder | ANNIMOS 180° | **0** | **A0** (`joy1X`) | [Firmware](../Firmware/Robotic_Arm_Porject_2.ino) |
| Elbow | ANNIMOS 180° | **2** | **A3** (`joy2Y`) | [Firmware](../Firmware/Robotic_Arm_Porject_2.ino) |
| Gripper | MG90S 180° | **3** | **A2** (`joy2X`) | [Firmware](../Firmware/Robotic_Arm_Porject_2.ino) |

This identifies the intended hardware-to-software mapping, not an independently audited wire-by-wire connection diagram. The original sketch retains the authoritative software definitions.

## Remaining procurement & engineering details

- [ ] Confirm full actuator variant/model codes and manufacturer electrical specifications.
- [ ] Record actual servo supply voltage **measured under load**, current, wiring gauge, connector ratings and protective devices.
- [ ] Verify installed terminal block count, connector details and exact M3 / sheet-metal screw sizes and counts.
- [ ] Document purchased unit costs or total project spending **only if actual receipt data is available**. Prices have intentionally been omitted.
- [ ] Add measured robot reach, payload, joint travel and gripper opening only after performing tests.
- [ ] Identify original PLA supplier only if records exist.

**Basis of this BOM:** Product links, model selections, material identification, 6 V user-selected setting and kit details reported by the project owner; PWM channel/pin assignments independently read from the committed sketch. Product ratings are listing specifications, **not lab-verified performance data**.

[Back to project overview](../README.md) · [Electronics architecture](../Documentation/ELECTRONICS_AND_CONTROL.md) · [Manufacturing & assembly](../Documentation/MANUFACTURING_AND_ASSEMBLY.md)
