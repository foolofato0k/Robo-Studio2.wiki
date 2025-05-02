# Welcome to the Robo-Da-Vinci wiki!

## Project Background
Have you ever been minding your own business as you go about your daily life before suddenly BAM, someone has robbed you blind in broad daylight. Fortunately, it was caught on cameras with a clear view of the perpetrators face, however you are an art student, and the image is oh so boring, it is almost worse than the robbing. We are here to help! We can create artistic interpretations of any portrait automatically with our state-of-the-art UR3. It can even assign a bounty to your assailant (“Wanted, dead or alive $8”)!


## Requirements
### Software Requirements:
* [Ubuntu 22.04](https://ubuntu.com/download/desktop)
* [ROS2 humble](https://docs.ros.org/en/humble/Installation.html)
* [Universal_Robots_ROS2_Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/humble)
* [Gazebo Fortress](https://gazebosim.org/docs/fortress/install_ubuntu/)
* [Universal_Robots_ROS2_Gazebo_Simulation](https://github.com/UniversalRobots/Universal_Robots_ROS2_Gazebo_Simulation)

### Hardware Requirements
* UR3 / UR3e
* Webcam

## Running a Demo
### Simulation
To run test nodes code in SIMULTATION, run in seperate terminals:
This demonstrates the ur3_control_node subscribing to geometry::PoseArray
and then completing the cartesian movements of the array.

`ros2 launch ur_simulation_gazebo ur_sim_moveit.launch.py`

`ros2 run control ur3_control_node`

`ros2 run py_planning test_publish_node`