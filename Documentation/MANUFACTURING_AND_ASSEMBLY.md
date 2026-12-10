# Manufacturing and assembly

## Process

The custom-designed mechanical components were fabricated using **PLA filament** on a **Bambu Lab P1S** using FDM printing. The printer was equipment made available for the build, not a purchased robot component. The PLA manufacturer is unknown.

```mermaid
flowchart LR
    CAD[Onshape design] --> STL[Mesh export]
    STL --> SLICE[Slice and orient]
    SLICE --> PRINT[3D print]
    PRINT --> FIT[Fit and alignment check]
    FIT --> ASSEMBLE[Assembly]
    FIT -->|revise if needed| CAD
```

## Print preparation

Review each part for:

- Bed contact and orientation relative to mechanical loads.
- Overhangs, support needs, and support-removal access.
- Hole dimensions and clearance for hardware.
- Infill/wall requirements based on the part's function.
- Orientation of layers at stressed bracket features.
- Print quality around mating or sliding surfaces.

**Print profile data** (temperature, nozzle size, layer height, walls, infill, supports and brand of PLA filament) has not yet been supplied. The material family (**PLA**) is known, but the remaining parameters must come from actual slicer files or project notes.

## Assembly sequence (high level)

1. Inspect printed parts for defects, holes, and fit.
2. Attach the base and shoulder components.
3. Install servo motors and confirm output shaft alignment.
4. Assemble the arm and forearm links using the correct spacers/fasteners.
5. Assemble gripper gears and fingers; check free motion without a load.
6. Place joysticks/electronics in the custom control enclosure.
7. Route wires clear of moving joints; verify electrical connections.
8. Test servo motion at low demand before full operation.

The exact screw order, fastener sizes, and joint reference positions require the final CAD and prototype photos to confirm.

## Assembly fasteners and measuring tools

- **Fgruh M3 assortment kit:** Purchased M3 screws, nuts and washers used for mechanical assembly. The kit contains 750 pieces, **not** 750 parts installed in the robot; installed lengths and counts remain to be documented.
- **Hillman steel Phillips pan-head sheet-metal screws (1/2 in long):** Used to mount electronics inside the custom printed control box. Exact thread diameter and installed count are not yet verified from the retail package.
- **Esydon digital caliper:** Used for measuring components and evaluating fit. This is an inspection tool, not a part of the robot.

See the full [Bill of Materials & Procurement](../Electronics/COMPONENTS.md) for links and component-versus-equipment distinctions.

## Design-for-manufacture observations

The project included evaluation of arm plates, shoulder U-bracket, spacers, gripper gear and electronic enclosure printing, including orientation/support choices and component reprints. Document each major revision with a before/after image and reason.

## Items to add

- Printer/slicer profile screenshots (per part when settings differ).
- PLA brand, print times and material usage (if recorded).
- Fastener sizes and physical assembly drawing.
- Photos from assembly and fit checks.

[Mechanical design](MECHANICAL_DESIGN.md) · [Back to README](../README.md)
