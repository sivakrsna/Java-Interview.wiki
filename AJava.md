## Java

#### POJO 
* It is a java file(class) which doesn't extend or implement any other java file(class).
* Plain Old Java Object is a Java object not bound by any restriction other than those forced by the Java 
  Language Specification. I.e., a POJO should not have to Extend prespecified classes Implement prespecified 
  interface Contain prespecified annotations

#### Bean
* It is a java file(class) in which all variables are private, methods are public and appropriate getters and 
          setters are used for accessing variables.
* All properties private (use getters/setters)
* A public no-argument constructor Implements Serializable.

#### Normal class
* It is a java file(class) which may consist of public/private/default/protected variables and which may or may not extend or implement another java file(class).

#### Random access
You can access the element of an array directly by its index value Eg. Arrays, ArrayList 

#### blank final
A blank final variable in Java is a final variable that is not initialized during declaration.

A blank final instance variable must be definitely assigned at the end of every constructor of the class in which it is declared; otherwise a compile-time error occurs.

#### Static methods and variables
Static methods and variables are defined as belonging to the class and not specifically to an instance.
They are common to all instances, and are usually accessed through the class name rather than a
specific instance.

#### Generics
Generics are also known as parameterized types. When you use generics with the collections classes, the compiler is being informed to restrict the collection to allow only certain types to be contained.

#### Reflection in Java
Reflection is an API which is used to examine or modify the behavior of methods, classes, interfaces at runtime.
* The required classes for reflection are provided under java.lang.reflect package.
* Reflection gives us information about the class to which an object belongs and also the methods of that class which can be executed by using the object.
* Through reflection we can invoke methods at runtime irrespective of the access specifier used with them.

One very common use case in Java is the usage with annotations. JUnit 4, for example, will use reflection to look through your classes for methods tagged with the @Test annotation, and will then call them when running the unit test.

The ability to inspect the code in the system and see object types is not reflection, but rather Type Introspection. Reflection is then the ability to make modifications at runtime by making use of introspection. The distinction is necessary here as some languages support introspection, but do not support reflection. One such example is C++

#### Comparable
* A comparable object is capable of comparing itself with another object. The class itself must implements the java.lang.Comparable interface in order to be able to compare its instances.
* Implementing Comparable means "I can compare myself with another object." This is typically useful when there's a single natural default comparison.

#### Comparator
* A comparator object is capable of comparing two different objects. The class is not comparing its instances, but some other class’s instances. This comparator class must implement the java.util.Comparator interface
* Implementing Comparator means "I can compare two other objects." This is typically useful when there are multiple ways of comparing two instances of a type - e.g. you could compare people by age, name etc.
