# Camel Lifecycle

Camel uses a simple _lifecycle_ interface called [Service](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Service.html) which has `start()` and `stop()` methods.

Many of Camel’s classes implement `Service` such as `CamelContext` along with all `Component` and `Endpoint` classes.

When you use Camel you typically have to start the `CamelContext` which will start all the various components and endpoints and activate the routing rules until the context is stopped again.

`CamelContext.start()` returns as soon as Camel is started: it does not wait for messages. The thread pools that Camel creates, such as the ones of the consumers that poll, use daemon threads, which do not keep the JVM running. A `main` method that creates a `CamelContext`, calls `start()` and returns ends the JVM, often before the first poll, and without an error. Use `Main.run()` of [Camel Main](../components/4.22.x/others/main.md), which blocks until Camel is stopped, or run Camel in Spring Boot or Quarkus.

To run Camel until a batch of work is done and then stop, see "Running until the work is done" in [Camel Main](../components/4.22.x/others/main.md).

## CamelContext Lifecycle

The `CamelContext` provides methods to control its lifecycle:

-   `build`
    
-   `init`
    
-   `start`
    
-   `stop`
    
-   `suspend`
    
-   `resume`
    
-   `shutdown`
    

The operations are paired: start/stop and suspend/resume.

Stop is performing a [Graceful Shutdown](graceful-shutdown.md) which means all its internal state, cache, etc is cleared; and the routes is being stopped in a graceful manner to ensure messages are given time to complete.

Shutdown is the last phase when Camel is shutting down. Starting Camel again after shutdown is not supported. The shutdown happens automatic when a JVM is terminating, such as Spring Boot applications that has been signalled to terminate.

> **Important**
> If you start a `CamelContext` after a stop, then its performing a _cold_ start, recreating all the state, cache etc. again; which is not guaranteed to startup correctly again. Instead, you can use the suspend/resume operations. They will keep the `CamelContext` _warm_ and only suspend/stop routes using the same [Graceful Shutdown](graceful-shutdown.md) feature. This ensures messages are given time to complete.

End users is encouraged to use suspend/resume if you are temporary stopping a Camel application.

All these operations are available in JMX as well, so you can control Camel from JMX management.

## Service lifecycle

A service (`org.apache.camel.Service`) in Camel adheres to the following lifecycle states as illustrated in the diagram below:

![The states of a Camel service: build, init and start lead from New to Started, suspend and resume move between Started and Suspended, stop leads to Stopped, from where start initializes the service again or shutdown ends it. A failing method leaves the service Failed.](_images/service-lifecycle-states.svg)

`getStatus()` returns the state as a `ServiceStatus`: `Initializing`, `Initialized`, `Starting`, `Started`, `Suspending`, `Suspended`, `Stopping` or `Stopped`. The internal states New, Built, Shutdown and Failed are reported as `Stopped`. `shutdown()` stops the service first when it is not stopped yet.

The `org.apache.camel.support.service.ServiceSupport` is a good base class to extend for custom services as it offers the basic functionality to keep track of state. You implement your custom logic in the `doInit`, `doStart`, `doStop`, `doSuspend`, `doResume` and `doShutdown` methods.

> **Tip**
> A service can optionally support suspend/resume by the `org.apache.camel.SuspendableService`. This means not all services in Camel supports suspension. It’s encouraged that consumers support suspension which allows suspending/resuming routes.

## Startup Lifecycle

When Camel startup there are various listeners that can be used to plugin custom code, that can listen and react during startup such as `LifecycleStrategy`, or `MainListener`.

If you need Camel to check for _something_ before it can start up, then look at [Startup Condition](startup-condition.md)