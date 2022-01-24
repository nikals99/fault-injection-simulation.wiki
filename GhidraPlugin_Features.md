# Overview

The plugin provides a simple to use interface to set the most common properties needed for simulating a fault injection attack.
The interface can be opened by clicking on window->GhidraFaultInjectorPlugin.

![](images/plugin_gui.png)

# Available options

## Main project options
These fields are prefilled with information provided by ghidra, but it may be necessary to adjust them manually
#### Loader Backend
This sets the backend which is used by angr to load the binary. Can be ```elf```, ```pe```, ```mach-o``` or ```blob``` for raw binaries.
#### Architecture
When using the ```blob``` loader backend angr can not automatically detect the architecture of the current binary. There isn't a specific format that has to be used since angr tries to interpolate from the input. 
#### Path to Binary
The path from which angr should load the binary.
#### Base Addr & Entrypoint
For raw/blob binaries angr needs to now at which address the process should be loaded (base_addr) and where to start execution (entrypoint).
#### BlankState
Sometimes execution should not be started at the entrypoint but rather at a specific instruction. When blank state is activated, execution will start at the specified address. 
Note that additional state modifications might be needed since no setup routines will be executed.

## State modifications
State modifications provide an easy to use way to modify the state of a given binary before it is executed. Currently only memory modifications are supported when using the gui. 
Each memory modification consists of an address, a value which is written to the address and the number of bytes that should be written.

## Find options
#### Find Address
The find address is the address angr tries to reach when executing the binary. All glitches leading to a path to the given address are considered successful. 
#### Avoid Addresses
Angr actively avoids these addresses during execution and discards all states which contain one of these addresses.
#### Custom find function
Sometimes using just the find address is not enough to find the desired state. Custom find functions can for example search for a specific memory region being written.
The custom function needs to be written inside the text area and needs to have the following signature: ```def custom_find(state):Boolean```. The following example checks if ```0x5678``` has been writen to ```0xcfe```:

```python
# complex find
def custom_find(state):
    # Load memory at 0xcfe see https://docs.angr.io/core-concepts/states#review-reading-and-writing-memory-and-registers for more options on reading memory/register values 
    mem = state.memory.load(0xcfe, 4)
    # Check if there is a concrete value
    if mem.symbolic:
        return False

    # Check if memory at 0xcfe has the correct value
    return claripy.backends.concrete.convert(mem).value == 0x5678
```

## Glitch options
#### glitch addresses
Glitchaddresses define a set of addresses at which angr tries to insert glitches.

## Result Tab


# Context Actions
