## Overview
Goal: Set up Roboclaw Motor Controller to drive a linear actuator and a dc motor. The linear actuator controls the velocity pedal of the tractor, while the dc motor controls the steering wheel. The Roboclaw will in turn be sent position commands by the Arduino Teensie.

## Parts
- RoboClaw 2x15A Motor Controller ([reference](http://www.ionmc.com/RoboClaw-2x15A-Motor-Controller_p_10.html)) ([documentation](http://downloads.ionmc.com/docs/roboclaw_user_manual.pdf))
- Servocity Linear Actuator ([reference](https://www.servocity.com/hda4-2))

## Procedure
1. Check that stall current of motors can be handled by RoboClaw
  - Stall current of velocity actuator: 15 A
  - Stall current of steering actuator: 24A @ 24V = 12A @ 12V
  - Peak current (per channel) of RoboClaw: 30A
2. Wire linear actuator to RoboClaw (insert image here)
3. Install Ion Studio from ION Motion Control website Downloads page ([link](http://www.ionmc.com/downloads))
  - Windows throws lots of virus warnings; ignore them, file is safe
4. Wire 12V lead acid battery to +/- on the main screw terminal (DOUBLE-CHECK THIS, OTHERWISE YOU KILL THE ROBOCLAW)
5. Plug RoboClaw into computer via microUSB-USB and update firmware through Ion Studio
6. Choose resistors for potentiometers in actuators (p. 54 of RoboClaw User Manual is helpful) ([link](http://downloads.ionmc.com/docs/roboclaw_user_manual.pdf))
  - 10K POT in velocity actuator | In-line resistor value 15K
  - 5K POT for steering actuator | In-line resistor value 7.5K
7. Solder resistors in-line as shown on p. 54 of RoboClaw User Manual
  - Velocity actuator: BLU = SIG, YEL = 5VDC, WHI = GND (insert picture here)
  - Steering actuator: TODO
8. 
