The flatbuffer compiler (flatc) can generate JSON files from TFLite models simply my invoking the following command

```flatc -t --strict-json --defaults-json schema/tflite.fbs -- $MODEL.tflite```

Note that this output files are usually too large to practically use.