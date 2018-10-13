## Overview

## Lidar
![Depiction of LIDAR code Variables](https://photos.google.com/search/_tra_/photo/AF1QipMku_I9KFh_oerXjD-NKnz4RFJqCTrVLt1R5IXQ)

## IMU
The IMU safety mechanism is orientation based.
When roll is above a specified amount of degrees (default 10 degrees), a `gravl/ImuSafety` message is published with a danger boolean as True and the roll angle.
Otherwirse, the danger boolean is False published with the current roll angle.
The parameter `maxRoll` specifies the maximum roll angle.
Possibilities for improvement is low-passing the signal to eliminate vibrations when almost in danger.

Running:
`roslaunch gravl safety.launch`.