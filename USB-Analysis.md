# Benchmarking Google's Coral Edge TPU - USB Analysis

Within the broader context of the Project, where we search for the optimal mapping/path to distribute the inference of a ML model across heterogeneous devices, this work aimed to better a model's inference measurements by analyzing the USB traffic that occurs during said deployment.

## Implementation
### Model Splitting
The first step taken was to create a way of splitting a `tflite model` into its individual operations. Such that each operation is recreated as a single model/layer that contains the input and output tensors corresponding to its position in the original model.

With use of the [flatbuffers compiler](https://google.github.io/flatbuffers/index.html#flatbuffers_overview), we are able to generate a group of Python Helper Classes that are callable during runtime. They allow us to retrieve information regarding the model which we aim to obtain our single operation models from. With use of  `flatc --python schema.fbs -- model.tflite` the helper classes are placed within a folder called tflite and can be called at runtime if added to pythons `sys.path`.