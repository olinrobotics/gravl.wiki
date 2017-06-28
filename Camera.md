```lsusb
ls -l /dev/bus/usb/XXX/YYY
crw-rw-r-- 1 root usbusers 189, 143 Jun 28 11:02 /dev/bus/usb/002/016
sudo chmod a+w /dev/bus/usb/XXX/YYY
sudo chmod o+w /dev/bus/usb/XXX/YYY
ls -l /dev/bus/usb/XXX/YYY
crw-rw-rw- 1 root usbusers 189, 143 Jun 28 11:02 /dev/bus/usb/002/016```