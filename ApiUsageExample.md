# API usage example

To demonstrate the programatic use of the Massif API, an introductory example project is placed under the massif/examples/hu.bme.mit.massif.examples.api project. In the following sections code fragments are from the corresponding example classes.

## Prerequisites

In order to successfully use the Importer or the Exporter, some other components has to be created first, namely:
 * command evaluator
 * command factory

In the followings an example shows their creation, and there is also an explained example for using both the importer and exporter.

### Command evaluator
In order to be able to execute commands in Matlab, a command evaluator has to be created first:

```java
ICommandEvaluator commandEvaluator = new CommandEvaluatorImpl(new MatlabClient(hostAddress, hostPort, serviceName));
```

This provides low level command evaluation, like sending commands to Matlab in form of strings and receiving the results in array of objects. It is recommended to use the CommandFactory instead for executing commands.

### Command Factory

To wrap low level Matlab commands a command factory is provided, which can be used to create objects that represent common commands in Matlab, and have methods like parameter addition, execution initiation. The factory is to be instantiated in the following way using the previously provided command evaluator:

```java
MatlabCommandFactory factory = new MatlabCommandFactory(commandEvaluator);
```

## Importer API example

The creation of the importer is shown below:
```java
ModelObject model = new ModelObject(modelName, commandEvaluator);
model.setLoadPath(modelPath);

Importer importer = new Importer(model);
```
First a ModelObject is created that represents a model in Simulink. It is parameterized with the model name string and an assigned command evaluator, that is used throughout the import process of the model.

```java
model.registerApplicableFilters("famfilter");
importer.traverseAndCreateEMFModel(ImportMode.FLATTENING);
```
The before the import filters can be registered to the ModelObject. They can be used to exclude some blocks from being exported. In the example, "famfilter" refers to a filter that skips importing the subblocks of subsysems with Tag value of "FAM Leaf".

The import process is then initiated with the `traverseAndCreateEMFModel` method of the importer.

The model is not persisted until an explicit save was done like in the following:
```java
importer.saveEMFModel(/*Name of the imported model*/);
```

## Exporter API example

### Configuration parameters
