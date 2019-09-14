# Overview
The RTK GPS is a GPS system that can operate independently or in coordination with a base station. If the unit operates independently, it is susceptible to the same error other GPS/GNSS systems have. When the unit operates in coordination with a surveyed base station, it gets significantly more accurate. For more information, see Swift Navigation's informational page. ([link](https://support.swiftnav.com/customer/en/portal/articles/2492803-understanding-gps-gnss-rtk-technology))

## Software setup
The GPS unit has a custom communication protocol. The Swift binary protocol (SBP) library has to be installed before installing the ros driver.

Official documentation is located on the ROS wiki page for swiftnav_ros ([link](http://wiki.ros.org/swiftnav_ros))

Instructions based on [this page](https://github.com/ethz-asl/ethz_piksi_ros/tree/master/piksi_multi_rtk_ros#installation-and-configuration)

0. If you still have the deprecated `swiftnav_ros` package installed, make sure to delete it first
1. Navigate to catkin workspace source directory (e.g. `cd ~/catkin_ws/src`)
2. `git clone https://github.com/ethz-asl/ethz_piksi_ros.git`
3. cd ethz_piksi_ros/piksi_multi_rtk_ros
4. source install/install_piksi_multi.sh
5. Build the package and source the workspace (e.g. cd ~/catkin_ws/ && catkin_make && source devel/setup.bash)

## Setup - Base Station
TODO: Add photos here
Make sure the GPS units are outdoors

1. Plug in the GPS to power
2. Screw in the antenna
3. Plug in the USB cable to the base station laptop
4. Run `roslaunch piksi_multi_rtk_ros piksi_multi_base_station.launch`
5. If you run `rostopic echo /piksi_multi_base_station/enu_pose_best_fix` in another terminal, you should see the position of the base station print at a regular frequency.

Troubleshooting notes:
If you get a serial port error, try modifying the default serial port setting in `ethz_piksi_ros/piksi_multi_rtk_ros/cfg/piksi_multi_driver_settings.yaml`
(e.g. change serial_port: '/dev/ttyUSB0' to serial_port: '/dev/ttyACM0’)

# Deprecated Instructions
### Swiftnav SBP library
```
cd Downloads/
git clone https://github.com/swift-nav/libsbp
cd libsbp/c/
mkdir build
cd build/
cmake ../
make
sudo make install
```

### Swiftnav ROS driver
```
cd catkin_ws/src
git clone https://github.com/swift-nav/swiftnav_ros
cd ..
catkin_make
```

## Hardware setup
The GPS units and radios can be reconfigured. Below is some useful configuration documentation

### Radio setup
The setup process for the radios is [here](https://support.swiftnav.com/customer/en/portal/articles/2739642)
The base station radio Network ID is 849 (the last 3 digits on the base station radio module)

### Piksi Multi Setup
To setup the system for a base station and a rover, see Swift Navigation's documentation.([link](https://support.swiftnav.com/customer/en/portal/articles/2771177))

### Piksi Multi Setup for Ardupilot
The setup for using the Piksi Multi with drones is [here](https://support.swiftnav.com/customer/en/portal/articles/2803651-piksi-multi-ardupilot-integration-guide)

## Running the GPS
### Without Base Station
- Power up the tractor
- Plug the GPS USB connector into your computer
- Run `roscore`
- In a separate terminal, run `roslaunch swiftnav_ros swiftnav_ros.launch`
- In a separate terminal, run `rostopic echo /diagnostics`
- Drive the tractor around outside until you get a satellite fix and the GPS starts publishing data
### With Base Station
- Follow Swift Navigation instructions for base station placement ([link](https://support.swiftnav.com/customer/en/portal/articles/2770372))
- See Piksi Multi Setup above