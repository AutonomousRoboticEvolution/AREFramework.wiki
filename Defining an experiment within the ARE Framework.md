# Defining an experiment within the ARE Framework

## Experiments Available

The following experiments are available:

* [NeuroEvolution :](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/experiments/neuroEvolution/) A simple evolutionary algorithm optimising the parameters of a fixed network.
* [nipes :](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/experiments/nipes/) This experiments run NIP-ES to optimise an neural network controlling a robot with a fix morphology.
* [mnipes_v2 :](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/experiments/mnipes_v2/) This experiments is an implementation of MELAI (Morpho-Evolution with Learning using Archive Inheritance). This the second version of this algorithm. It featured two nested optimisation process: Morpho-evolution algorithm evolving CPPN to generate the body-plan of the robots and NIP-ES optimising the controllers for each robot. This is an asynchronous algorithm which means there is no generation, after the initial population trained and evaluated, as soon as one robot is finished to be trained a new robot is generated. 
* [visualization :](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/experiments/visualization/) This is utility experiments to visualize robots produced by mnipes or nipes. It can be used to either replay an evaluation with a specific pair of body-plan and controller or just visualize a specific body-plan.
* [physical_melai :](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/experiments/physical_melai/) This experiment is the implementation of MELAI to work on physical robot. It is meant to be used with the ARE robot fabricator and the ARE tracking system.
* [physical_update :](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/experiments/physical_update/) This experiment is running a specific or a random controller on a real robot. This is a tool to test a robot design.

## Organisation of the experiment folder

Any new experiment *have to* be added in the experiment folder as a new folder. The specific source and header files to the experiment will be added in this folder. In addition, three existing folders are present :

* _common folder_: All source code which is common to several experiments may be put in this folder. All codes present in this folder are candidates to be added to the core framework in future iterations.
* _script folder_: This folder contain scripts to analyse the data and generate plot from the output of the experiments.

## How to define an experiment

As an example, for this tutorial, we will explain how the neuroEvolution experiment have been defined.

First and foremost, create a new folder in the [experiment](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/) folder in which you will put all the sources of your new experiment. In our case, it is called [neuroEvolution](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/neuroEvolution/).

Then, to define a new experiment you have to :

*  Define the new components of your experiment by defining new classes which inherit from the base class of the framework
*  Define the factories
*  Define the Logging class (if needed)
*  Write a CMakeLists.txt file to install your experiment
*  Write the parameter file.

### Defining new components

Experiments of the ARE framework has six essential components:

* [the evolutionary algorithm (EA)](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/EA%20class%20:%20Evolutionary%20Algorithm)
* [the morphology](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Individual,%20Morphology%20and%20Controller)
* [the controller](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Individual,%20Morphology%20and%20Controller)
* [the individual](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Individual,%20Morphology%20and%20Controller)
* [the controller or morphology genome](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Genome%20class)  
* [the environment](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Environment%20class) 

The _NeuroEvolution_ uses components already available in the framework : _FixedMorphology, NN2Controller, NN2Individual, and MazeEnv_. And it has a custom EA called _baseEA_ defined in _basicEA.cpp_ and _basicEA.hpp_. You can find them in the folder [neuroEvolution](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/neuroEvolution)



_TO DO: add a detailed explanation of each of these components_

### Defining the factories

You have to define 3 factories :

- the environment factory
- the EA factory
- the Logging factory

The factories of the neuroEvolution experiment are defined in the file [factories.cpp](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/neuroEvolution/factories.cpp).

The environment factory :

```
extern "C" are::Environment::Ptr environmentFactory
    (const are::settings::ParametersMapPtr& param)
{
    are::Environment::Ptr env(new are::MazeEnv);
    env->set_parameters(param); //Assigned parameters
    return env;
}
```


The EA factory : 

```
extern "C" are::EA::Ptr EAFactory(const misc::RandNum::Ptr &rn, const are::settings::ParametersMapPtr &st)
{
    are::EA::Ptr ea;
    ea.reset(new are::BasicEA(st)); Assigned parameters
    ea->set_randomNum(rn); //Initialised the random number generator
    return ea;
}
```

For both EA and Environment factories, a new object of the specific type is instantiated and returned. Of course, some properties can be modified trough setters of the object before being returned.

The Logging factory :

```
extern "C" void loggingFactory(std::vector<are::Logging::Ptr>& logs,
                               const are::settings::ParametersMapPtr &param)
{
    std::string fit_log_file = are::settings::getParameter<are::settings::String>(param,"#fitnessFile").value;
    are::FitnessLog::Ptr fitlog(new are::FitnessLog(fit_log_file));
    logs.push_back(fitlog);

    std::string eval_time_log_file = are::settings::getParameter<are::settings::String>(param,"#evalTimeFile").value;
    are::EvalTimeLog::Ptr etlog(new are::EvalTimeLog(eval_time_log_file));
    logs.push_back(etlog);

    std::string behav_desc_log_file = are::settings::getParameter<are::settings::String>(param,"#behavDescFile").value;
    are::BehavDescLog<are::NN2Individual>::Ptr bdlog(new are::BehavDescLog<are::NN2Individual>(behav_desc_log_file));
    logs.push_back(bdlog);

    are::NNParamGenomeLog::Ptr nnglog(new are::NNParamGenomeLog);
    logs.push_back(nnglog);
}
```
For the logging, each logging class needed are instantiated and then added to the vector _logs_.


** _Each factories have a specific prototype and name which have to be followed otherwise your code will not work properly._ **


### Defining the logging class

In the _neuroEvolution_ example all the logging class are already available in the framework. But sometimes an experiment needs custom logging. In this case, new classes have to be defined.

A typical log class is defined as follow : 
```
class FitnessLog : public Logging
{
public:
    FitnessLog(const std::string &file) : Logging(file,true){} //Logging at the end of the generation
    void saveLog(EA::Ptr & ea);
    void loadLog(const std::string& logFile){}
};
```
The constructor can take the name of the log file and a boolean as argument. If the boolean is true the saveLog function will be called at the end of each generations, otherwise it will be called after each evaluation. The name of the log file is optional.

The saveLog function will contain the implementation of the log's writing. 

You can find an example of a custom logging class in the _nipes_ experiments : [NIPESLoggings.cpp](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/experiments/nipes/NIPESLoggings.cpp) and [NIPESLoggings.hpp](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/experiments/nipes/NIPESLoggings.hpp)

_The loadLog is not usable. It is here for future development_ 


### Parameters

The parameters of your experiment have to be set in a .csv file. You can find an example [here](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/neuroEvolution/parameters.csv).

The parameters file has the following format :`#<name>,<type>,<value>`

You can find the mandatory parameters for the experiments [here](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Obligatory%20parameters%20for%20experiments%20in%20simulation)


** *Be careful of the type of your parameters! If the type specified in this file does not correspond to the one loaded, the program will crash with a segfault!* **


### Install the Experiment

First, you have to write a CMakeLists.txt in your experiment folder. You can follow the example of the neuroEvolution experiment [CMakeLists.txt](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/master/EvolutionVREP/experiments/neuroEvolution/CMakeLists.txt).

The CMakeLists.txt can look like this :
```
cmake_minimum_required(VERSION 3.0)

add_definitions(-DEIGEN3_ENABLED)

set(INCLUDE     
    "${VREP_FOLDER}/programming/include"
    "../common/"
    "../../modules"
    "/usr/include/eigen3/")

add_library(neuroEvolution SHARED
    basicEA.cpp
    factories.cpp)
target_include_directories(neuroEvolution PUBLIC ${INCLUDE})
target_link_libraries(neuroEvolution ER_library)

install(TARGETS  neuroEvolution DESTINATION lib)
install(DIRECTORY . DESTINATION include/neuroEvolution FILES_MATCHING PATTERN "*.hpp" PATTERN "*.h" ) #this line is optional, but it is conveniant to install the shared lib of the experiment for accessibility purpose.
```
Then, you have to add in the CMakeLists.txt of the experiment folder this line :
`add_subdirectory(exp_name)`

Finally, you just have to run the following commands :
```
cd <the root folder of ARE framework>
mkdir build #if the build folder does not exist yet
cd build
cmake -DCMAKE_INSTALL_PREFIX=where/you/want/to/install ..
make && make install # add sudo to the make install if the install prefix is /usr/local/
export LD_LIBRARY_PATH=where/you/want/to/install/lib
``` 

### Launch the experiment

```
cd v_rep_folder
./are_sim.sh simulation -h -g/path/to/exp/parameters/file/parameters.csv
```