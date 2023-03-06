# Install Flabuffers
## Dependencies
```
cmake
```

## Building with VCPKG
Based on any Linux system.

```
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
./bootstrap-vcpkg.sh
./vcpkg integrate install
./vcpkg install flatbuffers
```
## Set Up Flabuffers compiler to be used in Terminal:
- Locate the `flatc` binary inside `vcpkg/` directory. The default path to `flatc` is `vcpkg/installed/x64-linux/tools/flatbuffers`.

- Run
```
sudo ln -s <full-path-to-flatc>/flatc /usr/local/bin/flatc
chmod +x <full-path-to-flatc>
```
## Flatbuffers Compiler Usage
To convert a `.tflite` file into `.json`, run:
```
flatc -t --strict-json --defaults-json <path/to/schema.fbs> -- <path/to/model.tflite>
```
To convert a `.json` file into `.tflite`, run:
```
flatc -b <path/to/schema.fbs> <path/to/model.json>
```