# Benchmarking Google's Coral Edge TPU - USB Analysis

Within the broader context of the Project, where we search for the optimal mapping/path to distribute the inference of a ML model across heterogeneous devices, this work aimed to better a model's inference measurements by analyzing the USB traffic which occurs during said deployment.

## Implementation

The first step taken was to create a way of splitting a `tflite model` into its individual operations. Such that each operation is recreated as a single model/layer that contains the input and output corresponding to its position in the original model.