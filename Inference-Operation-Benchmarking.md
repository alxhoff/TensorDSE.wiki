# Tensorflow Benchmarking (x86, GPU and Coral)

The first step taken was to create a way of splitting a `tflite model` into its individual operations. Such that each operation is recreated as a single model/layer that contains the input and output tensors corresponding to its position in the original model.

With use of the [flatbuffers compiler](https://google.github.io/flatbuffers/index.html#flatbuffers_overview), we are able to generate a group of python helper classes that are callable during runtime. They allow us to retrieve information regarding the model which we wish to obtain our single operation models from. With use of  `flatc --python schema.fbs <model>.tflite` the helper classes are placed within a folder called tflite and can be called at runtime if imported correctly.

The main purpose of `convert.py` located at `benchmarking/usb_analysis/` was to fulfill this objective. It receives as an input a tflite model and through the already generated python helper classes from `flatc`, splits this model into single layer/operation models. 
```
    convert.py [ -t <target> ][ -c <count> ]
    -t or --target
        Target input tflite model to be processed and splitted.
        default: models/source/MNIST.tflite

    -c or --count
        Used in the tflite deployment that may occur directly after conversion.
        With count it is set the number of deployments done.
        default: 1
```
After the helper methods are imported, the script will go through all Operations within the model and call onto their respective processing functions that will in effect recreate this operation and convert it into a single tflite model. 

Afterwards it will directly compile all recreated single models onto the `edgetpu_compiler`, whose default location will be a docker with a debian image by the name of `debian-docker` (yes, very creative), then finally copy them back to the designated folder at `models/compiled`.

Finally it will deploy these newly converted models both to the `edge` and `cpu` and store their results at `results/edge` and `results/cpu` respectively. The name of the file with the inference results will be `Results.csv` and will be placed within a folder named after the model that has been deployed.

At the end of the deployment, meaningful stats are retrieved from the results, such as their probability density function, mean, standard deviation, etc. The stat results will be located at `results/cpu` or `results/edge`, each corresponding to the respective hardware the model was deployed to, with the name `Analysis.csv`.

## Original (Ines)

### Modifications
To make it work with the Coral (at the time, maybe still not the case) a modification to the `benchmark_tflite_model.cc` is required. The modification makes the execution of the custom operations which house Coral compiled models to be executed using the TFlite interpreter. We want to modify the benchmarking code to also include these custom operations and as such we can take a similar approach to modifying TFlite to support these operations during normal execution. The file that needs to be modified can be found in the benchmarking folder. Note that these modifications are rough and have not been compiled/tested as it is not the original. Information from the Coral pages can be found [here](https://coral.ai/docs/edgetpu/tflite-cpp/#run-an-inference), this details how to use the Coral TPU to execute these custom instructions. The `edgetpu.h` must be included to give access to the API of the closed source Coral libraries. Some modifications to the Basil build config of the benchmarking tool might be required. 

### Purpose
Runs inference on a model passing in random inputs and generates times, memory consumption and FLOPS for each operation. Does not do TPU models on a layer-by-layer basis as the TPU model is compiled into one custom operations. This is why in the original work the TPU was benchmarked using models consisting of single layers.

### Workflow

- Create single layer models for each operation supported by each device, with different parameters (input size, kernel size etc.). See `model_creation.py` inside the [`Inference Operation Benchmarking`](https://github.com/alxhoff/TensorDSE/tree/master/Inference%20Operation%20Benchmarking) folder for the original script used. Also useful is the program `netron` for visualizing the created models.
- Compile models when necessary (Coral)
- Execute models on target hardware and save results in CSV format. The original scripts can be found on the `benchmark_tool` branch in the `scripts` folder.

# Data Analysis

## Original (Ines)

_The original scripts from Ines can be found in [`Coral USB Benchmarking/Ines Original`](https://github.com/alxhoff/TensorDSE/tree/master/Coral%20USB%20Benchmarking/Ines%20Original). The original documentation is below._

There are some scripts for doing both data presentation as well as scripts to analyze the results.

Namely:
* `type_impact.py` shows the performance impact of different input data types
* `bar_graphs.py` generates the figures from the original thesis
* `data_analysis.py` script that performs linear regression to generate the linear cost functions from the thesis
* `fit_to_surface.py` original attempt to create higher order cost functions (this will be key going forward!)