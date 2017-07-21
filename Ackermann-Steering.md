## Overview
Kubo drives via Ackermann Steering, controlled via a linear actuator on the velocity pedal and a rotational actuator on the steering wheel.

## Setup for Ackermann Steering Class

### Setup Ackermann Steering Messages
- Installed ROS ackermann steering messages via `sudo apt-get install ros-indigo-ackermann-msgs`
- Re-setup rosserial on arduino IDE ([tutorial](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup))
- Go into /opt/"your arduino ide"/libraries/ros_lib/ArduinoHardware.h and find the following line of code:<img src="https://github.com/olinrobotics/Tractor/blob/master/images/170721_RosSerialSetupPic.png" width="700">
- Update the line to look like this:<img src="https://github.com/olinrobotics/Tractor/blob/master/images/170721_RosSerialSetupPic2.png" width="1150">


### 
*Connor Novak last edited this page 17/07/21* <br/>