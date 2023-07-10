# Data logging #

All the default data logged is described on this page with the following file structure:

* parameters.csv
* fitnesses.csv
* MD_Cart_WDH.csv
* morphGenome_GEN_ID.csv
* ctrlGenome_GEN_ID.csv

## 1. parameters.csv ##

This file is a copy of the parameters used to run the experiments.

## 2. fitnesses.csv ##

This data logs the progression for each objective in the experiment. Each row represents a new generation of robots. As for the columns:

1. The first column indicates the number of generations.
2. The second column indicates the population size.
3. The third column represents the number of objectives (N).
4. For each individual N column where represent the value achieved for each objective.

## 3. MD_Cart_WDH.csv ##

This file logs the physical features of each body plan. Each row represents a different body plan. As for the columns:

1. The first column represents the generation number.
2. The second column represents the robot number.
3. The third column represents the width of the robot (multiply by 0.55).
4. The fourth column represents the depth of the robot (multiply by 0.55).
5. The fifth column represents the height of the robot (multiply by 0.55).
6. The sixth column represents the number of voxels used by the robot (multiply by 1728).
7. The seventh column represents the number of wheels (multiply by 16).
8. The eighth column represents the number of sensors (multiply by 16).
8. The ninth column represents the number of joints (multiply by 16).
9. The tenth column represents the number of casters (multiply by 16).

## 4. morphGenome_GEN_ID.csv ##

This is the genome for the body plan.

## 5. ctrlGenome_GEN_ID ##

This is the genome for the controller.