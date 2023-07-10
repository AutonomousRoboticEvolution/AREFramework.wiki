# Interface for real experiments

*This component is in development. The following page describes the development plan. It will be avalaible in version 2.0 of the framework*

The interface for a real experiment will be split into 3 main components which will be executable : *generate, update, and assembling*.

The general algorithm will look like this :

![real_interface.jpg](https://bitbucket.org/repo/Mrpk74e/images/2953382225-real_interface.jpg)

The initialize will be most likely manual with data coming from other experiments

This interface has to be modular to allow the researcher to complete freedom on how the different component interacts with each other. However, this interface is designed to run an evolutionary algorithm. The following sections will explain each of these three components in this context. 

## Generate

The *generate* component is meant to generate the new population of robots. This population will be stored in stl files for the body plan and a neural network in **To determine** files. This component will run the selection and mate processes based on a previously evaluated population of robots. 

## Update

The *update* component will take as input a list of robots to evaluate. This list of robots is a list of identifiers and controllers. The main output will be a list of fitnesses.

The *update* component will also handle the tracking of the robot and the communication with it.

The *update* component will need extensive human interaction. This program will ask the user to put in the arena a particular robot (using an identifier) and then launch an evaluation. At the end of an evaluation, the user will have the possibility to redo the evaluation or to go for the next evaluation.


## Assembling

This component is a set of scripts to print and assemble the robot using the robot fabricator. It will take as input a list of stl files representing body plans.

## In the case of online learning

For instance, let's take an online RL algorithm with a fixed morphology. In this case, the *generate* components is not needed and the whole algorithm can be implemented in the update component. But another approach could be to use the generate component in parallel with the update component.


This algorithmic structure draws inspiration into the "ask & tell" pattern proposed in this study : 	

Collette, Y., N. Hansen, G. Pujol, D. Salazar Aponte and R. Le Riche (2010). On Object-Oriented Programming of Optimizers - Examples in Scilab. In P. Breitkopf and R. F. Coelho, eds.: Multidisciplinary Design Optimization in Computational Mechanics, Wiley, pp. 527-565; 

Where *ask* corresponds *generate* and *tell* corresponds to *update*.