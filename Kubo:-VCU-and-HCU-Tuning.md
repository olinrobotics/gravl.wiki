# 0. Table of Contents


# 1. Overview
The Vehicle Control Unit (VCU) and the Hitch Control Unit (HCU) contain the electronics necessary for controlling the actuation of the tractor. The VCU manipulates the steering wheel angle and the velocity pedal angle, controlling the vehicle's speed and turning angle. The HCU manipulates the 3-point hitch manual levers, controlling the hitch's z-height and pitch.

The purpose of this page is to document the tuning procedure for the motor controllers. This process assumes that the control unit wiring is completed and can supply full power to the sensors and actuators. The process starts with installing the Roboclaw configuration software and ends with updating limit constants in the hindbrain firmware.

Notable information not covered on this page: _TODO add links to appropriate locations_
- Component specifications
- Wiring diagrams and instructions
- Roboclaw Arduino Serial Interface API


# 2. Setup
1. Install BasicMicro Motion Studio for Windows from this website ([link](https://www.basicmicro.com/downloads))
  - _Windows throws lots of virus warnings; ignore them, file is safe_
  - _Most recently tested and working version: TODO_
2. Turn on both the tractor's primary electronics (turn the key one click) and the autonomous electronics (turn the battery switch above and behind the drivers seat to "ON:).
  - _It is worth plugging one or both batteries into a charger while this process goes on, and plugging the tractor's AC converter into an AC outlet to provide separate power._
3. Plug USB debug cable from VCU|HCU into computer
4. Start Motion Studio; when the unit shows up in the left hand list, select "Connect Unit"
| [[images/vcu-hcu/200224_gravl_ionmc-connect]] |
|-----------------------------------------------|
| IonMC Attached Devices Window |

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
2. Gently turn shaft clockwise until it stops, record the value shown in Motion Studio
3. Repeat above step for counter-clockwise direction
4. Turn shaft until value reads halfway between extreme points
5. Re-mount potentiometer to mechanical assembly

| Potentiometer | CW Max Reading | CCW Max Reading |
|---------------|----------------|-----------------|
| Velocity | 217 | 2037 |
| Steering | 210 | 2037 |

# 3.2 Velocity PID Tuning
In order for the motor controller to be able to control motor position, it first must be able to control motor velocity. A P-controller is sufficient for this purpose.

[[images/vcu-hcu/200218_gravl_vcu-pid-v.JPG]]

# 3.3 Mechanical Ranging
Before tuning the positional controller, the sensor values for the extremes of the mechanical travel need to be determined.
1. Physically (and carefully) drive the mechanical system to each of its limits and record the value in Motion Studio
2. Set the Max and Min values in Motion Studio for the positional controller

| Potentiometer | Max Reading | Min Reading | Center Reading |
|---------------|-------------|-------------|----------------|
| Velocity | (F) 1900 | (R) 1020 | 1127 |
| Steering | (R) 1670 | (L) 660 | 1170 |

_Insert image of settings here_

# 3.4 Positional PID Tuning
Once the physical limts are set on the positional controller to prevent breaking the mechanical systems, proceed to tune a PID controller to allow the motor to quickly and precisely.

[[images/vcu-hcu/200218_gravl_vcu-pid-p.JPG]]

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