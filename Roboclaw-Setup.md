## Overview
Goal: Set up Roboclaw Motor Controller to drive a linear actuator and a DC motor. The linear actuator controls the velocity pedal of the tractor, while the dc motor controls the steering wheel. The Roboclaw will in turn be sent position commands by the Arduino Teensie.

## Parts
- RoboClaw 2x15A Motor Controller ([reference](http://www.ionmc.com/RoboClaw-2x15A-Motor-Controller_p_10.html)) ([documentation](http://downloads.ionmc.com/docs/roboclaw_user_manual.pdf))
- Servocity Linear Actuator ([reference](https://www.servocity.com/hda4-2))
- Vishay Spectrol Precision Potentiometer 1K ([reference](https://www.digikey.com/product-detail/en/vishay-spectrol/533B1102JC/533B1102JC-ND/1287402))

## Procedure
### Initial Setup
1. Check that stall current of motors can be handled by RoboClaw
  - Stall current of velocity actuator: 15 A
  - Stall current of steering actuator: 24A @ 24V = 12A @ 12V
  - Peak current (per channel) of RoboClaw: 30A
2. Wire linear actuator to RoboClaw (insert image here)
3. Install Ion Studio from ION Motion Control website Downloads page ([link](http://www.ionmc.com/downloads))
  - Windows throws lots of virus warnings; ignore them, file is safe
4. Wire 12V lead acid battery to +/- on the main screw terminal (DOUBLE-CHECK THIS, OTHERWISE YOU KILL THE ROBOCLAW)
5. Plug RoboClaw into computer via microUSB-USB and update firmware through Ion Studio
6. Choose resistors for potentiometers in actuators (p. 81 of RoboClaw User Manual is helpful) ([link](http://downloads.ionmc.com/docs/roboclaw_user_manual.pdf))
  - 10K POT in velocity actuator | In-line resistor value 15K
  - 5K POT for steering actuator | In-line resistor value 7.5K
7. Solder resistors in-line as shown on p. 81 of RoboClaw User Manual
  - Velocity actuator: BLU = SIG, YEL = 5VDC, WHI = GND (insert picture here)
  - Steering actuator: TODO
8. On General Settings page in Ion Studio, change Encoder Mode 1 & 2 to Absolute, save settings, and power cycle the RoboClaw (insert picture here)
9. Ensure motor spins-actuates in correct direction corresponding to increasing encoder values (switch motor wires if necessary)
  - Velocity actuator: RED = -, BLK = +
  - Steering actuator: TODO
10. Ran motor speed test using PWM settings screen to determine QPPS value and set in Velocity settings screen
  - Velocity actuator: max 160 in + dir, neg. dir behaved funky
  - Steering actuator: TODO
11. Auto-calibrated Velocity
12. Set P,W,&M values from velocity to 0; left new QPPS & 10 (set by software)
13. Followed instructions on p. 83 of RoboClaw User Manual
### Packet Serial Communication Setup
1. Install Roboclaw Arduino library & examples from Ionmc; Move resulting folder to Arduino libraries folder ([link](http://www.ionmc.com/downloads))
2. Install BMSerial library from Github; Move BMSerial folder to Arduino libraries folder ([link](https://github.com/KurtE/Orion/tree/master/Libraries/BMSerial))
3. Wire Arduino Rx, Tx, & GND ports to Roboclaw using Roboclaw user manual diagram on page 62
4. Change Roboclaw mode to 7 and option to 4 using Roboclaw user manual instructions on page 35-36
5. Start running code from Arduino Examples
6. Useful link: https://www.pjrc.com/teensy/td_uart.html

*Connor Novak last edited on 17/08/02* <br/>