# ROS 2

This is a temporary page for saving notes related to ROS 2. Since python 2 is no longer officially supported, we hope to move our repositories to ROS 2 in the coming future

# Installing Ubuntu 20.04
The newest release of [ROS 2](https://index.ros.org/doc/ros2/Releases/Release-Foxy-Fitzroy/), is primarily supported on Ubuntu 20.04 (Focal), so this is the version we're also going to support. The instructions at [this link](https://www.google.com/amp/s/www.linuxtechi.com/dual-boot-ubuntu-20-04-lts-along-with-windows-10/amp/)) have been tested and everything seems to work fine (Note: my setup has Windows 10, Ubuntu 16, and Ubuntu 20 all playing nicely together). The instructions work pretty well, but here some additional notes:
+ Instead of the sizes listed, I used:
    + `/boot`    –     2048MB (Other sources seem to say this can be smaller, but I left it this way just to be safe)
    + `/`        –     50000MB (This is the amount of free space I had left after making the other two partitions)
    + `Swap`     –     12000MB (Based on this table [here](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/installation_guide/sect-disk-partitioning-setup-x86#sect-recommended-partitioning-scheme-x86) I'd like to be able to hibernate, and my laptop has 8GB of RAM. Per the table, I allocated 1.5 times the amount of RAM)
 
# Installing ROS
In theory, installing ROS 2 via Debian Packages should work ([reference](https://index.ros.org/doc/ros2/Installation/Foxy/Linux-Install-Debians/)), but each time I tried this or the prior versions it didn't work. I'm using the instructions [here](https://index.ros.org/doc/ros2/Installation/Foxy/Linux-Development-Setup/) instead.
