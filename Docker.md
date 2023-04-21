# Docker Setup

## 1. Dependencies

* [Docker](https://www.docker.com/)
* [Wireshark](https://www.wireshark.org/)

## 2. Setup

1. Install dependencies
```sh
sudo pacman -S wireshark docker
```

2. Set services
```sh
# have to double check if this is necessary,
# may be done automagically
sudo systemctl enable docker.service
sudo systemctl start docker.service --now
```

3. Add user to docker and wireshark groups
```sh
# enables non-sudo access to these resources
sudo usermod -aG docker <user>
sudo usermod -aG wireshark <user>
```

4. Build docker
```sh
cd benchmarking
make
```

## 2. Docker Enviroment
Steps to setup the environment are modeled after the official [coral tutorial](https://coral.ai/docs/accelerator/get-started/#requirements).
A custom docker build based on `ubuntu 20.04` is created and tagged with all the necessary dependencies for a working
system.

### 2.1 Introduction
The entry point of the system is run through the `entry.sh` script. Any changes and modifications to the workflow can be done
there. How the environment should be prepped and launched is quite flexible given a shell script can run
any secondary programs necessary. It can read environment variables, perform control flow
call on a debugger, run a series of scripts or anything else that comes to mind.

The entire project is mounted as a **volume** on the docker. That means that all changes done there
are persistent on the host system afterwards. This is done to avoid unnecessary copying of files and
obviously to have a uniform containerized and reproducible environment to work in.

As mentioned before, the docker is setup to run the *`entry.sh`* on launch,
however since this script is a file on the host system, one can make quick changes to it and
change completely the program flow without having to rebuild the docker, which in all honesty takes
too much time.

### 2.2 Usage
1. Build the custom docker:
```sh
make
```

2. Run the application:
```sh
make run
```

3. Debug the application:
```bash
# as of now, this will just call a bash shell upon entry instead of
# the entry script, giving the user the opportunity to snoop around.
# This can be easily changed, just look at entry.sh
make debug
```

4. Stop application, should however be stopped automatically:
```sh
make stop
```

5. Clean system from custom docker and possible running children:
```sh
make clean
```

6. Tensorflow Source
For programs requiring Tensorflow, for example building of the `summarize_graph` tool, one will need the TF source.

This by default can be found in `/home/tensorflow_$TF_VERSION`.
