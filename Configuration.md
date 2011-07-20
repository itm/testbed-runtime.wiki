The configuration of Testbed Runtime is non-trivial, therefore we provide some scenarios to illustrate the usage of the configuration files. Please feel free to improve, fix or remove outdated documentation!

## Scenarios
### Personal Desktop Testbed
**TODO: Write Me!**

### Small Scale Testbed
**This description needs improvement such as inlined configuration files and explanations of them!**
#### Scenario
The scenario contains a small-sized testbed in which all wireless sensor nodes are attached to the testbed server that exhibits the testbed to the internet as show below:

[[img/quick-start-simple.png]]

#### Components
For setting up the testbed you'll need several components that, together form a fully functional testbed (according to the specifications of the WISEBED project):

 * [[Reservation System]]
 * [[Sensor Network Authentication and Authorization]]
 * [[iWSN]]

The following image describes the scenario above in more detail, describing the Web Service endpoints and node names involved:

[[img/quick-start-simple-details.png]]

#### Configuration
The configuration files for iWSN, SNAA and RS located in [doc/quick-start-simple/](http://github.com/itm/testbed-runtime/tree/master/doc/quick-start-simple/) reflect the scenario above. After you have installed the testbed-runtime assembly, simply copy the files to the ```conf/``` subdirectory. Then replace the hostnames and URNs with hostnames and URNs that fit your needs and reflect your (domain) infrastructure and you're ready to go. 

#### iWSN
The iWSN is here configured (cmp. [doc/quick-start-simple/tr.iwsn-testbed.xml](http://github.com/itm/testbed-runtime/tree/master/doc/quick-start-simple/tr.iwsn-testbed.xml)) to connect with five sensor nodes and to expose itself to web service clients as depicted in the image above. Furthermore the configuration file points to the WiseML file [doc/quick-start-simple/tr.iwsn-wiseml.xml](http://github.com/itm/testbed-runtime/tree/master/doc/quick-start-simple/tr.iwsn-wiseml.xml) that is to be delivered to web service clients asking for the network topology.

For detailed information on configuring and starting the iWSN system please see [[iWSN]].

#### Sensor Network Authentication and Authorization (SNAA)
The SNAA is here configured to use a htpasswd-file for storing authentication credentials. It does so by using the HtpasswdFile module of JAAS which is configured by the file [doc/quick-start-simple/tr.snaa-testbed.jaas](http://github.com/itm/testbed-runtime/blob/master/doc/quick-start-simple/tr.snaa-testbed.jaas) (parameter configfile in [doc/quick-start-simple/tr.snaa-testbed.properties](http://github.com/itm/testbed-runtime/blob/master/doc/quick-start-simple/tr.snaa-testbed.properties)).

The JAAS config file further points to the file [doc/quick-start-simple/tr.snaa-testbed.htpasswd](http://github.com/itm/testbed-runtime/blob/master/doc/quick-start-simple/tr.snaa-testbed.htpasswd) which is a regular htpasswd file as also used by Apache HTTPD.

You guessed right, the clear-text password is *testbeduzl1*.

For detailed information on configuring and starting the SNAA please see [[SNAA]]. 

#### Reservation System (RS)
The configuration file [doc/quick-start-simple/tr.rs-testbed.properties](http://github.com/itm/testbed-runtime/blob/master/doc/quick-start-simple/tr.rs-testbed.properties) reflects the scenario described above. 

The RS is here configured to use an inmemory "persistence" layer (see persistence parameter) as it is the easiest for demonstration purposes. 

For detailed information on configuring and starting the reservation system, as well as on other persistence layers such as JPA or Google Calendar, please see the [[Reservation System]].

### Large Scale Testbed


### Federated Testbeds
