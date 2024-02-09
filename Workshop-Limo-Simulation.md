# Setup
Follow the instructions to set up the Limo robot simulation here [Limo-Robot-Simulation-Introduction](https://github.com/LCAS/ROB1001/wiki/Limo-Robot-Simulation-Introduction).

# Part 1

Use the scripts in the [ROB1001 repository](https://github.com/LCAS/ROB1001/tree/main/rob1001_ros_scripts) they subscribe to different topics and some publish movement messages to the robot, run the scripts and see what they do and try to understand how they work.

Instructions on how to run the Python scripts are here 
[Run-the-ROB1001-ROS-scripts](https://github.com/LCAS/ROB1001/wiki/Run-the-ROB1001-ROS-scripts)

# Part 2

1. Use the two scripts [move_square.py](https://github.com/LCAS/ROB1001/blob/main/rob1001_ros_scripts/move_square.py) and [displacement.py](https://github.com/LCAS/ROB1001/blob/main/rob1001_ros_scripts/displacement.py) as an example and create a new python script which subscribes to the odometry topic and publishes movement commands (cmd_vel) to move the robot in a specific shape and size (e.g a square 2x2m or circle 2m radius).

2. Use the two scripts [move_square.py](https://github.com/LCAS/ROB1001/blob/main/rob1001_ros_scripts/move_square.py) and [lidar_distance.py](https://github.com/LCAS/ROB1001/blob/main/rob1001_ros_scripts/lidar_distance.py) as an example to create a python script that subscribes to either (or both) the lidar scan or depth camera to move the robot forward in a straight line but avoids obstacles (e.g. by stopping, or waiting until the obstacle has moved, or moving around the obstacle).

**Make sure you commit any changes you make and push them to GitHub so you don't lose any work.**