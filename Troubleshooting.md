# LiDAR
+ Ethernet Connectivity Issues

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