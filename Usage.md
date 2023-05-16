#Current Usage
The basic usage of deployment is through this [Makefile](https://github.com/alxhoff/TensorDSE/blob/master/deployment/Makefile). 
The deployment process can be broken down into basic subprocesses which have to be executed in the right order described below:
    - Split models into single-layer models using the [Splitter](https://github.com/alxhoff/TensorDSE/blob/master/deployment/ModelLab/split.py#LL21C7-L21C15) class.
This process is called in [main.py](https://github.com/alxhoff/TensorDSE/blob/master/deployment/main.py)

    - Generate source models for every single-layer model and for every HW device (CPU, GPU and TPU) using the [generate.py](https://github.com/alxhoff/TensorDSE/blob/master/deployment/CPPSourceGen/generate.py#LL113C8-L113C8) script.
This process is called in [main.py](https://github.com/alxhoff/TensorDSE/blob/master/deployment/main.py)

    - Build and Compile the py_backend and cpp_interface shared libraries.
This process is called in this [Makefile](https://github.com/alxhoff/TensorDSE/blob/master/deployment/Makefile)

```
Usage:
cd deployment/
make compile
make run
```