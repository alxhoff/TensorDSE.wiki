# Docker Setup

## 1. Dependencies

* [Docker](https://www.docker.com/)
* [Wireshark](https://www.wireshark.org/)

```sh
sudo pacman -S wireshark wireshark-cli docker
```

## 2. Docker Enviroment
Steps are modeled after the official [coral tutorial](https://coral.ai/docs/accelerator/get-started/#requirements). A
custom docker build based on `ubuntu 20.04` is created and tagged with all the necessary dependencies for a working
environment.

### 2.1 Usage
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
make run DEBUG=1
```

4. Stop application, should however be stopped automatically:
```sh
make stop
```

5. Clean system from custom docker and possible running children:
```sh
make clean
```

### 2.2 Explanation
The entry point of the system is run through the `entry.sh` script. Any changes and modifications to the workflow can be done
there. How the environment should be prepped and launched is pretty much flexible given a shell script can run
any secondary programs necessary with their corresponding arguments.

The entire project is mounted as a volume in the docker with the name `tensorDSE`. That means that all changes done there
will be able to be seen on the host folder afterwards. Also the entry script can be changed locally and it will be launched
upon entry as is.
