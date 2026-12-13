# Mechanical design

## Objective

Create a custom printable arm structure that integrates commercial servo motors, permits assembly/maintenance, and supports manually controlled multi-joint movement and gripper actuation.

## CAD environment

- **Platform:** Onshape
- **Fabrication method:** FDM 3D printing (Bambu Lab P1S)
- **Design approach:** Components modeled for assembly, mounting interfaces, and later adjustment

The [CAD Design Gallery](../README.md#cad-design-gallery) includes two assembly views, the Onshape source link, and the assembly drawing [RA-ASM-001](../CAD/Drawings/RA-ASM-001.jpg).

## Subassemblies

| Subassembly | Function | Design considerations |
| --- | --- | --- |
| Base | Supports arm and rotation interface | Stability, joint clearance, attachment to base |
| Shoulder / bracket | Transfers load from base to arm | Servo placement, mounting-hole access, alignment |
| Arm / forearm links | Connect actuated joints | Link stiffness, weight, fasteners, print orientation |
| Gripper | Opens/closes end-effector jaws with gears | Gear meshing, finger attachment, servo alignment |
| Spacers / standoffs | Establish assembly spacing | Correct hole alignment and fastener length |
| Controller box + lid | Encloses user controls/electronics | Joystick clearance, standoffs, service access |

## Mechanical specifications

### Owner-reported CAD dimensions

| Dimension | Inches | Millimeters |
| --- | ---: | ---: |
| Base diameter | 7.5 | 190.50 |
| Lower base height | 2.3 | 58.42 |
| Upper base height | 0.5 | 12.70 |
| Total base height | 2.8 | 71.12 |
| Shoulder bracket thickness / separation | 0.25 | 6.35 |
| Arm overall length, outside end to outside end | 9.175 | 233.05 |
| Arm shoulder-end circle diameter | 1.6 | 40.64 |
| Arm opposite-end circle diameter (forearm connection) | 2.75 | 69.85 |
| Forearm overall length, outside end to outside end | 7.1 | 180.34 |
| Forearm arm-connection circle diameter | 1.7 | 43.18 |
| Forearm gripper-end circle diameter | 1.5 | 38.10 |
| Forearm gripper-end circle center to outer face of gripper mount | 1.83 | 46.48 |
| Gripper finger thickness | 0.2 | 5.08 |

The height of the shoulder servo axis above the underside of the base still needs verification. The 0.25 in value describes the bracket thickness / separation.

### Conditional geometry calculations

For each link, subtract half of each end-circle diameter from the outside-to-outside length. This assumes the circle centers lie on the longitudinal measurement line and the symmetric circular ends define the two outermost points along that line.

| Candidate joint spacing | Calculation (in) | Millimeters |
| --- | --- | ---: |
| L1, shoulder to elbow | 9.175 − (1.6 + 2.75) / 2 = 7.0 | 177.8 |
| L2, elbow to gripper connection | 7.1 − (1.7 + 1.5) / 2 = 5.5 | 139.7 |

Both values are calculated circle-center spacings. Their use as joint distances also depends on the actual servo axes passing through the corresponding circle centers. Both joint distances still need direct measurement or verification in the assembly.

If L1, L2, and the mount extension are collinear in a straightened pose, their sum gives a geometric estimate of 14.33 in (363.98 mm) from the assumed shoulder center to the outer face of the gripper mount. The 16.275 in sum of the arm and forearm outside-to-outside lengths describes only the two standalone part dimensions. Maximum reach remains unverified.

### Owner-reported physical estimates

| Dimension | Inches | Millimeters |
| --- | ---: | ---: |
| Maximum gripper opening | ≈ 4 | ≈ 101.6 |
| Overall height in upright posture | ≈ 20.5 | ≈ 520.7 |

[Onshape assembly](https://cad.onshape.com/documents/f33f522996e0dfd9410443b2/w/e7d4a2d9cf9717bb76fad9cf/e/da32d2e6a1b89454c6939721?renderMode=0&uiState=6afa6ab0cf5d158f1eb5acda) · [Assembly drawing RA-ASM-001](../CAD/Drawings/RA-ASM-001.jpg)

## Mechanical engineering choices

### Modularity and assembly

Separate structural components and fasteners allow parts to be printed individually and replaced after fit checks. Shoulder mounting and multi-plate link concepts were explored during CAD development. The detailed final geometry must be confirmed against the published CAD.

### Actuator alignment

For servo-mounted components, the position of the output shaft relative to the case and bracket matters. CAD placement was checked using servo reference geometry, with physical hole/shaft location validation part of the prototyping process.

### Gripper actuation

The design uses a servo-driven geared gripper. Gear alignment, finger fixation, and motion clearance are essential assembly considerations. Tooth counts, ratios, travel, and gripping force are **not measured here**.

### Design for FDM

Consider each part's build orientation, support accessibility, wall strength, holes, and fitting surfaces before slicing. Avoid treating printer default tolerances as guaranteed fits.

## Engineering evidence to add

- Dimensioned drawings of the base, shoulder bracket, linkages, and gripper
- Exploded view and actual fastener table
- Joint-axis locations and range of motion (measured)
- Mass/center-of-gravity assessment (if performed)

## Current limitations

Exact as-built dimensions, structural factors of safety, payload capacity, joint torques, and gripper force require physical measurements or additional analysis.

[Back to project homepage](../README.md)
