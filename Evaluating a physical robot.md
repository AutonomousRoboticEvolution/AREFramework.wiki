This page provides a guide to allow you to evaluate a robot. That is, if you have already constructed a physical robot (see [Constructing a physical robot using the RoboFab](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Constructing%20a%20physical%20robot%20using%20the%20RoboFab) or [Constructing a physical robot without the RoboFab](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Constructing%20a%20physical%20robot%20without%20the%20RoboFab)), and you now want to find a fitness value for it.

# What is are-update and are-melai?#

There are two ways to run the robot evaluation, called `are-update` and `are-melai`:

* `are-update` will load a controller file, and get the robot to run that controller as is.
* `are-melai` will take an existing controller and then implement the learning melai using that controller as a starting point.

# installation #

On the RoboFab PC, install the main framework by following the instructions under "Installation" on [ARE framework](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/ARE%20Framework) page. Then compile with ONLY_PHYSICAL=1 by:

* `cd evolutionary_robotics_framework/build`
* `cmake -DONLY_PHYSICAL=1 ..`
* `make`
* `sudo make install`

For the robot, follow the instructions [here](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Software%20installation%20on%20a%20robot%20(Raspberry%20Pi))

# required files

If you followed the instructions on [Constructing a physical robot using the RoboFab](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Constructing%20a%20physical%20robot%20using%20the%20RoboFab) or [Constructing a physical robot without the RoboFab](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Constructing%20a%20physical%20robot%20without%20the%20RoboFab), these files should have been created automatically.

The required files should be in the `waiting_to_be_evaluated` folder of the log folder (i.e. in `~/are-logs/experiment_name/waiting_to_be_evaluated`). The required files (for robot with ID 123) are:

* `list_of_organs_123.csv` as defined [here](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/List%20of%20organs%20convention).
* `ctrl_genome_123`