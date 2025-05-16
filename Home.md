# Welcome to the Robo-Da-Vinci wiki!

<details open>

<summary>Introduction</summary>

## Project Background
> "Have you ever been minding your own business as you go about your daily life before suddenly BAM, someone has robbed you blind in broad daylight. Fortunately, it was caught on cameras with a clear view of the perpetrators face, however you are an art student, and the image is oh so boring, it is almost worse than the robbing. We are here to help! We can create artistic interpretations of any portrait automatically with our state-of-the-art UR3. It can even assign a bounty to your assailant (“Wanted, dead or alive ”)!"

> *Disclaimer we do not condone violence of any kind

## Wiki Format
This wiki is intended mainly for technical users of the Robo-Da-Vinci project. The home page contains some general information and how to get started. The remaining pages contain technical descriptions of how each subsystem functions and how to effectively interact with the code.

![Wanted Poster](https://github.com/foolofato0k/Robo-Studio2/blob/main/src/img_processor/test_images/poster.png)

## Project Scope
* **Image Processing** to obtain splines from an image obtained from webcam / camera  
* **Path Planning** Algorithm that calculates the optimal paths to draw given splines. 
* **Control** and Localisation program that will identify the page, stay within its boundary and control UR3 to complete the given trajectory. 
* Simulation in Gazebo of the UR3 running through the localisation and path planning of the project.
* **End Effector** Design that is an optimal attachment for pen and camera. 
* **GUI** with a clear interface for users that implements the camera input and supports image customisation. 

</details>

<details open>

<summary>Requirements</summary>

## Requirements
### Software Requirements:
* [Ubuntu 22.04 Jammy Jellyfish](https://ubuntu.com/download/desktop)
* [ROS2 humble](https://docs.ros.org/en/humble/Installation.html)
* [Universal_Robots_ROS2_Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/humble)
* [Gazebo Fortress](https://gazebosim.org/docs/fortress/install_ubuntu/)
* [Universal_Robots_ROS2_Gazebo_Simulation](https://github.com/UniversalRobots/Universal_Robots_ROS2_Gazebo_Simulation)
* [OpenCV-Python](https://docs.opencv.org/4.x/d2/de6/tutorial_py_setup_in_ubuntu.html)
* [PyPotrace](https://docs.opencv.org/4.x/d2/de6/tutorial_py_setup_in_ubuntu.html) - python API for the [Potrace Library](https://ubuntu.pkgs.org/22.04/ubuntu-universe-arm64/potrace_1.16-2_arm64.deb.html)
* [LKH-3 Installation](https://github.com/foolofato0k/Robo-Studio2/wiki/LKH%E2%80%903-Installation)



### Hardware Requirements
* UR3 / UR3e
* Webcam
* Custom Pen Gripper

### Dependencies
To install other dependencies:

Navigate to the root of the git repository:

`pip install -r src/requirements.txt`

</details>

<details open>

<summary>Getting Started</summary>

## Getting Started
### Initial Setup
Create a ROS2 workspace ([Creating a ROS2 workspace tutorial](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html)) or use an existing one.

Copy this git to the src folder of your ROS2 workspace:

`git clone https://github.com/foolofato0k/Robo-Studio2.git`

In the root of your workspace run

`colcon build --symlink-install`

Ensure you souce your workspace

`source install/setup.bash`

You are now ready to run the project

### Running the Project
To run test nodes code in SIMULTATION, run in separate terminals:
This demonstrates the ur3_control_node subscribing to geometry::PoseArray
and then completing the cartesian movements of the array.

`ros2 launch ur_simulation_gazebo ur_sim_moveit.launch.py`

`ros2 run control ur3_control_node`

`ros2 run py_planning test_publish_node`

To run ACTUAL UR3e robot, run in separate terminals:
`ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3 robot_ip:=192.168.0.194 launch_rviz:=true`

`ros2 launch ur_moveit_config ur_moveit.launch.py ur_type:=ur3e launch_rviz:=true`

`ros2 run control ur3_control_node`

`ros2 run robo_da_vinci processing_node`


***
## Launch File

If you'd like to launch a full drawing simulation - including the GUI interface, image processing, path planning and UR3e simulation use:                   
`ros2 launch robo_da_vinci run_all.launch.py`

**This launch file automatically starts:**
* Gazebo simulation + MoveIt
* processing_node (for image-based path planning)
* gui_node (for user photo capture and confirmation)

</details>

<details open>

<summary>Troubleshooting</summary>

***
## Troubleshooting Common Issues
### Failing to connect to UR3e
1. Check UR3e IP address is correct in the following command:

`ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3 robot_ip:=192.168.0.194 launch_rviz:=true`

2. Check the UR3e is searching for the correct device ip:

`ip a` OR `ifconfig` 

3. Network may be causing issues
* Disable wifi

OR

* Open ~/.bashrc in your preferred code editor and add the following line at the bottom of the file: 
`export ROS_LOCALHOST_ONLY=1`

### OTHER ISSUES THAT YOU CAN THINK OF

</details>

<details open>

<summary>Subsystems</summary>

***
## Subsystems
Use these links to navigate directly to each subsystem’s documentation page.

* [Image Processor](https://github.com/foolofato0k/Robo-Studio2/wiki/Image-Processor)
* [Path Planning](https://github.com/foolofato0k/Robo-Studio2/wiki/Path-Planning)
* [Control](https://github.com/foolofato0k/Robo-Studio2/wiki/Control-Subsystem)
* [GUI](https://github.com/foolofato0k/Robo-Studio2/wiki/GUI-Subsystem)
* [End-Effector](https://github.com/foolofato0k/Robo-Studio2/wiki/End%E2%80%90Effector-Design)

</details>
