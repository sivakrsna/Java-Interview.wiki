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

### Normal class
* It is a java file(class) which may consist of public/private/default/protected variables and which may or may not extend or implement another java file(class).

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
