# Description

When mapping a Neural Network (NN) onto a heterogeneous device, ie. a device with more than one execution unit, eg. TPU, GPU, CPU, one must find an optimal (or highly optimal) mapping that dictates which inference operation should be executed where and when. To perform this mapping the [OpenDSE](https://github.com/SDARG/opendse) framework was used for performing the Y-graph mapping.

# Optimization Frameworks

[Opt4J](https://github.com/SDARG/opt4j)

[OpenDSE](https://github.com/SDARG/opendse)

# Running The Code

The code is built to be built using Java11 and Gradle6, from the AUR packages `extra/jdk-openjdk` and `aur/gradle6`.

## Building

From within the [TensorDSE folder](https://github.com/alxhoff/TensorDSE/tree/master/Mapping%20DSE/TensorDSE) execute `gradle6 run` to build and then run the code, to only build run `gradle6 build`.

## Running

The code is run as mentioned above using `gradle6 run` but one will need to pass the required command line arguments to the code. 

For example

`gradle6 run --args="--crossover 0.5 --populationsize 200 --parentspergeneration 80 --offspringspergeneration 50 --generations 300 --modelsummary this/is/a/model/summary/location --costfile src/main/resouces/costfiles/costs2910.csv --resultsfile outputfilename.csv"`

### Arguments

# Original Proof of Concept Thesis by [Ines Ben Hmidda](https://github.com/Inesbenhmida)

[Thesis Report](thesis_report_inesbenhmida.pdf)

# Original Instructions

[Ines' Notes](Ines'-Notes)

# Running Original Code

The original code from Ines can be found in the folder [InesDSE](https://github.com/alxhoff/TensorDSE/tree/master/Mapping%20DSE/InesDSE) which can be run using `gradle6`.

## Building
`gradle6 build`

## Running
`gradle6 run`

### Arguments

Examples can be found in the scripts from Ines [tests_mobilenet.sh](https://github.com/alxhoff/TensorDSE/blob/master/Mapping%20DSE/InesDSE/tests_mobilenet.sh) and [testsh_example_model.sh](https://github.com/alxhoff/TensorDSE/blob/master/Mapping%20DSE/InesDSE/testsh_example_model.sh).

`gradle6 run -Dexec.args=$MODEL_SUMMARY_CSV $COST_FILES_FOLDER $RESULTS_FILE $GEN_COUNT $POPULATION_SIZE $PARENTS_PER_GENERATION $OFFSPRING_PER_GENERATION $CROSS_RATE`

# Overhauled DSE Code

This can be found in the folder [TensorDSE](https://github.com/alxhoff/TensorDSE/tree/master/Mapping%20DSE/TensorDSE)