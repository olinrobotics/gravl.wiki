# 0. Table of Contents
TODO

# 1. Introduction
__Goal:__ Setup Roboclaw software environment and tune the Roboclaw motor controller units in the Vehicle Control Unit (VCU) and Hitch Control Unit (HCU).

__VCU:__ receives position commands from the Hindbrain on Serial port S1. It controls the following: 
| M# | Actuator Type | Sensor Type | Control Surface |
|----|---------------|-------------|-----------------|
| M1 | DC Motor | 10K Potentiometer | Velocity Pedal |
| M2 | DC Motor | 10K Potentiometer | Steering Wheel |

__HCU:__ receies position commands from the Hindbrain on Serial port S1. It controls the following:
| M# | Actuator Type | Sensor Type | Control Surface |
|----|---------------|-------------|-----------------|
| _M1_ | _Linear Actuator_ | _Internal Potentiometer_ | _Hitch Pitch Lever (Coming Soon!)_ |
| M2 | Linear Actuator | Internal Potentiometer | Hitch Height Lever |


# 2. Preparation
1. Check that stall current of motors can be handled by RoboClaw
  - Peak current (per channel) of 2X45 RoboClaw: 60A

2. Install BasicMicro Motion Studio from this website ([link](https://www.basicmicro.com/downloads))
  - Windows throws lots of virus warnings; ignore them, file is safe

3. Wire 12V source to +/- on the main screw terminal 
  - **DOUBLE-CHECK THIS, OTHERWISE YOU KILL THE ROBOCLAW**
  - **MAKE SURE YOUR POWER SUPPLY CAN SOURCE OPERATING CURRENT!** A lead-acid battery is a good choice.

4. Plug RoboClaw into computer via microUSB-USB and update firmware through Basic Micro


# 4. HCU
## 4.0 Hardware
- 2X30 RoboClaw Motor Controller ([reference](https://www.basicmicro.com/RoboClaw-2x30A-Motor-Controller_p_9.html))
- 6in Stroke Length Linear Actuator ([reference](https://www.servocity.com/hda6-2))

## 4.1 General Settings
  - Stall current of velocity actuator: <!--TODO-->
  - Stall current of steering actuator: 44.4A


# 3. VCU
[[images/vcu-hcu/200218_gravl_vcu.JPG]]

## 3.0. Hardware
*For specific information on these parts, please see the Kubo hardware documentation.* ([documentation](https://github.com/olinrobotics/Tractor/wiki/Kubo:-Current-Hardware))
- 2X45 RoboClaw Motor Controller ([reference](https://www.servocity.com/roboclaw-2x45a-motor-controller))
- DC Motor
- Velocity Pedal 10k Potentiometer (from You-Do-It)
- Steering Actuator
- Steering 10k Potentiometer (from You-Do-It)

## 3.1. Get Pot Limits
Determine the Roboclaw readings for the max and min positions of the potentiometer. This step is important because if the potentiometer is pushed past these readings for any reason, it will be permanently ruined.
1. Remove potentiometer from mount, but keep it wired to the Roboclaw.
2. Spin potentiometer clockwise with gentle pressure until it stops. Record the M# encoder value in Motion Studio software.
3. Repeat for the counter-clockwise direction.
4. Repeat for the other potentiometers

| Potentiometer | CW Max Reading | CCW Max Reading | Roboclaw Max Reading | Roboclaw Min Reading | Center Reading |
|---------------|----------------|-----------------|----------------------|----------------------|----------------|
| Velocity | 217 | 2037 | 1900 | 1020 | 1127 |
| Steering | 210 | 2037 | (R) 1670 | (L) 660 | 1170 |

## 3.1. General Settings
__Insert image of general settings here__  
Setup appropriate values for the "General Settings" page. See the boxed values in the image above for the important values to check.
- Control Mode: Set Roboclaw mode for external control. Use Packet Serial to allow the Teensy to communicate over a serial connection.
- C
  - Stall current of hitch actuator: 5A


### Setup and Tuning of Potentiometers
1. Choose resistors for potentiometers in actuators (see p. 81 of RoboClaw User Manual) ([link](http://downloads.ionmc.com/docs/roboclaw_user_manual.pdf))
  - **10K Velocity Potentiometer**: In-line resistor value 15K
  - **10K Steering Potentiometer**: In-line resistor value 15K
  - **10K Hitch Potentiometer**: In-line resistor value 15K

2. Solder resistors in-line with 5VDC POT line (see next step for identification tables)

### Device Status Page
<img src="https://lh3.googleusercontent.com/wBzx83bY84XOO6vt-QnXS4RaRNcjsFLx726KKYM7lF8L2MhiTevVjjQ8rREIAzbFuPfsGZ9Ff4C166X84BALKnBFU1u_DEZtTfAfBWRZn0ZMnm-hM5Dzv-ijbfga9dLQg48EvfKVQXPewfX-p5_JkE-mTM_L6CNd8O4q0MqIiw4a_QXlwSvrYJEgPtaPV8QOVB45Hmyr5Byy7rgLQ3Rv4ewC3T7oRHOrz8ZUcBDUtlWLH20G5K-zxpvzKOUypwnX4Lo40_g767zy-WLuesytXNXLUoQ6hhAa0aCJ9kcFVp_mWP5Hx8EmElahpv2bjp2mZOMpbbCJob6Dhq5sDFYJkZUK9FfKc-G46aWoWg4jkx23eT-8FSkhEd5MBT_vEGU3Ju3uGmoV8Q7FCn2CUj8LvcGzadbPlUtIunpbbhczii9SO3aCWyMEcpeftANXPE7eoC6rOTDn2CPtuO2ebNSrsMXpMGceWes63oxaw68KZPqcJln0LaJf4DjyospXwjtnq0QD-ALdl9T3QGuJgzGEqSsew24XVw8YOWwEJUl4oGXRCVObJwjpSABrXM89T4TyCQwqfOI8JzZriFvmwQ9iAOwZVsvc4-FXuI0c3mcnvzU2uH9_9fetYsNMWHjqSF5GyKxS8nowggBd_4NERuNxHq5czleHN0QdYqZvAbd-KxDPSNzYiWMQLq4=w512-h348-no" width="700">

### General Settings page
<img src="https://lh3.googleusercontent.com/pPjh_IBTAk6BMjgOzEitEu9mBVcOkmtDvhfJtZmexKOM-CpmH8WmDoc9gAf1N0gimKY6WlZ5BzQ0cFH0PW066TyUqSqCYJjrJFU_e8Dryv5c99BU1De6F8q2kBft-MqV_sXHh96Mc3c1BshHvDhdoJ13P9dHYxfxlT6jfW8kVa_tkTQG9uNiyaWliBuQMnBU763ihAbpNvysmMVkoH7BIqgchIgl0YEySK10WjdmbXW-MGsEeytfjoGJsbgIKjhLH-aqXl06yXExFyQebv8jjcY1UiEz-IiqJkWjpqe16lsfJVzjbe2JTRQ09nW7hMApIroZhrz0ZG1isxp2X9gEhQJSKoMv3eS2i2502suR21hsSmrmfuelP1oZGoaFJpQDTlmIdduc_QkRITFfhSnz2OYnjAf20AncAS1CDcQ7uOJHnuA-2bq27M4i-Bq3QUa2dTvXWFgLS6Ueq_xv_XTEDK2oPfBN1koXpdigoBnCQly2lEO-ju11Ovu-NPJryjUcM6yJBZIjEMXsd6yWCEIZWF-il0D1521JmfgZZiOqjCI-c7IUEwgwqNphxMnsMxFXnbgqlY2p6IwFvTs9w-QpXrq_qDCAfiKtI7JP8Cbn3ixOTmGXPpgp1dyJt4MGMSho-Kei7jFH4EejF6SYuzXwf9gs4aN9eG7OE2VJtCVciRN0vA-1Y2E0jZM=w1141-h775-no" width="700">

### Velocity Settings page
<img src="https://lh3.googleusercontent.com/4530GnU0W1QAn7EiYYAC9XYldVfJV4dOwScGqDqgEfU-mM5THn-Y1tczEX5PqdO5A8XYWLnjvUa-TyHl5wR6wQn8WSixGZXhTRGEdyXMnAyOLzwiOs_teC6Kp4Bzg3Mby2Q6LSzVl8XrsfT-p1qlbkzIBCWc_qOOHCLN0dD-9yO6IxfRm7QilVFKYaT3dlK5G69a09jYrb-ye9u_6-m2pLXf1MOgvnZau1Kuk5BWQ5hMomI3Xzu6ZGFnsrWUS5_kDRRsohtWEdahnukauAffRhBdyd8wnBhjdEO2wYOyejBoMU7ii4UnvOYpBTCH_Xcie2Pv_LRM7h90cSw9eytKpdjLjoo4sjB5kjwyLA3T8ScrE7Gw8VqYKUVFIdgzkxXTAnx0WH_WNtQusEswRM4FCSs_Zj-s7DhScHTMXSf7U9mKXCHDD44JkE43bsv2glsU6kxasy6jGhr3yCsi1rvuCwnDxWK8MOJ4vchb-R9o_SdDNNA8k3rwNP4uaj-b0EDB0em9dlbkY0UbobkREwPJe_2j-gvnmnTs7uUDqXZoVHdLeZNZiMYYcIRDl2c_m-2ZIkZPhpwFFdUnONK1KYoIkyAJj-F6rLR1jJEMyIo_MKSeG5GsgyHY7DUrm6x67nUmCyX9U6Rk9zeBNnFN5zcgeu7EpT-mWz4VRY7TwB0hozh-KlX3d5HgFA0=w512-h349-no" width="700">

### Position Settings page
<img src="https://lh3.googleusercontent.com/M36yfL15_IIb6w-iUqsPUR5rUfUWdGDJH8ITo5NqUjjqKw6sbArMlnDQK06MTQipWJuAk80xmnUTqLB_7KtMPc4hYt3hpbTQeuckDci4XXqLnOlCF6JYzGYDxCxkmoskg6VEdUW5vHL5uLtrTkX37S-NWyUE1FHX4fzUkkCzyC8LxJXaArhIZFssTaCAglM7Jb833W34GAu39Sb5CQkY8TNaIRwI4q0Miz2qxCKQw6m1wRV-ECf8eC8Upg8FBkeZ1mubA4z0FIS9hGY6jTa4kVqrsQHweFrH24zVecRmAUsamJ07ZfsVZncoMmlnt4CQ4pMz5M3E7gWP0iYOvZTeZqb160dLsubrWclYLJpCaAZooiE42VQaTnVvApjz6X_WAghXz0fGUYmpMcOp2-v2v8hfAFz9t3ahsNB8HFI8Vd0J7miArk1nL-EPjR6sx9hcCqCX0k4zvv9Q71EHA286retmtmtVt56ygagnF3vQ-lYf2Q-eUwbvsSNYceYeJvNYSocyYPTRD2zD9twOO8FWK3FKThmLBci29oo3qUqG9gzdDsJ4tZwvBqrjuDzg1_nT9N6i2_8hzqaxN0DCawkyhow7jQe4Agw_-xTyo2BRXxi9SxNyIr5iH5eVb1yb1W-OzM65kNzQSiPosctwZR5_2nbqZF0nIWCs8I2Gjlb2xVAmerwlBjsQdgY=w512-h349-no" width="700">

## Misc Notes
+ Potentiometers are susceptible to noise, deadzone in RoboClaw changes measurement sensitivity
+ Full potentiometer range in the RoboClaw is 0 to ~1750, we further limit the range in firmware to prevent breaking it. If you get readings outside that range, the potentiometer is probably broken
+ Current values that we use for the potentiometer can be found in the hindbrain.h file

<!--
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

  - **Hitch Actuator Wires**:

| Color   | BLUE | WHITE    | YELLOW  | BLK     | RED       |
|---------|------|----------|---------|---------|-----------|
| Purpose | SIG  | 5VDC POT | POT GND | ACT GND | 12VDC ACT |


<img src="https://github.com/olinrobotics/tractor/blob/master/images/170808_RoboClawDocs_1.jpeg" height="200">
<img src="https://github.com/olinrobotics/tractor/blob/master/images/170808_VelocityPotDocs_1%20(1).jpeg" height="200">
<img src="https://github.com/olinrobotics/tractor/blob/master/images/170808_SteeringPotDocs_1.jpeg" height="200">

4. On General Settings page in Ion Studio:
  - Make sure "Control Mode" is set to "Packet Serial" and "PWM Mode" is set to "Locked Antiphase"
  - Change "Encoder 1 Mode" and "Encoder 2 Mode" to "Absolute"
  - Save settings and power cycle the RoboClaw 

<img src="https://github.com/olinrobotics/tractor/blob/master/images/170808_IonmcDocs_1.jpg" width = "720">

5. Using the "PWM Settings" window in Ion Studio, ensure motor spins-actuates in correct direction corresponding to increasing encoder values (switch motor wires on RoboClaw ports if necessary)
  - **Velocity actuator**: RED = -, BLK = +
  - **Steering actuator**: RED = +, BLU = - <br/>
If the encoders are switched, check the box in the "General Settings" window labeled "Encoder Channels - Swap Encoder Channels" (Kubo's encoder channels are switched)

6. Run motor speed test using PWM settings screen to determine QPPS value and set in Velocity settings screen
  - **WARNING: DON'T DRIVE THE STEERING MOTOR TO THE STOPS, IT CAN BREAK MANY THINGS**
  - **Velocity actuator**: max 160 in + dir, neg. dir behaved funky
  - **Steering actuator**: max 490 when turning left to right
  - **Hitch actuator**: max 310

7. PID-Tune each motor velocity (instructions on p. 83 of RoboClaw User Manual) 
  - **Velocity actuator**:

| P       | I       | D       |
|---------|---------|---------|
| 0.95000 | 0.30000 | 0.00000 |

- **Steering actuator**:

| P       | I       | D       |
|---------|---------|---------|
| 0.95000 | 0.30000 | 0.00000 |

- **Hitch actuator**:

| P       | I       | D       |
|---------|---------|---------|
| 0.95000 | 0.30000 | 0.00000 |

8. PID-Tune each motor position (instructions on p. 83 of RoboClaw User Manual) 
  - **Velocity actuator**:

| P       | I       | D       | Min Pos | Max Pos |
|---------|---------|---------|---------|---------|
| 1000.00 | 40.0000 | 0.00000 | 190     | 2048    |

- **Steering actuator**:

| P       | I       | D       | Min Pos | Max Pos |
|---------|---------|---------|---------|---------|
| 500.000 | 1.00000 | 20.0000 | 600     | 1200    |

- **Hitch actuator**:

| P       | I       | D       | Min Pos | Max Pos |
|---------|---------|---------|---------|---------|
| 2600    | 0.00000 | 0.00000 | 540     | 1300    |

### Packet Serial Communication Setup
1. Install Roboclaw Arduino library & examples from Ionmc; Move resulting folder to Arduino libraries folder ([link](http://www.ionmc.com/downloads))

2. Cut USB 5V Pad from Teensy 5V Pad ([link](https://www.pjrc.com/teensy/external_power.html))

3. Wire Arduino Rx, Tx, 5V, & GND ports to Roboclaw using Roboclaw user manual diagram on page 62

| GRN     | WHI     |
|---------|---------|
| S1 (Rx) | S2 (Tx) |

4. Change Roboclaw mode to 7 and option to 4 using Roboclaw user manual instructions on page 35-36

5. Start running code from Arduino Examples

6. Useful link: https://www.pjrc.com/teensy/td_uart.html

-->