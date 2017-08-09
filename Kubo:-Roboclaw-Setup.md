## Overview
Goal: Set up Roboclaw Motor Controller on Kubo to drive a linear actuator and a DC motor. The linear actuator (M1) controls the velocity pedal of the tractor, while the dc motor (M2) controls the steering wheel. The Roboclaw will in turn be sent position commands for M1 and M2by the Arduino Teensie.

## Parts
*For specific information on these parts, please see the Kubo hardware documentation.* ([documentation](https://github.com/olinrobotics/Tractor/wiki/Kubo:-Current-Hardware))
- 2X45 RoboClaw Motor Controller
- Linear Actuator
- Steering Actuator
- Steering Potentiometer <br/>

## Procedure
### Initial Setup of RoboClaw
1. Check that stall current of motors can be handled by RoboClaw
  - Stall current of velocity actuator: 15A
  - Stall current of steering actuator: 44.4A
  - Peak current (per channel) of 2X45 RoboClaw: 60A

2. Install Ion Studio from ION Motion Control website Downloads page ([link](http://www.ionmc.com/downloads))
  - Windows throws lots of virus warnings; ignore them, file is safe

3. Wire 12V source to +/- on the main screw terminal 
  - **DOUBLE-CHECK THIS, OTHERWISE YOU KILL THE ROBOCLAW**
  - **MAKE SURE YOUR POWER SUPPLY CAN SOURCE OPERATING CURRENT!** A lead-acid battery is a good choice.

4. Plug RoboClaw into computer via microUSB-USB and update firmware through Ion Studio

### Setup and Tuning of Potentiometers
1. Choose resistors for potentiometers in actuators (see p. 81 of RoboClaw User Manual) ([link](http://downloads.ionmc.com/docs/roboclaw_user_manual.pdf))
  - **10K Velocity Potentiometer**: In-line resistor value 15K
  - **1K Steering Potentiometer**: In-line resistor value 1.5K

2. Solder resistors in-line with 5VDC POT line (see next step for identification tables)
3. Plug encoders and motors into RoboClaw as shown on p. 81 of RoboClaw User Manual
  - **RoboClaw PowerWerx Connectors**: (see image 1 below)

| Color   | PUR     | BLU | YEL      | BLK     | RED       |
|---------|---------|-----|----------|---------|-----------|
| Purpose | POT GND | SIG | 5VDC POT | ACT GND | 12VDC ACT |

  - **RoboClaw Wires**: (see image 1 below)

| Color   | GRN | WHI      | BLK(sm) | BLK(lg) | RED       |
|---------|-----|----------|---------|---------|-----------|
| Purpose | SIG | 5VDC POT | POT GND | ACT GND | 12VDC ACT |

  - **Velocity Potentiometer**: (see image 2 below)

| Color   | BLU | YEL  | WHI |
|---------|-----|------|-----|
| Purpose | SIG | 5VDC | GND |

  - **Steering Potentiometer**: (see image 3 below)

| Color   | YEL | RED  | BRN |
|---------|-----|------|-----|
| Purpose | SIG | 5VDC | GND |

<img src="https://github.com/olinrobotics/tractor/blob/master/images/170808_RoboClawDocs_1.jpeg" height="250">
<img src="https://github.com/olinrobotics/tractor/blob/master/images/170808_VelocityPotDocs_1.jpeg" height="250">
<img src="https://github.com/olinrobotics/tractor/blob/master/images/170808_SteeringPotDocs_1.jpeg" height="250">

3. Plug encoders into RoboClaw as shown on p. 81 of RoboClaw User Manual (insert picture here)
3. On General Settings page in Ion Studio, change Encoder Mode 1 & 2 to Absolute, save settings, and power cycle the RoboClaw (insert picture here)

4. Ensure motor spins-actuates in correct direction corresponding to increasing encoder values (switch motor wires on RoboClaw ports if necessary)
  - **Velocity actuator**: RED = -, BLK = +
  - **Steering actuator**: TODO

5. Ran motor speed test using PWM settings screen to determine QPPS value and set in Velocity settings screen
  - **Velocity actuator**: max 160 in + dir, neg. dir behaved funky
  - **Steering actuator**: TODO

6. Auto-calibrated Velocity

7. Set P,W,&M values from velocity to 0; left new QPPS & 10 (set by software)

8. Followed instructions on p. 83 of RoboClaw User Manual

### Packet Serial Communication Setup
1. Install Roboclaw Arduino library & examples from Ionmc; Move resulting folder to Arduino libraries folder ([link](http://www.ionmc.com/downloads))
2. Install BMSerial library from Github; Move BMSerial folder to Arduino libraries folder ([link](https://github.com/KurtE/Orion/tree/master/Libraries/BMSerial))
3. Wire Arduino Rx, Tx, & GND ports to Roboclaw using Roboclaw user manual diagram on page 62
4. Change Roboclaw mode to 7 and option to 4 using Roboclaw user manual instructions on page 35-36
5. Start running code from Arduino Examples
6. Useful link: https://www.pjrc.com/teensy/td_uart.html

*Connor Novak last edited on 17/08/02* <br/>