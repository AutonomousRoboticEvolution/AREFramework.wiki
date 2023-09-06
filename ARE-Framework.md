# Autonomous Robotic Evolution Framework

This page present globally what is this framework and then give a quick guide for the installation and running a simulated experiment.

## Introduction

The ARE Framework is an evolutionary robotic framework made within the [ARE project](https://www.york.ac.uk/robot-lab/are/). It is structured around an evolutionary algorithm structure allowing to evolve morphologies and optimise controllers. Currently, it is designed as a plugin to the V-REP simulator ([CoppeliaRobotics](https://www.coppeliarobotics.com)). 

The source code of this framework is splitted into 3 main part:

* EAFramework: The core code used by all the part of the framework. It contains the base class needed to implement an EA algorithm. Featuring the structure to implement any genetic algorithm, a wrapper to libcmaes, and an implementation of novelty search. 
* PhysicalER: All the base code related to experiments on real robot. This code is splitted into to part: ER_update and ER_generate. Update is used to execute the learning algorithm to optimise the controller on a real robot. Generate is used to iterate the EA.
* simulation: All the base code related to experiments in simulation. This part of the code is essentially organised around class deriving from the base class of the EAFramework. 

Addionally, a section called image_processing, gather specific code for the tracking of the robot in the real world.

Finally, a folder experiments gather all the experimental code (as much as in the scientific than in the software engineering meaning). This the "entry" point of the framework, where the experiments and the final algorithm are implemented. Both simulated and physical experiments are gather in this folder. This folder has two purposes: implementing the specific experiments needed for the research and developing new code that will be potentially integrated in the core part of the framework.

The following instruction is related to the master branch. After, having successfully installed the framework, you can refer to the next tutorial: [How to define an experiment within the ARE Framework (simulation only)](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Defining%20an%20experiment%20within%20the%20ARE%20Framework).

If you want to install the framework on a Raspberry Pi, please refer to this [page](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Installation%20on%20a%20Raspberry%20Pi).

## Documentation

The following pages are explanation of the components of the framework:

* [Parameters for simulation](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Obligatory%20parameters%20for%20experiments%20in%20simulation)
* [Interface for real experiments](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Interface%20for%20real%20experiments)
* [Automatic image and video capturing of body plans](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Automatic%20image%20and%20video%20capturing%20of%20body%20plans)
* [Tasks and Environments available](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Tasks%20and%20Environments)
* [CoppeliaSim Environments](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/CoppeliaSim%20Environments)
* [CoppeliaSim Models](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/CoppeliaSim%20Models)
* [Robot arm trajectory optimization](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Robot%20Arm%20Trajectory%20Optimization)


## Required software

Preferably use Ubuntu 18.04 or 20.04 as OS

Mandatory dependencies:

* V-REP 3.6.2 - [link](https://www.coppeliarobotics.com/files/V-REP_PRO_EDU_V3_6_2_Ubuntu18_04.tar.xz)
* libdlibxx - [link](https://github.com/m-renaud/libdlibxx)
* Boost ([link](https://www.boost.org/doc/libs/1_66_0/more/getting_started/unix-variants.html)) equal or greater than 1.77.
* Eigen 3 (apt package libeigen3-dev)
* TBB - (apt package libtbb-dev)

Dependencies for Morphogenesis and HyperNEAT

* Polyvox - [link](https://github.com/portaloffreedom/polyvox) 
* MultiNEAT -  [link](https://github.com/ci-group/MultiNEAT)

Dependencies for learning 

* LIBCMAES - [link](https://github.com/LeniLeGoff/libcmaes)
* NN2 (please put this code in modules) - [link](https://github.com/LeniLeGoff/nn2)

Dependencies for physical environment (tracking and communicating to pi):

* OpenCV (sudo apt install libopencv-dev)
* zeroMQ (details on installing below)

## Installation

### Simulation only
If you follow the instructions of this section only, the framework will work only in simulation.

Install the libraries available via aptitude :
```
sudo apt install libboost-all-dev libeigen3-dev libtbb-dev git cmake
```

Install Boost 1.77
```
wget https://boostorg.jfrog.io/artifactory/main/release/1.77.0/source/boost_1_77_0.tar.gz
tar -xvf boost_1_77_0.tar.gz
cd boost_1_77_0
./bootstrap.sh
./b2 install --prefix=<where you want to install it, typically /usr/local, run with sudo in this case>
```

Install V-REP 3.6.2:
```
wget https://www.coppeliarobotics.com/files/V-REP_PRO_EDU_V3_6_2_Ubuntu18_04.tar.xz
tar -xvf V-REP_PRO_EDU_V3_6_2_Ubuntu18_04.tar.xz
```

Install MutliNEAT :
```
git clone https://github.com/ci-group/MultiNEAT.git
cd MultiNEAT
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local  .. # you can install somewhere else if you'd like, but this is default
make 
sudo make install
```

Install Polyvox :
```
git clone https://github.com/portaloffreedom/polyvox.git
cd polyvox && mkdir build
cd build
cmake  ..
make && sudo make install
```

Install libdlibxx :
```
git clone https://github.com/m-renaud/libdlibxx.git
cd libdlibxx
mkdir build && cd build
cmake ..
make && sudo make install
```

Install LIBCMAES
```
git clone https://github.com/LeniLeGoff/libcmaes.git
cd libcmaes
mkdir build && cd build
cmake ..
make && sudo make install
```

Install NN2
```
git clone https://github.com/LeniLeGoff/nn2
```
This library has headers only, so there is no need to be compiled or installed. 
And this is a module of the framework

### Additional package for physical experiment.
Skip this part if you want to install the framework only for simulation

Install zeroMQ:
For Ubuntu 20.04:
```
sudo apt install libzmq5 libzmq3-dev libzmqpp-dev
```

For Ubuntu 18.04:
From apt:
```
sudo -i
echo "deb http://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-stable/xUbuntu_18.04/ ./" >> /etc/apt/sources.list
wget https://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-stable/xUbuntu_18.04/Release.key -O- | apt-key add
apt update
apt install libzmq3-dev libzmqpp-dev
```
From source:
```
git clone https://github.com/zeromq/libzmq
mkdir libzmq/build
cd libzmq/build
cmake ..
sudo make -j4 install

git clone https://github.com/zeromq/cppzmq
mkdir build
cd build
cmake ..
sudo make -j4 install
```


### The framework

The framework has compilation options you can pass to cmake:

* VREP_FOLDER: the path to V-REP simulator if using V-REP 3.6.2
* COPPELIASIM_FOLDER: the path Coppelia simulator if using CoppeliaSim 4.2.0
* ONLY_SIMULATION: (0|1) whether to compile only for simulation
* ONLY_PHYSICAL: (0|1) whether to compile only for real experiment
* RASPBERRY: (0|1) compile on a raspberry pi. Will compile only the part needed to control a ARE robot or Thymio
* WITH_NN2: (0|1) if using the NN2 headers library

Download and install the framework:
```
git clone git@bitbucket.org:autonomousroboticsevolution/evolutionary_robotics_framework.git
cd evolutionary_robotics_framework
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/your/library/folder -DCOPPELIASIM_FOLDER=/home/yourusername/CoppeliaSim ..
make install
```

If nn2 is needed
```
cd /framework/folder/modules
ln -s /path/to/nn2 #this will create a symbolic link to nn2
echo 'add_subdirectory(nn2)' >> CMakeLists.txt
cd /framework/folder/build/
cmake -DWITH_NN2=1 ..
make install
```

If you would like to use CLion IDE with this project please follow the instructions in the [report](https://www.overleaf.com/8988212588bdkjhpfdtckz).

## How to launch an experiment

You can launch experiments in two different ways: in sequential or parallel mode. The sequential mode is for launching sequential experiments only, it is meant to be a debug mode. The parallel mode is for launching several simulator instances and thus launch an experiment in parallel.

### Sequential Mode

```
cd v_rep_folder
./are_sim.sh simulation -h -g/path/to/exp/parameters/file/parameters.csv
```
-h option is for headless, which means without a GUI. The parameters file is a csv file in which all the parameters of your experiment are written. You can find an example [here](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/src/restruct_refact/EvolutionVREP/experiments/hyperneat/parameters.csv).
All the logs of your experiment are stored in a folder named after the name of your experiment (specified in the parameters file) and the date of its launch. This folder is itself in the repository folder you specified in the parameters file.

Be sure that the parameter #instanceType is set at 0 in the parameter file (parameters.csv)

### Parallel Mode
```
cd are_framework_folder/simulation/Cluster
python3 run_cluster.py N --vrep vrep_folder/are_sim.sh --client are_framework_folder/build/simulation/ERClient/are-client --params /path/to/exp/parameters/file/parameters.csv --port-start PORT-START --xvfb (0|1)
```
N corresponds to the number of simulator instances you want to launch which should not be greater than the number of core. PORT_START will be the communication port of the first simulator instance, then PORT_START + 1 will the port for the second instance and so on.
the --xvbf option is to be set at 1 if you launch your experiment through ssh. This script will launch N simulator instance and a client process which handles the experiment.

Like in local mode, all the logs of your experiment are stored in a folder named after the name of your experiment (specified in the parameters file) and the date of its launch. This folder is itself in the repository folder you specified in the parameters file.
As well, you have log files corresponding to the outputs of the client and all the simulator instances stored where you launched your experiment. This files are named client_<date> for the client output and sim_<nb-instance>_<date>.

Be sure that the parameter #instanceType is set at 1 in the parameter file (parameters.csv)

### Selecting the appropriate plug-in (If ONLY_SIMULATION = 0 and If ONLY_PHYSICAL = 0)

```
./are_sim.sh VARIABLE -h -g/path/to/exp/parameters/file/parameters.csv
```

VARIABLE can take only one of two values: *simulation* and *generate*. *Simulation* launches the normal plug-in to run experiments in simulation. *Generate* launches the plug-in to generate the [blueprint](https://bitbucket.org/autonomousroboticsevolution/evolutionary_robotics_framework/wiki/Blueprint%20specification) and mesh file for the robot to be manufactured in the Robot Fabricator. 


### York Viking Cluster
Load modules:
```
module load toolchain/foss/2018b
module load tools/nano 
module load devel/CMake
module load devel/Boost/1.66.0-foss-2018a
module load math/Eigen/3.3.7
module load lib/tbb/2019_U9-intel-2018b
module load compiler/GCCcore/9.3.0
```
```
export PolyVox_DIR=/users/username/scratch/polyvox/build/include/
```
How to compile:
In the directory of evolutionary_robotics_framework:
```
mkdir build 
cmake -DCMAKE_INSTALL_PREFIX=/users/username/scratch/V-REP_PRO_EDU_V3_5_0_Linux/ -DVREP_FOLDER=/users/username/scratch/V-REP_PRO_EDU_V3_5_0_Linux ..
make 
```
To run in local node:
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/users/username/scratch/V-REP_PRO_EDU_V3_5_0_Linux:/users/username/scratch/vrep/lib:/users/username/scratch/include:/users/username/scratch/vrep/include:/users/username/scratch/V-REP_PRO_EDU_V3_5_0_Linux/lib
cd /users/username/scratch/V-REP_PRO_EDU_V3_5_0_Linux
xvfb-run -a -s "-screen 0 1024x768x24" ./vrep.sh -h -g/users/username/scratch/evolutionary_robotics_framework_2/EvolutionVREP/experiments/hyperneat/parameters.csv
```

To run in batch mode:
```
nano parameters.csv
./submit.sh
nano exampleJob.job
sbatch exampleJob.job
```

## Frequently Asked Questions (FAQ)

* *Why V-REP (Coppelia sim) is not loading the plugin?* - Make sure if you have installed the libraries in a custom path to link. 
```
export LD_LIBRARY_PATH=/home/yourusername/VREP/lib # or where you set DCMAKE_INSTALL_PREFIX to, if different
```
* *Why the evolutionary process is not running properly?* - Make sure you have selected the appropriate instance type (parallel or sequential mode). In the parameter file, you have the #instanceType parameter which can be set as 0 (sequential) or 1 (parallel)