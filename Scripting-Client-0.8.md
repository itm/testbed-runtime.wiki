The Scripting Client provides an easy way to script interactions with the WISEBED Web Service APIs to e.g. automate experiments.

It consists of an executable JAR that takes a source file and passes it to a [BeanShell interpreter](http://www.beanshell.org/) instance for execution. Prior to execution some additional environment setup (i.e. importing packages, importing static helper functions, ...) is done (see details below).

The scripts are being developed in a Java 1.4-like language (no generics supported!). The big advantage of the scripting client is that you can execute it whereever Java is installed and the only thing you practically need is shell access. You don't even have to compile the scripts as they're interpreted by the BeanShell interpreter.

## Basic Usage

The Scripting Client is an executable jar file that you can start by executing:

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

### Pre-Imported Classes

For your comfort the scripting environment is prepared with a number of classes imports so that you don't have to import every class in every script yourself. Additional classes may still be imported, however.

_Web Service API Binding Classes_

 * [eu.wisebed.api.common](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/common/package-summary.html).*
 * [eu.wisebed.api.controller](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/controller/package-summary.html).*
 * [eu.wisebed.api.rs](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/rs/package-summary.html).*
 * [eu.wisebed.api.rs](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/snaa/package-summary.html).*
 * [eu.wisebed.api.sm](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/sm/package-summary.html).*
 * [eu.wisebed.api.wsn](http://wisebed.eu/api/java/current/reference/eu/wisebed/api/wsn/package-summary.html).*

_Web Service Helpers_

 * eu.wisebed.testbed.api.wsn.WSNServiceHelper
 * eu.wisebed.testbed.api.rs.RSServiceHelper
 * eu.wisebed.testbed.api.snaa.helpers.SNAAServiceHelper

_Additional Helpers specifically for the Scripting Client_

 * de.uniluebeck.itm.wisebed.cmdlineclient.*
 * de.uniluebeck.itm.wisebed.cmdlineclient.jobs.*
 * de.uniluebeck.itm.wisebed.cmdlineclient.protobuf.*
 * de.uniluebeck.itm.wisebed.cmdlineclient.wrapper.*

_Other Utility Classes_

 * [de.uniluebeck.itm.tr.util](http://itm.github.com/itm-utils/javadoc/v0.3.1/reference/de/uniluebeck/itm/tr/util/package-summary.html).*
 * de.itm.uniluebeck.tr.wiseml.WiseMLHelper

 * [java.util](http://download.oracle.com/javase/6/docs/api/index.html?java/util/package-summary.html).*
 * [java.util.concurrent.Future](http://download.oracle.com/javase/6/docs/api/index.html?java/util/concurrent/Future.html)
 * [java.util.concurrent.TimeUnit](http://download.oracle.com/javase/6/docs/api/index.html?java/util/concurrent/TimeUnit.html)
 * [java.util.concurrent.TimeoutException](http://download.oracle.com/javase/6/docs/api/index.html?java/util/concurrent/TimeoutException.html)
 * [java.util.concurrent.ExecutionException](http://download.oracle.com/javase/6/docs/api/index.html?java/util/concurrent/ExecutionException.html)

 * [com.google.common.base](http://docs.guava-libraries.googlecode.com/git-history/v9.0/javadoc/index.html?com/google/common/base/package-summary.html).*
 * [com.google.common.collect](http://docs.guava-libraries.googlecode.com/git-history/v9.0/javadoc/index.html?com/google/common/collect/package-summary.html).*

 * [javax.xml.datatype.DatatypeFactory](http://download.oracle.com/javase/6/docs/api/index.html?javax/xml/datatype/DatatypeFactory.html)
 * [javax.xml.datatype.XMLGregorianCalendar](http://download.oracle.com/javase/6/docs/api/index.html?javax/xml/datatype/XMLGregorianCalendar.html)

### Pre-Initialized Variables

Additionally to pre-imported packages there are some variables available to your script that are already initialized:

| **Variable Name** | **Class**                                               | **Description**       |
|-------------------|---------------------------------------------------------|-----------------------|
| log               | org.slf4j.Logger                                        | Logging facility      |
| helper            | de.uniluebeck.itm.wisebed.cmdlineclient.BeanShellHelper | Static helper methods |

The BeanShellHelper class contains a set of static methods that make writing the scripts less cumbersome.

### Importing Additional Classes in Your Scripts

You can easily import additional classes in your scripts. The set of importable classes is defined through the dependencies that are packaged into the scripting-client jar and the jars you might add to the classpath of the scripting-client environment upon execution. The bundled dependencies can be found in the scripting-client [pom.xml](https://github.com/itm/testbed-runtime/blob/master/clients/scripting-client/pom.xml). To see all (transitive) dependencies please run ```mvn dependency:tree``` in the scripting-client directory.

## Source

See the [Scripting Client module source code](https://github.com/itm/testbed-runtime/tree/v0.7.3/clients/scripting-client) to get the most precise "documentation".

## Example Scripts

The best examples are to be found within scripts that are actually used on a daily basis. Therefore, please take a look at the [scripts](https://github.com/itm/testbed-runtime/tree/v0.7.3/assemblies/experimentation-scripts/src/main/assembly/scripts) in the [Experimentation Scripts](https://github.com/itm/testbed-runtime/tree/v0.7.3/assemblies/experimentation-scripts/) assembly. Please, also take a look at [[Experimentation Scripts 0.7.3]].