![Hemisphere GPS](https://gnsssolutions.co.uk/wp-content/uploads/hemisphere-v103.jpg)
## Installation

- Install the ROS nmea_navsat_driver using the following command where `<ROS version>` is the version of ROS that you are using (eg. indigo, kinetic...)

>```sudo apt-get install ros-<ROS version>-nmea-navsat-driver```

## Documentation
- Documentation on ROS nmea_navsat_driver is located on ROS wiki ([link](http://wiki.ros.org/nmea_navsat_driver))
- Hemisphere data parser created by OARS ([link](https://github.com/olin-robotic-sailing/ors-enterprise/blob/8fa8a9a238bd67b550c830ab90daee50e059d1e5/fit_pc_pkg/scripts/sensors/hemisphere_parser.py))
- The specs can be found here: [link](https://hemispheregnss.com/Products/Products/Position-Heading/vector-v103e284a2-and-v113e284a2-gps-compasses-96)
- We assume the measurements are taken from the central 4-sided divot on the top of the unit as high as the separation between black and white.
## BUG
The hemisphere topics /heading and /gps/fix show up with `rostopic list`, but for example `rostopic echo /heading` yields no output. We connected to to the tractor battery because the electronics battery was low on voltage, and restarted the electronics for good measure. The issue persists.
