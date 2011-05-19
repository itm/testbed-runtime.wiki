# Overview
Testbed Runtime provides a set of bash-scripts that trigger the execution of various BeanShell scripts by the [[Scripting Client]]. You can download the current version [here](https://www.itm.uni-luebeck.de/projects/testbed-runtime-htdocs/tr.experimentation-scripts-0.7.tar.gz). Then, unpack it by running:

```
tar xvzf tr.experimentation-scripts-0.7.tar.gz
```

The extracted directory ```tr.experimentation-scripts-0.7.1``` contains the following subdirectories:

```
bin
lib
scripts
```

The directory ```bin``` contains the executable bash scripts described below, ```lib``` contains the [[Scripting Client]] used to execute the BeanShell scripts and ```scripts``` contains the BeanShell scripts that are being passed to the [[Scripting Client]] upon invocation of one of the bash scripts from the ```bin``` directory.

## check-alive
The ```check-alive``` script uses the method ```WSN.areNodesAlive()``` method to check for a sensor nodes liveness.
### Usage
```
bin/check-alive PROPERTIES_FILE SECRET_RESERVATION_KEYS [NODEURNS]
```
### Example
```
bin/check-alive live.properties urn:wisebed:uzl1:,D2C88AEE416EDD2FD4038BC1252A8900 urn:wisebed:uzl1:0xf859,urn:wisebed:uzl1:0xf860
```

## flash
## free
## list-node-urns
## list-nodes
## listen
## reserve
## reset
## show-wiseml