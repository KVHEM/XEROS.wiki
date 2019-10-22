The project implementation can be divided in certain groups and subgroups of actions. Each one contains some of the scripts in this git repository. The first time you will run the code you should start with the `create_dirs.R`, which will build all the directories not included in this repository. This script also installs all the packages needed for the project. Then, you can follow the workflow as presented below.

## Input data management

[Download data:](https://github.com/KVHEM/XEROS/tree/master/code/database/data_prep)

These scripts download and transform data to tidy format. They are saved as `.rds` files that can be found [here]().

[Validation:](https://github.com/KVHEM/XEROS/tree/master/data_valid)

Shiny scripts for the dataset validation. 

[Bias detection:](https://github.com/KVHEM/XEROS/tree/master/data_bias)

The _Validation_ step indicated substantial variance non-stationarities in Pauling dataset before 1900. Here we further analyze this bias. 
 
## Bias correction


