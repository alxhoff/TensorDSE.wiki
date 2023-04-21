# Flatc summaries - Not really useful

The flatbuffer compiler (flatc) can generate JSON files from TFLite models simply my invoking the following command

```flatc -t --strict-json --defaults-json schema/tflite.fbs -- $MODEL.tflite```

Note that this output files are usually too large to practically use.

# Summary script

There is a script [CreateModelSummary.py](https://github.com/alxhoff/TensorDSE/blob/master/DSE/TensorDSE/src/main/resources/modelsummaries/CreateModelSummary.py) that will step through a provided model using the MLTK python library to create a JSON summary.

```
usage: CreateModelSummary.py [-h] --model MODEL [--outputdir OUTPUTDIR] --output OUTPUT

Pass in the model file to be summarized

options:
  -h, --help            show this help message and exit
  --model MODEL         Path to the TFLite model that is to be loaded and summarized
  --outputdir OUTPUTDIR
                        Output directory for JSON file, defults to modelsummaries folder in java
                        resources
  --output OUTPUT       Filename of output JSON file

```

## Dependencies

### Python
```
python -m pip install git+https://github.com/siliconlabs/mltk.git
python -m pip install metrics visualization
```

### Other

I would recommend installing the following dependencies in the order: `cudnn`, `cuda-tools` and finally `cuda`.

#### Cudnn

```
sudo pacman -Sy cudnn
```

Also [this](https://github.com/alxhoff/TensorDSE/wiki/Useful-Notes#installing-a-specific-cuda-version) wiki entry if you need a specific `cudnn` version. 

#### Cuda tools

```
sudo pacman -Sy cuda-tools
```

#### Cuda 11

See [this](https://github.com/alxhoff/TensorDSE/wiki/Useful-Notes#installing-a-specific-cuda-version) wiki entry.
