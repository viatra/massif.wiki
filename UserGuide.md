## Introduction
Massif is Matlab Simulink Integration Framework for Eclipse. Its purpose is to convert Simulink models to Eclipse-EMF models, and vice versa. This guide introduces the main features of the software for end-users. It also contains illustrative screenshots in order to ease the learning process and to show configuration settings. 

## Installation

As it is mostly apparent from its full name (Matlab Simulink Integration Framework for Eclipse), Massif is an Eclipse-based tool. For installing just follow these steps:

1. Download an Eclipse product from http://www.eclipse.org/downloads/ or use the [Eclipse installer](https://www.eclipse.org/downloads/download.php?file=/oomph/epp/photon/R/eclipse-inst-linux64.tar.gz)

2. Install EMF-IncQuery or VIATRA Query prerequisites:
   * Check [ReadMe](https://github.com/viatra/massif#update-site) to see which version is needed.

3. Install Massif components from the update site, see links on  [ReadMe](https://github.com/viatra/massif#update-site)

Please note that as Massif is using the command line interface of Matlab it is required to have it installed on your computer and it has to be at least version R2012a. Additionally, the [Massif functions](https://github.com/viatra/massif/blob/master/plugins/hu.bme.mit.massif.simulink.api/scripts/massif_functions.m) need to be on the Matlab path.

Massif supports three different ways to communicate with Matlab:
 * **MatlabEngine**: this is the official Java API provided for Matlab. Massif can connect to an already running Matlab instance if `matlab.engine.shareEngine` is issued.
 * **MatlabControl**: this one is based on the open source MatlabControl package. Currently, each time a new MATLAB instance is started automatically for each import/export job.
 * **Command Evaluation Server** (in CE Server): it runs within the running Matlab instance itself. To support this version, an additional server component (called _MatlabServer_) is needed to be downloaded from separate links provided for each version in [ReadMe](https://github.com/viatra/massif#update-site) (details on how to set it up is discussed later).

## Model importing and exporting
In terms of Massif we speak about _model import_, when a Simulink model is converted into an EMF representation. In case of a reverse process we speak about _model export_. The following subsections highlight the importing and exporting capabilities of Massif.

### Model import

In Massif we defined a specific EMF metamodel for describing the Simulink modeling capabilities. This Ecore representation was defined to capture the super structure of the Matlab modeling language and thus provides a general representation for any Matlab systems and library. The _importer module_ is responsible to create the EMF instance model based on a single traversal on the original Matlab representation. 

How this traversal is configured is defined in the model import preferences in _Window/Preferences/Simulink Preferences/Model Import Preferences_. 
![Model Import Preference Page](screenshots/import_pref.png)

The available options are the followings:
* **Traverse mode**: In Simulink there are some modeling possibilities, which make the import process complex, and can lead to unexpectedly long import times, so that these cases require extra attention. One of these is the handling of blocks called _model reference blocks_. These can be used to embed an individual Simulink model to another model as though it was a single SubSystem. The first three options provide different import techniques for such special model elements:
  * The _Shallow_ mode means that when a model reference block is found, a model reference block is placed in the created EMF model, but the referenced model is not processed.
  * The _Deep_ mode means that for each model reference block a new EMF model is created for the referenced model. Those models are saved under the same directory using the name of the referenced Simulink model.
  * The _Flattening_ mode imports model reference blocks as though they were subsystems. This means, that the model reference is imported as a subsystem block, and the referenced model components are placed (copied) into the SubSystem.

 In case of very large models we provide a fourth option that can significantly reduce the import time. This mode provides the following:
  * _Referencing import_: during import all libraries are imported only once (the first they are traversed) and whenever there is a block that has a library reference to an already imported library only a referencing subsytem is created pointing to the corresponding library. 

* **Default result model location**: This field allows the user to select a default destination path for the imported models. 

* **Import filters to use by default**: For further import customization there is a filtering mechanism provided by Massif in addition to the previously introduced import modes. The basic idea was to decide whether the internal part of a certain SubSystem should be represented in the imported EMF model or not. This feature is usually based a specific _block parameter_ of the SubSystems.

* **Additional Matlab Path**: folder paths given here are added to Matlab path prior to model import. This setting allows the user to ensure that everything is available for Simulink to properly load the models and access their dependencies.
 
* **Startup Script names**: the scripts set here are executed prior to model import.

To import a model, open the context menu on a _.mdl_ or _.slx_ file in the package explorer within Eclipse (right click on the file).

![Model Import Menu](screenshots/import.png)

If no default path is set in preferences a popup window will appear automatically to set the required parameters.

![Model Export Popup](screenshots/import_popup.png)

After the model is imported, a manual refresh might be needed on the destination folder to see the EMF model in the Eclipse package explorer.

### Model export
The EMF representation stores all information to build up the Simulink model using only command line model manipulation commands. This process is more simple compared to importing, thus there are only basic parameters for configuring this feature on the export preferences page.

![Model Export Preference Page](screenshots/export_pref.png)

 * **Default result model location**: This field allows the user to select a default destination path for the exported models. 
 * **Additional Matlab Path**: folder paths given here are added to Matlab path prior to model export.
 * **Startup Script names**: the scripts set here are run prior to model export.

To start an export, open the context menu for a _.simulink_ file in the package explorer (right click on the file). The export menu entry is shown in the bicture below.

![Model Export Menu](screenshots/export.png)

If no default export path was set previously on the preferences page, a popup window will appear and the path can be selected.

![Model Export Popup](screenshots/export_popup.png)

Please note that no model with the same name as the exported model should be available on the Matlab path at the time of export. This case Matlab would open that model and edit that, instead of creating a new one.


## Accessing Simulink models
A possible way to work with Simulink is to parse the persisted model files. As a well known major problem with this approach is that the format of the serialized models might change over time (e.g., in 2012 suddenly the _.slx_ format became default instead of the _.mdl_), causing extensive additional work to adapt to these changes for tools based on parsing serialized Matlab file formats. For this reason Massif uses the Java interface of a running Matlab and discovers the model using Simulink model specific Matlab commands. This way it is independent from the format of the files in which models are stored. However, it requires at least one running Matlab instance to work. Currently the following two Matlab Connectors are supported: 

### MatlabControl
One option is to use the open source MatlabControl (https://code.google.com/p/matlabcontrol/) Java API for communicating with Matlab. This is integrated to Massif, the user can select this in Eclipse under the _Window/PreferencesSimulink preferences_ page.

![MatlabControl](screenshots/matlabcontrol_pref.png)

This connector handles Matlab sessions itself. Currently it operates the following way: opens a new Matlab instance, executes the required commands, and after its job is finished closes Matlab. Connection or reconnection to a running Matlab session is not supported with this connector.

**Important**: If you use additional libraries in Simulink, you will have to make sure the [library_collector.m](https://github.com/viatra/massif/blob/master/plugins/hu.bme.mit.massif.simulink.api/scripts/library_collector.m) script is on the Matlab search path when you are running the import (see [issue #80](https://github.com/viatra/massif/issues/80#issuecomment-393805561) for details).

### Command Evaluation Server (MatlabServer)
Another option is to use an RMI client-server based solution to execute Matlab commands programmatically. This option can be selected under the preference page shown in the figure below.

![MatlabServer](screenshots/matlabserver_pref.png)

This allows connection to an already running Matlab session. In order to do so, a _MatlabServer_ has to be started from within Matlab. After you downloaded the zip containing the MatlabServer, extract it to a folder on your computer, then make that folder as your current folder in Matlab.

Edit the Java properties file named _matlabserverconfig.properties_ with the _serveraddress_ and _serverport_ parameters. For example, set `serveraddress = 127.0.0.1` and `serverport = 1098`. Run the _setup_remote_ script. On the screen it will print the registered service name, which has to be entered on the preference page in Eclipse. If everything works well, you should get an output similar to the following:

```
>> setup_remote
Configuration path not provided, considering the following path: PATH\matlabserverconfig.properties

Host address = 127.0.0.1
Host port: 1098
Debug mode: null
Starting Matlab RMI Server...

Address = 127.0.0.1
port = 1098
serviceName = MatlabModelProviderr2012a480

Matlab RMI Server Started!
```

After this setup, the importer is ready to use. Please note, that the _Command Evaluation Server_-based approach is currently only available for Windows.

#### Enable debug mode

Open the `matlabserverconfig.properties` file (next to the setup-remote script) and uncomment the `debug = true` line. If this property is set, the Matlab console will print each executed command and you may be able to solve some issues that are hard to debug on the client side.