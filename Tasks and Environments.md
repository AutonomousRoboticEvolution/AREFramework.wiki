# Tasks and Environments #

All the tasks and environments available in the framework are described with the following structure:

* *Environment Class*: description of the environment class features including the fitness function. **NOTE** Should not be confused *the name of the class* and *the name of the environment*. The first one is the actual name of the class where the second one is an attribute of class called *name* which can be use to identify the kind of environment.
* *Update function in EA class*: What should be implemented in the update function of the EA class. The update function is called after each evaluation.
* *Evaluation ending conditions*: the ending conditions of the task which should be implemented in the EA's finish_eval function. These ending conditions are added to the maximum evaluation time condition with an *or* operator.
* *Parameters*: the parameters of the environment class which should be defined in the parameters file.
* *Coppelia's Scenes*: The scenes available and meant for this particular class. All scenes can of course be used for any task.

## 1. Maze Navigation with a Beacon ##

The goal of this task is for a robot to reach a target at a particular position.

### 1.1 Environment Class ###

The environment class is called MazeEnv and this class can be found in *EAFramework/src/* and *EAFramework/include/ARE*. 
The MazeEnv class is initialised by loading a specific coppelia scene and the target coordinates. Then, e the beacon is placed and the tiled floor which can be flat or uneven is created.

The **fitness function** is F = 1 - ||Pf - Pt||/D where Pf is the final position of the robot, Pt the target position and D (=2.83) the diagonal of the arena.  


For novelty search the advised **behavioral descriptor** is the final position of the robot. Other can be used.

### 1.2 Update function in EA class ###

The MazeEnv class stores the final position and trajectory of the robot. So if you want to log it you have to pass it the individual class:

```C++
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_final_position(env->get_final_position());
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_trajectory(env->get_trajectory());
```
Like defined in the mnipes experiment.



### 1.3 Evaluation ending conditions ###

This task has two ending conditions:
1. If the robot reach the target within a certain radius defined as a target fitness
2. If the robot does not move after 10 seconds

These conditions are implemented in mnipes experiments' M_NIPES class' finish_eval function:

Condition 1:
```C++
float pos[3];
simGetObjectPosition(handle,-1,pos);
float tPos[3];
tPos[0] = settings::getParameter<settings::Double>(parameters,"#target_x").value;
tPos[1] = settings::getParameter<settings::Double>(parameters,"#target_y").value;
tPos[2] = settings::getParameter<settings::Double>(parameters,"#target_z").value;
double fTarget = settings::getParameter<settings::Double>(parameters,"#FTarget").value;
double arenaSize = settings::getParameter<settings::Double>(parameters,"#arenaSize").value;

auto distance = [](float* a,float* b) -> double
{
     return std::sqrt((a[0] - b[0])*(a[0] - b[0]) +
                    (a[1] - b[1])*(a[1] - b[1]) +
                    (a[2] - b[2])*(a[2] - b[2]));
};

double dist = distance(pos,tPos)/sqrt(2*arenaSize*arenaSize);
bool stop = dist < fTarget || drop_eval;
```

Condition 2:

```C++
float pos[3];
simGetObjectPosition(handle,-1,pos);

if(simGetSimulationTime() < 0.1){
    current_ind_past_pos[0] = pos[0];
    current_ind_past_pos[1] = pos[1];
    current_ind_past_pos[2] = pos[2];
    move_counter = 0;
}else{
    if(fabs(current_ind_past_pos[0] - pos[0]) > 1e-3 ||
       fabs(current_ind_past_pos[1] - pos[1]) > 1e-3 ||
       fabs(current_ind_past_pos[2] - pos[2]) > 1e-3)
          move_counter++;

    current_ind_past_pos[0] = pos[0];
    current_ind_past_pos[1] = pos[1];
    current_ind_past_pos[2] = pos[2];
}
bool drop_eval = simGetSimulationTime() > 10.0 && move_counter <= 10;
```

### 1.4 Parameters ###

* *#scenePath* **string** : path to the coppelia scene.
* *#target* **sequence_double** : coordinate of the target. default (0,0,0.05)
* *#flatFloor* **bool** : if true flat floor otherwise uneven floor. default true
* *#withBeacon* **bool** : if true with beacon. default true
* *#nbrOfWaypoints* **int** : size of the trajectory saved during evaluation. default 2
* *#arenaSize* **double** : size of the squared arena. default 2

## 2. Maze Navigation with Multiple Targets ##

The goal of this task is for a robot to reach any target in an arena.

### 2.1 Environment Class ###
This class is named MultiTargetMaze and can be found in *experiments/mnipes_multitarget*. 

**TODO** move this environment either in the common foder or in the simulation folder.

The name of the environment is *multi_target_maze*.

Similar to maze navigation with beacon except for:

This environmnent features several targets loaded from a file (examples in experiment/sim/ folder : *escape_targets*,*empty_targets*, *amphitheatre_targets*) with the following syntax: 
```
x y z
0.75 0.75 0.12 
0.5 -0.4 0.12
```

Each time the fitnessFunction function of the class is called, a counter is incremented (*currentTarget*) to use the next target for the next evaluation. When the all the targets have been used the counter is reinitialised to 0 and therefore restart from the first target.

If only one target is specified, this task is equivalent to the maze navigation with a beacon.

### 2.2 Update function in EA class ###
Similar to maze navigation with a beacon except for:

As the same is evaluated several time with different targets, a vector of task performance values has to be maintained in order to compute the final reward/fitness. This vector has to be cleared in the update function after the robot has been evaluated on all the targets.

Also this vector has to be filled after each evaluation. The easiest way is to do it in the setObjectives function of the EA. Like that:
```C++
void M_NIPES::setObjectives(size_t indIndex, const std::vector<double> &objectives){
    currentIndIndex = indIndex;
    std::dynamic_pointer_cast<M_NIPESIndividual>(population[indIndex])->add_reward(objectives[0]);
    population[indIndex]->setObjectives(objectives);
}
```
You can find a full example of this impplementation in the experiment called *mnipes_multitarget*.

### 2.3 Evaluation ending conditions ###
Same as maze navigation with a beacon.


### 2.4 Parameters ###
* *#scenePath* **string** : path to the coppelia scene.
* *#targets* **sequence_double** : list of target positions
* *#flatFloor* **bool** : if true flat floor otherwise uneven floor. default true
* *#withBeacon* **bool** : if true with beacon. default true
* *#nbrOfWaypoints* **int** : size of the trajectory saved during evaluation. default 2
* *#arenaSize* **double** : size of the squared arena. default 2

## 3. Obstacle Avoidance ##

The goal of this task is for a robot to visit as much as possible areas.

### 3.1 Environment Class ###

The class is named *ObstacleAvoidance* and can be found in *experiments/common*.

The name of the environment is *obstacle_avoidance*.

The **fitness function** of the task is : number of zone visited / 64. The arena is divided into squared zone of 25cm sided. During the evaluation the number of zone visited by the robot is counted.

*Alternative fitness function*: number of zone visited / (number of collisions * 64). This fitness is currently commented. It integrates also the number of collisions which is caped to 64. This fitness function put a heavy penalty to the collisions. When there is no collision, the first fitness function should be used.


For novelty search the advised **behavioral descriptor** is the binary matrix marking the visited zones by the robot. Other can be used.

### 3.2 Update function in EA class ###

Like for the maze environments the ObstacleAvoidance class stores the final position and the trajectory of the robot. Additionally, the class stores a matrix of the visited zones by the robot. For logging purposes these information should be passed to the individual. In mnipes it is done in the following way:
```C++
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_final_position(env->get_final_position());
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_trajectory(env->get_trajectory());
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_visited_zones(std::dynamic_pointer_cast<sim::ObstacleAvoidance>(env)->get_visited_zone_matrix());
```


### 3.3 Evaluation ending conditions ###

This task has only one aditional ending conditions from the maximum evaluation time. This conditions is the same as condition 2 *If the robot does not move after 10 seconds* described in section 1.3 for the maze navigation with a beacon. 

### 3.4 Parameters ###

* *#scenePath* **string** : path to the coppelia scene.
* *#flatFloor* **bool** : if true flat floor otherwise uneven floor. default true
* *#nbrOfWaypoints* **int** : size of the trajectory saved during evaluation. default 2
* *#arenaSize* **double** : size of the squared arena. default 2

**TODO** : add the size of the zones as a parameters

## 4 Exploration ##

The goal of this task is for a robot to explore as far as possible of its initial position.

### 4.1 Environment Class ###

The class is named *Exploration* and can be found in *experiments/common*.

The name of the environment is *exploration*.

Like the obstacle avoidance task, the arena is divided into squared zone of 25cm sided. The **fitness function** of the task is computed as follow: for each zone visited the distance to the initial position of this zone is added to a score and then divided by the maximum score possible. So, the zone further a way from the starting zone gives higher reward.

Additionally, the exploration task can use several arenas. In this case, the robot will be evaluated on each of the arenas and the final fitness will be the average of the fitness obtained on each scenes. 

For novelty search the advised **behavioral descriptor** is the binary matrix marking the visited zones by the robot. Other can be used.

### 4.2 Update function in EA class ###

Like for the maze environments the Exploration class stores the final position and the trajectory of the robot. Additionally, the class stores a matrix of the visited zones by the robot but unlike ObstacleAvoidance, the matrix contains the distance from the starting zone for each zone visited zero otherwise. For logging purposes these information should be passed to the individual. In mnipes it is done in the following way:
```C++
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_final_position(env->get_final_position());
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_trajectory(env->get_trajectory());
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_visited_zones(std::dynamic_pointer_cast<sim::ObstacleAvoidance>(env)->get_visited_zone_matrix());
```

### 4.3 Evaluation ending conditions ###

This task has only one aditional ending conditions from the maximum evaluation time. This conditions is the same as condition 2 *If the robot does not move after 10 seconds* described in section 1.3 for the maze navigation with a beacon. 

### 4.4 Parameters ###

* *#scenes* **sequence_string** : list of coppelia scenes name.
* *#flatFloor* **bool** : if true flat floor otherwise uneven floor. default true
* *#nbrOfWaypoints* **int** : size of the trajectory saved during evaluation. default 2
* *#arenaSize* **double** : size of the squared arena. default 2

**TODO** : add the size of the zones as a parameters

### 4.5 Coppelia Scenes ###


## 5 Foraging Task ##

The goal of this task is for a robot to pick up a small object with cylindric shape (barrel) and carry it to a target location.

### 5.1 Environment Class ###

The class is named *BarrelTask* and can be found in *experiments/common*.

The name of the environment is *barrel task*.

The **fitness function** is F = 1 - ||Pb - Pt||/D where Pb is the final position of the barrel, Pt the target position and D (=2.83) the diagonal of the arena.  

The robot is evaluated several times. Each time the barrel is placed at a different location. The final fitness value is the average of the fitness values obtain from each evaluation.

For novelty search the advised **behavioral descriptor** is the final position of the barrel.

### 5.2 Update function in EA class ###

Like for the maze environments the BarrelTask class stores the final position and the trajectory of the robot. Additionally, the class stores the barrel current position. For logging purposes these information should be passed to the individual. In mnipes it is done in the following way:
```C++
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_final_position(env->get_final_position());
std::dynamic_pointer_cast<M_NIPESIndividual>(ind)->set_trajectory(env->get_trajectory());
```

**TODO** Log the barrel final position 

### 5.3 Evaluation ending conditions ###

This task has only one aditional ending conditions from the maximum evaluation time. This conditions is the same as condition 2 *If the robot does not move after 10 seconds* described in section 1.3 for the maze navigation with a beacon. 

### 5.4 Parameters ###

* *#scenePath* **string** : path to the coppelia scene .
* *#targetPositions* **sequence_double**: the list of targets of the barrel.
* *#flatFloor* **bool** : if true flat floor otherwise uneven floor. default true
* *#nbrOfWaypoints* **int** : size of the trajectory saved during evaluation. default 2
* *#arenaSize* **double** : size of the squared arena. default 2

**TODO** : add the size of the zones as a parameters

### 5.5 Coppelia Scenes ###

## 6 Gradual Tasks ##