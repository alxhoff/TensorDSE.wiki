# Creation Application Graph

`dump_ops_test.py` on the `summarize_graph` branch generates CSV data defining the model's layers and layer parameters. Example output can be found on the `optimization` branch in `OptimizationTensorflow/src/main/resources/model_summaries` which is where they are also read in from in the Java program.

## CSV columns

### task_name

Operations for a layer

### task_type

Elementary operation information

### task_inputs

Gives the input task_names to the current task_name

### output_tensor_shape

Output tensor shape for current task

## Recreating model application graph 

Recreating the model and the intermediate inter-layer tensor sizes is done by stepping backwards from the model output, using the `task_inputs` and the corresponding `output_tensor_shape`s for the inputs, setting the input size as the as the largest of these inputs.

## DSE Java integration

Read in in `FullSpecDef.java` as the `modelsummary`

# Running Optimization

## Script for automated runs

The script in the `optimization` branch `testsh_example_model.sh` will run multiple runs, given EA parameters of the specified model, given by its summary CSV and the cost models found in `OptimizationTensorflow/src/main/resources/costfiles`. The cost files store the costs for all the required operations of a model.

### Costfiles

Tells the operation name, the target hardware, type, the threads/shaves, first co-efficient(a) and second co-efficient(b) given the linear regression function of y = ax + b.

# Building

`grade run` from inside the OptimizationTensorflow.

# Files

## `OptimizationTensorflow.java`

~main

## `ExternalEvaluator.java`

Implements the evaluator used in the EA, using the sum of the cost functions for each mapped operation. Taking the costs from the provided costfile.

## `ExternalEvaluator2obj.java` 

Work in progress for a multi-objective evaluator.

## `FullSpecDef.java`

"Full specification definition", contains the application graph, the architecture (inc comms), and possible mappings (mapping constraints).

## `OpCosts.java`

Generates cost hashtable from CSV costfile. Comm costs (line 49) are taken as the minimum (simplest version of operation) execution times