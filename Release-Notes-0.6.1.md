During the WISEBED WP2 meeting at Lübeck we noticed an incompatibility between the official WSDL files of the reservation system (RS) that resulted out of a typo (in fact it has been a Java code refactoring gone wild). Therefore, a new release was necessary to be fully WSDL compliant. Because of that, *all client software* and *all backend software must be updated to 0.6.1* in order to be compatible with other WISEBED sites.

The (close to) full list of bugfixes:

* [#176](https://www.itm.uni-luebeck.de/projects/testbed-runtime/ticket/176): Reservation System incompatibility mentioned above
* [#177](https://www.itm.uni-luebeck.de/projects/testbed-runtime/ticket/177): Bug in the virtual links implementation resulting in no virtual link messages being delivered at all 
* [#178](https://www.itm.uni-luebeck.de/projects/testbed-runtime/ticket/178): Incompatibility bug with UBern reservation system 