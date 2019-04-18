When exporting Simulink blocks, it is not obvious what are the exact internal names of the block parameters, especially if the internal parameter names (listed in the _Block parameters (S-function)_ dialog) are cryptic like `SParam1`. The naming of parameters can be learned the following way:

* Set the relevant block parameters to unique values and save the Simulink model
* Rename the .slx file to .zip
* Open `simulink/blockdiagram.xml` in it
* Search for the block's name