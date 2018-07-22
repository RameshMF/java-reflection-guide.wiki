## Overview
A field may be either of primitive or reference type. There are eight primitive types: _boolean, byte, short, int, long, char, float, and double_. A reference type is anything that is a direct or indirect subclass of _java.lang.Object_ including _interfaces_, _arrays_, and _enumerated_ types.

Reflection API provides several methods to analyze Class fields and modify their values at runtime, in this guide, we will look into some of the commonly used reflection functions for methods.

## Reflection for Field API Example
* Get All Public Fields
* Get Public Field
* Field Declaring Class
* Get Field Type
* Get/Set Public Field Value
* Get/Set Private Field Value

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
	Class<?> concreteClass = Class.
               forName("com.javaguides.reflection.classes.ConcreteClass");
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

## Get Public Field
Reflection API also provides method to get specific public field of a class through _getField()_ method. This method look for the field in the specified class reference and then in the super interfaces and then in the super classes.
```java
/**
 * Returns a Field object that reflects the specified public member 
 * field of the class or interface represented by this Class object.
 * @throws ClassNotFoundException
 * @throws SecurityException 
 * @throws NoSuchFieldException 
 */
public static void pulicFields() throws ClassNotFoundException, 
                                      NoSuchFieldException,SecurityException {
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.fields.User");
	Field field = concreteClass.getField("id");
	System.out.println(field.getName());
}
```
Output:
```
id
```
## Field Declaring Class
We can use _getDeclaringClass()_ of field object to get the class declaring the field.
```java
/**
 * field object to get the class declaring the field id.
 * @throws ClassNotFoundException
 * @throws NoSuchFieldException
 * @throws SecurityException
 */
public static void fieldDeclaringClass() throws ClassNotFoundException
        , NoSuchFieldException, SecurityException{
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.fields.User");
	Field field = concreteClass.getField("id");
	System.out.println(field.getDeclaringClass().getCanonicalName());
}
```
Output:
```
com.javaguides.reflection.fields.User
```
## Get Field Type
_getType()_ method returns the Class object for the declared field type, if field is primitive type, it returns the wrapper class object.
```java
/**
 * getType() method returns the Class object for the declared field type, 
 * if field is primitive type, it returns the wrapper class object.
 * @throws ClassNotFoundException
 * @throws NoSuchFieldException
 * @throws SecurityException
 */
public static void fieldType() throws ClassNotFoundException
        , NoSuchFieldException, SecurityException{
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.fields.User");
	Field field = concreteClass.getField("id");
	System.out.println(field.getType().getCanonicalName());
}
```
Output:
```
int
```
## Get/Set Public Field Value
We can get and set the value of a field in an Object using reflection.
```java
/**
 * get and set public field id value.
 * @throws ClassNotFoundException
 * @throws NoSuchFieldException
 * @throws SecurityException
 * @throws IllegalAccessException 
 * @throws IllegalArgumentException 
 */
public static void setFieldValue() throws ClassNotFoundException, 
        NoSuchFieldException, SecurityException, IllegalArgumentException, IllegalAccessException{
	Class<?> concreteClass = Class.forName("com.javaguides.reflection.fields.User");
	User user = new User(10);
	Field field = concreteClass.getField("id");
	
	// Get value from concreteClass2 object
	System.out.println(field.getInt(user));
	
	// Set value to concreteClass2
	field.set(user, 20);
	
	// Get value from concreteClass2 object
	System.out.println(field.getInt(user));
}
```
Output:
```
10
20
```
## Get/Set Private Field Value
We know that private fields and methods can’t be accessible outside of the class but using reflection we can get/set the private field value by turning off the java access check for field modifiers.
```java
/**
 * get/set the private field value by turning off the java access check for field modifiers.
 * @throws ClassNotFoundException
 * @throws NoSuchFieldException
 * @throws SecurityException
 * @throws IllegalAccessException 
 * @throws IllegalArgumentException 
 */
public static void setPrivateFieldValue() throws ClassNotFoundException,
        NoSuchFieldException, SecurityException, IllegalArgumentException, IllegalAccessException{
	Field privateField = Class.forName("com.javaguides.reflection.fields.User").getDeclaredField("name");
	//turning off access check with below method call
	privateField.setAccessible(true);
	User user = new User(10);
	System.out.println(privateField.get(user)); // prints "private string"
	privateField.set(user, "private string updated");
	System.out.println(privateField.get(user)); //prints "private string updated"
}
```
Output:
```
null
private string updated
```
## Complete Source Code for Reference
```java
package com.javaguides.reflection.fields;

import java.lang.reflect.Field;

/**
 * Reflection For Field class API.
 * @author javaguide.net
 *
 */
public class ReflectionForFields {
	/**
	 * Returns a Field object that reflects the specified public member 
	 * field of the class or interface represented by this Class object.
	 * @throws ClassNotFoundException
	 * @throws SecurityException 
	 * @throws NoSuchFieldException 
	 */
	public static void pulicFields() throws ClassNotFoundException,
	    NoSuchFieldException,SecurityException {
		Class<?> concreteClass = Class.forName("com.javaguides.reflection.fields.User");
		Field field = concreteClass.getField("id");
		System.out.println(field.getName());
	}

	/**
	 * field object to get the class declaring the field id.
	 * @throws ClassNotFoundException
	 * @throws NoSuchFieldException
	 * @throws SecurityException
	 */
	public static void fieldDeclaringClass() throws ClassNotFoundException,
	    NoSuchFieldException, SecurityException{
		Class<?> concreteClass = Class.forName("com.javaguides.reflection.fields.User");
		Field field = concreteClass.getField("id");
		System.out.println(field.getDeclaringClass().getCanonicalName());
	}
	
	/**
	 * getType() method returns the Class object for the declared field type, 
	 * if field is primitive type, it returns the wrapper class object.
	 * @throws ClassNotFoundException
	 * @throws NoSuchFieldException
	 * @throws SecurityException
	 */
	public static void fieldType() throws ClassNotFoundException,
	    NoSuchFieldException, SecurityException{
		Class<?> concreteClass = Class.forName("com.javaguides.reflection.fields.User");
		Field field = concreteClass.getField("id");
		System.out.println(field.getType().getCanonicalName());
	}
	
	/**
	 * get and set public field id value.
	 * @throws ClassNotFoundException
	 * @throws NoSuchFieldException
	 * @throws SecurityException
	 * @throws IllegalAccessException 
	 * @throws IllegalArgumentException 
	 */
	public static void setFieldValue() throws ClassNotFoundException, NoSuchFieldException,
	    SecurityException, IllegalArgumentException, IllegalAccessException{
		Class<?> concreteClass = Class.forName("com.javaguides.reflection.fields.User");
		User user = new User(10);
		Field field = concreteClass.getField("id");
		
		// Get value from concreteClass2 object
		System.out.println(field.getInt(user));
		
		// Set value to concreteClass2
		field.set(user, 20);
		
		// Get value from concreteClass2 object
		System.out.println(field.getInt(user));
	}
	
	/**
	 * get/set the private field value by turning off the java access check for field modifiers.
	 * @throws ClassNotFoundException
	 * @throws NoSuchFieldException
	 * @throws SecurityException
	 * @throws IllegalAccessException 
	 * @throws IllegalArgumentException 
	 */
	public static void setPrivateFieldValue() throws ClassNotFoundException, 
	    NoSuchFieldException, SecurityException, IllegalArgumentException, IllegalAccessException{
		Field privateField = Class.forName("com.javaguides.reflection.fields.User").getDeclaredField("name");
		//turning off access check with below method call
		privateField.setAccessible(true);
		User user = new User(10);
		System.out.println(privateField.get(user)); // prints "private string"
		privateField.set(user, "private string updated");
		System.out.println(privateField.get(user)); //prints "private string updated"
	}
	
	public static void main(String[] args) throws ClassNotFoundException,
	    NoSuchFieldException,SecurityException, IllegalArgumentException, IllegalAccessException {
		//pulicFields();
		//fieldDeclaringClass();
		//fieldType();
		//setFieldValue();
		setPrivateFieldValue();
	}
	
	
}
````
## Reference
https://docs.oracle.com/javase/tutorial/reflect/class/index.html
https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/package-summary.html
