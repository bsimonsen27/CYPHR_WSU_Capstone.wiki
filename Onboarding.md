## Introduction

The purpose of this page is to provide onboarding information and tasks regarding the CyPhR project. CyPhR is an acronym for cyber-physical reconnaissance. Part of this project will be learning to spell reconnaissance correctly. The current goal of this project is to design and develop a robotic ground vehicle capable of autonomous navigation and mapping of a controlled environment. To accomplish these goals, the team will learn and implement ROS2 Humble to control the ground vehicle. Simulation testing will be done in Gazebo Fortress as it is the most stable compatible version of Gazebo with ROS2 Humble. 

## ROS2 Humble

ROS (Robot Operating System) is an open-source middleware suite that facilitates the development and operation of complex robotic systems by providing hardware abstraction, device control, message-passing, and package management. It supports multiple programming languages and hardware platforms, making it a popular choice in academia and industry for robotics research and development.

Ensure that you have ROS2 Humble and the compatible version of Gazebo installed on your machine. You can do this by visiting the Installation wiki page and following the instructions provided there. ROS2 Humble offers tutorials to help you learn its functionalities. Visit [this page](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) and follow the tutorials. There are several available, and completing all of them can be time-consuming. For efficiency, and to avoid overwhelming you with tutorials, I recommend focusing on the "Beginner: CLI Tools" sections to familiarize yourself with ROS and its operations.

Watch the first five videos on this YouTube channel about building a robot, available at this [link](https://www.youtube.com/playlist?list=PLunhqkrRNRhYAffV8JDiFOatQXuU-NnxT). This series reflects our approach to constructing our robot and will help you integrate with the team. Try to follow the videos closely; the goal is for you to be able to drive your vehicle around in a simulation by the end of the series.

## Gazebo

Gazebo is a powerful open-source simulation software designed for robotics. It provides accurate and dynamic simulation of robots in complex indoor and outdoor environments, featuring high-fidelity physics, lighting, and sensor models. Gazebo is widely used for developing and testing robotic algorithms, making it an essential tool in the field of robotics research and development.

We will be using Gazebo to simulate our software before implementing it in hardware. Fortunately, the YouTube videos linked above covers some basics for Gazebo as well. Gazebo Fortress is the version of Gazebo we will be using as it is the most compatible with ROS2 Humble. Here is a [link](https://gazebosim.org/docs/fortress/tutorials) to a tutorials page if you are interested in learning more about it. 