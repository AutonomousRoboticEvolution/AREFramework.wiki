Please find below a list of the mandatory parameters for **all** experiments in simulation:


```csv

#experimentName,string,NAME
#expPluginName,string,/file/path/to/plugin/libNAME.so
#repository,string,/file/path/to/plugin/repository

#seed,int,INT
#verbose,bool,BOOL
#instantType,int,INT "0 for sequential, 1 for parellel"

#envType,int,INT
#arenaSize,double,DOUBLE
#timeStep,float,0.02 
#ctrlUpdateFrequency,double,0.1
#maxEvalTime,float,INT

#isSegmentedRobot,bool,0 "This value must be zero"
#isCPPNGenome,bool,BOOL
#maxNbrOrgans,int,8 "This values must to be eight"
#saveBlueprint,bool,BOOL
#isExportModel,bool,BOOL
#isScreenshotEnable,bool,BOOL

#isWheel,bool,BOOL
#isSensor,bool,BOOL
#isJoint,bool,BOOL
#isLeg,bool,BOOL
#isCaster,bool,BOOL

#killWhenNotConnected,bool,0
#shouldReopenConnections,bool,0
#waitForAllInstances,bool,0
#updateSimulatorList,bool,0

```


Parameters for the MNIPES V2 experiments:

```csv
#evaluationOrder,int,3
#synchronicity,float,0.

#scenePath,string,/home/le_goff/git/evolutionary_robotics_framework/simulation/models/scenes/ARE_arena.ttt
#modelsPath,string,/home/le_goff/git/evolutionary_robotics_framework/simulation/models/
#repository,string,/home/le_goff/are-logs
#bootstrapFolder,string,None <or a path to a bootstrapFolder

#computeEvolvability,bool,0 "0 for normal experiment, 1 to compute the evolvability, to be used with the seedMorphGenome parameter and evaluationOrder set to 0"
#seedMorphGenome,string,None "None if not in use otherwise path to the a morph genome"
#oldExperimentFolder,string,None "None if not in use otherwise to a previous experiment archive"
#bootstrapFolder,string,None "None if not in use otherwise path to a previous experiment archive"

#fitnessFile,string,fitnesses.csv
#morphDescFile,string,morph_descriptors.csv
#genomesPoolFile,string,genomes_pool.csv
#bestGenomesInfoFile,string,morph_genomes_info.csv

#envType,int,0 (phototaxis); 1 (exploration fixed reward); 2 (multi-target), 3 (exploration proportional reward); 4 (Foraging); 5 (gradual tasks)
#envListFile,string,/home/le_goff/git/evolutionary_robotics_framework/simulation/models/scenes/gradual_env_test <for gradual tasks only
#scenes,sequence_string,shapes_exploration.ttt <for exploration only
#arenaSize,double,2.
#targetPosition,sequence_double,0.75;0.75;0.12
#targets,sequence_double,0.75;0.75;0.12;-0.75;-0.75;0.12;0.75;-0.75;0.12 <for multi-target only
#initPosition,sequence_double,0;0;0.12

#inputNoiseLevel,double,0
#outputNoiseLevel,double,0
#maxVelocity,double,6.
#MaxWeight,float,1.0
#NNType,int,2
#NbrHiddenNeurones,int,6
#UseInternalBias,bool,1
#useControllerArchive,bool,1
#reloadController,bool,0
#jointControllerType,int,2

#populationSize,int,25
#maxEvalTime,float,60
#maxNbrEval,int,40000 
#fitnessType,int,0
#withCrossover,bool,1
#tournamentSize,int,4

#cmaesSmallNbrEval,int,200
#cmaesLargeNbrEval,int,200
#cmaesPopSize,int,10
#cmaesMaxPopSize,int,40
#CMAESStep,double,1.
#FTarget,double,0.05
#elitistRestart,bool,0
#withRestart,bool,1
#incrPop,bool,1
#lengthOfStagnation,int,20
#kValue,int,1
#noveltyThreshold,double,0.9
#archiveAddingProb,double,0.4
#noveltyRatio,double,1.
#noveltyDecrement,double,0.05

#nbrWaypoints,int,180
#populationStagnationThreshold,float,0.05
#withBeacon,bool,1


#descriptor,int,0

#withTiles,bool,1
#flatFloor,bool,1

                                                                                                                                                                                                
```