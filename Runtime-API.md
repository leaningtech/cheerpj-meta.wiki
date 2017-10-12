# Basic HTML page integrated with CheerpJ

In the example below the main API exposed by CheerpJ can be seen, details for each method is available below.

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

```cheerpjInit``` should be called somewhere in the page to setup the CheerpJ runtime environment. It accept an optional object arguments which can be used to set options. For example: ```cheerpjInit({option:"value"});```

At this time only the ```status``` option is available; it accepts the following values

* ```"default"```: Enables status reporting during initialization and also short "Loading..." messages every time new runtime code is being downloaded.
* ```"splash": Enabled status reporting only during initialization. There will be no feedback after the first window is shown on screen.
* ```"none"```: Disable all status reporting.