# Swiftnav GPS

## Software setup
The GPS unit has a custom communication protocol. The Swift binary protocol (SBP) library has to be installed before installing the ros driver.

Official documentation is [here](http://wiki.ros.org/swiftnav_ros)

### Swiftnav SBP library
Run `rosrun nmea_navsat_driver nmea_serial_driver _port:=/dev/ttyUSB0 _baud:=19200`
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
The setup for the base station and the rover is [here](https://support.swiftnav.com/customer/en/portal/articles/2771177)

### Piksi Multi Setup for Ardupilot
The setup for using the Piksi Multi with drones is [here](https://support.swiftnav.com/customer/en/portal/articles/2803651-piksi-multi-ardupilot-integration-guide)