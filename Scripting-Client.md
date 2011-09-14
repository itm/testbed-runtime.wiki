The Scripting Client provides an easy way to script interactions with the WISEBED Web Service APIs to e.g. automate experiments. It provides an executable JAR that takes a source file and basically passes it to a [BeanShell interpreter](http://www.beanshell.org/) to execute it. It additionally provides some environmental setup (i.e. importing packages, importing static helper functions, ...) before the script is executed, thereby giving the script access to these ressources. The scripts are being developed in a Java 1.4-like language (no generics supported!). The big advantage of the scripting client is that you can execute it whereever Java is installed and the only thing you practically need is shell access. You don't even have to compile the scripts as they're interpreted by the BeanShell interpreter.

For more information on how the Scripting Client works please check [its source code](https://github.com/itm/testbed-runtime/tree/master/clients/scripting-client) and the [[Experimentation Scripts]] assembly (download from [[Downloads]]) which basically is a collection of scripts for common experimentation tasks that are being executed by the Scripting Client.

## Basic Usage

The Scripting Client is being built to an executable jar file that you can start by executing:

```
java -jar tr.scripting-client-$VERSION-onejar.jar
```

### Command Line Parameters

| Short | Long       | Arguments   | Comment                                                       | Optional |
|-------|------------|-------------|---------------------------------------------------------------|----------|
| f     | file       | $FILE       | The bean shell script to execute                              | false    |
| p     | properties | $PROPERTIES | A .properties file with key/value pairs to pass to the script | false    |
| v     | verbose    |             | Verbose logging output                                        | true     |
| h     | help       |             | Print help                                                    | true     |

The filename that is passed in the ```properties``` argument is expected to correspond to what is defined for the Java [Properties](http://download.oracle.com/javase/6/docs/api/java/util/Properties.html) class. Example:

```
testbed.snaa.endpointurl = http://wisebed.itm.uni-luebeck.de:8890/snaa
testbed.rs.endpointurl   = http://wisebed.itm.uni-luebeck.de:8889/rs
testbed.sm.endpointurl   = http://wisebed.itm.uni-luebeck.de:8888/sessions
testbed.urnprefixes      = urn:wisebed:uzl1:
```

All properties will be set as environment variables in the JVM environment. This is basically the same effect as if starting the JVM with e.g., ```java -Dpropertyname=propertyvalue ...```. Please note that this can be done additionaly. This way (either through command line arguments to the JVM or through the properties file) you can pass arguments to your script. In the script itself you will then be able to read the arguments e.g., like this:

```
String snaaEndpointUrl = System.getProperty("testbed.snaa.endpointurl");
```

## Environment

### Imported Classes

For your comfort the scripting environment is prepared with a number of classes imports so that you don't have to import every class in every script yourself. Additional classes may still be imported, however.

_Web Service API Binding Classes_

 * [eu.wisebed.api.common](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/common/package-summary.html).*
 * [eu.wisebed.api.controller](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/controller/package-summary.html).*
 * [eu.wisebed.api.rs](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/rs/package-summary.html).*
 * [eu.wisebed.api.sm](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/sm/package-summary.html).*
 * [eu.wisebed.api.wsn](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/wsn/package-summary.html).*

_Web Service Helpers_

 * eu.wisebed.testbed.api.wsn.WSNServiceHelper
 * eu.wisebed.testbed.api.rs.RSServiceHelper
 * eu.wisebed.testbed.api.snaa.helpers.SNAAServiceHelper

_Additional Helpers specifically for the Scripting Client_

 * de.uniluebeck.itm.wisebed.cmdlineclient.*
 * de.uniluebeck.itm.wisebed.cmdlineclient.jobs.*

_Other Utility Classes_

 * de.uniluebeck.itm.tr.util.*
 * de.itm.uniluebeck.tr.wiseml.WiseMLHelper
 * java.util.concurrent.TimeUnit

### Pre-Initialized Variables

Additionally to pre-imported packages there are some variables available to your script that are already initialized:

| **Variable Name** | **Class**                                               | **Description**       |
|-------------------|---------------------------------------------------------|-----------------------|
| log               | org.slf4j.Logger                                        | Logging facility      |
| helper            | de.uniluebeck.itm.wisebed.cmdlineclient.BeanShellHelper | Static helper methods |

The BeanShellHelper class contains a set of static methods that make writing the scripts less cumbersome.

## Examples

The best examples are to be found within scripts that are actually used on a daily basis. Therefore, please take a look at the [scripts](https://github.com/itm/testbed-runtime/tree/v0.7.2/assemblies/experimentation-scripts/src/main/assembly/scripts) in the [Experimentation Scripts](https://github.com/itm/testbed-runtime/tree/v0.7.2/assemblies/experimentation-scripts/) assembly. Please, also take a look at the corresponding [Wiki page](https://github.com/itm/testbed-runtime/wiki/Experimentation-Scripts).