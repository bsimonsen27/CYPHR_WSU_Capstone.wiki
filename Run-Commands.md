This is a list of terminal commands to use when trying to run specific programs related to the project. Assume that all commands are run in the workspace directory if not specified.

## Setting it up
Ensure that you have the correct file structure. Below is a picture to help illustrate the file structure for ROS. Be aware that the some names can be changed while others should be kept the same. 

![tree1](uploads/761b613f6923445ea906063a0f73d35d/tree1.png)

When working with ROS we also work within a work space, for the image above that is "dev_ws" for development workspace but you may see this called other names. Before running colcon build, "src" should be the only file inside of our workspace. After building, there will be build, install, and log files which are used to help create a running project. 

Test that your file structure is correct by navigating to the 'dev_ws' directory and running 'colcon build --symlink-install'. Then run 'ros2 launch cyphr_bot rsp.launch.py'. The terminal should show that there are topics being publish if the file structure has been set up properly. 

## RViz
Run the following commands in three separate terminals:
This will publish our ROS nodes
   ```bash
   ros2 launch cyphr_bot rsp.launch.py 
   ```
Either of these commands can be used to run RViz2. The second one will run a configured view that you have already saved.
   ```bash
   rviz2
   ```

   ```bash
   rviz2 -d src/cyphr_bot/config/view_bot.rviz
   ```

This will allow for the wheels to be published and viewed in RViz.
   ```bash
   ros2 run joint_state_publisher_gui joint_state_publisher_gui
   ```

## Gazebo
Run the following commands in separate terminals
- ros2 launch cyphr_bot rsp.launch.py use_sim_time:=true (this will publish our ros nodes using simulation time)
  - you can check sim_time is working by opening another terminal and running 'ros2 param get /robot_state_publisher use_sim_time' which should return 'true'
- ros2 launch gazebo_ros gazebo.launch.py (launch gazebo)
- ros2 run gazebo_ros spawn_entity.py -topic robot_description -entity bot_name (launch/spawn our robot into the gazebo world)

Alternatively, all these lines can be placed into a launch file, which has been done. We can then run the launch file:
   ```bash
   ros2 launch cyphr_bot launch_sim.launch.py
   ```

### Move in Gazebo
Launch Gazebo as previously instructed, then enter the following command in a separate terminal:
   ```bash
   ros2 run teleop_twist_keyboard teleop_twist_keyboard
   ```

### Spawn into a custom room
Run the following line to spawn the bot into a custom room:
   ```bash
   ros2 launch cyphr_bot launch_sim.launch.py world:=./src/cyphr_bot/worlds/<room_name>.world
   ```

Replace <room_name> with the name of the custom room. I have made all my world in the .world format but some people make make them in .sdf. I am not sure if the same command is used to open a world in that format. The current worlds I have are:
- 1rm.world
- 2rm.world
- 3rm.world
- empty.world

The first 3 rooms are the testing environments for the cyphr bot. The empty.world is a template that can copied and used to create a new world. 

## Hardware
In a terminal type in the following command:
```bash
ros2 launch cyphr_bot launch_robot.launch.py
```

Within the launch file we are launching:
- Nav2_bringup
- Slam_toolbox
- twist_mux
- rplidar
- explore_lite
- robot_state_publisher


### Separate Load

To assist the Pi with the processing load, we can run some of the files on the computer. This section describes what files need to be commented out of the launch file on the Pi and how to run those files on the computer. The following launch nodes are commented out from the Pi launch file:
- nav2_bringup_launch
- explore
- slam

These launch nodes can be moved to the computer to alleviate the processing load of the Pi. Here are the terminal commands to launch those nodes on the computer:

nav2_bringup_launch
```bash
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=false
```

explore
```bash
ros2 launch explore_lite explore.launch.py
```

slam
```bash
ros2 launch slam_toolbox online_async_launch.py params_file:=cyphr/src/cyphr_bot/config/mapper_params_online_async.yaml
```