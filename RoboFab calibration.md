# Introduction #

In `makeConfigurationFile.py`, you must define the origin positions of various things, such as the printer, organ bank and assembly fixture. All of these are defined relative to the orign of the UR5 arm, which is at the centre of the base. This page explains some techniques to help work out what they should be.

Many more details can be found in the UR5e manual [avilable here](https://s3-eu-west-1.amazonaws.com/ur-support-site/69093/99455_UR5e_User_Manual_en_US.pdf) (or you should have a paper copy with the UR5).

# Using the UR5 interface #
## Move Tab ##
You can manually move the robot around by holding down the "freedrive" button on the top back of the pendant. For more precise movement, you can use the move tab. You can change the frame of reference for the movement with the "Feature" dropdown (circled below); you will generally want this in "Base" mode. Then you can press and hold the direction buttons to move the robot. The speed slider at the bottom can be used to change the speed.

Under tool position (circled below), you can see the current position of the TCP (explained below). If you tap on one of the numbers this will bring up the Edit Pose screen where you can edit these values, to move directly to a particular point. This is very useful to get the TCP at a precise angle to the base frame:

* Use freedrive to move to approximatley the desired orientation
* Tap on a value in tool position to enter the Pose Editor screen
* Change the angle type to RPY[◦] (roll, pitch, yaw), which is easier for a human to understand
* For a pose that is at right angles to the base frame, all the angles should be a multiple of 90°, so edit each in turn to be rounded to the nearest 90°, e.g. if the angles are 86°, -173°, 2°, change them to 90°, -180°, 0°. Note that -180° is the same as 180°.
* Tap OK. For a small movement, it will just move, for larger movements you must press-and-hold an on-screen button while it moves.

![movetab.PNG](https://bitbucket.org/repo/Mrpk74e/images/838223639-movetab.PNG)

## tool centre point (TCP) ##
All the values for positions described above are the position of the TCP, realative to the UR5 base. The TCP is a frame of reference attached to the end-effector, i.e. the tip of the gripper. It can be set in the TCP section of the "Installation" tab. You will need to create a new TCP for using the button: press new, rename it e.g. "button", and set as default (see picture below). We will set the values later, leave as zeros for now.
**NOTE! the TCP is overwritten by the RoboFab code during the automated operation. Changing the TCP here will just affect manual movements desribed on this page.**

![TCP screen.PNG](https://bitbucket.org/repo/Mrpk74e/images/1389989355-TCP%20screen.PNG)


# Installing the button #

To help consistently find the location of any particular thing, a button can be placed into the gripper and connected to the stripboard. The "calibration helper" program on the UR5 will then move forward until the button is pressed. The button needs to be connected to the two-pin header pin socket on the strip board as shown in the picture below:
![PXL_20230223_104707326_2.jpg](https://bitbucket.org/repo/Mrpk74e/images/2457906515-PXL_20230223_104707326_2.jpg)

# Using the calibration helper program #

The calibration helper program can be found in the repository in *evolutionary_robotics_framework/RoboFab/UR5 programs*. Copy to USB stick and load it to Robot Arm.

1. Load the calibration helper program in the Robot Arm
2. Specify the axis to move along.
3. Press play. 

Note: use the same speed when calibrating all the point. Use the suggested speed (2 mm/s)

# Finding origin positions of things #
## Cases where the TCP doesn't matter ##
In some cases, the origin is the middle of physical object, e.g. the assembly fixture x and y are the middle of the square metal block which the magnets are attached to. In this case, approach from each side in turn, and take the average of the two positions. For example, in this diagram, x_A and x_B are the two measured positions; since the distance from the TCP (whether that is zero or not) to the origin point is the same each tim (x_offset + w/2), you can see the origin we are trying to find is the average.

![positionFindingDiagram.PNG](https://bitbucket.org/repo/Mrpk74e/images/253951898-positionFindingDiagram.PNG)

## Case where the TCP does matter ##
For if the orgin location for  a particular axis is defined as a surface, or the arm can't reach both sides.
The general idea is:
* find x_offset from the above diagram
* subtract/add this value from the reported position to get the position of the origin point

So, in the example in the picture above, if you already know x_offset the origin point can be found with only one measurement as (x_A+x_offset+w/2).
Or, if the origin was defined as the surface of the object it would be (x_A+x_offset)

# Finding angles of things #

* find the horizontal position of a point near the top of the object (as above)
* find the horizontal position of a point near the bottom of the object
* measure the vertical distance between the two points
* do some trigonometry

![photo_angle_finding_using_button.jpg](https://bitbucket.org/repo/Mrpk74e/images/1376593672-photo_angle_finding_using_button.jpg)

# Where is the origin supposed to be? #

Each component of the RoboFab has an "origin" defined, which is a coordinate frame attached to that component. This is relative to the RoboFab origin, which itself is at the base of the UR5. These are the values you see in the "move" tab of the UR5 pendent, when the "base" reference is selected.

Organ Bank: Corner marked by xy arrows on the laser cut plastic. Zero is the edge of the acrylic plastic. Height = top of acrylic.

Printers: The front left corner of the print bed (red print surface) is you are facing the front of the printer. The print bed needs to be in its end stop position. This corner technically is the (0,0) corner of the print bed from the printers perspective (G-Code). Height = print bed surface.

Assembly stand: Axis of rotation of the assemble stand. Height = Bottom of the plastic skeleton if it was on the stand. So measure a height and then offset it by the right amount.