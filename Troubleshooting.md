# Error Log
### Error 1:
Tractor induces runaway state after several seconds of teleoperated control
- **T1:** Put tractor on jacks, run system; Steering to limits, velocity to limits, steering to limits while velocity max, velocity to limits while steering max, estop, start again, repeat 1x.
- **R1:** Tractor performed nominally; softswitch for autonomous mode not working, everything else fine.
- **T2:** Tractor off of jacks, perform above tests while tractor running in neutral
- **R2:** Tractor performs nominally when off, actuators do not update when on; requires estop reboot for actuators to work again.
- **T3:** Tested starting tractor and controlling multiple times
- **R3:** Always locked up within a few seconds of starting; if locks up in a turning position, turning actuator attempts to re-home and strips itself.
- **T4:** Power RoboClaw logic battery separately from power with 5V regulator
- **R4:** RoboClaw functions nominally, no issues
#### Solution: Provide RoboClaw with stable, non-fluctuating data line

### Error 2:
Tractor velocity actuator does not move when signals are sent
- **T1:** Ensure all binding pins & clips are removed; run tractor in teleop mode, try to control actuators
- **R1:**
- **T2:** View printouts from teensie node; verify that commands are being sent
- **R2:** Velocity messages are being iterated and sent, no response from motor; steering motor performs nominally.
- **T3:** Plug RoboClaw into IonMC and verify that motor responds to controls in software
- **R3:** 
- **T4:** Remove hindbrain; Do connectivity tests on wires between RoboClaw and actuator; check Andersen connectors
- **R4:**
- **T5:** Upload simple example code to Teensie; verify that commands are being sent to the RoboClaw
- **R5:** 