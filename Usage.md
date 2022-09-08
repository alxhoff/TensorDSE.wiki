# How to use this project
## Connect the USB Accelerator 

## Download code
```
git clone https://github.com/alxhoff/TensorDSE/
cd TensorDSE/deployment/Model Splitting
```
**After cloning the repository, make sure to provide your `.tflite` model by placing it inside the `TensorDSE/deployment/Model Splitting/models/source_model/tflite/`directory.**

## Run the script
The executable to run has the name `compile_and_map.py` and can be run in the command line as follows:
```
python3 compile_and_map.py -map <path/to/mapping.csv>
```  