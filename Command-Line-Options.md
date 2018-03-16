The basic usage of the ```cheerpjfy.py``` build script is:

```
~/cheerpj_preview/cheerpjfy.py application.jar
```

The script also accept various command line options to customize the JAR.JS compilation process.

### --help

Shows all the command line options

### -v

Shows the CheerpJ version and the recommend ```loader.js``` to use in deployment

### --deps=DEPSPATHS

List of ```:``` separated JARs that this JAR depends on. Please note that all the listed JAR paths should be either relative to the target JAR or absolute.

###   --pack-jar=PACKJAR

Generate a packed version of the input JAR. Debug information and all code are removed.

### -j NUMJOBS

Number of parallel compilation jobs

### --natives=NATIVESPATH

Root of the native JS implementations for classes in this JAR file

### --stub-natives=STUBNATIVES

Generate stubs for all native methods for classes in this JAR