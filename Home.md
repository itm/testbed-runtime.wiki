[[img/testbed-runtime-logo.png]]

Testbed Runtime is the reference implementation of the wireless sensor network testbed platform WISEBED. It implements the Web Service APIs defined by the european research project WISEBED:

* [iWSN](http://www.wisebed.eu/images/stories/deliverables/TR/TR-iWSN-API-V2.3.pdf): Wireless Sensor Network API v2.3
* [RS](http://www.wisebed.eu/images/stories/deliverables/TR/TR-SNAA-API-V1.pdf): Reservation System API v1.0
* [SNAA](http://www.wisebed.eu/images/stories/deliverables/TR/TR-RS-API-V1.pdf): Sensor Network Authentication and Authorization API v1.0

## News

### Moved client applications 'scripting-client' and 'experimentation-scripts' to new home
We have recently moved the '[scripting-client](https://github.com/wisebed/scripting-client)' and '[experimentation-scripts](https://github.com/wisebed/experimentation-scripts)' projects to their new home under https://github.com/wisebed/. The projects realize clients to the official WISEBED APIs. Although they were started as part of the Testbed Runtime project, Testbed Runtime is essentially the back end implementation of the WISEBED APIs ([wsdl](https://github.com/wisebed/api-wsdl), [java](https://github.com/wisebed/api-java)) and should therefore only back end components. Also, we moved the documentation of the individual projects to their new homes.

### 26.07.2012 Release of Testbed Runtime 0.8.4
Fixes a bug reported yesterday afternoon that hindered some messages to arrive at the sensor node if the followed a certain byte-pattern, as well as two other fixes regarding the shutdown behavior of Testbed Runtime iWSN (see [issue tracker](https://github.com/itm/testbed-runtime/issues?milestone=15&state=closed) for details). Please grab your copy from the [[Downloads]] page!

### 24.07.2012 Release of Testbed Runtime 0.8.3
Fixed a series of bugs in the 0.8 branch. Please check out the [[Release Notes 0.8.3]] and grab your copy from the [[Downloads]] page!

### 09.02.2012 Release of Testbed Runtime 0.7.3
Fixed a bug in the reservation system implementation (see #137). Please grab your copy from the [[Downloads]] page! 

### 12.01.2012 Release of Testbed Runtime 0.8.1
Fixing high CPU load bug on gateway machines running iWSN. Please check out the [[Release Notes 0.8.1]] and grab your copy from the [[Downloads]] page!

### 03.01.2012 Release of Testbed Runtime 0.8
Featuring automatic configuration reloading, automatic device detection and reconnection, pre-configurable channel pipelines and loads of other new features! Please check out the [[Release Notes 0.8]] and grab your copy from the [[Downloads]] page!

### 19.07.2011 Release of Testbed Runtime 0.7.2
Featuring the implementation of ```WSN.setChannelPipeline()``` and ```WSN.getSupportedChannelHandlers()``` based on the new driver architecture, preliminary OTAP support and lots of other stuff! Please checkout out the [[Release Notes 0.7.2]] and grab your copy from the [[Downloads]] page!

## Clients
Testbed Runtime ships with clients that allow users to conduct experiments on any WISEBED-compatible testbed.

* [[Scripting Client]]
* [[Experimentation Scripts]]
* [[Debugging GUI Client]]

Please also check out the [WiseUI](http://github.com/itm/wiseui) project which aims to provide a Web-based user interface for WISEBED (currently under heavy development).

## Documentation
* [[Frequently Asked Questions]]
* [[Installation]]
* [[Configuration]]
* [[Customizing the ChannelPipeline]]
* [[Logging Customization]]
* [[Development]]
* [[Design Documents]]