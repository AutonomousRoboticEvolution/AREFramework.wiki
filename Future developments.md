# Future Developments

This page describes briefly the future development needed to improve the ARE Framework

## Real Experiments

Integration of the codes needed to conduct real experiments
This part is extensively described [here](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Interface%20for%20real%20experiments).

## Parallel Computing Refactoring.

The way how the individuals to be evaluated is distributed have to be changed. Currently, the framework does not support the distribution of individual from nested populations.   

This framework is supposed to be able to integrate learning in the loop of evolution. If the learning mechanism is an EA, this means two nested population. One population of body plans and each body plans has a population of controllers. Currently, the framework distributes over multiple simulators only the population of body plans. 

More generally, this means that the distribution system (DS) should be independent of any concept of population. The DS should be modular and flexible enough to be able to handle any combination of the learning algorithm. 

## Ecosystem Manager

This section will be developed in the future.

The idea will be to have an evaluation queue (EQ) in which the DS picks individuals to send them to simulators. This EQ will be constituted of pairs of body plans and controllers and information about where they come from so they can be sent back where they belong after evaluation.

Of course, this new system should be totally transparent to the user.