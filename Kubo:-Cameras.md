## Overview
Kubo has two cameras; one regular PointGrey camera and one FLIR thermal camera. The goal is to use either image processing or machine learning fusion to be able to detect various types of roads and paths using this setup. The FLIR camera only has an analog output, and so needs a Diamond VC500 video capture card which seems to play nicely with linux and ROS.


## Hardware
- **Pointgrey Blackfly Camera**: Color analog camera with ROS-interface capabilities ([reference](https://www.ptgrey.com/support/downloads/10308))
- **FLIR Thermal Camera**: 640x512 pixel thermal camera w/ 19mm lens ([reference](http://www.flircameras.com/flir-vue_640_19mm_lens.htm))
- **Diamond VC500 Video Capture Card**: Device to convert from analog output to USB ([reference](http://www.diamondmm.com/diamond-vc500-one-touch-video-capture-edit-stream.html)) ([documentation](http://www.diamondmm.com/vc500.html))
- **Dual Camera Mount**: Stratasys 3D-Printed fixturing mount for both cameras ([link]())

## Troubleshooting
**_Q: Why is the output a green block with some static?_**

_A: You probably need to change the udev rules. Try the following:_

Use lsusb to find the video capture card.
```
$ lsusb
Bus 001 Device 005: ID 0a5c:5800 Broadcom Corp. BCM5880 Secure Applications Processor
Bus 001 Device 004: ID 0c45:6709 Microdia 
Bus 001 Device 003: ID 8087:0a2a Intel Corp. 
Bus 001 Device 002: ID 8087:8001 Intel Corp. 
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 003 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 002 Device 004: ID 1f4d:0102 G-Tek Electronics Group 
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

The G-Tek Electronics Group is the capture card. Substitute _XXX_ with the Bus number and _YYY_ with the Device number in the following commands (_eg: /dev/bus/usb/002/004_ in this case).

```
$ ls -l /dev/bus/usb/XXX/YYY
crw-rw-r-- 1 root usbusers 189, 143 Jun 28 11:02 /dev/bus/usb/002/016
$ sudo chmod a+w /dev/bus/usb/XXX/YYY
$ sudo chmod o+w /dev/bus/usb/XXX/YYY
$ ls -l /dev/bus/usb/XXX/YYY
crw-rw-rw- 1 root usbusers 189, 143 Jun 28 11:02 /dev/bus/usb/002/016
```