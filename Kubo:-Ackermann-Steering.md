## Overview
&nbsp;&nbsp;&nbsp;&nbsp;Kubo drives via Ackermann Steering, controlled via a linear actuator on the velocity pedal and a rotational actuator on the steering wheel. The basic concept behind Ackermann steering is that the inner wheel in a turn turns a greater angle than the outer wheel to prevent excess wear and increase steering effectiveness. For more on Ackermann steering, read the following RcTek article ([link](http://www.rctek.com/technical/handling/ackerman_steering_principle.html)).

&nbsp;&nbsp;&nbsp;&nbsp;Ackermann steered vehicles function differently from differential-driver vehicles in that they cannot instantly reach a given heading, and must instead approach a heading by turning the wheels, driving forward for a certain period of time, then straightening the wheels. The OAK ([documentation](https://github.com/olinrobotics/oak/wiki)) hind-brain deals with Ackermann steering by taking in a ROS Ackermann steering message ([reference](http://docs.ros.org/api/ackermann_msgs/html/msg/AckermannDrive.html))

## Setup for Ackermann Steering Class

### Setup Ackermann Steering Messages - Arduino
- Installed ROS ackermann steering messages via `sudo apt-get install ros-indigo-ackermann-msgs`
- Re-setup rosserial on arduino IDE ([tutorial](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup))
- Go into /opt/"your arduino ide"/libraries/ros_lib/ArduinoHardware.h and find the following line of code:<img src="https://github.com/olinrobotics/Tractor/blob/master/images/170721_RosSerialSetupPic.png" width="700">
- Update the line to look like this:<img src="https://github.com/olinrobotics/Tractor/blob/master/images/170721_RosSerialSetupPic2.png" width="1150">

### Setup Ackermann Steering Messages - Python
- Install ROS ackermann steering messages via `sudo apt-get install ros-kinetic-ackermann-msgs`
- Use `catkin_make -DCATKIN_WHITELIST_PACKAGES="ackermann_msgs" (after doing this, you may want to use `catkin_make -DCATKIN_WHITELIST_PACKAGES=""`)
- At the top of your python file include the line `from ackermann_msgs import AckermannDrive`
- Documentation for ackermann_msgs ([Documentation](http://docs.ros.org/api/ackermann_msgs/html/msg/AckermannDrive.html))
- To use in code:<img src="https://github.com/olinrobotics/Tractor/blob/master/images/171031ackermann_drive_code.png" width="1150">

*Connor Novak last edited this page 17/08/02* <br/>