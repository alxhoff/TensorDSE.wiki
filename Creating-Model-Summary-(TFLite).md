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
python -m pip install metrics visualization tensorrt
```

#### TensorRT symlinks

It stupidly seems that there is no 7.X versions of `tensorrt` available on `pip`, but luckily 8.X is compatible with 7.X so we can just symlink 8.X to 7.X.

Check where you libraries are installed 

```
sudo find / -name "libnvinfer*"
```

For myself the two libraries I care about, `libnvinfer.so.7` and `libnvinfer_plugin.so.7`, are both located in `$HOME/.local/lib/python3.10/site-packages/tensorrt` so I can symlink using

```
ln -s /home/alxhoff/.local/lib/python3.10/site-packages/tensorrt/libnvinfer.so.8 /home/alxhoff/.local/lib/python3.10/site-packages/tensorrt/libnvinfer.so.7
ln -s /home/alxhoff/.local/lib/python3.10/site-packages/tensorrt/libnvinfer_plugin.so.8 /home/alxhoff/.local/lib/python3.10/site-packages/tensorrt/libnvinfer_plugin.so.7
```
Finally we need to add this path to the `LD_LIBRARY_PATH`. Adding 

```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$INSTALL_PATH
```
For me this evaluates to
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/alxhoff/.local/lib/python3.10/site-packages/tensorrt/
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
