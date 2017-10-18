# LiDAR
+ Ethernet Connectivity Issues

### Error 1:
Upon running the command `roslaunch mavros px4.launch`, receive the error `ERROR: cannot launch node of type [mavros/mavros_node]: can't locate node [mavros_node] in package [mavros]`
- **T1:** Source devel setup using command `source ~/catkin_ws/devel/setup.bash` ([reference](https://github.com/mavlink/mavros/issues/353))
- **R1:** Same as Error
- **T2:** Ran these commands: <br/>
`source /opt/ros/indigo/setup.bash` <br/>
`ls /opt/ros/indigo/lib/mavros` <br/>
`rosrun mavros mavros_node` <br/>
(same link as T1)
- **R2:** Couldn't find /opt/ros/indigo/setup.bash, does not exist. Could not find mavros package.
- **T3:** tried to `roscd mavros`
- **R3:** Could not find mavros package
- **T4:** Tried to catkin_make mavros with command `catkin_make -DCATKIN_WHITELIST_PACKAGES="mavros"`
- **R4:** Invoking cmake failed; Produced error: <br/>
`  Could not find a package configuration file provided by "libmavconn" with any of the following names: libmavconnConfig.cmake libmavconn-config.cmake`
- **T5:** 