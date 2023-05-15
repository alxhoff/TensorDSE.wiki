# Tools
## Hardware
- Google's Coral Edge TPU USB Accelerator
- Google's Coral Dev Board

## Software 
- Docker
- Flatbuffers
- Bazel

# Dependencies

To run the flow from your machine there are some dependencies that are required, here only Arch machines are handled.

## Bazel

Bazel5.X is required. This is available from the AUR [here](https://aur.archlinux.org/packages/bazel5). 

### 5.0.0

When running `install_tf.sh` on my machine, I needed Bazel 5.0.0 which isn't the default in the `bazel5` AUR package, simply set the version inside the `PKGBUILD` to 5.0.0 before running `makepkg`.

### GCC12

At the time of writing this there was not a specific AUR package for `gcc-12` which is listed as a dependency for Bazel5 despite, at least for me, my system's GCC being 12.X anyway. Thus I hackily symlinked my `gcc` to `gcc-12` which solved this problem when running `makepkg -si`. Ie. `sudo ln -s /usr/bin/gcc /usr/bin/gcc-12`.

