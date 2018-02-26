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

Def : It is the principle where the control flow of a program is inverted: instead the programmer controls the flow of a program, the external sources (framework, services, other components) take control of it. As the name implies Inversion of control means now we have responsibility of container to create object as required.

Inversion of Control is about getting freedom, more flexibility, and less dependency. When you are using a desktop computer, you are slaved (or say, controlled). You have to sit before a screen and look at it. Using keyboard to type and using mouse to navigate. And a bad written software can slave you even more. If you replaced your desktop with a laptop, then you somewhat inverted control. You can easily take it and move around. So now you can control where you are with your computer, instead of computer controlling it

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

## Spring Bean
In a traditional Java application, the lifecycle of a bean is simple. Java’s new keyword is
used to instantiate the bean, and it’s ready to use. Once the bean is no longer in use,
it’s eligible for garbage collection and eventually goes to the big bit bucket in the sky.

![](http://img.my.csdn.net/uploads/201212/08/1354965685_4338.png)

### Bean Lifecycle
1. Spring instantiates the bean.
2. Spring injects values and bean references into the bean’s properties.
3. If the bean implements BeanNameAware, Spring passes the bean’s ID to the set-
BeanName() method.
4. If the bean implements BeanFactoryAware, Spring calls the setBeanFactory()
method, passing in the bean factory itself.
5. If the bean implements ApplicationContextAware, Spring calls the set-
ApplicationContext() method, passing in a reference to the enclosing application
context.
6. If the bean implements the BeanPostProcessor interface, Spring calls its post-
ProcessBeforeInitialization() method.
7. If the bean implements the InitializingBean interface, Spring calls its after-
PropertiesSet() method. Similarly, if the bean was declared with an initmethod,
then the specified initialization method is called.
8. If the bean implements BeanPostProcessor, Spring calls its postProcess-
AfterInitialization() method.
9. At this point, the bean is ready to be used by the application and remains in the
application context until the application context is destroyed.
10. If the bean implements the DisposableBean interface, Spring calls its
destroy() method. Likewise, if the bean was declared with a destroy-method,
the specified method is called.

## Automatically wiring beans
Spring wiring in both Java and XML. All beans in a Spring application context are given an ID.

Spring attacks automatic wiring from two angles:
* _Component scanning_ —Spring automatically discovers beans to be created in the
application context.
* _Autowiring_ —Spring automatically satisfies bean dependencies.
Working together, component scanning and autowiring are a powerful force and can
help keep explicit configuration to a minimum.

### ComponentScan
*@Component* - This simple annotation identifies this class as a component class and
serves as a clue to Spring that a bean should be created for the class.

*@ComponentScan* - it will default to scanning the same
package as the configuration class. Spring will scan that package and any subpackages underneath
it, looking for classes that are annotated with @Component.
XML - <context:componentscan>

````
@Component("lonelyHeartsClub")
public class SgtPeppers implements CompactDisc {
...
}
@Named("lonelyHeartsClub")
public class SgtPeppers implements CompactDisc {
...
}
````
Spring supports the @Named annotation as an alternative to @Component. There are a
few subtle differences, but in most common cases they’re interchangeable.
With that said, I have a strong preference for the @Component annotation, largely
because @Named is … well … poorly named. It doesn’t describe what it does as well as
@Component.

@Inject comes from the Java Dependency Injection specification, the same specification
that gave us @Named. Spring supports the @Inject annotation for autowiring
alongside its own @Autowired. 

### @Autowired
Autowiring is a means of letting Spring automatically satisfy a bean’s
dependencies by finding other beans in the application context that are a match to
the bean’s needs. To indicate that autowiring should be performed, you can use
Spring’s @Autowired annotation.

Although there are some subtle differences between
@Inject and @Autowired, they’re interchangeable in many cases.
I have no strong preference between @Autowired and @Inject. In fact, I sometimes
find myself using both in a given project. For the purposes of the examples in
this book, however, I’ll consistently use @Autowired. You’re welcome to use whichever
one suits you best.

### Creating a configuration class
The key to creating a JavaConfig class is to annotate it with @Configuration. The
@Configuration annotation identifies this as a configuration class, and it’s expected
to contain details on beans that are to be created in the Spring application context.

````
@Configuration
public class CDPlayerConfig {
}
````

## Declaring a simple bean

To declare a bean in JavaConfig, you write a method that creates an instance of the
desired type and annotate it with @Bean. For example, the following method declares
the CompactDisc bean:
````
@Bean
public CompactDisc sgtPeppers() {
return new SgtPeppers();
}
````
The @Bean annotation tells Spring that this method will return an object that should
be registered as a bean in the Spring application context. The body of the method
contains logic that ultimately results in the creation of the bean instance.
By default, the bean will be given an ID that is the same as the @Bean-annotated
method’s name.

The difference is that @Bean is applicable to methods, whereas @Component is applicable to types.

* @Component (and @Service and @Repository) are used to auto-detect and auto-configure beans using classpath scanning. There's an implicit one-to-one mapping between the annotated class and the bean (i.e. one bean per class). Control of wiring is quite limited with this approach, since it's purely declarative.

* @Bean is used to explicitly declare a single bean, rather than letting Spring do it automatically as above. It decouples the declaration of the bean from the class definition, and lets you create and configure beans exactly how you choose.
