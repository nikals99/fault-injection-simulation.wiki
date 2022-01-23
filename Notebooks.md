# Running the Notebooks
First the main repository needs to be cloned and all python dependencies from ```requirements.txt``` have to be installed.
Next juptyter lab needs to be started. (```jupyter lab``` or ```./virtualenv/bin/jupyter lab```)
Jupyter lab opens a browser. The following notebooks can be selected: 

All notebooks are documented using comments and markdown blocks inside the notebook


# Available Notebooks
### 01_introduction
This notebooks provides a simple example on how to use angr for glitch simulation. Furthermore it's shown how to evaluate the results to obtain a instruction count.
### 02_multiglitch
Some binaries contain protection against glitching attacks. In these binaries multiple glitches have to be chained together. This notebook shows a simple way to insert glitches at multiple addresses.
### 03_complex_find
Sometimes simply using an address as the find parameter is not enough. A custom find function can for example check for register and memory values.
### 04_ghidra
This notebooks shows angr interacting with ghidra. It uses ghidra_bridge [[5]](References#5) to execute ghidra api functions. For example find address(green) successful glitch addresses (red) can be coloured. (see image below)

![](images/ghidra_bridge_colors.png)
