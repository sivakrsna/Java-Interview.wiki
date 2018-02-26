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
## JSP

#### Implicit Objects
JSP Implicit Objects are the Java objects that the JSP Container makes available to developers in each page and developer can call them directly without being explicitly declared. JSP Implicit Objects are also called pre-defined variables.

JSP supports nine Implicit Objects which are listed below:
* request : This is the HttpServletRequest object associated with the request.
* response : This is the HttpServletResponse object associated with the response to the client.
* out : This is the PrintWriter object used to write any data to buffer. 
* session : This is the HttpSession object associated with the request.
* application : This is the ServletContext object associated with application context.
* config : This is the ServletConfig object associated with the page.
* pageContext : This encapsulates use of server-specific features like higher performance 

JspWriters.
* page : This is simply a synonym for this, and is used to call the methods defined by the translated servlet class.
* Exception : The Exception object allows the exception data to be accessed by designated JSP.

## Spring

#### Dependency injection
With DI, objects are given their dependencies at creation time
by some third party that coordinates each object in the system. Objects aren't
expected to create or obtain their dependencies—dependencies are injected into the
objects that need them.

#### IOC
Dependency Injection was originally called Inversion of Control (IoC) because the normal control sequence would be the object finds the objects it depends on by itself and then calls them. Here, this is reversed: The dependencies are handed to the object when it's created. This also illustrates the Hollywood Principle at work: Don't call around for your dependencies, we'll give them to you when we need you.

#### Wiring
The act of creating associations between appli-
cation components is commonly referred to as wiring.

#### Application context
In a Spring application, an application context loads bean definitions and wires them
together. The Spring application context is fully responsible for the creation of and
wiring of the objects that make up the application. Spring comes with several implementations of its application context, each primarily differing only in how they load
their configuration

#### Aspect-oriented programming
AOP is often defined as a technique that promotes sepa-
ration of concerns within a software system. Systems are composed of several compo-
nents, each responsible for a specific piece of functionality. Often these components
also carry additional responsibility beyond their core functionality. System services
such as logging, transaction management, and security often find their way into components whose core responsibility is something else. These system services are
commonly referred to as cross-cutting concerns because they tend to cut across multiple
components in a system.

#### Spring container
The container is at the core of the Spring Framework. Spring's container uses
dependency injection (DI) to manage the components that make up an application.
This includes creating associations between collaborating components. As such, these
objects are cleaner and easier to understand, support reuse, and are easy to unit test.

### Microservices
The microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API.

These services are built around business capabilities and independently deploy-able by fully automated deployment machinery. There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies.