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