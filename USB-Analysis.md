# Benchmarking Google's Coral Edge TPU - USB Analysis
## Project Structure
```
Located at benchmarking/usb_analysis

├── analyze.py         (Executable)
├── cmpile.py          (Executable)
├── convert.py         (Executable)
├── deploy.py          (Executable)
├── docker.py          (Library)
├── models/            (Directory - Contains sub-folders with different models)
├── parse.py           (Not Implemented Fully - JSON Alternative to Python Helper Methods)
├── plot.py            (Executable)
├── results/           (Directory - Contains sub-folders with results from different stages)
├── schema/            (Directory - Contains schema.fbs)
├── shark.py           (Executable)
├── tflite/             (Directory - Contains schema generated python helper methods)
└── utils.py           (Library)
```

## Purpose
Within the broader context of the Project, we are searching for the optimal mapping/path to distribute the inference of a ML model across heterogeneous devices. This work had two main objectives: 
- To split a input tflite model into single operation models, compile and deploy them onto Google's Coral Edge TPU.
- To obtain more precise results regarding a model's inference by analyzing the USB traffic that occurs during its deployment onto Google's Coral Edge TPU.

## Implementation
### Model Splitting
The first step taken was to create a way of splitting a `tflite model` into its individual operations. Such that each operation is recreated as a single model/layer that contains the input and output tensors corresponding to its position in the original model. This is meaningful on its own when our purpose is to benchmark Google's USB Accelerator, however is also useful to observe the behavior of different operations when deployed to the Coral Edge TPU.

With use of the [flatbuffers compiler](https://google.github.io/flatbuffers/index.html#flatbuffers_overview), we are able to generate a group of python helper classes that are callable during runtime. They allow us to retrieve information regarding the model which we aim to obtain our single operation models from. With use of  `flatc --python schema.fbs <model>.tflite` the helper classes are placed within a folder called tflite and can be called at runtime if imported correctly.

The main purpose of `convert.py` located at `benchmarking/usb_analysis/` is to receive as an input a tflite model and through the already generated python helper classes from `flatc`, split this model into single layer/operation sub-models. 
```
    convert.py 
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

### USB Analysis
Once the model splitting, compilation, deployment and statistical analysis was completed, the next step was to analyze the USB traffic through [wireshark](https://www.wireshark.org/). With use of the USB protocol standards it becomes possible to reach a more granular understanding of the deployment process by evaluating URB transfers as models are deployed.

#### USB Protocol
![USBprotocol](https://user-images.githubusercontent.com/62443350/111724940-6952ae00-8866-11eb-9e4e-b402db72563b.png)


The patterns in which URB transfers take place can be seen below:
![usbpackets](https://user-images.githubusercontent.com/62443350/111724259-3a880800-8865-11eb-9239-ffd56102d1da.png)
