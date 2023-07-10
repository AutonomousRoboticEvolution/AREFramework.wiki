Please find below a list of the mandatory parameters for **all** experiments in hardware:


```c
#experimentName,string,NAME
#expPluginName,string,/file/path/to/plugin/libNAME.so
#repository,string,/file/path/to/plugin/repository

#seed,int,INT
#verbose,bool,BOOL

#envType,int,INT
#arenaSize,double,DOUBLE
#timeStep,float,0.1 "This value has to be 0.1"
#maxEvalTime,float,INT

#cameraPipe,string,tcp://192.168.2.248:5557

#debugDisplayOnPi,bool,1
#debugLEDsOnPi,bool,0
#useArucoAsInput,bool,0
#proximalJointCurrentLimitTensOfMilliAmps,int,65
#distalJointCurrentLimitTensOfMilliAmps,int,65
#wheelOrganCurrentLimitTensOfMilliAmps,int,33
```