## Overview

## Lidar
The node detects significant obstacles within sensing range (default set to 5 m) and within the tractors projected path. If the tractor is turning at the moment, the tractor has two modes to handle this. One method is to act as if it will go straight immediately afterward, resulting in straight lines as seen below. The other method is to act as if the wheels will keep their current angle, resulting in a curved path is seen below. If a significant obstacle is detected, the node will publish True to the e-stop once. At the time where there are no longer obstacles, the tractor will publish one False to the e-stop.

### How to operate

#### Basic

`roslaunch gravl lidarvis.launch`

#### Additional parameters

add any of these to the above to change them:

` vis:=True`    - launches RVIZ showing the data

` senseRange:=#` - substitute # with a number in meters to change the range at which the tractor senses

` mode:=#` - substitute # with either "circle" or "line" to change the modes described above

### Depection of the Variables for Lidar Code
![Depiction of LIDAR code Variables](https://lh3.googleusercontent.com/Stm5ewIMXuFDisPHwmHhgF51tB7MjaC_VXAG-WFwGof5MfcA75PTj6IpCyE0_j1hIFbDtzewT0jKhnMmDoZ2AZu8TdqRNUkwmTQAqEvYmEAxZDHMOc_bgFWZD1Mg1CWdYBzZ6zQ-GpsIy-_YaJulsATJa_fr56R0HvpyD1p4QCMhDOXIE1x54fZnvBPn4N990ySfucs-7Iyny6GnLQc_fJ4wDReD0JPK83yCz1SW9VxwOnYv0bRfAVm_OgjkS6ImDZMhTuCMJdDXnjUbRGKoj8PrnButXiBXHRxrpFtCwqs35Pjn8GKXDlqSCcTeGFGVvhPOljorlEvv0ciYrj3DwGsYl_90bQ6-obJTrvPDcfKRQ9O5YHgeLD4WYPOAi_qzPUhD30y422QV_EiJdLGNFRsV457ChlQpeEa5ce7eXQZH-Xrk736vvfaA5aXJrqpOqvQxVExOEQ6ZlyEQAH1U8fsWRA6jGltLdNoBYKXO2C-w40kTmjJd1L8eoFCyP-RPRY-duKBl76tsEGVf8G1BaGN3haz_rGDd-oUcErTFY3ekPan4waOkI6vChcWAlTTpVzNSEuRDFxNpnSLBTYm99H6LcsX6pr3PTHyspfBTVC2nVpujXPNgU85Y9FsFfsc=w672-h896-no)

## IMU
The IMU safety mechanism is orientation based.
When roll is above a specified amount of degrees (default 10 degrees), a `gravl/ImuSafety` message is published with a danger boolean as True and the roll angle.
Otherwirse, the danger boolean is False published with the current roll angle.
The parameter `maxRoll` specifies the maximum roll angle.
Possibilities for improvement is low-passing the signal to eliminate vibrations when almost in danger.

Running:
`roslaunch gravl safety.launch`.