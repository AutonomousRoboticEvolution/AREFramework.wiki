# Parallel Computing in the ARE Framework

The ARE Framework permit to parallelized the evaluations of multiple individuals using several simulator instances. The approach used in the framework is multi-process one. Each simulator is a process and a main process called client is used as a conductor

The main algorithm is running on the client process and distributes the individuals of the current population across the different simulators.

![client_server_system.jpg](https://bitbucket.org/repo/Mrpk74e/images/3395818729-client_server_system.jpg)