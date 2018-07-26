## Overview
An _enum_ is a language construct that is used to define type-safe enumerations which can be used when a fixed set of named values is desired. All enums implicitly extend _java.lang.Enum_. _Enums_ may contain one or more enum constants, which define unique instances of the enum type. An enum declaration defines an enum type which is very similar to a class in that it may have members such as fields, methods, and constructors (with some restrictions).

Since enums are classes, reflection has no need to define an explicit _java.lang.reflect.Enum_ class. 

## The Reflection APIs to Enums
* _Class.isEnum()_
* _Class.getEnumConstants()_
* _java.lang.reflect.Field.isEnumConstant()_

Most reflective operations involving enums are the same as any other class or member. For example, enum constants are implemented as public static final fields on the enum. T

## The Reflection APIs to Enum Examples

he following sections show how to use Class and java.lang.reflect.Field with enums.
Examining Enums illustrates how to retrieve an enum's constants and any other fields, constructors, and methods
Getting and Setting Fields with Enum Types shows how to set and get fields with an enum constant value
Troubleshooting describes common errors associated with enums

https://docs.oracle.com/javase/tutorial/reflect/special/enum.html