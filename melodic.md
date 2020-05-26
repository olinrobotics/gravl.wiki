Make bootable drive with 18

Follow setup instructions for melodic

Add source to bashrc
```
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### Catkin tools: 
Based on instructions [here](https://catkin-tools.readthedocs.io/en/latest/installing.html)
1. Get ROS repositories with `.deb` for `catkin_tools`
```
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
```
2. Install
```
$ sudo apt-get update
$ sudo apt-get install python-catkin-tools
```

### Workspace
catkin build


## TODO
+ Add state controller to gravl build
+ make dockerfile for state_controller