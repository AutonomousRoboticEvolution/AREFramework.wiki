# The EA class: Evolutionary Algorithm


The EA class is the central class in the ARE framework. Despite its name, this class can be used to define any kind of machine learning algorithm (MLA). the [_BayesOpt_](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/bayesopt/) experiment is an example of a bayesian optimisation (BO) algorithm implemented within the framework.

To define a custom EA class you have to inherit from the abstract [EA class](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/include/ARE/EA.h) and you have to override the following methods:
```
virtual void init();
virtual void epoch();
virtual void init_next_pop();
```

Optionally, you can override the following methods:
```
virtual bool is_finish();
virtual bool finish_eval();
virtual bool update(const Environment::Ptr&);
``` 
These methods have default implementations. 

Finally, If you want to follow a standard genetic algorithm template you have the following helper methods:
```
virtual void selection(){}  	
virtual void replacement(){}	
virtual void mutation(){}		
virtual void crossover(){}
```  

You can choose to override these methods instead of _epoch_ and _init_next_pop_. The default implementation of _epoch_ call _selection_ and of _init_next_pop_ call _replacement_, _crossover_ and _mutation_ in this specific order. An example of how to use these methods is shown in the [_BasicEA_](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/neuroEvolution/basicEA.hpp) class of the _NeuroEvolution_ experiment.


## init, epoch and init_next_pop

These three methods defined the core behaviour of the algorithm.

The _init_ method, as its name indicates, is called only one time at the beginning of the experiment. So, all the initialisation operations are meant to be implemented in this method. This method is the only pure virtual one of the EA class.

The _epoch_ method is called at the end of each generation or iteration. In an EA, the selection process and update of possible parameters (like in CMAES) should be implemented in this method. For a gradient descent based MLA, the gradient update should be implemented in this method. In BO, the gaussian processes are updated in this method.

The _init_next_pop_ is called at the beginning of each generation or iteration. In an EA, the replacement, crossover and mutations should be implemented in this method. And more generally, in an MLA, all operation related in updated an agent/robot should be implemented in this method.

You can find an example of the use of these three methods in the [_NSLC_](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/nslc/) experiment.


## is_finish, finish_eval and update

_is_finish_ method defines the ending condition of the experiment. The default criterion is a fixed number of generation or iteration.

_finish_eval_ method defines the ending condition of an evaluation. The default criterion is a fixed time in second. 

_update_ method is called after each evaluation. For an MLA without a population, this method is called just before the _epoch_ method. In this case, the only difference between _epoch_ and _update_ is:

* _update_ takes as argument the environment
* _update_ returns a boolean: if true the evaluation is done another time, otherwise the algorithm continues as normal.

In the case of a population-based MLA (EA), the update function is called after each individual evaluation.
So, this method is meant to retrieve information about the environment and to allow a reevaluation if necessary. The current individual may be modified before reevaluation. 

** Implement this method with caution when launching an experiment in parallel **