# Overview
Kubo's main state controller is designed to take action input to the tractor from the joystick, safety nodes, and behavior nodes, and send the appropriate messages through to the hindbrain. The state controller also handles activating/disactivating the tractor and interacts with the softestop.

# ROS Structure
- Topics
  - Subscribers
    - `/scin_state`: Changes behavior being passed through the state controller (UInt8)
    - `/scin_activated`: Activates/disactivates tractor (Bool)
    - `/scin_behavior`: topic for control messages (TwistLabeled)
  - Publishers
    - `/cmd_vel`: Outputs control message corresponding to current behavior (Twist)

# 1. Writing a Behavior Node
The following instructions detail how to create a behavior that interfaces with the tractor's state controller. First, let's create a basic behavior node (example code adapted from ROS c++ PublisherSubscriber tutorial ([link](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29)):

## 1.1 Code
Create a MyBehavior directory in the gravl/src directory:
```
../catkin_ws/src/gravl/src$ mkdir MyBehavior
```
Create the src/behavior_ex.cpp file within your new directory and paste the following inside it:  
```

```