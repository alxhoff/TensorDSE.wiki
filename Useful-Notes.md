# CUDA

On Arch systems the default CUDA has, as of writing this, moved to 12.X. If CUDA 11.X is required it can be installed from the AURs but one must also export the `lib64` directory in `.bashrc` to `LD_LIBRARY_PATH`.

For example my `.bashrc` entries for CUDA currently look like.

```
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/opt/cuda/lib64"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/opt/cuda-11.1/lib64"
export CUDA_HOME=/opt/cuda/
export PATH="/opt/cuda/bin:$PATH"
export CPATH="/opt/cuda/include:$CPATH"
```