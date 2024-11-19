Below are the steps used to install and set up ROS2 Humble and Gazebo Fortress on Ubuntu 22.04. I use the text editor vim for editing files in the Linux terminal but vi and nano can also be used. To use vim on a new computer it will need to be installed first. This can be done by typing 'sudo apt-get install vim' into the Linux terminal.

## ROS2 Humble
Here is a [link](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html) to the ROS2 page regarding installing ROS2 Humble. If this link does not work, you should be able to search 'ROS2 Humble installation' and pick the link to the ROS website. 
- Follow the instruction for installation
- At the "Install ROS2 Packages" section, do the desktop install not the bare bones install. Also remember to install the dev tools. 

Install joint_state_publisher to allow for the wheels to be viewed in RViz. In a Linux terminal, run the following command.
   ```bash
   sudo apt install ros-humble-joint-state-publisher-gui
   ```

You can run the following command to ensure that it was install correctly.
   ```bash
   ros2 pkg list | grep joint_state_publisher_gui
   ```
The terminal should return 'joint_state_publisher_gui' to indicate it was installed correctly. 
Below is the command used to install necessary libraries to drive the robot around.
  ```bash
  sudo apt install ros-humble-ros2-control ros-humble-ros2-controllers ros-humble-gazebo-ros2-control ros-humble-twist-mux
  ```

### Sourcing 
When running ROS we will need to source the files every time a new terminal is opened or when new directories and files are added. The .bashrc file can be edited to always source the setup.bash file whenever a new terminal is opened. 
- Open the .bashrc file by navigating to the home directory and typing 'vim .bashrc'
- Scroll to the bottom of the file and add the line 'source /opt/ros/humble/setup.bash'
- Add another line and insert a random value from 0-101 'export ROS_DOMAIN_ID=<random_value>' (This to avoid ROS network errors)
- Exit the file and save changes by running 'source .bashrc' in the terminal

After these steps, every time a new terminal is opened you shouldn't need to run '. install/setup.bash'. Keep in mind this is assuming that from the home directory, you have saved the project in a directory named cyphr and build your project from within this file. If you clone the project down from GitLab, it should automatically be in a directory named cyphr. There is a bit of a further explanation of this in the [ROS Goblins](https://gitlab.com/sodo-launch-pad/cyphyr/cyphr/-/wikis/ROS%20Goblins) wiki page. 

### Domains Used

Below is a list of the domains already being used. Please ensure that you use a different domain if you are on a different device. 

| Team   | Person   | Domain # |
|--------|----------|----------|
| CyPhR  | Brendon  | 7        |
| CyPhR  | Ryan     | 10       |
| CyPhR  | Nate     | 76       |
| CyPhR  | PI       | NA       |
| DOG    | Karlie   | 69       |
| DOG    | DOG      | 24       |
| DOG    | DOG      | 42       |

## Gazebo Fortress
Here is a [link](https://gazebosim.org/docs/garden/ros_installation) to the Gazebo page with instruction for installation. If this link does not work, you should be able to to search something similar to 'gazebo ros installation'. Ensure that you add the word 'ros' because merely searching 'gazebo installation' will yield results about installing garden gazebos. 

In a terminal run the following command to install the compatible version of gazebo for Ros2 Humble:
   ```bash
   sudo apt-get install ros-humble-ros-gz
   ```
Next run the following three commands:
   ```bash
   sudo apt-get update
   ```
   ```bash
   sudo apt-get install ros-humble-gazebo-ros
   ```
   ```bash
   sudo apt install ros-humble-gazebo-ros-pkgs
  ```



This should install everything necessary for running gazebo with ros2 Humble. The second and third commands will help install gazebo_ros directory which contains necessary launch files for this project. 