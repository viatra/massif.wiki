When exporting Simulink blocks, it is not obvious what are the exact names of the block parameters. This can be learned the following way:

* Set the relevant block parameters to unique values and save the Simulink model
* Rename the .slx file to .zip
* Open `simulink/blockdiagram.xml` in it
* Search for the block's name