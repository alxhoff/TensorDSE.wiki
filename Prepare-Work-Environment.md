# Tools
## Hardware
- Google's Coral Edge TPU USB Accelerator
## Software 
- Docker
- Flatbuffers


# Step 1: Install and prepare Docker
## Dependencies
```
docker
```

## Installation
Based on an Arch system.

```
sudo pacman -S docker
sudo systemctl enable docker.service
sudo systemctl start docker.service --now
```
### Groups
To enable the use of docker without sudo.
```
sudo usermod -aG docker <user>
```

### Docker Setup
Commands will not contain sudo, since the user has been added to the docker group.

Pull down the debian image.
```
docker pull debian
```

Create and run the debian docker.

Recommended name is **debian-docker** as this is hardcoded in the
scripts to interact and execute tasks within the docker container.
```
docker run --name <docker_name> --privileged -v /dev/bus/usb:/dev/bus/usb -it -d debian
docker start <docker_name>
docker attach <docker_name>
```
Update packages and install/setup the bare *essentials*.
```
apt-get update
apt-get install vim sudo # Vim Long and Prosper
```

Theoretically, one could use the docker as root always, but I had encountered hiccups here
and there when doing so. It could also well be due to my own  mistakes, but using the docker with
a user worked flawlessly.
```
adduser deb # The user is called deb (as in Debian.. lol)
    <create password>

usermod -aG sudo deb

passwd root
    <create password>

login deb
    <insert password>
```
### Tensorflow Lite and Coral Setup
Install project-related packages and tools.

The `Gnupg` package may also not be needed, but Ive encountered issued
without it.
```
sudo apt-get install gnupg curl git python3 python3-pip
```
Installing the coral edge tpu compiler and library. Please review the following [link](https://coral.ai/docs/accelerator/get-started/#1-install-the-edge-tpu-runtime) to check if installing these packages for Ubuntu/Debian has been updated/changed.
```
echo "deb https://packages.cloud.google.com/apt coral-edgetpu-stable main" | sudo tee /etc/apt/sources.list.d/coral-edgetpu.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

sudo apt-get update
sudo apt-get install libedgetpu1-std edgetpu-compiler
```

### Docker Manual Usage
```
1. docker start <docker_name>
2. docker attach <docker_name>
3. docker info
4. docker images
5. docker ps -a
```
1. Starts docker. 
2. Attaches to it, meaning "ssh's" into the docker installation.
3. Get general information of the dockers within the system.
4. Displays docker images installed (Debian, Arch BTW, etc)
5. Looks at the status of dockers within the systems, useful to visualize if docker has
   started/is stopped.

### Coral Usage
#### Coral 'Hello World'
**Setup:**

Look again [here](https://coral.ai/docs/accelerator/get-started/#1-install-the-edge-tpu-runtime) to ensure this is still the workflow for the *Hello World* for the Coral Edge TPU.
```
mkdir coral && cd coral
git clone https://github.com/google-coral/tflite.git
cd tflite/python/examples/classification
bash install_requirements.sh

sudo pip3 install Pillow
sudo pip3 install tensorflow
sudo apt-get install python3-pycoral
```

**Run:**

```
mkdir coral && cd coral
git clone https://github.com/google-coral/tflite.git
cd tflite/python/examples/classification
bash install_requirements.sh

sudo pip3 install Pillow
sudo pip3 install tensorflow
sudo apt-get install python3-pycoral

python3 classify_image.py \
--model models/mobilenet_v2_1.0_224_inat_bird_quant_edgetpu.tflite \
--labels models/inat_bird_labels.txt \
--input images/parrot.jpg
```
Now wait and see :).

#### Coral Compilation
```
edgetpu_compiler [options] model...
edgetpu_compiler --help

Ex:
    edgetpu_compiler -s path/to/model
```

# Step 2: Install Flabuffers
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
## Flatbuffers Compiler Usage
To convert a `.tflite` file into `.json`, run:
```
flatc -t --strict-json --defaults-json <path/to/schema.fbs> -- <path/to/model.tflite>
```
To convert a `.json` file into `.tflite`, run:
```
flatc -b <path/to/schema.fbs> <path/to/model.json>
```

# Step 3: How to use this project
## Setup
```
git clone https://github.com/alxhoff/TensorDSE/
cd TensorDSE/deployment/Model Splitting
```
After cloning the repository, make sure to provide the tflite model by placing it inside the `TensorDSE/deployment/Model Splitting/models/source_model/tflite/`directory.

## Run the script
The executable to run has the name `compile_and_map.py` and can be run in the command line as follows:
```
python3 compile_and_map.py -map <path/to/mapping.csv>
```  