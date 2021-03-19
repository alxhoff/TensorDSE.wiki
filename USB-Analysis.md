# Benchmarking Google's Coral Edge TPU - USB Analysis
## Project Structure
```
Located at benchmarking/usb_analysis

├── analyze.py         (Executable)
├── cmpile.py          (Executable)
├── convert.py         (Executable)
├── deploy.py          (Executable)
├── docker.py          (Library)
├── models/            (Directory - Contains sub-folders with different models)
├── parse.py           (Not Implemented Fully - JSON Alternative to Python Helper Methods)
├── plot.py            (Executable)
├── results/           (Directory - Contains sub-folders with results from different stages)
├── schema/            (Directory - Contains schema.fbs)
├── shark.py           (Executable)
├── tflite/             (Directory - Contains schema generated python helper methods)
└── utils.py           (Library)
```

## Purpose
Within the broader context of the Project, we are searching for the optimal mapping/path to distribute the inference of a ML model across heterogeneous devices. This work had within this scope, two main objectives that follow the line of benchmarking Google's Coral Edge: 
- To split a input tflite model into single operation models, compile and deploy them onto Google's Coral Edge TPU and the CPU.
- To obtain more precise results regarding a model's inference by analyzing the USB traffic that occurs during its deployment onto Google's Coral Edge TPU.

## Implementation
### Model Splitting
The first step taken was to create a way of splitting a `tflite model` into its individual operations. Such that each operation is recreated as a single model/layer that contains the input and output tensors corresponding to its position in the original model.

With use of the [flatbuffers compiler](https://google.github.io/flatbuffers/index.html#flatbuffers_overview), we are able to generate a group of python helper classes that are callable during runtime. They allow us to retrieve information regarding the model which we wish to obtain our single operation models from. With use of  `flatc --python schema.fbs <model>.tflite` the helper classes are placed within a folder called tflite and can be called at runtime if imported correctly.

The main purpose of `convert.py` located at `benchmarking/usb_analysis/` was to fulfill this objective. It receives as an input a tflite model and through the already generated python helper classes from `flatc`, splits this model into single layer/operation models. 
```
    convert.py [ -t <target> ][ -c <count> ]
    -t or --target
        Target input tflite model to be processed and splitted.
        default: models/source/MNIST.tflite

    -c or --count
        Used in the tflite deployment that may occur directly after conversion.
        With count it is set the number of deployments done.
        default: 1
```
After the helper methods are imported, the script will go through all Operations within the model and call onto their respective processing functions that will in effect recreate this operation and convert it into a single tflite model. 

Afterwards it will directly compile all recreated single models onto the `edgetpu_compiler`, whose default location will be a docker with a debian image by the name of `debian-docker` (yes, very creative), then finally copy them back to the designated folder at `models/compiled`.

Finally it will deploy these newly converted models both to the `edge` and `cpu` and store their results at `results/edge` and `results/cpu` respectively. The name of the file with the inference results will be `Results.csv` and will be placed within a folder named after the model that has been deployed.

At the end of the deployment, meaningful stats are retrieved from the results, such as their probability density function, mean, standard deviation, etc. The stat results will be located at `results/cpu` or `results/edge`, each corresponding to the respective hardware the model was deployed to, with the name `Analysis.csv`.

### USB Analysis
Once the model splitting, compilation, deployment and statistical analysis was completed, the next step was to analyze the USB traffic through [wireshark](https://www.wireshark.org/). However, a working understanding of the USB protocol standards is needed to obtain the necessary results.

#### USB Protocol
![USBprotocol](https://user-images.githubusercontent.com/62443350/111724940-6952ae00-8866-11eb-9e4e-b402db72563b.png)

USB Devices are seen as USB Functions within the protocol, they are connected to the host/machine through a **bus** and a unique **address**. How Data is exchanged between the host and the device are through **pipes** that culminate, on the device's end, in **endpoints**. Endpoints are buffers where data is read and loaded onto. Each device within its one or many configurations will have several endpoints, numbered from 0 up and designated as _in_ or _out_ endpoints depending on if they are meant to send or receive data.

As a device is plugged into a machine, certain device describing packets are requested from the host. These are:
- Device Descriptors
- Configuration Descriptors
- Interface Descriptors
- Endpoint Descriptors

The `Device Descriptor` will specify general information about the device, but most importantly its number of configurations through the `bNumConfigurations` field. This field, as the name suggests tells how many configurations the plugged device has. In the case of the Coral Edge USB there is only one configuration available.

The `Configuration Descriptor` will specify information regarding the power state of the device, the maximum consumption of energy and also the number of interfaces exposed by it. This number shown by the `bNumInterfaces` field tells us how many `Interfaces` the device has. In the case of the Coral Edge USB there is only on interface available. 

The `Interface Descriptor` will specify information regarding the feature it implements as Interfaces are seen as a logical grouping of endpoints that perform a specific function of the device. Apart from that, it also exposes the number of endpoints under it. This number is shown by the `bNumEndpoints` field and that value will show how many `Endpoint Descriptors` are expected. In the case of the Coral Edge USB there are 6 endpoints. However, one can logically group the endpoints in 3 as for each buffer number there is a _in_ and _out_ endpoint pair for sending and reading data.

Finally, the `Endpoint Descriptors` specify the type of URB Transfers that will be sent and received from their endpoints. They are sectioned as the following:

- Endpoints 1 and 2 send and receive `Bulk Transfers`, which are URB Transfers that send and receive data, as well as acknowledge their successful arrival.
- Endpoint 3 sends and receives `Interrupt Transfers`, which are used by the Host to grab attention of the device and is used by the device to signal the end of a open communication session.

#### URB (USB Request Block) Transfers

Having established the device's configuration and how URB transfers take place. The next step consisted of analyzing the USB traffic that takes place when deploying our models. Below we can see an example diagram of how URB transfers are organized when capturing them through wireshark.

The patterns in which URB transfers take place can be seen below:
![usbpackets](https://user-images.githubusercontent.com/62443350/111724259-3a880800-8865-11eb-9239-ffd56102d1da.png)

The 4 sections are:
- **Initialization Phase**:
Occurs during the creation of the interpreter object, necessary within Python to deploy a model onto the USB accelerator. Occurs only once independent of how many times a model will be deployed.
- **Host-Data Transfer**:
The actual data send from host to device.
- **TPU-Acknowledgement**:
The acknowledgement of successful data transactions from host to tpu. This period also coincides with the actual inference of the device as it is the exact interval between the last data arrived from host until the first data sent back from the tpu. This is then the time taken to compute the necessary result.
- **TPU-Data Transfer**:
The return of data from the tpu/device.

As the model is deployed, the first event is the sending of an `Interrupt Transfer` from the host to the device. This signals the TPU that it needs its attention and will commence communication soon. Then, the already mentioned initialization phase will begin, where the host describes to the device what format of data will be sent to it and what output data it will expect. Following to that, the host will then send the necessary input data to the USB device. As transfers arrive onto Google's Coral Edge, it will acknowledge these packets back, as well as compute the results. Finally, the TPU will send its results back. When it has sent all data necessary, it will queue an Interrupt that will be eventually polled by the Host, which intends to signal the end of communication between both the Host and the device. However, in the meantime, where the host hasn't polled the device for interrupts yet, the device will send bulk transfers with empty data. This is showed by the light orange transfers at the end of diagram above.


#### USB Experimental Setup
Since it is now possible to split models, compile them, deploy them and successfully understand their resulting USB traffic, the next task was to implement a robust test to obtain our wished results. 

Using [pyshark](http://kiminewt.github.io/pyshark/) we are able to call on methods from python to listen onto the USB interface and read URB transfers as they come in and read the same fields available within Wireshark.

The workflow of our test setup is illustrated below:
![USBworkflow](https://user-images.githubusercontent.com/62443350/111733143-85ab1680-8877-11eb-8011-d67f8db5e87f.png)

The purpose of `shark.py` is to deploy this USB analysis test.
```
    shark.py [ -m mode ][ -t <target> ][ -f folder ][ -c <count> ]
    -m or --mode
        Mode in which the script should run. Group, Single, Capture or Debug.
        Group is supposed to be used to deploy a group of models in sequence.
        Single deploys a single model a number of times passed by the '-c' flag.
        Capture will begin capture directly without any filters or manager function,
        useful for debugging, but needs that a separate script executes the deployment
        of a model.
        Debug will turn on the Debug flag and go directly to the usb analysis function,
        to be useful should be done before a separate script gets runned by the user to
        deploy a model onto the edgetpu. Use the deploy.py script.

    -f or --folder
        Should be used in conjunction with the 'Group' mode, where -f must be followed
        by the path to a folder containing all models to be deployed.

    -t or --target
        Should be used in conjunction with the 'Single' mode, where -t must be followed
        by the path to the model (target) that will be deployed.

    -c or --count
        Should be followed by the number of times one wishes to deploy the group of models
        or the single target (Depends on mode).

```
In normal circumstances the script will eventually execute a function called `shark_single_manager` that creates two threads that are shown in the diagram above. One thread will simply deploy the inputted model a `N` number of times, whilst the second thread will listen on the machine's USB interface and filter URB transfers as they come in. 

This filter is somewhat straight-forward. It checks the source and destination of the incoming packet, its URB Transfer Type, data length and other attributes and will then evaluate if this is packet is supposed to be read or not. If it passes the filter, its necessary information will be saved according to its own attributes onto an object called `UsbTimer' and then appended onto an array. When all URB transfers have come in and the final interrupt arrives, this array of objects will be passed down to the parent thread where it will be processed. There the packets timestamps will be used to obtain the timing of all the sections that compose the total deployment process.

This way we finally can compare the USB results to the python and cpu inference measurements.

## Results
### Parameters
- **Single Layer Models**: Softmax, Maxpool, Fully Connected, Fully Connected Relu, Reshape and Conv 2D.
- **Complete Models**: MNIST and Mobilenet.
- **Mapped Models**: Mobilenet00-03_08-11_16-19_24-27, Mobilenet00-07_16-23, Mobilenet00-07, Mobilenet00-09_21-30, Mobilenet04-07_12-15_20-23_28-30, Mobilenet08-15_23-30, Mobilenet08-15, Mobilenet08-22, Mobilenet10-20 and Mobilenet_21-30.

### Softmax Layer
Below there will be two graphs that illustrate one of the single-layer models final results, the `Softmax Layer`. The main takeaways here are that the deviation between python inferences and USB total times are significant, as well as that the submission time plays a large role in the ratio of all sub-processes that compose the total USB timing. This is expected as submission times will be proven later to be constant in regards to model size and such a small and simple model should have a small inference time. Also it is noteworthy to mention that the initialization phase has a significant duration even though it only occurs once.

![sotfmax](https://user-images.githubusercontent.com/62443350/111734276-184cb500-887a-11eb-8c94-3779dc335a48.png)
![softmax_pie](https://user-images.githubusercontent.com/62443350/111734294-21d61d00-887a-11eb-8789-2fb3e0c0b5b4.png)

### MNIST Model
Now a more complex example will be shown, the `MNIST model`. The first points to be noticed is the increase in the inference ratio in comparison to the previous pie chart. Since we are now analyzing a more complex model that contains 8 operations, it is expected that the time needed to compute the final results should be longer. Also, the deviation between python and USB total inference times are now shown to be smaller. It is supposed that the time it takes from the arrival of the last URB transfer and python finalizing the deployment's execution is somewhat constant. Therefore, more complex models should show less of a deviation between python and USB inferences as this constant offset is proportionally smaller when increasing the total time of deployment. The inverse case is also seen on simpler models.

![MNIST](https://user-images.githubusercontent.com/62443350/111735404-416e4500-887c-11eb-8ce6-30a4e613b871.png)
![maxpool_pie](https://user-images.githubusercontent.com/62443350/111735423-4cc17080-887c-11eb-90ec-1aaa21c9a7f4.png)

### Mobilenet Model
Next, the `Mobilenet model` will be shown below. This is the heaviest of our tested models and therefore already shows a drastic increase in its inference ration in comparison to the `MNIST model`. Also, the python and USB total times are shown to be even closer in values. Both occurrences confirm our beliefs stated before.

![mobilenet](https://user-images.githubusercontent.com/62443350/111736225-b4c48680-887d-11eb-8200-a866c2ed7c6f.png)
![mobilenet_pie](https://user-images.githubusercontent.com/62443350/111736257-c4dc6600-887d-11eb-9a4f-20acc4279983.png)

### Trends
Coming up are now two graphs that show us trends in regards to these models and their increase in complexity. These trends are:
- Submission Times are constant or highly invariant to model complexity increase.
- Initialization Times are linear to an increase in model complexity.

![overview_trend](https://user-images.githubusercontent.com/62443350/111736745-b6db1500-887e-11eb-8f35-37004d0cd797.png)
![overview](https://user-images.githubusercontent.com/62443350/111736928-fd307400-887e-11eb-950a-2a62ebd14a22.png)

### Mapped Mobilenet Models
Finally, below it will be illustrated a direct comparison of two  there is shown two `Mapped Mobilenet models`. The first graph shows a `Mobilenet model` where the first and last 10 operations were mapped onto the edge tpu, whilst the second graph has only the last 10 mapped onto Google's Coral Edge.

It is known that the first inference on the USB Accelerator will always be slower than the subsequent inferences. This is so because the first deployment includes the loading of the input data onto memory. This can be seen on all previous graphs where not only the total time between the first and ongoing inferences decrease significantly, but also the submission times shows the greatest decrease between the first and ongoing deployments.

However, we can see here that when looking at the two `sessions` of the first graph, the second sessions shows a small decrease between its first and ongoing inferences. On the other hand, when we look at a mapped model that has only the last 10 operations mapped to the TPU, as done in the second graph, we observe a major decrease between the first and ongoing inferences. 

This shows us that subsequent mapped operations will operate slower in comparison to when mapped on their own. It is supposed that this happens because of the conflicting memory allocation that occurs when having sequential custom ops deployed.


![mobilenet_0-9_21-30](https://user-images.githubusercontent.com/62443350/111737346-c018b180-887f-11eb-8c24-b058546dee84.png)
![mobilenet_21-30](https://user-images.githubusercontent.com/62443350/111737363-c6a72900-887f-11eb-86f7-b7068f5e9a16.png)

## Conclusions
- Single layer/less complex models show a larger deviation of total deployment time.
- More Complex models show a significantly smaller deviation of total deployment time.
- Submission Times are constant or highly invariant to model complexity increase.
- Initialization Times are linear to an increase in model complexity.
- Subsequent mapped operations perform slower.