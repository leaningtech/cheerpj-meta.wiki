# Overview

Traditionally, users had to have Java already installed on their computer to run Java applications and applets. CheerpJ makes it possible to convert Java applications and applet to HTML5 and JavaScript, which can then run on any browser without installing any additional program on the computer.

This also means, though, that CheerpJ needs to dynamically download runtime components which would have been otherwise already on the computer. CheerpJ is already highly optimized and only downloads the components which are actually used. Normally, the very first time a user loads any CheerpJ based application around 10-20MB of data are downloaded from our Cloud Runtime. Subsequent visits do not need to download as much as all the data is cached, the same applies for visiting any other CheerpJ based application as the data is also shared. As a point of comparison, keep in mind that downloading the binary Java installer requires 60+MB.

This initial download may take some time on computers with a slower connection and the user may perceive this as the application being "slow", even if all the time is actually spend downloading. This page provides recommendation to reduce download time and improve the user experience.

# Enable compression for JS file on your application server

In our experience it is not uncommon to see that most of the loading time is spent downloading the main ```jar.js``` file for the application (i.e. not from the runtime). It is critical that the Web server on which your application is deployed has gzip compression enabled for JS file. We already enable gzip (or better) compression on our Cloud Runtime.

# Reduce the size of the JAR file by stripping code and debug info

```cheerpjfy.py``` supports a command line option (```--pack-jar```) to generate a smaller JAR for deployment. This smaller JAR does not contain any code and cannot be used anymore to run the application. It is however sufficient to support reflection in the context of CheerpJ. See [here](https://github.com/leaningtech/cheerpj-meta/wiki/Command-Line-Options#--pack-jarpackjar)

# Preload resources

CheerpJ cannot predict which runtime resources are required by a given application, but it does include support to profile real world requests during deployment to optimize the download time for users.

Taking advantage of preloading is a 2 step process

