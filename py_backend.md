# The Python Backend
Path: [py_backend](https://github.com/alxhoff/TensorDSE/tree/master/deployment/py_backend)

## The cpp_backend Script
Path: [cpp_backend.py](https://github.com/alxhoff/TensorDSE/blob/master/deployment/py_backend/cpp_backend.py)
This script is invoked by [main.py](https://github.com/alxhoff/TensorDSE/blob/master/deployment/main.py) to run the distributed_inference function.

```
Usage:
import cpp_backend
cpp_backend.distributed_inference(input_data, output_data, input_data_size:int output_data_size)
```
## The compile Script
Path: [compile.py](https://github.com/alxhoff/TensorDSE/blob/master/deployment/py_backend/compile.py)
This script is invoked by the build target on the following [Makefile](https://github.com/alxhoff/TensorDSE/blob/master/deployment/py_backend/Makefile) which in turn is called by the compile target on this [Makefile](https://github.com/alxhoff/TensorDSE/blob/master/deployment/Makefile)
```
Usage:
python3 compile.py
```


