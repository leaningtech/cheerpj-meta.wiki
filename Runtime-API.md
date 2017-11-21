# Basic HTML page integrated with CheerpJ

In the example below the main APIs exposed by CheerpJ can be seen, details for each method is available below.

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
      cheerpjRunMain("AppClass", "/app/my_application_archive.jar:/app/my_dependency_archive.jar"); 
  </script>
</html>
```

# cheerpjInit

```cheerpjInit``` should be called somewhere in the page to setup the CheerpJ runtime environment. It accept an optional object argument which can be used to set options. For example: ```cheerpjInit({option:"value"});```

At this time only the ```status``` and ```listener``` options are available; see below for details.

## ```status```

* ```"default"```: Enables status reporting during initialization and short-lived "Loading..." messages every time new runtime code is being downloaded.
* ```"splash"```: Enabled status reporting only during initialization. There will be no feedback after the first window is shown on screen.
* ```"none"```: Disable all status reporting.

## ```listener```

An object containing callbacks that CheerpJ will use to report various debugging information to the developer. Please note that enabling any listener may have significant performance impact and should not happen in production. Currently only the ```jsLoadReason``` callback is supported.

### ```jsLoadReason(scriptName, directReason, userReason)```

For each new .jar.js which is loaded the system will call this function. It can be useful to debug why some parts of the runtime are unexpectedly loaded.

* ```scriptName```: The name of the JS file being loaded
* ```directReason```: A CheerpJ uncompressed and mangled symbol. The method that most directly caused the load, this may be of limited usefulness since it will most often be a ```java.lang.ClassLoader``` method. Can be ```(Internal)``` if it could not be detected.
* ```userReason```: A CheerpJ uncompressed and mangled symbol. The last not-runtime method in the stack before the loading. This should be more useful in understanding the user code that introduce the dependency. Can be ```(Internal)``` if it could not be detected.

Example usage:

```
var cheerpjListener = {jsLoadReason:function(scriptName, directReason, userReason){ ... }};
cheerpjInit({listener:cheerpjListener});
```

# cheerpjCreateDisplay

This method will create the HTML element that will contain all Java windows. It is only required to run graphical applications.

```cheerpjCreateDisplay(width, height, /*optional*/parent)```

The ```width``` and ```height``` parameter represent the display area size in CSS pixels. It is also possible to specify a parent element if required, if a parent element is not specified the display area will be appended to the page ```body``` element. If a parent is specified it is also possible to pass ```-1``` to both ```width``` and ```height```, in that case the size will correspond to the parent size and it will also change dynamically if the parent is modified by either CSS changes or browser window resize.