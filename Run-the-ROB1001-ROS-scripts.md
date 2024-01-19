## Installing the ROB1001 ROS Scripts
This works the same for both the real robots and the simulation.

1. Fork the module GitHub repository to your account.

2. Change to the ROS2 workspace src directory.
```
cd ros2_ws/src
```

3. Clone your fork of the module repository.
```
git clone https://github.com/<username>/ROB1001.git
```

4. Change to the ROS2 workspace directory
```
cd ~/ros2_ws
```

5. Run colcon build this builds the package.
```
colcon build --symlink-install --packages-select rob1001_ros_scripts
```

6. Change to the ROS2 workspace directory
```
cd ~/ros2_ws
```

7. Source the ROS2 workspace **you may need to do this every time you open a new terminal**.
```
source ros2_ws/install/setup.bash
```

8. Check that the package was installed, this lists all the installed packages scroll up to see if rob1001_ros_scripts is in the list.
```
ros2 pkg list
```

## Runing the ROB1001 ROS scripts
