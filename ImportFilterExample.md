#Example code

An [example here](https://github.com/FTSRG/massif/tree/master/examples/hu.bme.mit.massif.examples.filter) is provided to demonstrate the definition and usage of a custom import filter.

#Documentation for the example

As it is briefly described [here](https://github.com/FTSRG/massif/wiki/ApiUsageExample#importer-api-example), import filters can be used to select which SubSystem blocks should be imported as though they weren't SubSystems. Using filters the internal blocks of the filtered SubSystems will not be present in the imported EMF model. This approach is useful when certain blocks - based on their parameter values and properties - are not important from a certain aspect. With filters for the appropriate blocks one can also reduce import time dramatically. For an import job arbitrary number of filters can be registered.

In the followings the creation of an import filter is introduced with the use of the uploaded example code.

##1. Create an Eclipse plug-in project

Filters are registered to Massif using the extension mechanism of Eclipse. To use this platform service, create an Eclipse plug-in project - the example project it is called `hu.bme.mit.massif.examples.filter`.

Add the following projects to the list of required bundles:
 * `hu.bme.mit.massif.simulink.api`
 * `hu.bme.mit.massif.communication`

##2. Create an extension

Create a `filter` extension to the extension point with ID `hu.bme.mit.massif.simulink.api.import.filters`. Provide a unique identifier and create and implementation class to the interface `ISimulinkImportFilter`.

##3. Implement the filter interface

Due to technical requirements, a public constructor without parameters must be implemented in the filter clas (can have an empty body, like in the example).

Additionally, there are 3 methods in the `ISimulinkImportFilter` interface to be overridden:
 * `getName()`: this method should return the name of the filter as a String. In the example it is MaskFilter
 * `getDescription()`: returns a (short) explanation about the function and purpose of the filter
 * `filter(MatlabCommandFactory commandFactory, String blockFQN)`: returns a Boolean deciding whether the internal blocks of the SubSystem block with the fully qualified name `blockFQN` should be ignored/filtered (value `true` is returned) or not (value `false` is returned). The received `commandFactory` can be used to execute commands within Matlab, allowing the filter to query the parameters of the blocks.

##4. Use the filter

When the filter is successfully created and the plug-in is loaded and started within Eclipse, the filter appears in the preference page as well, under Window/Preferences/Simulink Preferences/Model Import Preferences. Then, like the inbuilt filters, it can be selected using a checkbox. The filter is also registered to the import popup window.