# Introduction
Author: Matt

This is a general guide for setting up and/or using RoboFab, and a place for making notes about how things were done and how they work. It aims to be helpful for understanding things if you didn't design them, or after you've forgotten.

See also [RoboFab calibration](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/RoboFab%20calibration).

# General System Overview
Author: Matt

This pictures shows the connections between different parts of the RoboFab:
![System overview.jpg](https://bitbucket.org/repo/Mrpk74e/images/2383346589-System%20overview.jpg)
The network between PC and UR5 controller is set to use the fixed IP addresses shown.

# Lulzbot Taz setup
## Cura Lulzbot Edition

This is the program that does the process called "slicing", that is converting a 3D mesh (stl) into gcode which can be directly understood by the 3D printer. Cura Lulzbot is a graphical program that makes it easy to manually slice things. Under to hood it uses a terminal application called `cura-engine`, which is what is called by the RoboFab program when the slicing is done automatically.

Installation instructions are included on the [Installation of system on RoboFab PC](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Installation%20of%20system%20on%20RoboFab%20PC) page.


## A note on MOARstruder issue

We had some problems with the auto-bed-levelling system, where the nozzle would not be brought down far enough to contact the metal washers a the corners of the bed. This was solved with a custom part which holds the z-axis homing switch slightly lower that the standard design, causing the head to be brought lower during the auto-leveling routine.


# UR5 Robot Arm
Author: Matt

We have the "UR5e" from Universal Robots.
Online versions of the manual can be found here:
`https://www.universal-robots.com/download/`.

To run: 

* Turn on robot arm and activate it so the circle in bottom left is green (tap on the circle) on the touchscreen interface
* Load and run the RoboFab program on the PC
* Change your wired network to a manual static IP settings. You need an IP address to match the image in the system overview section above, and Netmask: \emph{255.255.255.0}. Guide on changing these settings: `https://tecadmin.net/change-ip-address-on-ubuntu-18-04-desktop/`

# How To Set Up the Gripper Electronics

This section describes the design of the gripper electronics and how to set it up.

* Setup URCap for using the tool serial interface
    1. Download the file ``rs485-1.0.urcap" from folder 20.61 in the google drive (source: `https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/tree/master/ur_robot_driver/resources`)
    1. Copy this ``.urcap" onto a USB flash drive
    1. Insert this flash drive into the USB port on the UR5 pendant
    1. Tap the hamburger menu -> settings -> system -> URCaps, then then plus button at the bottom (see picture below)
    1. Navigate to the .urcap file on the flash drive and tap it to install
    1. once installed, an item ``rs485" should show in the list, as in picture below.

![UR5_interface_URCaps.jpg](https://bitbucket.org/repo/Mrpk74e/images/3866457433-UR5_interface_URCaps.jpg)

# Electronics board
This section describes the design of the gripper electronics.

    1. Assemble the various components onto the header pins. There is a diagram and photo below showing the layout of the board. The UR5 cable connections are:
        * Power (+): Gray and Blue
        * GND: Red and Pink
        * ``A"/RS485+: White
        * ``B"/RS485-: Brown

The Arduino code for the gripper board can be found in the git repository at `evolutionary_robotics_framework/RoboFab/arduino/gripper`.
Note, in order to connect to the arduino over usb (e.g. for programming), it must not be connected to the MAX485 board. Therefore, the arduino and/or MAX485 board should removed from their header pins when you want to connect to the Arduino directly over USB.

* Set the Tool Serial Settings on the UR5:

    * On the UR5 pendent, go to Installation -> General -> Tool IO
    * Change the settings to as shown in the picture below:
        * Tool Analogy Inputs: Communication Interface
        * Baud Rate: 9600
        * Parity: None
        * Stop Bits: One
        * Tool Output Voltage: 24*
        * Dual Pin Power
    **Be careful - changing this takes effect immediately, so ensure you have connected the power correctly first. It should also work on 12V, so you may wish to start with this.**

* Run test code
        * Execute the python file `toolSerialCommunication.py` (in the RoboFab folder). This should open and close the gripper to check it is working correctly.

![UR5_Tool_IO_settings-min(1).jpg](https://bitbucket.org/repo/Mrpk74e/images/1824992784-UR5_Tool_IO_settings-min%281%29.jpg)

![gripper_servo_electrical_board_plan.png](https://bitbucket.org/repo/Mrpk74e/images/724214168-gripper_servo_electrical_board_plan.png)

![Gripper_electronics_photo.jpg](https://bitbucket.org/repo/Mrpk74e/images/259356170-Gripper_electronics_photo.jpg)


# Assembly Fixture communication protocol

The Arduino on the Assembly Fixture communicates with the PC over its serial port.
The protocol is for the PC to send a single letter or a number as a string:

* Hold (h) robot
* Release (r) robot
* Reset current position memory (m)
* Enable outputs (e - enable)
* Disable outputs (o - off)
* Find origin/self calibrate (f - find)

Or

Any number go to that angle in degrees


# Set up the PC
[See the  Installation of system on RoboFab PC page](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Installation%20of%20system%20on%20RoboFab%20PC)


# OctopPrint

This runs on the raspberry pis connected to each of the printers to allow remove and automatic access.

## Setup notes

Download and install octoprint on a Raspberry Pi using the instruction here:
`https://octoprint.org/download/`

## RasPi static network setup
edit this file:

> /etc/dhcpcd.conf

uncomment the "Example static IP configuration" (near the bottom), setting IP address to what you want (e.g. `192.188.2.251`, see system overview picture above), gateway to the router (192.168.2.1).

## API key for the automated printing

The software needs an API key in order to connect. The needs to be generated for each octopi, on the we interface, go to user settings (in the menu in top right), then go to "Application keys", type in a name ("e.g. "robofab") and then click generate (screenshot below). The key then must be copy-pasted into the settings file `evolutionary_robotics_framework/RoboFab/makeConfigurationFile.py`, as the variable "API_KEY" of the corresponding printer.

![Screenshot from 2021-11-02 11-15-45.png](https://bitbucket.org/repo/Mrpk74e/images/567387150-Screenshot%20from%202021-11-02%2011-15-45.png)

## TouchUI

If you have a touchscreen attached to the Raspberry Pi, this can be a useful thing to install to make it easier to use.
Install TouchUI though the Plugin Manager on the web interface, then followed instructions here `https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Boot-to-Browser` to set up Boot to Browser (so it appears on the OctoPi touchscreen)


# Coordinate Definitions
Author: Rob W

Each assembly location has its own zero and orientation.

Organ Bank: Corner marked by xy arrows on the laser cut plastic. Zero is the edge of the acrylic plastic. Height = top of acrylic. 

Printers: The front left corner of the print bed (red print surface) is you are facing the front of the printer. The print bed needs to be in its end stop position. This corner technically is the (0,0) corner of the print bed from the printers perspective (G-Code). Height = print bed surface.

Assembly stand: Axis of rotation of the assemble stand. Height = Bottom of the plastic skeleton if it was on the stand. So measure a height and then offset it by the right amount. 

[RoboFab Calibration](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/RoboFab%20calibration)

Follow the instructions below to set up the Tool Centre Point (TCP) (The TCP defines the location of the gripper fingers relative to the tool flange of the UR5).

Follow the instructions below to find the coordinates of each component in the RobotFab.
1. Move first by hand the TCP to the point of interest.
1. Make more accurate movements by using the touch screen interface in low speed.
1. Set the location in `makeConfigurationFile.py`

# Super-computer
Author: Edgar

Follow the instructions below to connect to the supercomputer in York. These instructions assume that you are connected to the University of York network.


```
ssh are@areevo0.york.ac.uk
```
The password is `evolution`.