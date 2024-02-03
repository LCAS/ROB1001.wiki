## Download the ROB1001 ROS Scripts
This works the same for both the real robots and the simulated version in Gazebo.

1. Fork the module GitHub repository to your account.

2. Open the terminal and clone your fork of the module repository.
```
git clone https://github.com/<username>/ROB1001.git
```

## Running the ROB1001 ROS scripts
1. Change to the ROS2 workspace src directory.
```
cd ~/ROB1001/rob1001_ros_scripts
```

2. Run the scripts, these only work when the Limo robot or simulation is already running ROS.
```
python3 <python_file_name.py>