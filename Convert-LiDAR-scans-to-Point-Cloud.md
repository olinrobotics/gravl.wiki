## Overview
In order to view large amounts of laser data in context, it is necessary to concatenate the scans into a point cloud. ROS has tools to do this.

## Links
- TheConstructSim ROS Q&A page ([link](http://www.theconstructsim.com/merge-laser-scans-single-pointcloud/))
- laser_assembler ROS package ([link](http://wiki.ros.org/laser_assembler))
- ROS Answers rosbag play ([link](https://answers.ros.org/question/217588/error-in-rosbag-play-despite-setting-use_sim_time-param/))

## Running ROS Bags
```
roscore
roslaunch gravl laser_to_pc.launch
rviz
rosbag play -l 180424test1.bag --clock
```