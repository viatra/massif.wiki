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

### Importer configuration parameters 



## Exporter API example

### Configuration parameters
