## Overview
In Java, every type is either a reference or a primitive. _Classes_, _enums_, and _arrays_ (which all inherit from java.lang.Object) as well as _interfaces_ are all reference types.
Examples of reference types include _java.lang.String_, all of the wrapper classes for primitive types such as _java.lang.Double_, the interface _java.io.Serializable_, and the enum _javax.swing.SortOrder_. 

There is a fixed set of primitive types: _boolean, byte, short, int, long, char, float, and double_.

_java.lang.Class_ is the entry point for all the reflection operations. For every type of object, JVM instantiates an immutable instance of _java.lang.Class_ that provides methods to examine the runtime properties of the object and create new objects, invoke its method and get/set object fields.

## Reflection Class API Examples

* Get Class Object
* Get Super Class
* Get Public Member Classes
* Get Declared Classes
* Get Declaring Class
* Getting Package Name
* Getting Class Modifiers
* Get Type Parameters
* Get Implemented Interfaces
* Get All Public Methods
* Get All Public Constructors
* Get All Public Fields
* Get All Annotations

In this guide, we will look into all the above important methods of Class. Let's First create BaseInterface,BaseClass and ConcreteClass then we will apply all the reflection API's on these reference types.
### BaseInterface.java
```java
package com.javaguides.reflection.classes;

/**
 * Base Interface
 * @author javaguides.net
 *
 */
public interface BaseInterface {
	void method1();
	void method2(String str);
	void method3(int a);
}
```
### BaseClass.java
```java
package com.javaguides.reflection.classes;

/**
 * 
 * @author javaguides.net
 *
 */
public class BaseClass {
	public void method4(){
		System.out.println("method4");
	}
	
	public void method5(){
		System.out.println("method5");
	}
	
	public void method6(){
		System.out.println("method6");
	}
}
```
### ConcreteClass.java
```java
package com.javaguides.reflection.classes;

/**
 * Concrete class
 * @author javaguides.net
 *
 */

@Deprecated
public class ConcreteClass extends BaseClass implements BaseInterface {
	public int id;
	private String name;

	public ConcreteClass(int id){
		this.id = id;
	}
	public void method1() {
		System.out.println("ConcreteClass :: method 1");
	}

	public void method2(String str) {
		System.out.println("ConcreteClass :: method 2");
	}

	public void method3(int a) {
		System.out.println("ConcreteClass :: method 3");
	}

	// Inner classes
	private class InnerPrivateClass {
	}

	public class InnerPublicClass {
	}

	protected class InnerProtectedClass {
	}

	class InnerDefaultClass {
	}

	// Member enum
	public enum ConcreClassMemberEnum {
	}

	// Member Interface
	public interface ConcreteMemberInterface {
	}

}
```
## Get Class Object
There are 3 ways to get the instance of Class class. They are as follows:

* forName() method of Class class
* getClass() method of Object class
* the .class syntax

Examples to demonstrate 
```java
/**
/**
 * Different ways to obtain class objects.
 * 
 * @throws ClassNotFoundException
 */
public static void classObjects() throws ClassNotFoundException {

	Class<BaseClass> baseClass = BaseClass.class;
	System.out.println(baseClass.getCanonicalName());

	// using forName() method
	// Returns the Class object associated with the class or interface with
	// the given string name
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	System.out.println(concreteClass.getSimpleName());

	// for primitive types
	Class<?> booleanClass = boolean.class;
	System.out.println(booleanClass.getCanonicalName()); // prints boolean

	// wrapper classes
	Class<?> cDouble = Double.TYPE;
	System.out.println(cDouble.getCanonicalName()); // prints double

	// For arrays
	Class<?> cDoubleArray = Class.forName("[D");
	System.out.println(cDoubleArray.getCanonicalName()); // prints double[]

	// Two Dimensional array.
	Class<?> twoDStringArray = String[][].class;
	System.out.println(twoDStringArray.getCanonicalName()); // prints
															// 
        java.lang.String[][]

	// For Collections
	Set<String> s = new HashSet<String>();
	Class c4 = s.getClass();
	System.out.println(c4.getCanonicalName());

	// For String
	Class c = "foo".getClass();
	System.out.println(c.getCanonicalName());
}
```
Output:
```
com.javaguides.reflection.classes.BaseClass
ConcreteClass
boolean
double
double[]
java.lang.String[][]
java.util.HashSet
java.lang.String
```
## Get Super Class
_getSuperclass()_ method on a Class object returns the super class of the class. If this Class represents either the Object class, an interface, a primitive type, or void, then null is returned. If this object represents an array class then the Class object representing the Object class is returned.
```java
/**
 * Get super class of different reference types such as ConcreteClass,
 * Object, String, Wrapper classes, primitives, Arrays
 * 
 * @throws ClassNotFoundException
 */
public void superClassExample() throws ClassNotFoundException {

	// Get super class BaseClass of ConcreteClass.
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	System.out.println(concreteClass.getSuperclass());

	// Get super class of Object class
	System.out.println(Object.class.getSuperclass()); // prints null

	// Get super class of String class
	System.out.println(String.class.getSuperclass());

	// Get super class of String[]
	System.out.println(String[].class.getSuperclass());

	// Get Super class of Integer class
	System.out.println(Integer.class.getSuperclass());
}
```
Output:
```
class com.javaguides.reflection.classes.BaseClass
null
class java.lang.Object
class java.lang.Object
class java.lang.Number
```
## Get Public Member Classes
_getClasses()_ method of a Class representation of object returns an array containing Class objects representing all the public classes, interfaces and enums that are members of the class represented by this Class object. This includes public class and interface members inherited from superclasses and public class and interface members declared by the class. This method returns an array of length 0 if this Class object has no public member classes or interfaces or if this Class object represents a primitive type, an array class, or void.
```java
/**
 * Prints all public class members
 * 
 * @throws ClassNotFoundException
 */
public static void publicMemberClasses() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	Class<?>[] classes = concreteClass.getClasses();
	for (Class<?> class1 : classes) {
		System.out.println(class1.getCanonicalName());
	}
}
```
Output:
```
com.javaguides.reflection.classes.ConcreteClass.ConcreClassMemberEnum
com.javaguides.reflection.classes.ConcreteClass.ConcreteMemberInterface
com.javaguides.reflection.classes.ConcreteClass.InnerPublicClass
```
## Get Declared Classes
_getDeclaredClasses()_ method returns an array of Class objects reflecting all the classes and interfaces declared as members of the class represented by this Class object. The returned array doesn’t include classes declared in inherited classes and interfaces.
```java
/**
 * getDeclaredClasses() method returns an array of Class objects reflecting
 * all the classes and interfaces declared as members of the class
 * represented by this Class object.
 * 
 * @throws ClassNotFoundException
 */
public static void declaredClasses() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	Class<?>[] classes = concreteClass.getDeclaredClasses();
	for (Class<?> class1 : classes) {
		System.out.println(class1.getCanonicalName());
	}
}
```
Output:
```
com.javaguides.reflection.classes.ConcreteClass.ConcreClassMemberEnum
com.javaguides.reflection.classes.ConcreteClass.ConcreteMemberInterface
com.javaguides.reflection.classes.ConcreteClass.InnerDefaultClass
com.javaguides.reflection.classes.ConcreteClass.InnerPrivateClass
com.javaguides.reflection.classes.ConcreteClass.InnerProtectedClass
com.javaguides.reflection.classes.ConcreteClass.InnerPublicClass
```
## Get Declaring Class
_getDeclaringClass()_ method returns the Class object representing the class in which it was declared.
```java
/**
 * getDeclaringClass() method returns the Class object representing the
 * class in which it was declared.
 * 
 * @throws ClassNotFoundException
 */
public static void declaringClass() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass$InnerProtectedClass");
	System.out.println(concreteClass.getDeclaringClass().getCanonicalName());
	// prints com.javaguides.reflection.classes.ConcreteClass
}
```
Output:
```
com.javaguides.reflection.classes.ConcreteClass
```
## Getting Package Name
_getPackage()_ method returns the package for this class. The class loader of this class is used to find the package. We can invoke getName() method of Package to get the name of the package.
```java
/**
 * Gets the package for this class. The class loader of this class is used
 * to find the package
 * 
 * @throws ClassNotFoundException
 */
public static void packageName() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	System.out.println(concreteClass.getPackage());
}
```
Output:
```
package com.javaguides.reflection.classes
```
## Getting Class Modifiers
_getModifiers()_ method returns the int representation of the class modifiers, we can use _java.lang.reflect.Modifier.toString()_ method to get it in the string format as used in source code.
```java
/**
 * Gets the package for this class. The class loader of this class is used
 * to find the package
 * 
 * @throws ClassNotFoundException
 */
public static void classModifiers() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	System.out.println(Modifier.toString(concreteClass.getModifiers()));
	// prints public
}
```
Output:
```
public
```
## Get Type Parameters
_getTypeParameters()_ returns the array of _TypeVariable_ if there are any Type parameters associated with the class. The type parameters are returned in the same order as declared.
```java
//Get Type parameters (generics)
TypeVariable<?>[] typeParameters = Class.forName("java.util.HashMap").getTypeParameters();
for(TypeVariable<?> t : typeParameters)
System.out.print(t.getName()+",");
```
## Get Implemented Interfaces
_getGenericInterfaces()_ method returns the array of interfaces implemented by the class with generic type information. We can also use _getInterfaces()_ to get the class representation of all the implemented interfaces.
```java
/**
 * getGenericInterfaces() method returns the array of interfaces implemented
 * by the class with generic type information.
 * 
 * @throws ClassNotFoundException
 */
public static void genericInterfaces() throws ClassNotFoundException {

	Type[] interfaces = Class.forName("java.util.HashMap").getGenericInterfaces();
	// prints "[java.util.Map<K, V>, interface java.lang.Cloneable,
	// interface java.io.Serializable]"
	System.out.println(Arrays.toString(interfaces));
	// prints "[interface java.util.Map, interface java.lang.Cloneable,
	// interface java.io.Serializable]"
	System.out.println(Arrays.toString(Class.forName("java.util.HashMap").getInterfaces()));
}
```
Output:
```
[java.util.Map<K, V>, interface java.lang.Cloneable, interface java.io.Serializable]
[interface java.util.Map, interface java.lang.Cloneable, interface java.io.Serializable]
```
## Get All Public Methods
_getMethods()_ method returns the array of public methods of the Class including public methods of it’s superclasses and super interfaces.
```java
/**
 * Gets public methods of ConcreteClass, BaseClass, Object.
 * to find the package
 * 
 * @throws ClassNotFoundException
 */
public static void publicMethods() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	Method[] methods = concreteClass.getMethods();
	for (Method method : methods) {
		System.out.println(method.getName());
	}
}
```
Output:
```
method1
method2
method3
method4
method5
method6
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
## Get All Public Constructors
_getConstructors()_ method returns the list of public constructors of the class reference of object.
```java
/**
 * Gets public methods of ConcreteClass, BaseClass, Object.
 * to find the package
 * 
 * @throws ClassNotFoundException
 */
public static void publicConstructors() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	Constructor<?>[] constructors = concreteClass.getConstructors();
	for (Constructor constructor : constructors) {
		System.out.println(constructor.getName());
	}
}
```
Output:
```
com.javaguides.reflection.classes.ConcreteClass
```
## Get All Public Fields
_getFields()_ method returns the array of public fields of the class including public fields of it’s super classes and super interfaces.
```java
/**
 * Gets public methods of ConcreteClass, BaseClass, Object.
 * to find the package
 * 
 * @throws ClassNotFoundException
 */
public static void pulicFields() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	Field[] fields = concreteClass.getFields();
	for (Field field : fields) {
		System.out.println(field.getName());
	}
}
```
Output:
```
id
```
## Get All Annotations
_getAnnotations()_ method returns all the annotations for the element, we can use it with class, fields and methods also. 

```java
/**
 * getAnnotations() method returns all the annotations for the element, 
 *  we can use it with class, fields and methods.
 * 
 * @throws ClassNotFoundException
 */
public static void annotations() throws ClassNotFoundException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.classes.ConcreteClass");
	Annotation[] annotations = concreteClass.getAnnotations();
	for (Annotation annotation : annotations) {
		System.out.println(annotation);
	}
}
```
Output:
```
@java.lang.Deprecated()
```
## Reference
https://docs.oracle.com/javase/tutorial/reflect/class/index.html
https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/package-summary.html
