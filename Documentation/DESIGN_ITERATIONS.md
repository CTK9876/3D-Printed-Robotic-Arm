# Engineering challenges and design iterations

These notes describe the design and control issues encountered during prototyping.

## 1 — Control-axis remapping

**Observation:** A joystick originally made the arm move vertically when commanded sideways, and rotate when commanded vertically.

**Target behavior:** Right/left inputs rotate the arm; up/down inputs raise/lower it.

**Investigation:** The joystick-to-servo mapping and direction signs were reviewed.

## 2 — Startup collision and gripper damage

During one of the first power-ups after assembly, the arm moved abruptly, lost stability, and struck nearby objects. The collision broke one of the two gripper fingers.

The assembled prototype now has a single moving gripper finger. The [gripper close-up](../Images/Final-Assembly/gripper-detail.webp) shows this configuration.

The firmware issues a single initial setpoint to each servo at startup. See the [startup analysis](CODE_REVIEW.md).

## 3 — Servo placement and shaft location

**Observation:** Accurate servo-output-shaft location was important for arm component alignment. Reference servo geometry was used during CAD layout.

**Design lesson:** Confirm commercial-component interface dimensions before finalizing printed mating features.

## 4 — FDM manufacturability and reprints

**Observation:** Multiple printed parts were reviewed for build orientation/support and fit, including the gripper gear, arm plate, spacers, shoulder bracket, controller box, and lid.

**Design lesson:** Part orientation and printer constraints affect assembly quality and repeatability; iterative fabrication is part of the engineering process.

## 5 — Servo cable clearance

Large rotations can bring the servo cables into the arm's path and restrict movement. The prototype's starting orientation and cable placement affect how far the arm can rotate before the cables interfere.

A wireless controller is an option for a later prototype. It could remove the controller tether, while the servo cables on the arm would still need clearance at the moving joints.

[Back to README](../README.md)
