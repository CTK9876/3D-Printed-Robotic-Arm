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

Print preparation considerations included:

- Bed contact and orientation relative to mechanical loads.
- Overhangs, support needs, and support-removal access.
- Hole dimensions and clearance for hardware.
- Infill/wall requirements based on the part's function.
- Orientation of layers at stressed bracket features.
- Print quality around mating or sliding surfaces.

### Forearm and base print settings

The forearm build plate settings are documented in the Bambu Studio sliced export `forearm.gcode.3mf`. The same print profile is assumed for the base. The base CAD export, `bot-base.3mf`, contains model geometry.

| Setting | Forearm build plate profile, also assumed for the base |
| --- | --- |
| Printer and nozzle | Bambu Lab P1S, 0.4 mm nozzle |
| Filament profile | Generic PLA |
| Build plate | Textured PEI |
| Layer height | 0.16 mm, with a 0.20 mm first layer |
| Walls | 5 wall loops |
| Top and bottom layers | 6 each |
| Infill | 30% gyroid |
| Supports | Disabled |
| Nozzle and bed temperatures | 220 °C nozzle, 55 °C bed |

## Assembly sequence (high level)

1. Inspect printed parts for defects, holes, and fit.
2. Attach the base and shoulder components.
3. Install servo motors and confirm output shaft alignment.
4. Assemble the arm and forearm links using the correct spacers/fasteners.
5. Assemble gripper gears and fingers; check free motion without a load.
6. Place joysticks/electronics in the custom control enclosure.
7. Route wires clear of moving joints; verify electrical connections.
8. Test servo motion at low demand before full operation.

## Assembly fasteners and measuring tools

- **Fgruh M3 assortment kit:** Purchased M3 screws, nuts and washers used for mechanical assembly. The retail kit contains 750 pieces.
- **Hillman steel Phillips pan-head sheet-metal screws (1/2 in long):** Used to mount electronics inside the custom printed control box.
- **Esydon digital caliper:** Used for measuring components and evaluating fit. This is an inspection tool, not a part of the robot.

See the full [Bill of Materials & Procurement](../Electronics/COMPONENTS.md) for links and component-versus-equipment distinctions.

## Design-for-manufacture observations

The project included evaluation of arm plates, shoulder U-bracket, spacers, gripper gear and electronic enclosure printing, including orientation/support choices and component reprints.

[Mechanical design](MECHANICAL_DESIGN.md) · [Back to README](../README.md)
