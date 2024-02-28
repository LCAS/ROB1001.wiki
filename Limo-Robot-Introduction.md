The goal of this tutorial is to make you familiar with the LIMO robot platform which will be used in future in-class activities. This includes the robot's components and functionality, tools for remote operation, software development and simulation. We are going to use Visual Studio Code (VSC) which will serve as a development platform but also enable remote interaction with the robot. It is a fairly intuitive development environment but you might want to refer to some [docs](https://code.visualstudio.com/docs) if some of the concepts are not very clear.

# 1. Get to know your LIMO
- Check the [manufacturer's webpage](https://global.agilex.ai/education/4) and read Sections 1.1-1.6 of the [manual](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md) whilst inspecting the real robot and its components. 
- [Limo Robot Quick Start Guide](https://lncn.ac/LIMOQSG)
- [Limo Robot Risk Assessment](https://lncn.ac/LIMORA)
- If you have a mobile phone, you can try out the remote controller phone app by following the instructions in [Section 1.8](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md#18-instructions-on-operation) of the manual.
- The iPhone app is available from the [App Store](https://apps.apple.com/gb/app/agilex/id1602170455). Unfortunately, the Android app is not available on the Play Store you can side-load it from [PGYER](https://www.pgyer.com/lbDi) but it is currently unavailable.
- Try it out and joystick the robot around in different configurations (differential and Ackerman drives). Switch back to the differential drive at the end (orange lights).

# 2. Setup Limo Robot
## Get your robot and check it out
- Take the box and scan the QR code on it (or go to the page [Log Limo Use](https://lncn.ac/limouse)). Fill out the online form to check out the robot for your use. Remember to use the same form to check it back in when you are done!
- This logs the robot's use so we can log any faults and know when the batteries need charging or replacing.

- **Always keep the robot on the floor to avoid it accidentally driving off a table!**

## Battery
- Ensure you insert the battery correctly (so that the ribbon is underneath it).
  
## Power up
- Press and hold the power button for about 5 seconds (until it beeps) to turn the robot on.

## Power down
- Press and hold the power button for about 5 seconds (until it beeps) to turn the robot off again.

## IP address
The robot is connected wirelessly to the lab network (if it is not please ask a member of staff for details). To establish a connection with your LIMO, we need to find out its IP address. Open the terminal and type `ip a` using the robot's touchscreen keyboard (see next paragraph on how to switch it on). Note the `inet` address associated with the `wlan0` device. Write this IP address down. You will need to repeat that procedure at the start of each session. It should be something like `10.82.0.XXX`, where `XXX` is a number between 2 and 254. The IP address should stay always the same as long as you are using the same robot.

To enable the robot's touchscreen keyboard, first check if there is a small four-square icon on the desktop's top bar and if yes, select `Show Onboard`.

# 3. Remotely Connect your Lab PC or Laptop to the robot using Zenoh
This section explains how to connect to the robot remotely, being able to develop and run code from the Lab PC.

1. In the Lab PC, log in to docker, `docker login lcas.lincoln.ac.uk`, username `lcas` and password `lincoln`.
2. If you have not already forked the ROB1001 repository make a fork, and make sure your fork is up to date with the main LCAS/ROB1001 repository.
3. Clone your fork to the lab PC or your laptop `git clone https://github.com/<user name>/ROB1001.git`, if you are using Ubuntu on the lab machine clone it to the **Desktop** or **Documents** folder.
4. Open VS Code and open the ROB1001 folder.
5. In the bottom right corner a box should appear click on "Reopen in Container", this starts the container and VS Code connects to it.
6. Start the Zenoh ROS bridge `zenoh-bridge-ros2dds -e tcp/10.82.0.XXX:8888` (you need to add your robot's IP here!) and keep it running, don't close this terminal window.
7. Open another terminal tab and run `ros2 topic list -v` and you should see all the robot topics. Check which topic names are different to the simulation and which are the same.
8. To disconnect from the robot's ROS system, simply stop the `zenoh-bridge-ros2dds` process by pressing `[Ctrl-c]` in the terminal where it is running.

## Access the embedded lite Desktop 
This subsection is required only for visualization purposes (e.g. to use rviz2)

1. Click on the "Port" in VSCode, find the "novnc" port, right click on it to open the menu, and then choose either "Open in Browser" to open it outside of VSCode or "Preview in Editor" to have it open within VSCode.

   <img width="735" alt="image" src="https://github.com/LCAS/ros2-teaching-ws/assets/1153084/2b0bdfa9-07ea-4238-a0b9-dd2dc8f4c111">

2. (recommended) Set the desktop scaling by clicking on the settings cog and choose scaling mode "Remote Resizing" if it's not set.

   <img width="292" alt="image" src="https://github.com/LCAS/ros2-teaching-ws/assets/1153084/2d9bc88e-7319-4723-968a-0aa08db026ef">

3. click on "Connect" and enter the password `vscode` when prompted.

   <img width="455" alt="image" src="https://github.com/LCAS/ros2-teaching-ws/assets/1153084/ddc224eb-5980-4d9a-994e-b05aa1e9fc1d">

The remote desktop will just be a black empty window, use the terminal in VS Code to run ROS2 commands and start applications such as RViz as detailed in the next section.

# 4. Remotely Connect your Lab PC or Laptop to the robot using SSH or VNC
This section explains how to connect to the robot remotely, but unlike section 3, here you are developing and running code from the robot PC.

## Remote connection using VNC
Open the VSC on the lab PC and head to the VNC tab (install `vnc-extension` in the Extensions tab if required). Add _limo_IP_ as a server address and connect. You should now see the robot's desktop on your PC monitor and be able to interact with the robot remotely by typing and using the mouse on your PC!

## Remote connection using SSH
Connect to the robot using SSH. In VSC, first, connect to the robot by SSH (install `Remote - SSH` in the Extensions tab if required):
1. Show All Commands (`Ctrl` + `Shift` + `P`) and then start typing `Remote-SSH: Connect to Host…`.  
2. `Add New SSH Host..` `ssh agilex@limo_IP` and `Select SSH configuration file to update:` select `.ssh/config`.
3. Press `Connect` in the `Host added!` window.
4. Specify remote platform: `Linux` and enter password: `agx`.

You should be now remotely connected to the robot.

## Build and run the ROS2 container in the Robot PC
The ROS2 functionality for the LIMO robots is wrapped up into a docker container which is provided through [limo_ros2](https://github.com/LCAS/limo_ros2) repository. To connect to the docker in VSC, in Explorer (`Ctrl` + `Shift` + `E`) choose `Open Folder` and check if the `limo_ros2` folder exists on the robot. 
  * If yes, scroll down and select that folder from the list. Then pull any potential changes from the `limo_ros2` repository by issuing the `git pull` command from the terminal. 
  * If no, choose `Clone Repository` instead and provide `https://github.com/LCAS/limo_ros2` as the address. Wait for the files to download.

Now, VSC will detect the docker environment in `limo_ros2` and will ask you for the folder to be `Reopen in Container`. This step might take some time to complete if your docker image needs to be pulled first, but after that first time, it should generally not take too long. At the end, your ROS2 docker container is up and running and you can use it as a separate remote machine from VSC. 

# 5. Basic operations
These operations and tasks are the same as for the simulation robot to show how both the simulation and real robots work the same using ROS2.

1. Inspect the robot's nodes and topics by using the `ros2 node` and `ros2 topic` commands (in a new terminal, no need to source this time). When you type the command without any additional arguments, you should see all available options. Display and compare the format of the following topics `/odom`, `/scan`, `/tf` and `/camera/color/image_raw`. You might want to also refer to the official [node](https://docs.ros.org/en/foxy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) and [topic](https://docs.ros.org/en/foxy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) tutorials.

2. Now, let us use the graphical visualizer [RVIZ](https://github.com/ros2/rviz) to look at the robot and its sensor topics. Start by typing `rviz2 -d rob1001_ros_scripts/rviz/limo.rviz` which uses a pre-defined configuration file, and you should see the interface with a robot model and its sensor data displayed. To get familiar with the interface, adjust the laser scan visualization options and see how these affect the output. Try to add new visualization for sensors not included in the provided configuration (e.g. odometry).

3. Teleoperation. Leave running. In a new terminal start the keyboard teleoperation node `ros2 run teleop_twist_keyboard teleop_twist_keyboard` and drive the robot around using the keyboard.

4. Let's now send some basic robot control commands using ROS topics. The robot's speed can be controlled by the `/cmd_vel` topic. Use the `ros2 topic pub` functionality to send a single `Twist` message (linear and angular velocity command) as in this example:

```
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}"
```

Now, adjust the linear components of the `Twist` message and see the resulting trajectory.

5. Using your knowledge of the topic publishing, issue a series of commands that will drive the robot:
- in a circle with a radius of 0.5 m;
- in a 1 m square.

Try using as few commands as possible.