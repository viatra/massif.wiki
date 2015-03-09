# Massif demo
This page documents the steps needed to reproduce the demo shown at the EclipseCon 2015.

## Setup
To get started, you best set up your environment as described in the [Installation section of the User guide](https://github.com/FTSRG/massif/wiki/UserGuide#installation). To build up a connection with Matlab, see [Accessing Simulink models github wiki page](https://github.com/FTSRG/massif/wiki/UserGuide#accessing-simulink-models).

Additionally, the demonstration will be held using the following inbuilt Matlab Simulink example models:
 * _sldemo_applyVarStruct_
 * _sldemo_hydcyl_
 * _sldemo_mdlref_basic_

It is recommended to copy these models' model files (.slx) and rename the copies (e.g. _sldemo_applyVarStruct.slx_ to _sldemo_applyVarStruct_demo.slx_) to avoid any name clashes, shadowings and confusions.

## Demo1: Import-export-simulation
The first part of this demonstration shows a basic import-export scenario. The model used for this purpose is _sldemo_applyVarStruct_.
 * Create a new general, empty project in Eclipse with Massif installed, and copy the original model file with a new name to the root (e.g. _sldemo_applyVarStruct_demo.slx_).
 * Import the model using Massif with the default options This will create a model named _sldemo_applyVarStruct_demo.simulink_, that is already an EMF model.
 * To see the result model of the import, it can be viewed by the default generated EMF model editor (called Simulink editor) within Eclipse.
 * Before export, delete the model file _sldemo_applyVarStruct_demo.slx_ from the root of the project and make sure that the model name is not known by Matlab:
   * `which -all sldemo_applyVarStruct_demo`

 This command should yield `'sldemo_applyVarStruct_demo' not found.`. If it still exists, open it, then close it, and also make sure that the file is deleted.
 * Now export the .simulink model. Open it in Matlab (type `sldemo_applyVarStruct_demo`), and the model is ready for simulation.

The second part shows elementary model manipulation techniques for Simulink models via their EMF representation.
 * Open the .simulink model with the editor in Eclipse. In the next step a new 'gain' block will be added to the root of the model
 * On the root model element labeled _Simulink Model sldemo_applyVarStruct_demo_ right click > new child > Block
 * It must be added an identifier reference and a library link reference. Copy those type of elements from the block called 
