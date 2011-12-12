### I Can't See any Messages
Testbed Runtime by default uses a deframing algorithm in its backend that does packetizing from the UARTs stream into individual packets based on some framing mechanism. If you don't see any output being generated that may be due to the fact that the wrong deframing algorithm is currently configured for your sensor nodes application (and operating system) in the testbeds *ChannelPipeline*. Please see [[Customizing the ChannelPipeline]] for more information on this.

### How Can I Use Serial Port Autodetection?
Please see [[Serial Port Autodetection]].

### How Can I Customize the Logging Behavior?
Please see [[Logging Customization]].

### I Think I Found a Bug, Where Can I Post It?
In the [issue tracker](https://github.com/itm/testbed-runtime/issues). Please make sure to check the existing issues so that issues are not posted twice.

### Is There a Mailing List?
Yes, there is! Please see [[Mailing List]] for details.

### How Can I Contribute?
Easily! The only thing you need is a github account and you're ready to go. If you want to contribute documentation please simply edit the Wiki. Please check [[Contributing]] for more information if you want to contribute code.

### In the large scale testbed scenario, is it possible to use embedded systems like Alix as gateways?
Sure it is! We tested the deployment of a small-scale testbed with 1 testbed server and 1 Alix acting as a gateway, with a few telosb nodes connected to it. We used the linux voyage distribution on our Alix, so if you use that one you should not have any problem. For details on installation and configuration, just follow the instructions, there is no difference in using an embedded system or a standard pc!

### When running TR from my IDE I the connection to the Session Management Service hangs
This behavior has been observed at least on Mac computers depending on the current connectivity status (WLAN, Ethernet, ...). Sometimes the TCP connection to the service is made but then no data is transmitted between Web service client and server and eventually the connection times out. This can be fixed by not binding to all network interfaces (i.e. not using 0.0.0.0 as binding IP address). Please pass the command line parameter ```-DdisableBindAllInterfacesUrl``` to the JVM when starting TR to disable binding to all interfaces.