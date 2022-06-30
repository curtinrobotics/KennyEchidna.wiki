## Overview

### Structure
One launch file for all base nodes (state publishers, robot description, etc.). Sets up robot description, and base requirements for other launch files. 

Additional launch file for all control nodes, spawns all joint controllers, allows steering, etc.




### Useful Commands - *ROS1*
Initialise Kenny state publisher and robot description: `roslaunch kenny_control setup.launch useGazebo:=False showSteeringPlugin:=False`

Steerable Kenny: `roslaunch kenny_control controller_spawner.launch`

## Control
https://github.com/BorgesJVT/ros2_control_demos/tree/demo_diff_drive_controller
https://github.com/ros-controls/ros2_control_demos

https://roboticsbackend.com/create-a-ros-driver-package-introduction-what-is-a-ros-wrapper-1-4/

## Navigation

### ROS2 Migration
- https://automaticaddison.com/how-to-simulate-a-robot-using-gazebo-and-ros-2/

### Simulating Tracks
Current solution, two large wheels with 2 casters to balance. Unable to simulate the tracks well, but is good enough for control and teleoperation purposes. 

- [Gazebo Tracked Example](https://github.com/osrf/gazebo/blob/gazebo11/worlds/tracked_vehicle_simple.world)
  - Many links to simulate collision
- [Simulating skid steering for tracked robot](https://answers.gazebosim.org/question/5476/parameters-for-a-skid-steeringsimulated-tracked-robot-use-of-the-fdir1-tag/)

## Manipulation

The joints of Kenny's arm are labelled as:
<img src="images/arm-labelled-links.png" width="300">


MoveIt

- [MoveIt Quickstart](http://docs.ros.org/melodic/api/moveit_tutorials/html/doc/quickstart_in_rviz/quickstart_in_rviz_tutorial.html)
- [MoveIt Documentation](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/urdf_srdf/urdf_srdf_tutorial.html)
- [MoveIt Config Assistant](http://docs.ros.org/hydro/api/moveit_setup_assistant/html/doc/tutorial.html) -- for Hydro?


*ROS2* - [MoveGroup Node](https://moveit.picknik.ai/galactic/doc/concepts/move_group.html)

## Hardware Interface

ROS2 Control Package
- http://control.ros.org/
- http://control.ros.org/resources/presentations/2021-10_ROS_World_2021-ros2_control_The_future_of_ros_control.pdf

CAN Packages
- http://wiki.ros.org/socketcan_interface
- https://github.com/ros-industrial/ros_canopen

## Other/Reference Robot Stacks

- Slate Robotics TR1
  - https://www.slaterobotics.com/blog/5abd8a1ed4442a651de5cb5b/how-to-implement-ros_control-on-a-custom-robot
  - https://github.com/SlateRobotics
- Turtlebot 3
  - _bringup: cameras/lidar?
  - _description: meshes, rviz, urdf
  - _example
  - _navigation: 
    - move_base.launch: uses DWAPlannerROS?
    - _navigation.launch: tbot3_remote.launch, move_base.launch, rviz open
  - _slam
  - _teleop
    - _teleop_key.launch: launches teleop node (python script w/out .py extension)
- MecanumBot
  - https://github.com/deborggraever/ros2-mecanum-bot
- RazorBotz (NASA Lunarbotics/Robot Mining Competition Team)
  - https://github.com/Razorbotz/ROS2 -- also using a SparkMax controller (with CAN?)