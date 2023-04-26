The DSE needs three things, a model, benchmark results for the model's layers and a summary of the hardware architecture that the DSE should target. The summary simply lets us know how many CPUs, GPUs and TPUs the target system has.

# [CreateArchitectureSummary.py](https://github.com/alxhoff/TensorDSE/blob/master/DSE/TensorDSE/src/main/resources/architecturesummaries/CreateArchitectureSummary.py)

```
usage: CreateArchitectureSummary.py [-h] [--outputdir OUTPUTDIR] [--outputname OUTPUTNAME]

Creates a architecture summary from prompted information

options:
  -h, --help            show this help message and exit
  --outputdir OUTPUTDIR
                        Output directory for JSON file, defults to architecturesummaries folder in java resources
  --outputname OUTPUTNAME
                        Filename of output JSON file
```

