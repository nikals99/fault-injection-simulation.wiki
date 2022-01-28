# Building 
To build the example ```gcc-9-aarch64-linux-gnu``` is needed. If ```gcc-9-aarch64-linux-gnu``` is installed the examples can be build by running ```make all``` inside the ```example_binaries``` directory. 
There is also a Dockerfile that provides the necessary dependencies. To build the project using docker run the following commands:
```shell
# build the container
docker build -t build-image .
# build the example binaries with a mounted directory
docker run -v $(PWD):/work -it build-image make all
```

# Available Examples
## 01_simple
Example 01 simulates a simple code read protection (CRP) where a memory value at ```0x1FE``` is responsible for setting the CRP level. 
- When ```0x1FE``` is set to ```0x12345678```, ```0x4007b0``` is reached during execution and CRP is set to level 1.
- When ```0x1FE``` is set to ```0x87654321```, ```0x4007d4``` is reached during execution and CRP is set to level 2.
- When ```0x1FE``` is set to neither of these values, ```0x4007e4``` is reached during execution and CRP is disabled.

The goal of the glitch attack is to reach ```0x4007e4``` while ```0x1FE``` is set to ```0x12345678``` or ```0x87654321```.

## 02_multiglitch
Example 02 displays a more complex scenario in which multiple glitches need to be found. There a multiple steps that can be reached during execution.
Step 1 is protected by a check if address ```0x1FE``` equals ```0x12345678```. Step 1 is executed successfully if ```0x4007c4``` is executed.
Step 2 is protected by first reaching step 1 and a check if address ```0x2FE``` equals ```0x12345678```. Step 2 is reached successfully if ```0x4007e4``` is executed.

The goal of the glitch attack is to find 2 glitches so that step 2 (```0x4007e4```) is reached while ```0x1FE``` and ```0x2FE``` are not equal to ```0x12345678```.

## 03_complex find
Example 03 shows the usage of a more complex find function instead of simply finding an address that is executed.
This example writes a value to ```0xcfe```. The value can either be ```0x5678``` (when ```0x1FE``` is set to ```0x12345678```) or ```0x1234``` (else).

The goal of the glitch attack is to reach the end of the binary and ```0xcfe``` is equal to ```0x5678``` while ```0x1FE``` is not set to a value other than ```0x12345678```.
