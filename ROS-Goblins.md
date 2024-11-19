These are problems that have been encountered suring this project and solutions that may help to resolve them. 

## Gazebo won't open at all
In a new terminal run 'ros2 launch gazebo_ros gazebo.launch.py' and an empty gazebo world should populate your screen. If it doesn't work you may see something similar to the image below on the terminal.

![Screenshot from 2024-11-19 11-35-57](https://github.com/user-attachments/assets/c8c9eeac-9a3a-4cbe-a340-3a36b56bafef)

Run 'ps aux | grep gazebo' in the terminal. This command searches for processes related to Gazebo. If you find any Gazebo processes running, you can terminate them. You can kill these processes with the 'kill -9 <PID>' command. The image below is an example of how this would look in a terminal.

![Screenshot from 2024-11-19 11-36-23](https://github.com/user-attachments/assets/9d3e5f96-9605-425a-9ff2-34a4a4b65597)

There are two processes being run related to Gazebo. The second command is what we just ran on the terminal but the first one, 
"cypher      3342  2.1  0.2 1578572 176136 pts/0  SLl  10:28   0:55 gzserver -s libgazebo_ros_init.so -s libgazebo_ros_factory.so -s libgazebo_ros_force_system.so" is a current gazebo that is running and preventing us from successfully running Gazebo. Use the command 'kill -9 3342' to kill the process. Then run 'ros2 launch gazebo_ros gazebo.launch.py' and gazebo should work again. notice that we get the PID value from the first number. This PID value will change and will likely not be the same as in this example. 

## Not Building

When trying to run 'colcon build --symlink-install' you may encounter the following error:


![Screenshot from 2024-11-19 11-37-16](https://github.com/user-attachments/assets/dfffd8f0-c951-4593-9c06-7f92282819da)

To resolve this error run 'source /opt/ros/humble/setup.bash' to source the directory. You should now be able to build successfully. This command is used in Linux environments to configure the shell to include the settings and environment variables required by a specific software package—in this case, ROS2 Humble. 

## Lost Control of Motors

One of the issues we have encountered is BADGER doing 360s or having no control over his motors. This is probably due to a mismatch of encoder to motor. Meaning that since we have two motors, Encoder1 is wired up to motor2 on the Roboclaw and vise versa. This can be solved by switching Voltage/Ground of M1 with M2. Follow the following diagram incase of further issues

![Screenshot from 2024-11-19 11-37-53](https://github.com/user-attachments/assets/901f58fb-b0c5-49a9-8ce6-2b5d73302dce)
