# MatlabEngine as the Connector for MATLAB
Recent versions of MATLAB [come with an official Java API](https://www.mathworks.com/help/matlab/matlab-engine-api-for-java.html). Starting from Massif version 0.7.0, you can use this as the connector for MATLAB.

To do so, you need to 
1. copy the `engine.jar` from `$MATLAB_ROOT/extern/engines/java/jar` to `$JAVA_HOME/jre/lib/ext`.
2. Set the `-Dorg.osgi.framework.bootdelegation=com.mathworks.*` and `-Dosgi.parentClassloader=ext` Java VM arguments when starting Massif.