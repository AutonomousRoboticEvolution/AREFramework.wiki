## Robot arm trajectory optimization #
###### *author by Eric Walker (0eric0walker0@gmail.com)*

Student project in parallel to main project. Not currently integrated to main system.

### Abstract 

Trajectory optimisation is the field of finding a set of controls for a robot that are the best by some metric: They could result in the lowest duration, the shortest path, or the least input energy for example. There are many methods to solve a trajectory optimisation problem, and this project will explore a method of solving a trajectory optimisation problem by representing it as a nonlinear program. This allows a set of design variables, representing the trajectory, to be chosen to minimise an objective function, measuring the metric to be optimised. Constraints can be set on the problem to keep the solution within physical constraints on the system. This method will be applied to a problem faced by the ARE Project: A set of controls must be automatically generated to allow a robot arm to assemble a robot from separate components in as little time as possible, without colliding with any of the obstacles in the environment of the arm. This will be done by breaking up the process of building the robot into separate moves between points that can be individually trajectory optimised. The project found that while the method may potentially produce valid, optimal trajectories, the current implementation of it takes so long to run that it is not fit for purpose.

### Report 

* [Link](https://drive.google.com/file/d/1zz7hdGMJnJVWQNz2xkaJ76BmUliQLZJi/view?usp=sharing)

### Video

* [Link](https://drive.google.com/file/d/1Y9IJ94woqQflB3v2Y8qsigd2BK6lMOg4/view?usp=sharing)


### Code repositories

* [RoboFab model in the Coppelia Simulator](https://github.com/DasGabelhauser/MEng-RobotFabSim)
* [NLP trajectory optimization code](https://github.com/DasGabelhauser/MEng-TrajOptCode)
* [Coppelia simulator trajectory optimization code](https://github.com/DasGabelhauser/MEng-VREP_TrajOpter)