# Angr nomenclature
#### state
A angr state contains a program's memory, registers, filesystem data... any "live data" that can be changed by execution has a home in the state. [[6]](References#6)
There are multiple [presets](https://docs.angr.io/core-concepts/states#state-presets) available which construct an initial state for a given binary.
#### block
A block is a code sequence with no branches except at the end. This makes them easy to analyze.
#### simulation manager
A simulation manager can be used to simulate a state. One option is to manually step through the binary by calling the next() method which returns a list of possible child states.
Another option is to use the explore() function. The explore function automatically executes the binary starting at a given state. The explore method has multiple options:
- findAddress: angr tries to find an execution path through the binary which leads to the findAddress being executed
- avoidAddresses: angr avoids all addresses contained in this list. All states/simulations that reach on of these addresses are discarded.
#### history
The output of the simulation managers explore function is a list of states. Since states only represent a single point in time they can not be used to reconstruct the path that led to this state. 
Each state has a history attribute which contains all the previous states that led to the current state.
