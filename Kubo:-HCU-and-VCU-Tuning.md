# 0. Table of Contents


# 1. Overview
_Define HCU and VCU_  
_Outline goal of page - document firmware tuning procedure_  
_No wiring advice - link to wiring page_


# 2. Setup
_Install BasicMicro Motion Studio_  
_Power Roboclaw, motors, sensors_  
_Plug in Roboclaw_  


# 3. VCU
[[images/vcu-hcu/200218_gravl_vcu.JPG]]

# 3.0 Hardware
| M# | Actuator Type | Sensor Type | Control Surface |
|----|---------------|-------------|-----------------|
| M1 | DC Motor | 10K Potentiometer | Velocity Pedal |
| M2 | DC Motor | 10K Potentiometer | Steering Wheel |

# 3.1 Sensor Ranging
Before tuning the system, determine the extreme sensor values for the potentiometer - the sensor only has a finite mechanical range and will be permanently destroyed if pushed past its limits.
1. Remove potentiometer from mechanical assembly
2. Gently turn shaft clockwise until it stops, record the value in Motion Studio
3. Repeat above step for counter-clockwise direction
4. Turn shaft until value reads halfway between extreme points
5. Re-mount potentiometer to mechanical assembly


# 3.2 Velocity PID Tuning
In order for the motor controller to be able to control motor position, it first must be able to control motor velocity. A P-controller is sufficient for this purpose.

_Insert image of settings here_

# 3.3 Mechanical Ranging
Before tuning the positional controller, the sensor values for the extremes of the mechanical travel need to be determined.
1. Physically (and carefully) drive the mechanical system to each of its limits and record the value in Motion Studio
2. Set the Max and Min values in Motion Studio for the positional controller

_Insert image of settings here_

# 3.4 Positional PID Tuning
Once the physical limts are set on the positional controller to prevent breaking the mechanical systems, proceed to tune a PID controller to allow the motor to quickly and precisely 

# 3.5 Teensy Firmware
Now that the Motor controller is fully tuned, the refined parameters need to be set in the Teensy firmware, specifically in `HindBrain.h`.


# 4. HCU
[[images/vcu-hcu/200218_gravl_hcu.JPG]]

# 4.0 Hardware
| M# | Actuator Type | Sensor Type | Control Surface |
|----|---------------|-------------|-----------------|
| _M1_ | _Linear Actuator_ | _Internal Potentiometer_ | _Hitch Pitch Lever (Coming Soon!)_ |
| M2 | Linear Actuator | Internal Potentiometer | Hitch Height Lever |

# 4.1 Sensor Ranging
Unlike the custom-built mechanical systems, there is no fear of destroying the linear actuator systems by overdriving them. As such, this step is unnecessary.

# 4.2 Velocity PID Tuning
In order for the motor controller to be able to control motor position, it first must be able to control motor velocity. A P-controller is sufficient for this purpose.

[[images/vcu-hcu/200218_gravl_hcu-velpid.JPG]]

# 4.3 Mechanical Ranging
Before tuning the positional controller, the sensor values for the extremes of the mechanical travel need to be determined.
1. Physically (and carefully) drive the mechanical system to each of its limits and record the value in Motion Studio
2. Set the Max and Min values in Motion Studio for the positional controller

[[images/vcu-hcu/200218_gravl_hcu-velmaxmin.JPG]]

# 4.4 Positional PID Tuning
Once the physical limts are set on the positional controller to prevent breaking the mechanical systems, proceed to tune a PID controller to allow the motor to quickly and precisely reach positions within the system.

[[images/vcu-hcu/200218_gravl_hcu-pospid.JPG]]

# 4.5 Teensy Firmware
Now that the Motor controller is fully tuned, the refined parameters need to be set in the Teensy firmware, specifically in `HindBrain.h`.

```
#TODO Insert Code
```