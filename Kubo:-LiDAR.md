
## Links
- Specification Documentation ([link](https://www.hokuyo-aut.jp/dl/UXM-30LX-EW_Specification.pdf))

## Setup

1 Install the ROS urg-node using the following command where `<ROS version>` is the version of ROS that you are using (eg. indigo, kinetic...): <br/>
`sudo apt-get install ros-<ROS version>-urg-node` <br/>
Urg-node documentation is located on the ROS wiki ([link](http://wiki.ros.org/urg_node))

2 Add a wired connection to your computer, name it something related, and change the settings so that they match the image below: <br/>
![Lidar Network Image](https://github.com/olinrobotics/tractor/blob/master/images/171004_LidarDocImage_1.png)

3. Plug in Lidar Ethernet cable and connect using connection created in Step 2.

4. Open a new Terminal and run `roscore`, then in a new Terminal, connect to the Lidar by running `rosrun urg_node urg_node _ip_address:="192.168.1.10"` Alternately, run `roslaunch tractor lidar.launch`

The IP address of the Lidar should be 192.168.1.10


## Mount 
The CAD for the LIDAR mount is [here](https://cad.onshape.com/documents/c21e463bdceaf36611a657c6/w/5c7fc8288f20847ad44e317c/e/bbedc8a5e35e7df9a6678cf8)

## Documentation
Quick Data Sheet (mostly physical specifications) ([link](http://www.pishrobot.com/files/products/datasheets/hokuyo_uxm-30lx-e.pdf))


Some sort of C Library ([link](https://gbiggs.github.io/rtchokuyoaist/))


More Official Documentation ([link](https://sourceforge.net/p/urgnetwork/wiki/top_en/))


Old Olin Documentation: ([link](http://olinrobotics.wikidot.com/hokuyo-uxm-30lx-e-lidar)) ([link](http://olinrobotics.wdfiles.com/local--files/igvc/IGVC_2011_report.pdf))