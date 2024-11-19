This page discusses how we were able to get ros2_control working for this project. 

### Simulation

Began by following this [video](https://www.youtube.com/watch?v=4QKsDf1c4hc&list=PLunhqkrRNRhYAffV8JDiFOatQXuU-NnxT&index=12) from the articubot series. For the most part, this video can be followed directly, with some minor changes. Adjust the wheel separation and diameter values to match the dimensions of the specific bot. When designing for the BADGER bot we set the following values in the my_controllers.yaml file:

- wheel_separation: 0.32 (320mm)
- wheel_radius: 0.096 (96mm)

Build and source the project as normal then run a launch file to start gazebo with our bot. In a separate terminal run the following two commands:
```bash
ros2 run controller_manager spawner diff_cont
```

```bash
ros2 run controller_manager spawner joint_broad
```

Notice that in the tutorial, Josh runs spawner.py and the commands above just run spawner. This is because the tutorials are running ROS2 Foxy whereas we are running ROS2 Humble and this is something that was changed between the two versions. If a launch file calls spawner.py, ensure to change it to spawner.

To control the bot via teleop_twist_keyboard, adjust the previous command to this new command:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/diff_cont/cmd_vel_unstamped
```

This updated command will have the keys from the keyboard publishing to diff_cont/cmd_vel_unstamped instead. If you enter 'ros2 topic list' into a terminal while running the simulation, you should see that there is no longer a cmd_vel topic. It has been replaced by this new topic. 