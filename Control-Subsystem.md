# Control Subsystem Technical User Guide

## Summary and Scope
This subsystem handles trajectory execution for the UR3 robot using Cartesian motion based on received goal poses. It subscribes to a topic with pose arrays, transforms them into a motion-friendly format, and performs execution via MoveIt. This is essential for translating drawing instructions into actual robot arm movements.

## Scope:
* Generate Cartesian trajectory paths
* Send trajectory commands to UR3 / UR3e
* Visually identify A4 canvas location and adjust trajectory accordingly (**WIP**)
* Adaptively adjust velocity based on trajectory complexity (**WIP**)
* Allow optional motion planning to the first pose.

## Architecture
### UR3Control Node
The UR3Control class is defined in ur3_control.cpp. It is a ROS 2 node responsible for:
1. Receiving target pose arrays.
2. Optionally adjusting the poses (lift height, orientation).
3. Executing the poses using MoveIt.

The execution occurs through Cartesian paths for smooth, linear motion between drawing waypoints.
