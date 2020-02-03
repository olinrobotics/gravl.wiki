# Table of Contents
1. [Overview](#overview)  
  a. [Background](#background)  
  b. [Static Transform Structure](#static-transform-structure)  
  c. [Sources of Measurement Error](#sources-of-measurement-error)  
2. [Static TF Frames](#static-tf-frames)  
  a. [Current](#current)  
  b. [Deprecated](#deprecated)  
3. [Links](#links)
4. [Troubleshooting](#troubleshooting)

# Overview

## Background
ROS provides an easy way to understand the data taken by sensors, referenced to the world. Tf frames are automatic transforms applied to data collected from specific sensors so that the data can be visualized at its absolute location in the world. For more information about ROS transforms specifically, read REP 105 and Ros TF Documentation (see [Links](#links)).

The following excerpt is taken from the [ROS Wiki page](https://wiki.ros.org/tf2_ros) on `tf2`:

> `static_transform_publisher x y z yaw pitch roll frame_id child_frame_id`  
> Publish a static coordinate transform to tf2 using an x/y/z offset in meters and yaw/pitch/roll in radians. (yaw is rotation about Z, pitch is rotation about Y, and roll is rotation about X). 
>
> `static_transform_publisher x y z qx qy qz qw frame_id child_frame_id`  
> Publish a static coordinate transform to tf2 using an x/y/z offset in meters and quaternion.  
>
> Unlike in tf, there is no period argument, and a latched topic is used.

## Static Transform Structure
One difficulty in measuring the transforms for each sensor is that the tractor is usually in the way of easily measurements. To get around this, a transform is defined between `/base_link` (the tractor) and `/hood` (the sensor mount). The origin of the sensor mount is shown in the image below:  
[[images/200201_gravl_tf-origin-hood.png]]  
The subsequent transforms for sensors are determined from CAD to this point. The origins of the two lidar transforms defined are shown below, represented with basic shapes: 
 
| UXM-30LX Lidar | Lidar X |
|----------------|---------|
| [[images/200201_gravl_tf-origin-uxm30lx.png]] | [[images/200201_gravl_tf-origin-lidarx.png]] |

The transform tree outlined above results in the following diagram of transform relations:  
[[images/200201_gravl_tf-tree.png]]

To verify that the static transforms were calculated properly, the frames were displayed in rviz. In the images below, three frames are visualized: `/base_link`, `/hood`, and the relevant lidar frame:    

| UXM-30LX Lidar | Lidar X |
|----------------|---------|
| [[images/200201_gravl_tf-rviz-laser.png]] | [[images/200201_gravl_tf-rviz-lidarx.png]] |

## Sources of Measurement Error
- Measurements were taken using plumb bob and tape measure, probably generating inaccuracies
- Measurement points for sensors are assumed, not validated, because this information is difficult to find in documentation (with the exception of the UXM-30LX)
- Y positions of all sensors assumed to be 0 - perfectly centered
- These transforms change, to a certain extent, based on tire inflation
- Tractor base assumed level

# Static TF Frames
- Tractor north is -y axis, tractor east is -x axis, and elevation is +z axis (RH coordinate system)
- RH coordinate system => left is positive, right is negative (for both /cmd_twist and /cmd_vel)
    - **`/cmd_twist`**: -1 max right, 1 max left
    - **`/cmd_vel`**: -45 max right, 45 max left

## Current
- **`/base_link`**: Point on the ground centered across and along the rear wheel axle.
- **`/hood`**: Point at the front of the lidar hood at the front of the tractor - see the figure below
- **`/laser`**: Sensor position & orientation for the UXM-30LX Lidar receiver
- **`/lidarx`**: Sensor position & oridntation for the Lidar X receiver (estimated)
- **`/image_raw`**: PointGrey Camera`**: Center of the lens cap of the PointGrey camera.
- **`/gps`**: Center of the base of the antenna on the level of the grey dividing line for the RTK GPS Antenna on the roof of the tractor.
- **`/imu`**: Phidget IMU - center of top of case.

## Deprecated
- **`/hemisphere:`** Beneath the 4-sided divot on the Hemisphere unit and on the level where the black plastic joins with the white plastic.

# Links
- Kubo localization.launch file ([link](https://github.com/olinrobotics/gravl/blob/master/launch/localization.launch))
- REP (ROS Enhancement Proposal) 105 ([link](http://www.ros.org/reps/rep-0105.html))
- ROS TF Documentation ([link](http://wiki.ros.org/tf2))
- ROS TF Codebase Overview ([link](http://wiki.ros.org/tf/Overview))
- ROS Navigation Tutorials ([link](http://wiki.ros.org/navigation/Tutorials/RobotSetup))
- ROS TF Setup Tutorial ([link](http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF))
- robot_pose_ekf node Documentation ([link](http://wiki.ros.org/robot_pose_ekf))
- Adding GPS to robot_pose_ekf node Tutorial ([link](http://wiki.ros.org/robot_pose_ekf/Tutorials/AddingGpsSensor))

# Troubleshooting
#### ERROR 1: 
When launching `localization.launch`, got error `ERROR: cannot launch node of type [robot_localization/ekf_localization_node]: robot_localization`
- **T1:** Googled error
- **R1:** Found ROS Answers page ([link](https://answers.ros.org/question/67488/roslaunch-error-error-cannot-launch-node-of-type/https://answers.ros.org/question/67488/roslaunch-error-error-cannot-launch-node-of-type/)), Github Issue ([link](https://github.com/stereolabs/zed-ros-wrapper/issues/116))
- **T2:** Following Github Issue instructions from R1, ran `catkin_make` and `source devel/setup.bash` in my `catkin_ws`
- **R2:** Same as original error
- **T3:** Looked up ekf_localization_node
- **R3:** Found ROS Answers page ([link](https://answers.ros.org/question/217415/ekf_localization_node-what-frame-for-imu/))