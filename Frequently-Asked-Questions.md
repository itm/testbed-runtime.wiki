### I Can't See any Messages
Testbed Runtime by default uses a deframing algorithm in its backend that does packetizing from the UARTs stream into individual packets based on some framing mechanism. If you don't see any output being generated that may be due to the fact that the wrong deframing algorithm is currently configured for your sensor nodes application (and operating system) in the testbeds *ChannelPipeline*. Please see [[Configuring an Experiments ChannelPipeline]] for more information on this.

### How To Use Serial Port Autodetection?
Please see this [mailing list message](http://www.itm.uni-luebeck.de/pipermail/testbed-runtime-users/2010-October/000002.html).

### How Can I Customize the Logging Behavior?
Please see [[Customizing Logging]].

### I Think I Found a Bug, Where Can I Post It?
In the [issue tracker](https://github.com/itm/testbed-runtime/issues). Please make sure to check the existing issues so that issues are not posted twice.

### Is There a Mailing List?
Yes, there is! Please see [[Mailing List]] for details.

### How Can I Contribute?
Easily! The only thing you need is a github account and you're ready to go. If you want to contribute documentation please simply edit the Wiki. Please check [[Contributing]] for more information if you want to contribute code.
