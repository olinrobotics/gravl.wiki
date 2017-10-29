### Installation

1. Go [here](https://www.ptgrey.com/support/downloads) to create an account and download the FlyCapture SDK for your OS

2. Install the ROS pointgrey_camera_driver using the following command where `<ROS version>` is the version of ROS that you are using (eg. indigo, kinetic...)
```
sudo apt-get install ros-<ROS version>-pointgrey-camera-driver
```
3. You can run this command to list the connected cameras
```
rosrun pointgrey_camera_driver list_cameras
```
4. You can run this command launch the driver
```
roslaunch pointgrey_camera_driver camera.launch
```

- The official documentation is [here](http://wiki.ros.org/pointgrey_camera_driver#Usage)

### Mount
The CAD for the camera mount is [here](https://cad.onshape.com/documents/1ea0df5da3a2caa6c4a83b51/w/2f6814a1da3bb7b362a1108d/e/4a40f00c464d7fee068a540e)

### Making Bags
Things to remember when collecting data:
- Focus the camera
- run test_pointgrey.py while recording to check on what is being picked up real time.