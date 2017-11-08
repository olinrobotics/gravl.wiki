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
- **T5:** Searched file system for above specified folders with `locate` command
- **R5:** Found `/home/cnovak/catkin_ws/devel_isolated/libmavconn/share/libmavconn/cmake/libmavconnConfig.cmake` and `/home/cnovak/catkin_ws/build_isolated/libmavconn/catkin_generated/installspace/libmavconnConfig.cmake
`
- **T6:** Updated location of libmavconn by changing `libmavconn_DIR` in file `libmavconn-extras.cmake.installspace.in` to `~/catkin_ws/src/mavros` following instructions from T4 error ([reference](https://gitlab9.in.tum.de/pangerca/mavros/blob/c0b27bba333faed091db8dbcacd2acdd687b366b/libmavconn/cmake/libmavconn-extras.cmake.installspace.in))
- **R6:** Same as R4.
- **T7:** Changed `libmavconn_DIR` to `/home/cnovak/catkin_ws/devel_isolated/libmavconn/share/libmavconn/cmake` (same link as T6)
- **R7:** Same as R4.
- **T8:** Changed `libmavconn_DIR` to `/home/cnovak/catkin_ws/devel_isolated` (same link as T6)
- **R8:** Same as R4.
- **T9:** Tried to catkin_make libmavconn with command `catkin_make -DCATKIN_WHITELIST_PACKAGES="libmavconn"`
- **R9:** Invoking cmake failed; Produced error: <br/>
  `Could not find a package configuration file provided by "mavlink" with any of the following names: mavlinkConfig.cmake mavlink-config.cmake`
- **T10:** Tried to catkin_make mavlink with command `catkin_make -DCATKIN_WHITELIST_PACKAGES="mavlink"`
- **R10:** mavlink package is a plain cmake file, according to resulting error. Not a catkin package.
- **T11:** Ran `catkin clean --all`
- **T11:** Same as R10.
- **T12:** `rm -rf` devel_isolated, devel, build_isolated, build folders, ran `catkin_build`. ([reference](https://github.com/mavlink/mavros/issues/454))
- **R12:** Got error `catkin_build: command not found`
- **T13:** Ran `sudo apt-get install python-catkin-tools`.
- **R13:** Same as R13.
- **T14:** Revised `package.xml` to use catkin_make rather than cmake
- **R14:** Got error `  Could not find a package configuration file provided by "mavlink" with any of the following names: mavlinkConfig.cmake, mavlink-config.cmake`
- **T15:** `rm -rf` build, devel, ran `catkin build` ([reference](https://github.com/mavlink/mavros/issues/454))
- **R15:** catkin build worked, but did weird shit with some packages, didn't do anything useful.
- **T16:** Installed mavros through binary installation following instructions from this link ([reference](https://dev.px4.io/en/ros/mavros_installation.html))
- **R16:** Installation completed with no errors, running `roslaunch mavros node.launch` returned error msg `[/opt/ros/indigo/share/mavros/launch/node.launch] requires the 'fcu_url' arg to be set`
- **T17:** Set values of args to same as `px4.launch`.
- **R17:** Some other values errored out (yaml file, specifically)
- **T18:** Ran command `rosrun mavros mavros_node _fcu_url:=/dev/ttyUSB0:921600 _gcs_url:=""` from this link ([reference](https://answers.ros.org/question/220319/ros-run-mavros-with-permission-denied/))
- **R18:** It worked
#### Solution: Determine USB port, pass as argument to `fcu_url`, pass null argument to `gcu_url`

### Error 2:
Tractor induces runaway state after several seconds of teleoperated control
- **T1:** Put tractor on jacks, run system; Steering to limits, velocity to limits, steering to limits while velocity max, velocity to limits while steering max, estop, start again, repeat 1x.
- **R1:** Tractor performed nominally; softswitch for autonomous mode not working, everything else fine.
- **T2:** Tractor off of jacks, perform above tests while tractor running in neutral
- **R2:** Tractor performs nominally when off, actuators do not update when on; requires estop reboot for actuators to work again.
- **T3:** Tested starting tractor and controlling multiple times
- **R3:** Always locked up within a few seconds of starting; if locks up in a turning position, turning actuator attempts to re-home and strips itself.
- **T4:** Power RoboClaw logic battery separately from power with 5V regulator
- **R4:** RoboClaw functions nominally, no issues
#### Solution: Provide RoboClaw with stable, non-fluctuating data line