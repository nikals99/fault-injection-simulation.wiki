# Building 
To build the example ```gcc-9-aarch64-linux-gnu``` is needed. If ```gcc-9-aarch64-linux-gnu``` is installed the examples can be build by running ```make all``` inside the ```example_binaries``` directory. 
There is also a Dockerfile that provides the necessary dependencies. To build the project using docker run the following commands:
```shell
# build the container
docker build -t build-image .
# build the example binaries with a mounted directory
docker run -v $(PWD):/work -it build-image make all
```
