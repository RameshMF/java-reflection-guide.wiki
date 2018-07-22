## Overview
The [java.lang.reflect.Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html) class provides APIs to access information about a method's modifiers, return type, parameters, annotations, and thrown exceptions. It also be used to invoke methods.

## Reflection Method API Examples

* Get Public Method
* Invoking Public Method
* Get All Public Methods
* Obtaining Method Type Information

In this guide, we will look into all the above important methods of Class. Let's First create Employee.java class and then we will apply all the reflection API's on Employee class methods.
### Employee.java
```java
package com.javaguides.reflection.methods;

public class Employee {
	
	private int id;
	private String name;
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
}
```
## Get Public Method
We can use _getMethod()_ to get a public method of class, we need to pass the method name and parameter types of the method. If the method is not found in the class, reflection API looks for the method in superclass.
```java
Class<?> concreteClass = Class.forName("com.javaguides.reflection.methods.Employee");
Method method = concreteClass.getMethod("getName");
System.out.println(method.getName());

Method method2 = concreteClass.getMethod("getId", String.class);
System.out.println(method2.getName());

Method putMethod = Class.forName("java.util.HashMap").getMethod("put", Object.class, Object.class);
// get method parameter types, prints "[class java.lang.Object, class
// java.lang.Object]"
System.out.println(Arrays.toString(putMethod.getParameterTypes()));
// get method return type, return "class java.lang.Object", class
// reference for void
System.out.println(putMethod.getReturnType());
// get method modifiers
System.out.println(Modifier.toString(method.getModifiers()));
```
Output:
```
getName
setId
[class java.lang.Object, class java.lang.Object]
class java.lang.Object
public
```
## Invoking Public Method
We can use _invoke()_ method of Method object to invoke a method, in below example code let's invoke put method on HashMap using reflection.
```java

Method method = Class.forName("java.util.HashMap").getMethod("put", Object.class, Object.class);
Map<String, String> hm = new HashMap<>();
method.invoke(hm, "key", "value");
System.out.println(hm); // prints {key=value}
```
## Get All Public Methods
_getMethods()_ method returns the array of public methods of the Class including public methods of it’s superclasses and super interfaces.
```java
Class<?> concreteClass = Class.forName("com.javaguides.reflection.methods.Employee");
Method[] methods = concreteClass.getMethods();
for (Method method : methods) {
	System.out.println(method.getName());
}
```
Output:
```
getName
getId
setName
setId
wait
wait
wait
equals
toString
hashCode
getClass
notify
notifyAll
```
## Obtaining Method Type Information
This example illustrates how to enumerate all of the declared methods in a given class and retrieve the return, parameter, and exception types for all the methods of the given name.
```java
public static void reflectionMethodExamples() {
	final String fmt = "%24s: %s%n";
	try {
		Class<?> c = Class.forName("com.javaguides.reflection.methods.Employee");
		Method[] allMethods = c.getDeclaredMethods();
		for (Method m : allMethods) {
			out.format("%s%n", m.toGenericString());

			out.format(fmt, "ReturnType", m.getReturnType());
			out.format(fmt, "GenericReturnType", m.getGenericReturnType());

			Class<?>[] pType = m.getParameterTypes();
			Type[] gpType = m.getGenericParameterTypes();
			for (int i = 0; i < pType.length; i++) {
				out.format(fmt, "ParameterType", pType[i]);
				out.format(fmt, "GenericParameterType", gpType[i]);
			}

			Class<?>[] xType = m.getExceptionTypes();
			Type[] gxType = m.getGenericExceptionTypes();
			for (int i = 0; i < xType.length; i++) {
				out.format(fmt, "ExceptionType", xType[i]);
				out.format(fmt, "GenericExceptionType", gxType[i]);
			}
		}
		// production code should handle these exceptions more gracefully
	} catch (ClassNotFoundException x) {
		x.printStackTrace();
	}
}
```
Output:
```
public java.lang.String com.javaguides.reflection.methods.Employee.getName()
              ReturnType: class java.lang.String
       GenericReturnType: class java.lang.String
public int com.javaguides.reflection.methods.Employee.getId()
              ReturnType: int
       GenericReturnType: int
public void com.javaguides.reflection.methods.Employee.setName(java.lang.String)
              ReturnType: void
       GenericReturnType: void
           ParameterType: class java.lang.String
    GenericParameterType: class java.lang.String
private int com.javaguides.reflection.methods.Employee.getAge()
              ReturnType: int
       GenericReturnType: int
public void com.javaguides.reflection.methods.Employee.setId(int)
              ReturnType: void
       GenericReturnType: void
           ParameterType: int
    GenericParameterType: int
```
## Reference
https://docs.oracle.com/javase/tutorial/reflect/class/index.html

https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/package-summary.html

https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html