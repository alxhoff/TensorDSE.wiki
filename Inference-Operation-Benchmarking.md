# Tools

## Tensorflow benchmarking tool (x86, GPU and Coral)

### Modifications
To make it work with the Coral (at the time, maybe still not the case) a modification to the `benchmark_tflite_model.cc` is required. The modification makes the execution of the custom operations which house Coral compiled models to be executed using the TFlite interpreter. We want to modify the benchmarking code to also include these custom operations and as such we can take a similar approach to modifying TFlite to support these operations during normal execution. The file that needs to be modified can be found in the benchmarking folder. Note that these modifications are rough and have not been compiled/tested as it is not the original. Information from the Coral pages can be found [here](https://coral.ai/docs/edgetpu/tflite-cpp/#run-an-inference), this details how to use the Coral TPU to execute these custom instructions. The `edgetpu.h` must be included to give access to the API of the closed source Coral libraries. Some modifications to the Basil build config of the benchmarking tool might be required. 

### Purpose
Runs inference on a model passing in random inputs and generates times, memory consumption and FLOPS for each operation. Does not do TPU models on a layer-by-layer basis as the TPU model is compiled into one custom operations. This is why in the original work the TPU was benchmarked using models consisting of single layers.

## Workflow

- Create single layer models for each operation supported by each device, with different parameters (input size, kernel size etc.). See `models_creation.py` inside the `benchmarking/scripts` folder for the original script used. Also useful is the program `netron` for visualizing the created models.
- Compile models when necessary (Coral)
- Execute models on target hardware and save results in CSV format. The original scripts can be found on the `benchmark_tool` branch in the `scripts` folder.

## Data Analysis

### Ines

The original scripts from Ines can be found in [`Coral USB Benchmarking/Ines Original`](https://github.com/alxhoff/TensorDSE/tree/master/Coral%20USB%20Benchmarking/Ines%20Original). The original documentation is below.

Inside the `data_fitting` branch are some scripts for doing both data presentation as well as scripts to analyze the results. 

Namely:
- `type_impact.py` shows the performance impact of different input data types
- `bar_graphs.py` generates the figures from the original thesis
- `data_analysis.py` script that performs linear regression to generate the linear cost functions from the thesis
- `fit_to_surface.py` original attempt to create higher order cost functions (this will be key going forward!)

## Improvements
- Get more accurate models for communication overhead. Coral might offer some functionalities for doing this now or maybe the USB Linux subsystem can be leveraged to get accurate timing from the kernel.