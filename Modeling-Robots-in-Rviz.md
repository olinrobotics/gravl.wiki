<img src="https://image.freepik.com/free-icon/text-document_318-48568.jpg" width="300">

_(Above image is a topical image of the subject of the wiki, if applicable)_

## Introduction
This page details the process for generating a model for use in Rviz to represent a robot. This is more complicated than simply slapping a Solidworks model onto a coordinate frame, as robots often contain moving parts with their own coordinate frames and transforms, often related to the main model through some sensor feedback. As an example, a roomba has two wheels, each with an encoder. In this case, the model would have a main base and two separate wheels, each updated based on their individual encoder values. The updates of the wheels would then update the base's position with respect to the ground. The following documentation shows how to generate this model, using Solidworks, URDF files, and coordinate transforms.

## Setup/Installation
#### Solidworks URDF Plugin
Read about and download Solidworks URDF Exporter Plugin here ([link](http://wiki.ros.org/sw_urdf_exporter))
## Process
1. __Solidworks Model & URDF File__<br/>
Create the simplest CAD model possible and generate a urdf file following the urdf plugin tutorials. ([link](http://wiki.ros.org/sw_urdf_exporter/Tutorials)) Also helpful to read the ROS tutorials on hand-generating URDF files, but don't do this yourself! ([link](http://wiki.ros.org/urdf/Tutorials/Building%20a%20Visual%20Robot%20Model%20with%20URDF%20from%20Scratch))
2. __

## Troubleshooting
If you have issues relating to your specific topic, document them here.

## Helpful Links
Here is a list of all of the links you read and found helpful.