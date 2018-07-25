## Overview of Reflection
_Java Reflection_ is a process of examining or modifying the run time behavior of a class at run time.

Reflection is commonly used by programs which require the ability to examine or modify the runtime behavior of applications running in the Java virtual machine. This is a relatively advanced feature and should be used only by developers who have a strong grasp of the fundamentals of the language. 

Java _Reflection_ makes it possible to inspect classes, interfaces, fields, and methods at runtime, without knowing the names of the classes, methods etc. at compile time. It is also possible to instantiate new objects, invoke methods and get/set field values using reflection.

This guide will get into Java reflection in depth. It will explain the basics of Java Reflection for classes, methods, fields, constructors, enums, useful Reflection Utility methods and Reflection Utility class.

## Drawbacks of Reflection
_Reflection_ is powerful, but should not be used indiscriminately. If it is possible to perform an operation without using reflection, then it is preferable to avoid using it. The following concerns should be kept in mind when accessing code via reflection.

### 1. Performance Overhead
Because reflection involves types that are dynamically resolved, certain Java virtual machine optimizations can not be performed. Consequently, reflective operations have slower performance than their non-reflective counterparts, and should be avoided in sections of code which are called frequently in performance-sensitive applications.
### 2. Security Restrictions
Reflection requires a runtime permission which may not be present when running under a security manager. This is in an important consideration for code which has to run in a restricted security context, such as in an Applet.
### 3. Exposure of Internals
Since reflection allows code to perform operations that would be illegal in non-reflective code, such as accessing private fields and methods, the use of reflection can result in unexpected side-effects, which may render code dysfunctional and may destroy portability. The reflective code breaks abstractions and therefore may change behavior with upgrades of the platform.

* The common uses of reflection for accessing and manipulating classes, fields, methods, and constructors.

* The _java.lang.Class_ class provides many methods that can be used to get metadata, examine and change the runtime behavior of a class.

* The _java.lang_ and _java.lang.reflect_ packages provide classes for java reflection.

In this guide, we will learn the reflection for accessing and manipulating classes, fields, methods, and constructors.

## Where it is used
The Reflection API is mainly used in:

* IDE (Integrated Development Environment) e.g. Eclipse, MyEclipse, NetBeans etc.
* Debugger
* Test Tools etc.

Some of the frameworks that use java reflection are:

* JUnit – uses reflection to parse @Test annotation to get the test methods and then invoke it.
* Spring – dependency injection, read more at Spring Dependency Injection
* Tomcat web container to forward the request to correct module by parsing their web.xml files and request URI.
* Eclipse auto-completion of method names
* Struts
* Hibernate


