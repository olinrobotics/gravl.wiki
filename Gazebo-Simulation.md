## Original plan: 
To find a working simulation with everything prebuilt then building a model of the tractor closely based on it
## Options Explored:
#### Erle Rover
Erle Rover is a well-documented platform typically used for learning ROS and Gazebo. 

Pros:
- Sensors (camera, lidar) are already integrated
- Has ackermann steering
- Well documented with people actively maintaining the project

Cons:
- Lots of dependencies and large overhead to get one thing working
- Uses a different distro of ROS, wouldn't build successfully on ROS Kinetic after several attempts
[Erle-Rover Reference](http://docs.erlerobotics.com/simulation/vehicles/erle_rover/tutorial_1)

#### Ackermann Steering Simulation
This is a sample ROS package for simulating a vehicle with Ackermann steering
Pros:
- Working ackermann drive simulation
- Simple and easy to understand - few unnecessary dependencies/files

Cons:
- Tweaking any parameter causes simulation to break

[Informative Blog Post](http://ros-developer.com/2017/11/09/ackermann-steering-car-robot-model-with-simulation-in-gazebo/)

[Source](https://github.com/trainman419/ackermann_vehicle-1)

## Other Resources
[Open Source Self-Driving](https://github.com/CPFL/Autoware): Contains lots of self-driving modules and bag data

[Simple Gazebo Tutorial](http://gazebosim.org/tutorials?tut=build_robot): Contains tutorials for making a simple robot platform that moves

[Gazebo Plugin For Ackermann Steering](http://wiki.ros.org/steer_bot_hardware_gazebo)

[Controller for Ackermann Steering](http://wiki.ros.org/steer_drive_controller)

[Another Controller for Ackermann Steering](https://github.com/easymov/ackermann_controller)

[Xacro to URDF explained](http://wiki.ros.org/urdf/Tutorials/Using%20Xacro%20to%20Clean%20Up%20a%20URDF%20File)

[Adding lidar and camera to bot with xacro](https://www.youtube.com/watch?v=EZ3MYf24c6Y)

[Good examples for different sensors](https://github.com/qboticslabs/ros_robotics_projects/blob/master/chapter_10_codes/sensor_sim_gazebo/urdf/laser.xacro)

## To Do:
+ switch over to official plugin from ackermann_controller script (we're currently missing odom)

## Known Dependencies:
https://github.com/tu-darmstadt-ros-pkg/hector_gazebo (maybe, not be necessary)

## CAD Models:
+ [Lidar](https://www.hokuyo-aut.jp/search/single.php?serial=163)
+ [How to download Gazebo Models](http://machineawakening.blogspot.com/2015/05/how-to-download-all-gazebo-models.html)

## TODO:
+ Modify mass of cone
+ Add Olin model online
