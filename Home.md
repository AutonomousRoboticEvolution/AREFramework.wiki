# Autonomous Robotic Evolution Documentation

The documentation of the ARE project is in three part : the framework, the robots firmware and the robofab scripts. The ARE framework gathers all the code running the evolutionary algorithm for the morphogenesis and the learning algorithm for the robots behaviors. The robots firmware is the low level code used to send commands to and take data from the actual robots. Finally, the robofab scripts control the robot fabricator called RoboFab. 

## Summary

The software is split into these sections:

* [Software](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/ARE%20Framework)
* [Hardware](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/WP2:%20Physical%20stuff%20index)


## Introduction to the ARE Project 

The ARE Project aims at automatically generating robotic structures while the human only designs reusable and reconfigurable parts of the robot, the modules; and to train efficient controllers for these generated robots  It can be seen as a rapid prototyping mechanism where people can analyze how a composition of modules can lead to the design of an eventual robotic phenotype. Artificial Evolution is the main optimization strategy through which the robotic elements are designed. Evolutionary algorithms are implemented due to their proven efficiency as well as their connection with the natural world. Where machine learning algorithms are used to train the controllers (evolutionary algorithm is one of this machine learning algorithm).

The ARE Framework can serve as a test-bed for evolutionary robotics researchers to program and control their robotic elements. It can serve as a unique test-bed for evolving morphology and control using either either centralised or decentralised control.