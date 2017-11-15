### Overview
Kubo is a Kubota tractor being developed as the first large Olin unmanned ground vehicle (UGV) to be run using c++, ROS, and arduinos rather than LabView hardware and software.

### Documentation
- Ackermann Steering: Overview of Ackermann steering and explanation of corresponding ROS data type ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Ackermann-Steering))
- Hardware: List of the current navigational units, computational platforms, sensors, and other electrical hardware currently installed on Kubo as part of its autonomous system. ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Current-Hardware))
- NUC: Documentation on Kubo's mid-brain, its interface, and how to use it. ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-NUC))
- Roboclaw Setup: Steps taken to set up Roboclaw Motor Controller for Kubo hind-brain ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Roboclaw-Setup))

### Missions
- **IMPACT-HCP**: Developing an autonomous supply chain for the army's front-line using autonomous ground and air vehicles to transport goods.

### Robot Behaviors
- **GPS Waypoint Navigation**: Uses GPS data from robot to publish heading and velocity commands to navigate robot to pre-selected waypoints
- **LiDar Obstacle Avoidance** Uses LiDar data from Hokuyo to publish change in steering to avoid obstacles. ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-LiDar))

### Running Teleop System
1. Plug in the Logitech Gamepad F310. Then, in a new Terminal, cd into `../gravl/launch` and execute `roslaunch teleop.launch`.
- _This launch file initializes the software necessary to read the controller and publish heading and velocity commands to `/teledrive`._
2. Turn Kubo's wheels to the straight position and install the steering column pin; Attach the actuator clip to the velocity pedal.
3. Turn on the power to Kubo's electronics and verify that all controls are functioning nominally. DO NOT TEST STEERING UNLESS ON JACKSTANDS, WHEEL FRICTION WRECKS THE MOTORS

| **Control**  | L. Joy     | R. Joy | B Btn  | A Btn    | L. Bump   | R. Bump     |
|--------------|------------|--------|--------|----------|-----------|-------------|
| **Function** | Vel. Pedal | Steer  | E-Stop | UnE-Stop | Auto Mode | Teleop Mode |

4. Plug in the Tractor Teensie. Then, in a new Terminal, execute `rosrun rosserial_python serial_node.py _port:=[insert port here] baud:=115200`.
- _Example port: `/dev/ttyACM0`. Use Arduino IDE to see to which port the Teensy has connected._
- _This command connects to the Teensie via rosserial. The port (usually in the form /dev/ttyACM#) can be found through the Arduino IDE by selecting "Tools", then mousing over "Ports". This command also specifies the baud rate of the connection._
5. In a new Terminal, execute `rosrun gravl State State.cpp`.
- _This command starts the program that takes either autonomous or teleop commands and publishes them to one topic for the Teensie to listen to.
5. Release the brakes; Verify that velocity pedal is released; Start the engine.
6. After estop, you have to take the pin out to allow the steering to reset, then put the pin back in. <br/>
*This Github Wiki Page Under Construction* <br/>
*Nathan Estill last edited on 11/14/17* <br/>