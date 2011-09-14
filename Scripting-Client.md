The Scripting Client provides an easy way to script interactions with the WISEBED Web Service APIs to e.g. automate experiments. It provides an executable JAR that takes a source file and basically passes it to a [BeanShell interpreter](http://www.beanshell.org/) to execute it. It additionally provides some environmental setup (i.e. importing packages, importing static helper functions, ...) before the script is executed, thereby giving the script access to these ressources. The scripts are being developed in a Java 1.4-like language (no generics supported!). The big advantage of the scripting client is that you can execute it whereever Java is installed and the only thing you practically need is shell access. You don't even have to compile the scripts as they're interpreted by the BeanShell interpreter.

For more information on how the Scripting Client works please check [its source code](https://github.com/itm/testbed-runtime/tree/master/clients/scripting-client) and the [[Experimentation Scripts]] assembly (download from [[Downloads]]) which basically is a collection of scripts for common experimentation tasks that are being executed by the Scripting Client.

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
