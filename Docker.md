# Overview
The docker image is a way to build our code on a clean platform, and then run it on the tractor.
This allows you to write your code and test it in an easy manner.

# Usage
- Build the image `docker build -t gravl <your_gravl_project`>.
-Ssave the image in a transportable format: `docker save gravl -o gravl.tar`
- Transfer this file to the tractor e.g, with SCP: `scp gravl.tar kubo@192.168.1.3`
- From the NUC, run `docker load -i <that file location>`.
- From the NUC, run `docker run --privileged -it --rm gravl`
- Test your code in the presented console.