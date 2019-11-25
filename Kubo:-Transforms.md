## Overview
ROS provides an easy way to understand the data taken by sensors, referenced to the world. Tf frames are automatic transforms applied to data collected from specific sensors so that the data can be visualized at its absolute location in the world. For more information about ROS transforms specifically, read REP 105 and Ros TF Documentation (see links)

_All measurements defined in meters or radians. Positions are (x, y, z). Headings are (pitch, roll, yaw) <br/>_

**Sources of Measurement Error:**
- Measurements were taken using plumb bob and tape measure, probably generating inaccuracies
- Measurement points for sensors are assumed, not validated, because this information is difficult to find in documentation
- Y positions of all sensors assumed to be 0 - perfectly centered
- Z positions change based on tire inflation
- Tractor base and sensor mounts assumed level
## Links
- Kubo localization.launch file ([link](https://github.com/olinrobotics/gravl/blob/master/launch/localization.launch))
- REP (ROS Enhancement Proposal) 105 ([link](http://www.ros.org/reps/rep-0105.html))
- ROS TF Documentation ([link](http://wiki.ros.org/tf))
- ROS TF Codebase Overview ([link](http://wiki.ros.org/tf/Overview))
- ROS Navigation Tutorials ([link](http://wiki.ros.org/navigation/Tutorials/RobotSetup))
- ROS TF Setup Tutorial ([link](http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF))
- robot_pose_ekf node Documentation ([link](http://wiki.ros.org/robot_pose_ekf))
- Adding GPS to robot_pose_ekf node Tutorial ([link](http://wiki.ros.org/robot_pose_ekf/Tutorials/AddingGpsSensor))

## TF Mapping
The point at which Kubo's base_link frame is defined is a point on the ground centered across and along the rear wheel axle. All subsequent transforms are defined off of this point. The launch file containing Kubo's full set of tf frames is `localization.launch`. ([link](https://github.com/olinrobotics/gravl/blob/master/launch/localization.launch))

## Sensor origin points
- **Hemisphere GPS:**
  - Hemisphere data is assumed by us to be beneath the 4-sided divot on the unit and on the level where the black plastic joins with the white plastic.
  - (1.94, 0, 1.49)
- **Hokuyo Lidar:**
  - Sensor origin assumed to be located at back of viewing glass, halfway up the panel.
  - Position: (2.02, 0, 1.19)
  - Heading: (-.157, 0, 0)
- **PointGrey Camera**
  - The sensor center is assumed to be the center of the lens cap.
  - (2.08, 0, 1.04)
- **RTK GPS**
  - The origin is assumed to be above the center of the base of the antenna on the level of the grey dividing line.
  - (.03, 0, 2.21)
- **Phidget IMU:**
  - The origin is assumed to be centered on top of the case.
  - Position: (,,)
  - Heading: (,,)

## Frames
+ Tractor north is -y axis, tractor east is -x axis, and elevation is +z axis (RH coordinate system)
+ RH coordinate system => left is positive, right is negative (for both /cmd_twist and /cmd_vel)
    + /cmd_twist: -1 max right, 1 max left
    + /cmd_vel: -45 max right, 45 max left


## Troubleshooting
#### ERROR 1: 
When launching `localization.launch`, got error `ERROR: cannot launch node of type [robot_localization/ekf_localization_node]: robot_localization`
- **T1:** Googled error
- **R1:** Found ROS Answers page ([link](https://answers.ros.org/question/67488/roslaunch-error-error-cannot-launch-node-of-type/https://answers.ros.org/question/67488/roslaunch-error-error-cannot-launch-node-of-type/)), Github Issue ([link](https://github.com/stereolabs/zed-ros-wrapper/issues/116))
- **T2:** Following Github Issue instructions from R1, ran `catkin_make` and `source devel/setup.bash` in my `catkin_ws`
- **R2:** Same as original error
- **T3:** Looked up ekf_localization_node
- **R3:** Found ROS Answers page ([link](https://answers.ros.org/question/217415/ekf_localization_node-what-frame-for-imu/))