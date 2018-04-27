# Introduction
The `CMAKELISTS.txt` file is to declare dependencies and build/test rules.
This page will outline use for dependencies, as further usage is better left to the [main documentation](http://wiki.ros.org/catkin/CMakeLists.txt).

# Usage
Near the top of the file there should be a block resembling this:

```cmake
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  ...
)
```

Simply put the dependent packages in that block and run `rosdep install --from-paths ~/catkin_ws/src/gravl` to make sure the dependencies are declared correctly or to install dependencies on a new system.
