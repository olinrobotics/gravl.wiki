# Overview
The RTK GPS is a GPS system that can operate independently or in coordination with a base station. If the unit operates independently, it is susceptible to the same error other GPS/GNSS systems have. When the unit operates in coordination with a surveyed base station, it gets significantly more accurate. For more information, see Swift Navigation's informational page. ([link](https://support.swiftnav.com/customer/en/portal/articles/2492803-understanding-gps-gnss-rtk-technology))

## Software setup
The GPS unit has a custom communication protocol. The Swift binary protocol (SBP) library has to be installed before installing the ros driver.

Official documentation is located on the ROS wiki page for swiftnav_ros ([link](http://wiki.ros.org/swiftnav_ros))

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