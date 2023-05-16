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

Similarly `cudnn` packages can be found [here](https://archive.archlinux.org/packages/c/cudnn/).

Which version of `cudnn` is required for which version of `cuda` can be found [here](https://docs.nvidia.com/deeplearning/cudnn/support-matrix/index.html).

### Check CUDA version

```
nvcc --version
```

# Tensorflow

When building Tensorflow the configure stage will search for the CUDA headers on your system, on Arch the headers sit in an unusual place, at least for me they sit in `/opt/cuda/targets/x86_64-linux`. The configure step of Tensorflow's build will not find them unless you export this location to `TF_CUDA_PATHS`, ie. add `export TF_CUDA_PATHS="/opt/cuda/targets/x86_64-linux"` to your `~/.bashrc`.

The same thing goes for `nvcc` which will by default be searched for in `bin` and `local/cuda/bin`, whereas on my system at least it can be found in `/opt/cuda/bin/nvcc`. So either symlink it into `local/cuda/bin` or set the environment variable "CUDA_TOOLKIT_PATH" to point to `/opt/cuda/bin`, ie. add `export CUDA_TOOLKIT_PATH="/opt/cuda/bin"` to your `~/.bashrc`. There is only one problem now, if `CUDA_TOOLKIT_PATH` is set, `cuda.h` will also be looked for in this path. I decided thus to add the sub-directory path `targets/x86_64-linux/include` to the `_header_paths` function in `third_party/gpus/find_cuda_config.py` and keep `CUDA_TOOLKIT_PATH` set whilst removing `TF_CUDA_PATHS`.