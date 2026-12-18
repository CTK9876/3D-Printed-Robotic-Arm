# Testing, Validation and Engineering Evidence

## Prototype tests

These checks were performed during the build. **Done** indicates that a check was carried out. The observations below describe issues found during testing.

| ID | Test | Scope | Status |
| --- | --- | --- | --- |
| T01 | Startup behavior | Initial movement and stability at power-on | Done |
| T02 | Base motion mapping | Joystick direction and base response | Done |
| T03 | Shoulder motion mapping | Joystick direction and shoulder response | Done |
| T04 | Elbow motion mapping | Joystick direction and elbow response | Done |
| T05 | Gripper cycles | Gripper opening and closing | Done |
| T06 | End-stop clearance | Clearance near the ends of joint travel | Done |
| T07 | Wire routing and base stability | Cable interference and base movement | Done |
| T08 | Payload capacity | Maximum weight the arm can lift | Not tested |
| T09 | Repeatability | Returning to a reference pose | Done |

## Existing qualitative engineering observations

- Joystick direction did not initially match the intended physical motions; remapping was investigated.
- On power-up, rapid initial servo motion was reported to disturb balance; code requires correction/validation before claiming smooth startup.
- Servo shaft alignment and printed bracket fitting were design concerns.
- Part orientation, support selection and reprints were considered during FDM fabrication.

## Data collection

The [test log](test-log.csv) records dated test results.

Every claimed metric in the public résumé should have a test method, measurement and associated evidence (photo/video, log or CAD model).