# Camel Lifecycle

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

When an application starts, it starts the [CamelContext](camelcontext.md), and this starts the routes. When it ends, Camel stops the routes, and lets the messages in them finish.

## What Happens at the Start

1.  Camel gets its settings and beans.
    
2.  It loads the routes, and creates their components and endpoints. When a URI is wrong, the application ends here.
    
3.  It prepares all routes, without taking messages.
    
4.  It starts the consumers, one route after the other. Only now do messages come in, so a message never meets a route that is not ready.
    

For the order of the routes, see [Startup Order](configuring-route-startup-ordering-and-autostartup.md). To wait for something first, such as a database, see [Startup Condition](startup-condition.md).

## Keep the Application Running

`CamelContext.start()` returns when Camel has started. It does not wait. When your `main` method then ends, the JVM ends, too, without an error and often before the first message.

So use `Main.run()` of [Camel Main](camel-main.md), which waits until Camel is stopped, or run Camel in Spring Boot or Quarkus. To stop when the work is done, see [Camel Main](camel-main.md), too.

## Stop, or Make a Break

 
| Method | What it does |
| --- | --- |
| `stop()` | The routes stop taking messages, finish the ones that they have, and are removed. See [Graceful Shutdown](graceful-shutdown.md). |
| `suspend()` | The routes finish their messages and stop taking new ones, but all stays in memory |
| `resume()` | Go on after `suspend()` |

You need `stop()` only when you have created the `CamelContext` yourself. Camel Main, Spring Boot and Quarkus call it when the JVM ends, for example when Kubernetes stops the pod.

For a break, use `suspend()` and `resume()`, also with JMX. Do not start a `CamelContext` again after `stop()`: this builds everything new, and not all components and beans can do that.

> **Note**
> While Camel is suspended, a `direct` route takes no messages either. Who calls it waits for up to 30 seconds, and then gets an error.

## Your Own Code at the Start and the End

 
| To run code | Use |
| --- | --- |
| When a bean is created and when Camel stops | `initMethod` and `destroyMethod` of `@BindToRegistry`, see [Registry](registry.md) |
| When Camel or a route has started or stopped | An [Event Notifier](event-notifier.md) |
| When a route starts or stops | A [Route Policy](route-policy.md) |
| Before and after each phase of Camel Main | A `MainListener`, see [Camel Main](camel-main.md) |
| When components, endpoints, routes or services are added | A `LifecycleStrategy`, added with `context.addLifecycleStrategy(...)` |

## Write a Service

Something that starts and stops, such as a connection, is a `Service` in Camel. Components, endpoints and consumers are services. To write one, extend `ServiceSupport`, and add it with `context.addService(...)`. Camel then starts and stops it:

_Java-only: a service that has a connection_

```java
public class PriceFeed extends ServiceSupport {

    private Connection connection;

    @Override
    protected void doStart() throws Exception {
        connection = Connection.open("prices.example.com");
    }

    @Override
    protected void doStop() throws Exception {
        connection.close();
    }
}
```

There are also `doInit`, `doSuspend`, `doResume` and `doShutdown`. A service has these states:

![The states of a Camel service: build, init and start lead from New to Started, suspend and resume move between Started and Suspended, stop leads to Stopped, from where start initializes the service again or shutdown ends it. A failing method leaves the service Failed.](_images/service-lifecycle-states.svg)

`getStatus()` says `Stopped` for a service that was never started, that is shut down, or that has failed, too.