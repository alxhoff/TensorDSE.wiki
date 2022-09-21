As originally done in the work from Ines, the TFLite models must be summarized into a data input that can be used by the DSE to build the application graph. The [original](https://github.com/alxhoff/TensorDSE/blob/55edb65281359f91088e37bccd215c81053edc3d/benchmarking/.InesOriginal/scripts/bench_script.py#L237) method used the `summarize_graph` Tensorflow tool to generate a text output that could then be parsed into the the DSE. 

The revised approach uses the same tool but produces a JSON representation of the model instead of a raw text.

There are two approaches for building the tooling, either build it manually on your system or build using Docker with all dependencies already sorted. Building on your own machine can prove challenging, somewhat easier with Debian based systems due to their very old default software versions, but on Arch systems the bleeding edge versioning on installed compiler tools can prove tricky. Below is some explanation to changing the Bazel version if required\, any further versioning issues are up to you to solve as I swapped to Docker for building the tooling after finding my GCC was 3 major releases too high for Tensorflow.

# Building `summarize_graph` Tool

## Docker

Tensorflow provides reconfigured Docker images with all Tensorflow dependencies already installed, pull the development environment Docker with

```
docker pull tensorflow/tensorflow:devel
```
If you want GPU support then I'd recommend the `devel-gpu` docker instead. Then fire up a terminal in the Docker

```
docker run -it tensorflow/tensorflow:devel bash
```
Now follow the instructions below in [Invoking Build](#Invoking-Build). 

## Non-Docker

Located in Tensorflow's [Graph Transform Tool](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/tools/graph_transforms), one must first build the tool before one can use it.

### Bazel Version

At the time of writing this Tensorflow requires the very old version 1.2.1 of Bazel to build the tool. A binary is available for download [here](https://github.com/bazelbuild/bazel/releases/tag/1.2.1).

The binary required on an Arch system is `/usr/bin/bazel-1.2.1-linux-x86_64`, therefore download and move the appropriate binary into `/usr/bin`. 

```sudo mv ~/Downloads/bazel-1.2.1-linux-x86_64 /usr/bin```

The newly copied binary also requires execution permissions, grant these by running 

```sudo chmod +x /usr/bin/bazel-1.2.1-linux-x86_64``` 

To make sure that the correct version of Bazel is invoked by the system symlink the copied binary to `/usr/bin/bazel` by running 

```sudo ln -sf /usr/bin/bazel-1.2.1-linux-x86_64 /usr/bin/bazel```

Once this is complete running `bazel version` should show version 1.2.1.

## Invoking Build

After cloning the Tensorflow source `git clone https://github.com/tensorflow/tensorflow.git`, note that the `devel` Docker has the Tensorflow source in `/tensorflow_src`, Tensorflow must be configured by running `./configure`, specify appropriate software versions when prompted. For simply building the tool one does not need to include all the extra build configurations, eg. CUDA.

Then to build the `summarize_graph` tool, from the root Tensorflow directory execute

```bazel build tensorflow/tools/graph_transforms:summarize_graph```

This may take a few minutes to complete depending on how potato your system is.

The compiled binary will appear in the directory `bazel-bin/tensorflow/tools/graph_transforms`. 

To copy this binary to your host system you will need to find the docker ID (the docker must be running). Assuming you have just 1 Docker running the command `docker ps` will provide you with the ID. The ID should also be viewable from inside the docker on the command line, eg. `root@$DOCKER_ID`.

Then to copy the file run

```docker cp $DOCKER_ID:$TENSORFLOW_SRC_LOCATION/bazel-bin/tensorflow/tools/graph_transforms/summarize_graph ~/Downloads/```

Eg.

```docker cp 5a847d0a8e49:/tensorflow_src/bazel-bin/tensorflow/tools/graph_transforms/summarize_graph ~/Downloads/```

If you have the appropriate libraries installed on your systems you should be able to invoke the executable, else you can invoke the executable on a target file by running the conversion in docker.

## Running Conversion

