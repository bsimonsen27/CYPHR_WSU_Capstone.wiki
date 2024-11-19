[[_TOC_]]

# Synopsis
The RPLidar A1 will be used for mapping data acquisition for this project.  The RPLidar was selected due to the availability and ease of use.  There are other lidars in the launchpad that are not being used to the difficulty of use.  From prior testing and experience, this lidar will meet the requirements of the project.  

- You can find the datasheet and user manual on the [Datasheets](/Data-Sheets) wiki page

![Screenshot from 2024-11-19 11-38-53](https://github.com/user-attachments/assets/46d94c66-abac-4ed8-bd13-2d1829035372)


# Setup
Go through the following to use the RPLidar S1.

## Hardware

The lidar is plug and play.  It uses a micro-USB connection type to power and transmit data.  The RPLidar has a special connection piece that is the only one in the launchpad.  Refer to page 5 of the datasheet to see the USB adapter.

## Package Installations

The [sllidar_ros2](https://github.com/Slamtec/sllidar_ros2) library is being used as the hardware driver.  Install the library in the workspace as a ROS package (within the SRC directory).  The library includes the different RPLidars so the process is still the same for the different RPLidars.

If following the ArticulatedRobot YouTube videos, it uses a different library called rplidar_ros (sudo apt install ros-humble-rplidar-ros).  This library was not as we get errors that we were not able to resolve.

