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