Take the following Java class

```java
public class SomeClass {
    public static void someStaticMethod() {
        ...
    }
    public float someInstanceMethod() {
        ...
    }
    public native int someNativeMethod();
}
```

Java would search for the implementation of ```someNativeMethod``` using the JNI. In the case of CheerpJ you need to provide an implementation at the JavaScript level. This can be useful to use browser functionalities that are not currently directly exposed at the Java level.

Implementing the native methods is a matter of adding a JS function in the global scope with the correctly mangled signature. Since this is a rather involved process, the ```cheerpjfy.py``` script provides functionality to simplify the process by using the ```--stub-natives=destinationDir``` command line option.

Assume the previous class has been compiled and packaged in ```some.jar```, to generate a directory tree for JS native code you can do:

```
mkdir native/
cheerpjfy.py --stub-natives=native/ some.jar
```

In the ```native``` there will be a tree of directories corresponding to Java packages and for each class that has native methods there will be a ClassName_native.js file with some stub code.

When you have implemented the native methods you can packages them together with the compiled code with the following command:

```
cheerpjfy.py --natives=native/ some.jar
```