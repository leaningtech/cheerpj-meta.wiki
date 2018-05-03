This page is a collection of different steps to reduce the startup time of a Java application converted with CheerpJ. 

# Overview

Traditionally, users had to have Java preinstalled on their computer in order to run Java applications and applets. CheerpJ converts Java to HTML5/JavaScript, allowing to run applications and applets on browser without users having to install any additional dependency on their computer.

Similarly to their JVM counterparts, applications converted to JavaScript with CheerpJ require runtime components to be loaded during execution. In CheerpJ, runtime components are JavaScript modules that are loaded on demand, only if required. The CheerpJ runtime is highly optimised to minimise the total download size of an 'average' application, totalling 10-20MB of data for a typical download (as a point of comparison, the approximate size of the Java runtime installer is over 60MB). All downloaded components of CheerpJ are cached by the browser, which reduces the download time in subsequent executions of a same application.

This page provides a list of recommendations toi reduce the one-time download size, and the resulting application first startup time.

# Enable compression of JavaScript files on your application server

In our experience it is not uncommon to see that most of the loading time is spent downloading the main ```jar.js``` file for the application (i.e. not from the runtime). It is critical that the Web server on which your application is deployed has gzip compression enabled for JavaScript file. 

If you are using the CheerpJ cloud runtime (most likely you will be doing this), you don't need to do anything, as gzip (or better) compression is already enabled on our servers.

# Reduce the size of the JAR file

```cheerpjfy.py``` supports a command line option (```--pack-jar```) to generate a smaller JAR for deployment. This smaller JAR does not contain any code and cannot be used anymore to run the application. It is however sufficient to support reflection in the context of CheerpJ. See [here](https://github.com/leaningtech/cheerpj-meta/wiki/Command-Line-Options#--pack-jarpackjar)

# Preload resources

CheerpJ cannot predict which runtime resources are required by a given application, but it does include support to profile real world requests during deployment to optimize the download time for users.

Taking advantage of preloading is a 2 step process

1. Run the application normally using CheerpJ. After the application is loaded, open the JavaScript console of the browser (e.g. Ctrl+Shift+I on many browsers), and type

```cjGetRuntimeResources()```

The result will be something like ```["/lts/file1","/lt/file2"]```, and it should be used in step 2. Please note that the JavaScript console may enclose the string between quotes (```"```). Ignore those. See [here](https://github.com/leaningtech/cheerpj-meta/wiki/Runtime-API#cjgetruntimeresources) for more information.

2. Modify the CheerpJ integration to enable preloading. You only need to change the ```cheerpjInit``` call, to pass the ```preloadResources``` option. For example: ```cheerpjInit({preloadResources:["/lts/file1","/lt/file2"]});``` See [here](https://github.com/leaningtech/cheerpj-meta/wiki/Runtime-API#preloadresources) for more information.

When preloading is enabled CheerpJ will be able to download multiple resources in parallel with the execution of the program. This will greatly improve loading time.