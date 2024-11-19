# Synopsis

The [RoboClaw 2x7A Motor Controller](/https://www.basicmicro.com/Roboclaw-2x7A-Motor-Controller_p_55.html) will be used for assisting with motor control for this project. This controller has been selected due to its availability at the launchpad. There were already a couple of these controllers in stock and not being used so we decided to use them instead of ordering new ones and waiting for them to arrive. From research conducted, this controller meets the needs of this project with its capability to control two brushed DC Motors at 7.5 Amps. It offers multiple modes for controlling including compatibility with microcontrollers such as the Raspberry Pi. 

- You can find the datasheet and user manual on the [Datasheets](/Data-Sheets) wiki page

# Hardware

## Control Modes

We will be using the USB Control mode. The RoboClaw will need to be in packet serial mode to allow the connected device (Rasberry Pi) to send commands. The mode of the controller can either be set up through the Motion Studio software or via the button on the board. Currently planning to use the buttons, as there will be no need to download additional software. Additionally, it appears that the Motion Studio application is intended to be run on a Windows machine. There are Windows machines in the office but we are using Ubuntu Linux for this project due to its compatibility with ROS. 

Below is a snapshot from the user manual that outlines how to set up the mode using the buttons:


<img src="https://github.com/user-attachments/assets/f99862ef-7d49-4776-97a1-fcb5253d1c71" alt="mode_setup" width="300">

As previously stated, we will be setting the motor controller up in packet serial mode and using the first address 0x80.

### Motion Studio

This [page](https://resources.basicmicro.com/roboclaw-motor-controllers-getting-started-guide/) is a short guide of how to set up the RoboClaw controller with the Motion Studio software. This software is useful for initial testing of the controller and ensuring that the circuit is set up properly. A few important steps include:
- Using a computer with Windows 10 installed
- Connecting the computer and controller with a single wire connection. Do not use adapters.
- Ensure the drivers are installed before attempting to connect the device. 
The website linked above explains the basics for testing the wheel movement. We used this software for a proof of concept test. We have our buck converter and motor controller connected properly and were able to spin the motors in the desired directions. 
### Tuning

Within motion studio go to the velocity setting page. First turn both motors to full speed, and keep track of the value of M1 and M2 speed. Then put those values into QPPS section. With the motors and motor driver connected and powered select the "Autotune" button.  The motors will oscillate and will tune the PID settings.  Once you are done tuning both motors, click on "device" and "write settings".  

# Software

Fortunately, the Motor Control has a Python 3 library that we can use to operate the motor. You can find the library [here](https://downloads.basicmicro.com/code/roboclaw_python.zip). It's important to note that `roboclaw_3.py` is the library for Python 3, while `roboclaw.py` is for Python 2.

Before you use the motor controller, it must be configured. Download [Motion Studio](https://downloads.basicmicro.com/software/BMStudio/setup.exe) and the drivers [here](https://downloads.basicmicro.com/code/USBRoboclawVirtualComport.zip). Please note that the user must be on a Windows 8, 9, or 10 computer for the drivers to work.

Once both the driver and Motion Studio are downloaded, connect and power the Motor Controller to the Pi and the Windows computer. The device should appear on the top left. In the software, we will be changing the baud rate of the controller to 38400. It is important to note that we also change the mode to packet serial mode. Write to the controller by going to the device tab. Once you finish setting up the configuration, the controller is ready to be used with the Pi.

There are a couple of things we must address and know before we can continue. Because the device is connected via USB, it is considered RX/TX, so we must find the comport of the controller connected to the Pi located at the `/dev` folder. In short, the comport should be `ttyACM0`.

Here is an example using the `roboclaw_3` library using the comport and baud rate:
```python
from roboclaw_3 import Roboclaw
from time import sleep

if __name__ == "__main__":
    
    address = 0x80
    roboclaw = Roboclaw("/dev/ttyACM0", 115200)
    print(roboclaw.Open())

    roboclaw.ForwardM1(address, 64)
    sleep(2)
    roboclaw.ForwardM1(address, 0)
    sleep(2)
    roboclaw.ForwardM2(address, 64)
    sleep(2)
    roboclaw.ForwardM2(address, 0)
    sleep(2)
```

If you find that there is an issue where print(roboclaw.Open()) returns 0 and not 1, or if you encounter an error message "AttributeError: 'Roboclaw' object has no attribute '_port'", it means it could not open the comport location. There are multiple things that could be wrong, but for starters, we might need to add permission to the comport. Use the following commands and test again:

```bash
sudo adduser <username> dialout
```
```bash
sudo chmod a+rw /dev/ttyACM0
```
```bash
sudo udevadm trigger
```

If you find that it is still not working, please consider:
- The comport might be incorrect; go into /dev to locate the right comport.
- Make sure you gave permissions to the right comport.
- Ensure the Baud Rate is configured correctly.
- Ensure the configuration of the Motor Controller is correct.
- Refer to the Roboclaw website, which has multiple sources for support.

For more information on the Library please refer to the following [link](https://resources.basicmicro.com/using-the-roboclaw-python-library/)
# ROS2

In order to connect the roboclaw you must install [Roboclaw Hardware Interface Package](https://github.com/dumbotics/roboclaw_hardware_interface) and [Roboclaw Serial Package](https://github.com/dumbotics/roboclaw_serial) into your /dev_ws/src directory.  On the repo, as it is here is an example on how to use roboclaw_hard_interface. There is no example for roboclaw_serial is only used by the former package.
Once the packages are cloned, rebuild and resource the workspace.  If following the [tutorials](https://www.youtube.com/watch?v=4QKsDf1c4hc) note the ros2-control installation line.  The command can be found in the [installations](https://gitlab.com/sodo-launch-pad/cyphyr/cyphr/-/wikis/Installations) wiki page.  