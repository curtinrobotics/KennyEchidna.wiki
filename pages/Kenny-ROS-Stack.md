## Design Structure/Ideology


## Useful Commands
Control Kenny through a gui `roslaunch kenny_control useGazebo:=True showSteeringPlugin:=True `

## Navigation


## Simulating Tracks
Current solution, two large wheels with 2 casters to balance. Unable to simulate the tracks well, but is good enough for control and teleoperation purposes. 

- [Gazebo Tracked Example](https://github.com/osrf/gazebo/blob/gazebo11/worlds/tracked_vehicle_simple.world)
    - Many links to simulate collision
- [Simulating skid steering for tracked robot](https://answers.gazebosim.org/question/5476/parameters-for-a-skid-steeringsimulated-tracked-robot-use-of-the-fdir1-tag/)

## Hardware Abstraction Layer
CAN Packages
- http://wiki.ros.org/socketcan_interface
- https://github.com/ros-industrial/ros_canopen

## Useful Robot Stacks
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