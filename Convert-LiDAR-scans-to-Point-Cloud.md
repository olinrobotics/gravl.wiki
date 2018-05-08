## Introduction
In order to view large amounts of laser data in context, it is necessary to concatenate the scans into a point cloud. ROS has tools to do this.

## Running ROS Bags
```
roscore
rviz
roslaunch gravl laser_to_pc.launch
rosbag play 180424test1.bag --clock 
```

## Links
- TheConstructSim ROS Q&A page ([link](http://www.theconstructsim.com/merge-laser-scans-single-pointcloud/))
- laser_assembler ROS package ([link](http://wiki.ros.org/laser_assembler))
- ROS Answers rosbag play ([link](https://answers.ros.org/question/217588/error-in-rosbag-play-despite-setting-use_sim_time-param/))
- Python PointCloud2 library ([link](http://docs.ros.org/jade/api/sensor_msgs/html/namespacesensor__msgs_1_1point__cloud2.html))
- PCL (seems like opencv but for point clouds) [link](http://www.pointclouds.org/documentation/)
- PCL with ros [link](http://wiki.ros.org/pcl)

## Troubleshooting
1. Running roslaunch file `roslaunch gravl localization.launch` returns error: 

```
ERROR: cannot launch node of type [gravl/const_vel_tf.py]: can't locate node [const_vel_tf.py] in package [gravl]
```

Answer: ([link](https://groups.google.com/a/rethinkrobotics.com/forum/#!topic/brr-users/c7OYLnoZTc4))