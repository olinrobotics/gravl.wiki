## Install Ubuntu
**If you have an Ubuntu stick, skip these instructions.**
How to make an Ubuntu stick:
+ Install Ubuntu disk image from this website ([link](https://www.ubuntu.com/download/desktop))
+ Download rufus from this website ([link](https://rufus.ie/en_IE.html))

http://wiki.ros.org/catkin/Tutorials/create_a_workspace

## Install ROS Kinetic
These instructions are based on the ones at this link. If issues arise, see this link for details: http://wiki.ros.org/kinetic/Installation/Ubuntu

```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt-get update
sudo apt-get install ros-kinetic-desktop-full
sudo rosdep init
rosdep update
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential
```

## http://wiki.ros.org/catkin/Tutorials/create_a_workspace

## Set up this Repo
```
cd catkin_ws/src/
git clone git@github.com:olinrobotics/gravl.git
cd ..
catkin_make
```

## Arduino Setup
Follow [[this tutorial|Arduino setup]]

## ROS Packages
- [[Point Grey Camera setup|Point-Grey-Camera#installation]]
- [[Swiftnav RTK GPS setup|Swift-Navigation-RTK-GPS#software-setup]]