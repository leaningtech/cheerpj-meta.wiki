CheerpJ is very easy to use, this tutorial will guide you step by step into compiling an unmodified JAR file to a JAR.JS file. We will also create a basic HTML file integrated with the CheerpJ loader to run the Java application in the browser.

# Download and install CheerpJ

Visit [our download page](https://www.leaningtech.com/cheerpj/download/noncommercial/) and download the CheerpJ archive for your platform. CheerpJ is available for Linux, Mac OS X and Windows.

CheerpJ is distributed as an archive for all the platforms, you can unpack the archive anywhere in the system. During the tutorial we will assume that CheerpJ has been unpacked in the home directory and its root is ```~/cheerpj_1.0/```. Please keep in mind to use a different path in the following commands if you have chosen a different position or you are using a different version of CheerpJ.

# Build or download the JAR file

CheerpJ compiles unmodified JAR files to JavaScript so that they can run in the browser. Java source code is not needed to use CheerpJ. If you are building your own application you should already have its JAR file. For this example we will download a basic Swing example. Download the [TextDemo.jar](https://docs.oracle.com/javase/tutorialJWS/samples/uiswing/TextDemoProject/TextDemo.jar) file.

# Build the JAR.JS file

CheerpJ provides a convenient python program to convert whole JARs to JavaScript: ```cheerpjfy.py```. It supports several options for advanced users, but it's basic syntax is very simple. The following command will generate ```TextDemo.jar.js```

```
~/cheerpj_1.0/cheerpjfy.py TextDemo.jar
```

**NOTE**: ```cheerpjfy.py``` it's a python3 program, you need to have python3 installed on your system.
**NOTE**: On windows you should prefix the command with the ```py``` launcher to use the correct version of python.

# Create an HTML page