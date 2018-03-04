## Overview
All measurements defined in meters or radians. Positions are (x, y, z). Headings are (pitch, roll, yaw) <br/>
**Sources of Measurement Error:**
- Measurements were taken using plumb bob and tape measure, probably generating inaccuracies
- Measurement points for sensors are assumed, not validated, because this information is difficult to find in documentation
- Y positions of all sensors assumed to be 0 - perfectly centered
- Z positions change based on tire inflation
## Links
- Kubo localization.launch file ([link](https://github.com/olinrobotics/gravl/blob/master/launch/localization.launch))
- REP (ROS Enhancement Proposal) 105 ([link](http://www.ros.org/reps/rep-0105.html))
- ROS TF Documentation ([link](http://wiki.ros.org/tf))
- ROS TF Codebase Overview ([link](http://wiki.ros.org/tf/Overview))

## TF Mapping
The point at which Kubo's base_link frame is defined is a point on the ground centered across and along the rear wheel axle. All subsequent transforms are defined off of this point. The launch file containing Kubo's full set of tf frames is `localization.launch`. ([link](https://github.com/olinrobotics/gravl/blob/master/launch/localization.launch))

## Sensor origin points
- **Hemisphere GPS:**
  - Hemisphere data is assumed by us to be beneath the 4-sided divot on the unit and on the level where the black plastic joins with the white plastic.
  - (1.94, 0, 1.49)
- **Hokuyo Lidar:**
  - Sensor origin assumed to be located at back of viewing glass, halfway up the panel.
  - Position: (2.02, 0, 1.19)
  - Heading: (-.157, 0, 0)
- **PointGrey Camera**
  - The sensor center is assumed to be the center of the lens cap.
  - (2.08, 0, 1.04)
- **RTK GPS**
  - The origin is assumed to be above the center of the base of the antenna on the level of the grey dividing line.
  - (.03, 0, 2.21)
- **Phidget IMU:**
  - The origin is assumed to be centered on top of the case.
  - Position: (,,)
  - Heading: (,,)