### Overview
Kubo is a Kubota tractor being developed as the first large Olin unmanned ground vehicle (UGV) to be run using c++, ROS, and arduinos rather than LabView hardware and software.

### Documentation
- Ackermann Steering: Overview of Ackermann steering and explanation of corresponding ROS data type ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Ackermann-Steering))
- Hardware: List of the current navigational units, computational platforms, sensors, and other electrical hardware currently installed on Kubo as part of its autonomous system. ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Current-Hardware))
- NUC: Documentation on Kubo's mid-brain, its interface, and how to use it. ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-NUC))
- Roboclaw Setup: Steps taken to set up Roboclaw Motor Controller for Kubo hind-brain ([documentation](https://github.com/olinrobotics/tractor/wiki/Kubo:-Roboclaw-Setup))

### Missions
- **IMPACT-HCP**: Developing an autonomous supply chain for the army's front-line using autonomous ground and air vehicles to transport goods.

### Running Teleop System
1. Plug in the Logitech Gamepad F310. Then, in a new Terminal, cd into `../Tractor/launch` and execute `roslaunch teleop.launch`.
- _This launch file initializes the software necessary to read the controller and publish heading and velocity commands to `/teledrive`._
2. Plug in the Tractor Teensie. Then, in a new Terminal, execute `rosrun rosserial_python serial_node.py port:=/[insert port here] baud:=115200`.
- _This command connects to the Teensie via rosserial. The port (usually in the form /dev/ttyACM#) can be found through the Arduino IDE by selecting "Tools", then mousing over "Ports". This command also specifies the baud rate of the connection._
3. Turn Kubo's wheels to the straight position and install the steering column pin; Attach the actuator clip to the velocity pedal.
4. Turn on the power to Kubo's electronics and verify that all controls are functioning nominally. DO NOT TEST STEERING, WHEEL FRICTION WRECKS THE MOTORS

| **Control**  | L. Joy     | R. Joy | B Btn  | A Btn    | L. Bump   | R. Bump     |
|--------------|------------|--------|--------|----------|-----------|-------------|
| **Function** | Vel. Pedal | Steer  | E-Stop | UnE-Stop | Auto Mode | Teleop Mode |

5. Release the brakes; Verify that velocity pedal is released; Start the engine. <br/>
*This Github Wiki Page Under Construction* <br/>
*Connor Novak last edited on 09/23/17* <br/>