![Kubo head-on image](https://github.com/olinrobotics/gravl/blob/master/images/171216_tractordemo_3.jpg)
## Overview
Kubo is a Kubota tractor being developed as the first large Olin unmanned ground vehicle (UGV) to be run using C++, ROS, and Arduino rather than LabView hardware and software.

Currently Using:
+ Ubuntu 16
+ ROS Kinetic

** TURNING CONSTRAINTS** <br/>
Left max:  45 degrees
Right max: 30 degrees 

** SPEED CONSTRAINTS** <br/>
Speed max: ~1.3 mph

## Documentation
#### Ackermann Steering: Overview of Ackermann steering and explanation of corresponding ROS data type ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Ackermann-Steering))
- Hardware: List of the current navigational units, computational platforms, sensors, and other electrical hardware currently installed on Kubo as part of its autonomous system. ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Current-Hardware))
- NUC: Documentation on Kubo's mid-brain, its interface, and how to use it. ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-NUC))
- Roboclaw Setup: Steps taken to set up Roboclaw Motor Controller for Kubo hind-brain ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Roboclaw-Setup))
- TF Transforms: Documentation of coordinate frames and references for Kubo and its sensors. ([documentation](https://github.com/olinrobotics/gravl/wiki/Kubo:-Transforms))

## Missions
- **IMPACT-HCP**: Developing an autonomous supply chain for the army's front-line using autonomous ground and air vehicles to transport goods.
- **Target Tracking**: Kubo follows a set distance behind a moving object, rejecting disturbances and stopping when the object stops. Can be used to follow people or other vehicles.
- **Road Repair**: Kubo uses an autonomously controlled box blade and grading blade to repair a weather-damaged or erosion-damaged road template. ([documentation](https://github.com/olinrobotics/gravl/wiki/Research:-Autonomous-Road-Repair))

## Robot Behaviors
- **GPS Waypoint Navigation**: Uses GPS data from robot to publish heading and velocity commands to navigate robot to pre-selected waypoints
- **LiDar Obstacle Avoidance** Uses LiDar data from Hokuyo to publish change in steering to avoid obstacles. ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-LiDar))

## Running Teleop System
1. Make sure the steering is straight, the brake is off, the RPM is set to the minimum, and the tractor is set to low gear.
2. Remove pins
3. Turn the tractor electronics on
4. Plug controller and Teensy into your laptop
5. Run roslaunch hindbrain_min.launch
6. Add pins, start tractor, raise hitch

1. Plug in the Logitech Gamepad F310. Then, in a new Terminal, execute `roslaunch gravl teleop.launch`.
- _This launch file initializes the software necessary to read the controller and publish heading and velocity commands to `/teledrive`._
2. In a new Terminal, execute `rosrun gravl DriveState DriveState.cpp`.
- _This command starts the program that takes commands from either `/autodrive` or `/teledrive` and publishes them to `/drive`, to which the hind brain listens._
3. Turn on the power to Kubo's electronics.
4. Plug in the Tractor Teensie. Then, in a new Terminal, execute `rosrun rosserial_python serial_node.py _port:=[insert port here] _baud:=115200`. Test steering and velocity actuators BEFORE moving onto the next step.
- _Example port: `/dev/ttyACM0`. Use Arduino IDE to see to which port the Teensy has connected._
- _This command connects to the Teensie via rosserial. The port (usually in the form /dev/ttyACM#) can be found through the Arduino IDE by selecting "Tools", then mousing over "Ports". This command also specifies the baud rate of the connection._
5. Turn Kubo's wheels to the straight position and install the steering column pin; Attach the actuator clip to the velocity pedal.
6. Release the brakes; Verify that velocity pedal is released; Start the engine.

| **Control**  | L. Joy Vert| R. Joy Horiz |    B Button   |  A Button   |
|--------------|------------|--------------|---------------|-------------|
| **Function** | Vel. Pedal |    Steer     | E-Stop Toggle | Auto Toggle |

7. After estop, stop all terminals, remove steering pin, restart electronics, and reinstall steering pin. Currently, the velocity actuator does not recover from e-stop and must undergo a full system cycle to respond. <br/>

## Links
1. Kubota B7510 Data Page ([link](http://www.tractordata.com/farm-tractors/001/8/6/1860-kubota-b7510.html))
2. How to Read Tire Sizes ([link](http://www.millertire.com/faqs/))