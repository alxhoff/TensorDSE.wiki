# Checking GPU

## How many GPUs are detected on your system

To check GPU drivers

```
sudo lshw -C display
```

## Tensorflow GPUs

```
import tensorflow as tf
print("Num GPUs Available: ", len(tf.config.list_physical_devices('GPU')))
```

## CUDA GPUs

# CUDA

On Arch systems the default CUDA has, as of writing this, moved to 12.X. If CUDA 11.X is required it can be installed from the AURs but one must also export the `lib64` directory to `LD_LIBRARY_PATH` and set `CUDA_HOME` in your `.bashrc` such that the correct version is used.

For example my `.bashrc` entries for CUDA currently look like.

## Checking versions

```
nvcc --version
```

### Tensorflow
```
import tensorflow as tf
print(tf.__version__)
```
### CuDNN
```
sudo find / -name "cudnn_version.h"
cat /usr/include/cudnn_version.h | grep CUDNN_MAJOR -A 2
```


## Installing

### Arch Version
```
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/opt/cuda/lib64"
export CUDA_HOME=/opt/cuda/
export PATH="/opt/cuda/bin:$PATH"
export CPATH="/opt/cuda/include:$CPATH"
```

### AUR/Other Versions
```
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/opt/cuda-11.1/lib64"
export CUDA_HOME=/opt/cuda-11.1/
export PATH="/opt/cuda-11.1/bin:$PATH"
export CPATH="/opt/cuda-11.1/include:$CPATH"
```

### If needing multiple static libraries
One can also include, for example, both 11.X and 12.X static libraries if needed
```
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/opt/cuda/lib64:/opt/cuda-11.1/lib64"
```

## Installing a specific CUDA version

One can download CUDA versions from the Arch archives [here](https://archive.archlinux.org/packages/c/cuda/) and use `pacman` to install.

Eg.
```
sudo pacman -U --noconfirm --nodeps cuda-11.8.0-1-x86_64.pkg.tar.zst
```

Use `--nodeps` if necessary.

Similarly `cudnn` packages can be found [here](https://archive.archlinux.org/packages/c/cudnn/) and `cuda-tools` packages can be found [here](https://archive.archlinux.org/packages/c/cuda-tools/).

Which version of `cudnn` is required for which version of `cuda` can be found [here](https://docs.nvidia.com/deeplearning/cudnn/support-matrix/index.html) and [here](https://www.tensorflow.org/install/source#gpu).

### Python CUDA

Specific Python CUDA version can be installed using pip

```
 python3 -m pip install cuda-python==11.8.0
```


### Check CUDA version

```
nvcc --version
```

## Python VENV

If versions are being a pain the ass then using a Python virtual environment might help iron out these issues. Check [here](https://www.tensorflow.org/install/source#tested_build_configurations) for version compatibilities.

```
python3 -m venv tensornas
source tensornas/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install tensorflow[and-cuda]==2.12.0
python3 -m pip install cuda-python==11.8.0
```

## XLA_FLAGS error

If you are presented with an error mentioning the XLA_FLAGS see [this](https://github.com/tensorflow/tensorflow/issues/57055), and [this](https://stackoverflow.com/questions/42708389/how-to-set-environment-variables-in-pycharm) if using Pycharm.