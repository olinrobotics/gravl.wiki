## Overview
Kubo currently has two lidar units, both manufactured by Hokuyo. The Hokuyo UXM 30LX-E is a larger 190 degree sweep lidar pointing forward with mounting-adjustable angle. The Hokuyo UST-10LX is a smaller 270 degree sweep lidar pointing downward for measuring ground height.

## UXM 30LX-E
<img src="https://cdn.shopify.com/s/files/1/1222/4922/products/uxm30_photo_1024x1024.png?v=1459902206" width="200">

## UST-10LX
<img src="https://www.robotshop.com/media/files/images2/hokuyo-ust-10lx-scanning-laser-rangefinder-large.jpg" width="200">

## Links

### UXM 30LX-E
- Specification Documentation ([link](https://www.hokuyo-aut.jp/dl/UXM-30LX-EW_Specification.pdf))
- Quick Data Sheet (mostly physical specifications) ([link](http://www.pishrobot.com/files/products/datasheets/hokuyo_uxm-30lx-e.pdf))
- Some sort of C Library ([link](https://gbiggs.github.io/rtchokuyoaist/))
- More Official Documentation ([link](https://sourceforge.net/p/urgnetwork/wiki/top_en/))
- Old Olin Documentation: ([link](http://olinrobotics.wikidot.com/hokuyo-uxm-30lx-e-lidar)) ([link](http://olinrobotics.wdfiles.com/local--files/igvc/IGVC_2011_report.pdf))

### UST-10LX
- Specification Documentation ([link](https://acroname.com/sites/default/files/assets/ust-10lx_specification.pdf))
- RobotShop Product Page ([link](https://www.robotshop.com/en/hokuyo-ust-10lx-scanning-laser-rangefinder.html))

## Configuration
### UST-10LX
- **WIRING:** RJ45 Ethernet cable for data - 12V(cln) w/ 2A fuse - GND
- Due to periodic package dropping and reading good values on hokuyo_node ROS wiki ([link](http://wiki.ros.org/hokuyo_node)), reset `skip` parameter using `rosrun rqt_reconfigure rqt_reconfigure` ([link](http://wiki.ros.org/rqt_reconfigure)) from 0 to 1. Resulting config .yaml file in gravl/cfg folder.
### UXM 30LX-E
- **WIRING:** RJ45 Ethernet cable for data - 12V(cln) w/ 3A fuse - GND
## Setup

### UXM 30LX-E
1 Install the ROS urg-node using the following command where `<ROS version>` is the version of ROS that you are using (eg. indigo, kinetic...): <br/>
`sudo apt-get install ros-<ROS version>-urg-node` <br/>
Urg-node documentation is located on the ROS wiki ([link](http://wiki.ros.org/urg_node))

2 Add a wired connection to your computer, name it something related, and change the settings so that they match the image below: <br/>
![Lidar Network Image](https://github.com/olinrobotics/tractor/blob/master/images/FrontLidarConfig.png)
  - The address has to have the same 3rd number as the Lidar's address, but a different 4th number

3. Plug in Lidar Ethernet cable and connect using connection created in Step 2.

4. Open a new Terminal and run `roscore`, then in a new Terminal, connect to the Lidar by running `rosrun urg_node urg_node _ip_address:="192.168.1.10"` Alternately, run `roslaunch tractor lidar.launch`

The IP address of the Lidar should be 192.168.1.10

### UST 10-LX
1 Install the ROS urg-node using the following command where `<ROS version>` is the version of ROS that you are using (eg. indigo, kinetic...): <br/>
`sudo apt-get install ros-<ROS version>-urg-node` <br/>
Urg-node documentation is located on the ROS wiki ([link](http://wiki.ros.org/urg_node))

2 Add a wired connection to your computer, name it something related, and change the settings so that they match the image below: <br/>
![Lidar Network Image](https://github.com/olinrobotics/tractor/blob/master/images/DownLidarConfig.png)
  - The address has to have the same 3rd number as the Lidar's address, but a different 4th number

3. Plug in Lidar Ethernet cable and connect using connection created in Step 2.

4. Open a new Terminal and run `roscore`, then in a new Terminal, connect to the LiDAR by running `rosrun urg_node urg_node _ip_address:="192.168.0.4"`

 The IP address of the Lidar should be 192.168.0.4

## Mount 
### UXM 30LX-E
Onshape CAD for mount ([link](https://cad.onshape.com/documents/c21e463bdceaf36611a657c6/w/5c7fc8288f20847ad44e317c/e/bbedc8a5e35e7df9a6678cf8))

### UST 10-LX
- GrabCAD CAD for LiDAR unit ([link](https://grabcad.com/library/hokuyo-ust-10lx-lidar-1))
- Solidworks CAD for mount located in GRAVL GrabCAD
- Hardware
  - 2x 1/4 x 28 in Phillips-head bolts
  - 2x Appropriate nuts
  - 2x 12mm M3 Screws
### Lidar Data
- Based upon 1 data set, the ground seems to have an incline. It could be a problem with the LIDAR or code, or the ground could have been slanted.