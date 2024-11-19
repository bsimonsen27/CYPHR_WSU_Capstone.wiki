


[[_TOC_]]

# Hardware

The PS4 wireless controller will be used for control of the robot.  This controller was selected due to the availability and bluetooth capabilities.  While testing SLAM mapping on the raspberry pi the controller will allow for control of direction.

## Pairing

Currently the green camo PS4 controller is paired with the raspberry pi.  In order to replicate the process on Ubuntu 22.04 Server follow the steps below via SSH:

In a terminal run the following command:
```bash
sudo bluetoothctl
```
This will open the bluetoothctl environment and you should see the following on your terminal: 
```bash
[bluetooth]#
```

In the bluetoothctl environment run the following command begin the scanning process for nearby Bluetooth devices:
```bash
scan on
```

With the scan on, put the PS4 controller in pairing mode by holding down the PS button and Share button simultaneously. Continue to hold down the two buttons and you should see the the front light begin flashing a pale blue light fairly quickly. 
While the light is flashing, look for a device named "Wireless Controller" and copy the MAC address. Then run the following three commands with the X's replaced by the MAC address:
```bash
pair XX:XX:XX:XX:XX:XX
```
```bash
connect XX:XX:XX:XX:XX:XX
```
```bash
trust XX:XX:XX:XX:XX:XX
```

The controller should stop flashing and have a constant blue light indicating a successful pairing.

While in the bluetoothctl environment, running the following command will list the connected devices:
```bash
devices
```
In the terminal, you can also run the following command to show the connection status of Bluetooth devices. This command will only show the MAC address.
```bash
hcitool con
```