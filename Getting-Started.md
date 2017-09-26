To begin testing CheerpJ you need to have the ```cheerp_preview.tar.bz2```/```cheerp_preview.zip``` archive already on your system.

Decompress the cheerpj preview archive anywhere, for example in ```~/cheerpj_preview```

# Converting a single JAR to a JAR.JS file

```cheerpjfy.py``` it's an helper script that automatically handles unpacking, compilation and optimization of  whole JAR files and it's the preferred way of compiling code using CheerpJ.

The basic usage is very simple:

```
~/cheerpj_preview/cheerpjfy.py application.jar
```

This command will generate a file called ```application.jar.js```. CheerpJ will automatically try to load the corresponding JAR.JS file for each JAR in the classpath, so if you deploy the JAR.JS file in the same directory as the JAR it's going to be automatically used.

**Windows users:** You will need to have python3 installed on the system. Python provides a launcher called ```py``` that will automatically detect and use the right version of python for a given script. To use ```cheerpjfy.py``` on Windows you need to prefix all the commands with ```py```, for example:

```
py c:\cheerpj_preview\cheerpjfy.py application.jar
```

# Converting multiple JARs to JAR.JS's files

If your JAR is using code from another JAR, the ```cheerpjfy.py``` command line must be modified as such

```
~/cheerpj_preview/cheerpjfy.py --deps dependency.jar application.jar
```

This command will generate ```application.jar.js``` but **not** ```dependency.jar.js```. It should be compiled separately by invoking ```~/cheerpj_preview/cheerpjfy.py dependency.jar```.

It is in general safe to put the target JAR in the ```--deps``` list, although it is not required. If you have an application composed of many JARs you can do something like this:

```
for f in one.jar two.jar three.jar
do
    ~/cheerpj_preview/cheerpjfy.py --deps one.jar:two.jar:three.jar $f
done
```

# Basic HTML page for testing

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>CheerpJ test</title>
    <script src="https://cjrtnc.leaningtech.com/loader.js"></script>
  </head>
  <body>
  </body>
  <script>
      cheerpjInit();
      cheerpjCreateDisplay(800,600);
      cheerpjRunMain("AppClass", "/app/application.jar:/app/dependency.jar"); 
  </script>
</html>
```
This page will initialize the CheerpJ system, create a graphical environment to contain all Java windows and then execute the ```main``` method of ```AppClass```. The second parameter of cheerpjRunMain is a ```:``` separated list of JARs where application classes can be found (the classpath). The ```/app/``` is a virtual file system mount point that reference the root of the web server this page is loaded from.

With this basic setup CheerpJ can already run code by compiling it on the fly with the ```cheerpj.js``` compiler. You can generate much faster code ahead of time by using the ```cheerpjfy.py``` tool.

# Converting an applet

Applets can be run by Chrome users using the [CheerpJ Applet Runner](https://chrome.google.com/webstore/detail/cheerpj-applet-runner-bet/bbmolahhldcbngedljfadjlognfaaein) chrome extension. To support all users by default you can add the following tag to your page

```
<script src="https://cjrtnc.leaningtech.com/loader.js"></script>
```

This should be enough to get the applet to run, but to achieve higher performance we recommend pre-compiling the JAR or JARs files to JAR.JS's files as described above. The pre-compiled JAR.JS's files should be deployed alongside (i.e. in the same directory) the original JAR files.