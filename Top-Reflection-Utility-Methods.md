In this article, we will learn the useful reflection utility methods. You can use these file utility methods in your day to day project work. 
Let's list 20 useful and commonly used reflection utility methods.

Reflection API for Methods
## 1. Find Field
find a Field on the supplied Class with the supplied name. Searches all superclasses up to Object.
```java
public static Field findField(Class<?> clazz, String name) {
	Class<?> searchType = clazz;
	while (Object.class != searchType && searchType != null) {
		Field[] fields = searchType.getDeclaredFields();
		for (Field field : fields) {
			if ((name == null || name.equals(field.getName()))) {
				return field;
			}
		}
		searchType = searchType.getSuperclass();
	}
	return null;
}
```
## 2. Set Field
Set the field represented by the supplied Field field object on the specified Object target object to the specified value.
```java

public static void setField(Field field, Object target, Object value) {
	try {
		field.set(target, value);
	} catch (IllegalAccessException ex) {
		throw new IllegalStateException(
				"Unexpected reflection exception - " + ex.getClass().getName() + ": " + ex.getMessage());
	}
}
```
## 3. Get Field
Get the field represented by the supplied Field field object on the specified Object target object.
```java
public static Object getField(Field field, Object target) {
	try {
		return field.get(target);
	} catch (IllegalAccessException ex) {
		throw new IllegalStateException(
				"Unexpected reflection exception - " + ex.getClass().getName() + ": " + ex.getMessage());
	}
}
```
## 4. Make the Given Field Accessible
Make the given field accessible, explicitly setting it accessible if necessary.
```java
public static void makeAccessible(Field field) {
	if ((!Modifier.isPublic(field.getModifiers()) || !Modifier.isPublic(field.getDeclaringClass().getModifiers())
			|| Modifier.isFinal(field.getModifiers())) && !field.isAccessible()) {
		field.setAccessible(true);
	}
}
```
## 5. Check Field "public static final" constant
Determine whether the given field is a "public static final" constant.
```java
public static boolean isPublicStaticFinal(Field field) {
	int modifiers = field.getModifiers();
	return (Modifier.isPublic(modifiers) && Modifier.isStatic(modifiers) && Modifier.isFinal(modifiers));
}
```
## 6. Get Fields Including Super Classes
```
public static List<Field> getFieldsIncludingSuperclasses( Class<?> clazz )
{
	List<Field> fields = new ArrayList<Field>( Arrays.asList( clazz.getDeclaredFields() ) );

	Class<?> superclass = clazz.getSuperclass();

	if ( superclass != null )
	{
		fields.addAll( getFieldsIncludingSuperclasses( superclass ) );
	}

	return fields;
}
```
## 7. Find Method
find a Method on the supplied class with the supplied name and no parameters. Searches all superclasses up to Object.
```java
public static Method findMethod(Class<?> clazz, String name) {
	Class<?> searchType = clazz;
	while (searchType != null) {
		Method[] methods = (searchType.isInterface() ? searchType.getMethods() : searchType.getDeclaredMethods());
		for (Method method : methods) {
			if (name.equals(method.getName())) {
				return method;
			}
		}
		searchType = searchType.getSuperclass();
	}
	return null;
}
```
## 8. Invoke the specified Method 
Invoke the specified Method against the supplied target object with the supplied arguments. The target object can be null when invoking a static Method.
```java
public static Object invokeMethod(Method method, Object target, Object... args) {
	try {
		return method.invoke(target, args);
	} catch (Exception ex) {
		handleReflectionException(ex);
	}
	throw new IllegalStateException("Should never get here");
}
```
## 9. Check method is an "equals" method
 Determine whether the given method is an "equals" method.
```java
public static boolean isEqualsMethod(Method method) {
	if (method == null || !method.getName().equals("equals")) {
		return false;
	}
	Class<?>[] paramTypes = method.getParameterTypes();
	return (paramTypes.length == 1 && paramTypes[0] == Object.class);
}
```
## 10. Check method is an "hashCode" method
Determine whether the given method is a "hashCode" method.
```java
public static boolean isHashCodeMethod(Method method) {
	return (method != null && method.getName().equals("hashCode") && method.getParameterCount() == 0);
}
```