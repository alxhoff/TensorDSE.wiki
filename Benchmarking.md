# Tools

## Tensorflow benchmarking tool (x86, GPU and Coral)

To make it work with the Coral (at the time, maybe still not the case) a modification to the `benchmark_tflite_model.cc` is required. The modified file can be found in the benchmarking folder. Note that these modifications are rough and have not been compiled/tested as it is not the original. Information from the Coral pages can be found [here](https://coral.ai/docs/edgetpu/tflite-cpp/#run-an-inference). 

Runs inference on a model passing in random inputs and generates times, memory consumption and flops for each operation. Does not do TPU models on a layer-bt-layer basis as the TPU model is compiler into one custom operations. This is why in the original work the TPU was benchmarked using models consisting of single layers.

