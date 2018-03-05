## AOP
* In software development, functions that span multiple points of an application are
called cross-cutting concerns.
* Typically, these cross-cutting concerns are conceptually
separate from (but often embedded directly within) the application’s business logic.
Separating these cross-cutting concerns from the business logic is where aspectoriented
programming (AOP) goes to work.
* With AOP, you still define the common functionality in one
place, but you can declaratively define how and where this functionality is applied
without having to modify the class to which you’re applying the new feature. Crosscutting
concerns can now be modularized into special classes called aspects. This has
two benefits. First, the logic for each concern is in one place, as opposed to being scattered
all over the code base. Second, your service modules are cleaner because they
only contain code for their primary concern (or core functionality), and secondary
concerns have been moved to aspects.
* Aspects are often described in terms of advice, pointcuts, and join points.

**AOP is often defined as a technique that promotes sepa- ration of concerns within a software system. Systems are composed of several compo- nents, each responsible for a specific piece of functionality. Often these components also carry additional responsibility beyond their core functionality. System services such as logging, transaction management, and security often find their way into components whose core responsibility is something else. These system services are commonly referred to as cross-cutting concerns because they tend to cut across multiple components in a system.**

### ADVICE
When a meter reader shows up at your house, his purpose is to report the number of
kilowatt hours back to the electric company. Sure, he has a list of houses that he must
visit, and the information he reports is important. But the actual act of recording electricity
usage is the meter reader’s main job.
Likewise, aspects have a purpose—a job they’re meant to do. In AOP terms, the job
of an aspect is called advice.
Advice defines both the what and the when of an aspect.

### Spring aspects can work with five kinds of advice:
* _Before_ —The advice functionality takes place before the advised method is
invoked.
* _After_ —The advice functionality takes place after the advised method completes,
regardless of the outcome.
* _After-returning_ —The advice functionality takes place after the advised method
successfully completes.
* _After-throwing_ —The advice functionality takes place after the advised method
throws an exception.
* _Around_ —The advice wraps the advised method, providing some functionality
before and after the advised method is invoked.

### Configuration

````
<aop:aspectj-autoproxy>

<aop:config>
	<aop:aspect ref="audience">
		<aop:before
			pointcut="execution(** concert.Performance.perform(..))"
			method="silenceCellPhones"/>
		<aop:before
			pointcut="execution(** concert.Performance.perform(..))"
			method="takeSeats"/>
		<aop:after-returning
			pointcut="execution(** concert.Performance.perform(..))"
			method="applause"/>
		<aop:after-throwing
			pointcut="execution(** concert.Performance.perform(..))"
			method="demandRefund"/>
	</aop:aspect>
</aop:config>

<aop:config>
  <aop:aspect ref="audience">
  <aop:pointcut
    id="performance" **this pointcut bean id can be used in above example as pointcut-ref**
    expression="execution(** concert.Performance.perform(..))" />
  <aop:around
    pointcut-ref="performance"
    method="watchPerformance"/>
  </aop:aspect>
</aop:config>
````