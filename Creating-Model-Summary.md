As originally done in the work from Ines, the TFLite models must be summarized into a data input that can be used by the DSE to build the application graph. The [original](https://github.com/alxhoff/TensorDSE/blob/55edb65281359f91088e37bccd215c81053edc3d/benchmarking/.InesOriginal/scripts/bench_script.py#L237) method used the `summarize_graph` Tensorflow tool to generate a text output that could then be parsed into the the DSE. 

The revised approach uses the same tool but produces a JSON representation of the model instead of a raw text.

# Building `summarize_graph` Tool 

Located in Tensorflow's [Graph Transform Tool](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/tools/graph_transforms), one must first build the tool before one can use it.

## Bazel Version

At the time of writing this Tensorflow requires the very old version 1.2.1 of Bazel to build the tool. A binary is available for download [here](https://github.com/bazelbuild/bazel/releases/tag/1.2.1).

The binary required on an Arch system is `/usr/bin/bazel-1.2.1-linux-x86_64`, therefore download and move the appropriate binary into `/usr/bin`. 

```sudo mv ~/Downloads/bazel-1.2.1-linux-x86_64 /usr/bin```

The newly copied binary also requires execution permissions, grant these by running 

```sudo chmod +x /usr/bin/bazel-1.2.1-linux-x86_64``` 

To make sure that the correct version of Bazel is invoked by the system symlink the copied binary to `/usr/bin/bazel` by running 

```sudo ln -sf /usr/bin/bazel-1.2.1-linux-x86_64 /usr/bin/bazel```

Once this is complete running `bazel version` should show version 1.2.1.

## Invoking Build

After cloning the Tensorflow source `git clone https://github.com/tensorflow/tensorflow.git`, Tensorflow must be configured by running `./configure`, specify appropriate software versions when prompted. For simply building the tool one does not need to include all the extra build configurations, eg. CUDA.

Then to build the `summarize_graph` tool, from the root Tensorflow directory execute

```bazel build tensorflow/tools/graph_transforms:summarize_graph```

This may take a few minutes to complete depending on how potato your system is.