## Overview
Spring simplifies Java development.
* Lightweight and minimally invasive development with POJOs
* Loose coupling through DI and interface orientation
* Declarative programming through aspects and common conventions
* Eliminating boilerplate code with aspects and templates

[Spring Baeldung](http://www.baeldung.com/inversion-control-and-dependency-injection-in-spring)
## Dependency Injection
Any nontrivial application (pretty much anything more complex than a Hello World example) is made up of two or more classes that collaborate with each other to perform some business logic. Traditionally, each object is responsible for obtaining its own references to the objects it collaborates with (its dependencies). This can lead to highly coupled and hard-to-test code.  
Coupling is a two-headed beast. On the one hand, tightly coupled code is difficult to test, difficult to reuse, and difficult to understand, and it typically exhibits “whack-amole” bug behavior (fixing one bug results in the creation of one or more new bugs). On the other hand, a certain amount of coupling is necessary—completely uncoupled code doesn’t do anything. In order to do anything useful, classes need to know about each other somehow. Coupling is necessary but should be carefully managed.

 **With DI, objects are given their dependencies at creation time by some third party that coordinates each object in the system. Objects aren’t expected to create or obtain their dependencies.**

**The act of creating associations between application components is commonly referred to as wiring.** In Spring, there are many ways to wire components together, but a common approach has always been via XML.

## Inversion of control (IoC)
Def : Dependency Injection was originally called Inversion of Control (IoC) because the normal control sequence would be the object finds the objects it depends on by itself and then calls them. Here, this is reversed: The dependencies are handed to the object when it's created. This also illustrates the Hollywood Principle at work: Don't call around for your dependencies, we'll give them to you when we need you.

Def : It is the principle where the control flow of a program is inverted: instead the programmer controls the flow of a program, the external sources (framework, services, other components) take control of it. As the name implies Inversion of control means now we have inverted the control of creating the object from our own using new operator to container or framework. Now it’s the responsibility of container to create object as required.

## Application context
In a Spring application, an application context loads bean definitions and wires them
together. The Spring application context is fully responsible for the creation of and
wiring of the objects that make up the application. Spring comes with several implementations
of its application context, each primarily differing only in how it loads its
configuration.

### Working with an application context
Spring comes with several flavors of application context. Here are a few that you’ll
most likely encounter:
* AnnotationConfigApplicationContext—Loads a Spring application context
from one or more Java-based configuration classes
* AnnotationConfigWebApplicationContext—Loads a Spring web application
context from one or more Java-based configuration classes
* ClassPathXmlApplicationContext—Loads a context definition from one or
more XML files located in the classpath, treating context-definition files as classpath
resources
* FileSystemXmlApplicationContext—Loads a context definition from one or
more XML files in the filesystem
* XmlWebApplicationContext—Loads context definitions from one or more
XML files contained in a web application

Loading an application context from the filesystem or from the classpath is similar
to how you load beans into a bean factory. For example, here’s how you’d load a File-
SystemXmlApplicationContext:
> ApplicationContext context = new FileSystemXmlApplicationContext("c:/knight.xml");

Similarly, you can load an application context from the application’s classpath using
ClassPathXmlApplicationContext:
> ApplicationContext context = new ClassPathXmlApplicationContext("knight.xml");

## Spring container
In a Spring-based application, your application objects live in the Spring container.The container
creates the objects, wires them together, configures them, and manages their complete
lifecycle from cradle to grave (or new to finalize(), as the case may be).

The container is at the core of the Spring Framework. Spring’s container uses DI to
manage the components that make up an application. This includes creating associations
between collaborating components. As such, these objects are cleaner and easier
to understand, they support reuse, and they’re easy to unit test.

