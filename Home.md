[[images/OSC-logo.png]]

1. <a href="#what">What Is OSC?</a>
1. <a href="#purpose">What Is OSC For?</a>
1. <a href="#problem">What Problem Does OSC Solve?</a>

<a name="what" />

## What Is Hystrix?

In a distributed environment, inevitably some of the many service dependencies will fail.  Hystrix is a library that helps you control the interactions between these distributed services by adding latency tolerance and fault tolerance logic.  Hystrix does this by isolating points of access between the services, stopping cascading failures across them, and providing fallback options, all of which improve your system&#8217;s overall resiliency.

#### History of Hystrix

Hystrix evolved out of resilience engineering work that the Netflix API team began in 2011.  In 2012, Hystrix continued to evolve and mature, and many teams within Netflix adopted it.  Today tens of billions of thread-isolated, and hundreds of billions of semaphore-isolated calls are executed via Hystrix every day at Netflix. This has resulted in a dramatic improvement in uptime and resilience.

The following links provide more context around Hystrix and the challenges that it attempts to address:

* [&ldquo;Making Netflix API More Resilient&rdquo;](http://techblog.netflix.com/2011/12/making-netflix-api-more-resilient.html)
* [&ldquo;Fault Tolerance in a High Volume, Distributed System&rdquo;](http://techblog.netflix.com/2012/02/fault-tolerance-in-high-volume.html)
* [&ldquo;Performance and Fault Tolerance for the Netflix API&rdquo;](https://speakerdeck.com/benjchristensen/performance-and-fault-tolerance-for-the-netflix-api-august-2012)
* [&ldquo;Application Resilience in a Service-oriented Architecture&rdquo;](http://programming.oreilly.com/2013/06/application-resilience-in-a-service-oriented-architecture.html)
* [&ldquo;Application Resilience Engineering & Operations at Netflix&rdquo;] (https://speakerdeck.com/benjchristensen/application-resilience-engineering-and-operations-at-netflix)

<a name="purpose" />

## What Is Hystrix For?

Hystrix is designed to do the following:
* Give protection from and control over latency and failure from dependencies accessed (typically over the network) via third-party client libraries.
* Stop cascading failures in a complex distributed system. 
* Fail fast and rapidly recover. 
* Fallback and gracefully degrade when possible.
* Enable near real-time monitoring, alerting, and operational control.

<a name="problem" />

## What Problem Does Hystrix Solve?

Applications in complex distributed architectures have dozens of dependencies, each of which will inevitably fail at some point.  If the host application is not isolated from these external failures, it risks being taken down with them.

For example, for an application that depends on 30 services where each service has 99.99% uptime, here is what you can expect:

>99.99<sup>30</sup>  =  99.7% uptime  
>0.3% of 1 billion requests = 3,000,000 failures  
>2+ hours downtime/month even if all dependencies have excellent uptime.  

Reality is generally worse.

Even when all dependencies perform well the aggregate impact of even 0.01% downtime on each of dozens of services equates to potentially hours a month of downtime __if you do not engineer the whole system for resilience__. 

***

When everything is healthy the request flow can look like this:

[[images/soa-1-640.png]]

When one of many backend systems becomes latent it can block the entire user request:

[[images/soa-2-640.png]]

With high volume traffic a single backend dependency becoming latent can cause all resources to become saturated in seconds on all servers.

Every point in an application that reaches out over the network or into a client library that might result in network requests is a source of potential failure.  Worse than failures, these applications can also result in increased latencies between services, which backs up queues, threads, and other system resources causing even more cascading failures across the system.

[[images/soa-3-640.png]]

These issues are exacerbated when network access is performed through a third-party client &mdash; a &ldquo;black box&rdquo; where implementation details are hidden and can change at any time, and network or resource configurations are different for each client library and often difficult to monitor and change. 

Even worse are transitive dependencies that perform potentially expensive or fault-prone network calls without being explicitly invoked by the application.

Network connections fail or degrade. Services and servers fail or become slow. New libraries or service deployments change behavior or performance characteristics. Client libraries have bugs. 

All of these represent failure and latency that needs to be isolated and managed so that a single failing dependency can&#8217;t take down an entire application or system.

<a name="principles" />


Learn more about [[How It Works]] and [[How To Use]].
