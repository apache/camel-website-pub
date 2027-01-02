# Extending Camel

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Most extensions of Camel are [components](writing-components.md), [data formats](data-format.md) and [languages](languages.md). Camel also has extension points that are not components: interfaces in `org.apache.camel.spi` of `camel-api` that let your code set up a CamelContext, react to its lifecycle, act on every send or step of the routes, or add a function to the Simple language.

This page is for advanced users: library and platform authors, and authors of test and development tools. An application usually needs none of them: route configuration, [error handling](exception-clause.md) and the [Intercept](../components/4.22.x/eips/intercept.md) EIP cover most needs inside the routes.

## Overview

  
| Extension point | Use it to | How it is registered |
| --- | --- | --- |
| `ContextServicePlugin` | Set up a library in every CamelContext: bind beans, add event notifiers, install hooks | A `META-INF/services/org.apache.camel.spi.ContextServicePlugin` file in your JAR (Java `ServiceLoader`) |
| `OnCamelContextInitializing`, `OnCamelContextInitialized`, `OnCamelContextStarting`, `OnCamelContextStarted`, `OnCamelContextStopping`, `OnCamelContextStopped` | Run code at one phase of the CamelContext lifecycle | A bean in the registry |
| `LifecycleStrategy` | Be told when components, endpoints, routes, services and thread pools are added or removed | `camelContext.addLifecycleStrategy(...)`, or a bean in the registry (Camel Main, Spring XML) |
| `CamelContextCustomizer` | Configure the CamelContext when it is created | A bean in the registry (Camel Main, Spring Boot, Quarkus); see [CamelContext Auto Configuration](camelcontext-autoconfigure.md) |
| `EventNotifier` | React to events: an exchange created, sent, completed or failed, a route started, and more | `camelContext.getManagementStrategy().addEventNotifier(...)`, or a bean (Camel Main); see [Event Notifier](event-notifier.md) |
| `RoutePolicy`, `RoutePolicyFactory` | Control a route (start, stop, throttle) and see each exchange it begins and completes | On the route, or `camelContext.addRoutePolicyFactory(...)`; see [RoutePolicy](route-policy.md) |
| `SendHook` | Change, delay, skip or fail the sends to endpoints, and change the reply | `camelContext.getCamelContextExtension().addSendHook(...)` |
| `StepHook` | Delay or fail a step of a route | `camelContext.getCamelContextExtension().addStepHook(...)` |
| `StepListener` | Observe each call of the processor of a step (for development and test tools) | `camelContext.getCamelContextExtension().addStepListener(...)`, before the routes are created |
| `InterceptStrategy` | Wrap the processor of each step of the routes | `camelContext.getCamelContextExtension().addInterceptStrategy(...)`, or a bean (Camel Main, Spring XML) |
| `SimpleFunction` | Add a function to the [Simple](../components/4.22.x/languages/simple-language.md) language | A bean in the registry, or `SimpleFunctionRegistry.addFunction(...)` |
| `PeriodTaskScheduler` | Run a small task in the background, periodically | `PluginHelper.getPeriodTaskScheduler(camelContext).schedulePeriodTask(...)` |
| `RouteTemplateLoaderListener` | Be told before a route template (such as a Kamelet) is loaded from a resource | A single bean in the registry |
| `UuidGenerator` | Choose how the ids of exchanges and messages are made | `camel.main.uuidGenerator` for the ones of Camel, or `camelContext.setUuidGenerator(...)` |
| `Injector` | Choose how Camel creates objects from a class | `camelContext.setInjector(...)` |
| `ClassResolver` and other resolvers | Load classes and resources in another way | See [Class and resource resolvers](#_class_and_resource_resolvers) |
> **Note**
> With Camel Main and Camel CLI, `@BindToRegistry` on the class is enough for most of these types, such as an `InterceptStrategy`, a `LifecycleStrategy` or a `RoutePolicyFactory`. For the exceptions, see [When the Bean Is Not Used](camelcontext-autoconfigure.md#_when_the_bean_is_not_used).

## ContextServicePlugin

A `ContextServicePlugin` sets up a library in every CamelContext of the JVM, with no code in the application: adding the JAR to the classpath is enough. Camel’s own `camel-chaos` and `camel-sanitizer` modules install themselves this way.

```java
public class AuditPlugin implements ContextServicePlugin {

    @Override
    public void load(CamelContext camelContext) {
        camelContext.getRegistry().bind("auditService", new AuditService());
        camelContext.getManagementStrategy().addEventNotifier(new AuditEventNotifier());
    }

    @Override
    public void unload(CamelContext camelContext) {
        // free what load allocated
    }
}
```

List the class in `META-INF/services/org.apache.camel.spi.ContextServicePlugin`:

```text
com.example.audit.AuditPlugin
```

Camel finds the plugins with the Java `ServiceLoader` (with the application class loader of the CamelContext), and calls them:

-   `load`: when the CamelContext is built, early, before the routes are created and started.
    
-   `onReload`: in development mode, before the routes are reloaded after a change, so the plugin can refresh beans that depend on changed properties.
    
-   `unload`: when the CamelContext stops.
    

An exception that a plugin throws is logged at WARN level and ignored, so the other plugins still load. The order in which the plugins are called is the order in which the `ServiceLoader` finds them, which is not defined.

## Lifecycle callbacks

To run code at one phase of the CamelContext lifecycle, bind a bean that implements one or more of the `OnCamelContext...` interfaces. Camel finds them in the registry:

 
| Interface | Called |
| --- | --- |
| `OnCamelContextInitializing` | When the CamelContext starts to initialize, before the routes are initialized |
| `OnCamelContextInitialized` | When the CamelContext and its routes are initialized, before they start |
| `OnCamelContextStarting` | When the CamelContext starts, before the routes start |
| `OnCamelContextStarted` | When the CamelContext and its routes have started |
| `OnCamelContextStopping` | When the CamelContext starts to stop |
| `OnCamelContextStopped` | When the CamelContext has stopped |

For example, to send a warm-up message once the routes run:

```java
public class WarmUp implements OnCamelContextStarted {

    @Override
    public void onContextStarted(CamelContext context) {
        context.createProducerTemplate().sendBody("direct:warmup", "ping");
    }
}
```

Bind it in the registry, such as with `@BindToRegistry`, a `@Bean` in Spring Boot, or `context.getRegistry().bind("warmUp", new WarmUp())`. Each interface has one method, so a lambda works too:

```java
context.getRegistry().bind("startedHook",
        LifecycleStrategySupport.onCamelContextStarted(ctx -> LOG.info("{} is ready", ctx.getName())));
```

> **Note**
> A `RouteBuilder` can implement these interfaces too, with no binding: Camel registers it when it adds its routes. A `RouteBuilder` in the registry is therefore skipped there, so it is not called twice.

For more events (components, endpoints, routes, services and thread pools added or removed), implement `LifecycleStrategy`, by extending `org.apache.camel.support.LifecycleStrategySupport`, and add it with `camelContext.addLifecycleStrategy(...)`. See [Camel Lifecycle](lifecycle.md).

## SendHook

A `SendHook` runs around each send to the producer of an endpoint: the `to`, `toD`, `wireTap`, `enrich`, `recipientList`, `routingSlip` and `dynamicRouter` steps of a route, and the sends of a `ProducerTemplate`. Before the send it can change the message, delay the send, skip it or fail it; after the send it can change the reply.

This hook skips the sends to `log` endpoints, as a dry run:

```java
public class DryRunSendHook implements SendHook {

    @Override
    public long beforeSend(Exchange exchange, Endpoint endpoint) {
        if (endpoint.getEndpointUri().startsWith("log:")) {
            exchange.getMessage().setHeader("DryRun", true);
            return SKIP; // the send completes as if it succeeded, without calling the producer
        }
        return PROCEED;
    }

    @Override
    public void afterSend(Exchange exchange, Endpoint endpoint) {
        // the reply is on the exchange, or the exception when the send failed
    }
}
```

```java
context.getCamelContextExtension().addSendHook(new DryRunSendHook());
```

The value that `beforeSend` returns decides what happens to the send:

 
| Return | The send |
| --- | --- |
| `PROCEED` (`0`) | Calls the producer now |
| A positive number | Waits that many milliseconds, on the thread that sends, then calls the producer |
| `SKIP` | Completes without calling the producer, as if it succeeded |
| `SEND_TWICE` | Sends the message twice, to test that the receiver copes with a duplicate |

To fail the send, set an exception on the exchange (or throw one): the producer is not called. The hook runs inside the error handler of the send, so `onException`, redelivery and the dead letter channel handle that failure, and each redelivery runs the hook again (a send of a `ProducerTemplate` has no error handler: the caller gets the exception). `afterSend` is called exactly once for each `beforeSend` that returned, also when the producer was not called.

Several hooks can be installed: they run in their `Ordered` order (lower first), and the `afterSend` calls nest in the reverse order. A hook is called by many threads at the same time and must be thread-safe. Remove a hook with `removeSendHook(...)`.

## StepHook

A `StepHook` is asked before every step of every route (each node with its id, such as `to1`, `log2` or an id you set with `id("...")`, also the steps inside `split` or `choice`), and before each redelivery of the step. It can delay the step or fail it, for example to simulate a slow or failing step in a test:

```java
StepHook slowStep = (exchange, nodeId) -> "enrich-customer".equals(nodeId) ? 2000 : StepHook.PROCEED;
context.getCamelContextExtension().addStepHook(slowStep);
```

A positive return value waits that many milliseconds on the thread that runs the step. To fail the step, set an exception on the exchange or throw one: the processor of the step is not called, and the error handler of the step handles the failure as a failure of the processor. Negative return values are reserved.

The CamelContext does not start or stop a hook: whoever installs it manages it. Several hooks can be installed, asked in their `Ordered` order; their delays add up. The [camel-chaos](../components/next/others/chaos.md) module uses `SendHook` and `StepHook` to inject faults.

To observe the steps without changing them, use a `StepListener`, which sees each call of the processor of a step, its return, what it throws and each call of its callback. It is meant for tools that check the asynchronous routing contracts. Add it before the routes are created: a route created without a listener installed does not call it.

## InterceptStrategy

An `InterceptStrategy` wraps the processor of each step when the route is created, by returning a processor that calls the target processor:

```java
public class LogStepStrategy implements InterceptStrategy {

    @Override
    public Processor wrapProcessorInInterceptors(
            CamelContext context, NamedNode definition, Processor target, Processor nextTarget) {
        return new DelegateAsyncProcessor(target) {
            @Override
            public boolean process(Exchange exchange, AsyncCallback callback) {
                LOG.info("Step {}", definition.getId());
                return super.process(exchange, callback);
            }
        };
    }
}
```

```java
context.getCamelContextExtension().addInterceptStrategy(new LogStepStrategy());
```

Extend `DelegateAsyncProcessor` so the wrapped step stays asynchronous. A strategy must be added before the routes are created.

> **Tip**
> For a new cross-cutting feature, look at the other extension points first: a `StepHook` delays or fails a step, a `StepListener` observes the calls, and an `EventNotifier` or `RoutePolicy` sees each exchange. The cross-cutting features of Camel itself (message history, tracing, debugging, JMX statistics) are advices of the internal processor of each step, which is internal to Camel and not an extension point for applications.

## Custom Simple functions

A `SimpleFunction` adds a function to the Simple language, used like a built-in one:

```java
public class ShoutFunction implements SimpleFunction {

    @Override
    public String getName() {
        return "shout";
    }

    @Override
    public Object apply(Exchange exchange, Object input) {
        return input.toString().toUpperCase() + "!";
    }
}
```

Bind it as a bean in the registry, and use it as `${shout}` (the message body is the input) or `$\{shout(${body})}`:

```java
context.getRegistry().bind("shout", new ShoutFunction());
```

The name must not clash with a built-in function (`PluginHelper.getSimpleFunctionRegistry(context)` lists them with `getCoreFunctionNames()`). See [Adding custom functions to Simple language](../components/4.22.x/languages/simple-advanced.md#_adding_custom_functions_to_simple_language) for functions built from expressions and in Groovy.

## PeriodTaskScheduler

The `PeriodTaskScheduler` runs small tasks in the background on a timer that Camel shares, with no thread pool of your own. The vault components use it to check for refreshed secrets.

```java
public class StuckExchangeWatcher implements Runnable, CamelContextAware {

    private CamelContext camelContext;

    @Override
    public void run() {
        InflightRepository.InflightExchange oldest = camelContext.getInflightRepository().oldest(null);
        if (oldest != null && oldest.getDuration() > 60_000) {
            LOG.warn("Exchange {} is stuck at {}/{}", oldest.getExchange().getExchangeId(),
                    oldest.getAtRouteId(), oldest.getNodeId());
        }
    }

    // getCamelContext and setCamelContext
}
```

```java
PluginHelper.getPeriodTaskScheduler(context).schedulePeriodTask(new StuckExchangeWatcher(), 10_000);
```

Camel sets the CamelContext on a task that is `CamelContextAware`, and a task that extends `ServiceSupport` is started and stopped with the CamelContext. The timer ticks once a second, so the period is approximate, and a periodic task runs on the timer thread: keep it short. For a task that runs all the time, use `scheduledTask(...)`, which runs it once on a thread of its own.

## RouteTemplateLoaderListener

A `RouteTemplateLoaderListener` is called with each resource that Camel loads route templates from, before it loads it, such as when the [Kamelet](../components/4.22.x/kamelet-component.md) component loads a Kamelet from its location. The Camel CLI uses this to download the dependencies of a Kamelet before it is loaded. Bind a single bean of this type:

```java
RouteTemplateLoaderListener listener = resource -> LOG.info("Loading Kamelet from {}", resource.getLocation());
context.getRegistry().bind("templateListener", listener);
```

An exception it throws is logged at WARN level and ignored.

## UuidGenerator

A `UuidGenerator` makes the ids of the exchanges and messages, and the other unique ids that Camel needs. Choose one of these in `application.properties`:

```properties
camel.main.uuidGenerator = simple
```

  
| Value | Class | The ids |
| --- | --- | --- |
| `default` | `DefaultUuidGenerator` | 32 characters, such as `46570AE69697789-0000000000000001`. A part for the JVM, and a counter. |
| `short` | `ShortUuidGenerator` | 16 characters, such as `41035-0000000001` |
| `classic` | `ClassicUuidGenerator` | 32 characters or more, with the name of the host, such as `ID-myhost-1798662586023-0-2` |
| `simple` | `SimpleUuidGenerator` | A counter: `1`, `2`, `3`. Easy to follow in the log of a test, but only unique in this `CamelContext`. |
| `off` | `OffUuidGenerator` | No ids for exchanges. Only for performance tests. |
|  | `RandomUuidGenerator` | A random UUID (type 4), such as `2d7ebcc9-c9d8-47c3-9488-c82c86073f34`. It has no name for the property, so set it with `setUuidGenerator`. |

The classes are in the package `org.apache.camel.support`. For a generator of your own, implement `org.apache.camel.spi.UuidGenerator` and set it on the `CamelContext`:

```java
camelContext.setUuidGenerator(new MyCustomUuidGenerator());
```

With Camel Main and Spring Boot, a single bean of this type in the [registry](registry.md) is used too.

## Injector

The `Injector` creates the objects that Camel needs from a class, such as beans, processors and type converters, and injects their dependencies. A runtime such as Spring has its own injector, so its container creates these objects:

 
| Injector | How it creates objects |
| --- | --- |
| `DefaultInjector` (core) | With the public no-arg constructor (or a static factory method), and then the Camel bean post processing, which handles annotations such as `@EndpointInject` and `@BindToRegistry`. It does not autowire constructor parameters. |
| `SpringInjector` (`camel-spring`) | With the Spring bean factory, so Spring autowires the dependencies. |

A custom injector is set with `CamelContext.setInjector(injector)`. The runtime (Camel Main, Spring Boot, Quarkus) sets up the right injector.

Most applications never need one of their own. See [Bean Integration](bean-integration.md) for the annotations that the bean post processing handles.

## Class and resource resolvers

Camel loads classes and resources with resolvers. A platform with its own class loading, such as Spring Boot, has its own ones. The pluggable resolvers are in the `org.apache.camel.spi` package:

 
| Resolver | What it does |
| --- | --- |
| `ClassResolver` | Loads classes and classpath resources for all of Camel, instead of `Class.forName()`. More class loaders can be added with `addClassLoader`. |
| `FactoryFinderResolver` | Creates the `FactoryFinder` instances that find the factories in `META-INF/services/org/apache/camel/`, such as the components, languages and data formats by their name. |
| `PackageScanClassResolver` | Scans packages on the classpath for classes, by annotation or by supertype. |
| `PackageScanResourceResolver` | Scans packages on the classpath (or folders) for resources, such as route files. |
| `ResourceResolver` | Loads a resource for one URI scheme, such as `file:`, `classpath:` or `http:`. A resolver for a new scheme is discovered from `META-INF/services/org/apache/camel/resource-resolver/<scheme>`. |

To instruct Camel to use your own custom resolver, set it on the `CamelContext` (`setClassResolver`), or on its extension as a context plugin, such as `context.getCamelContextExtension().addContextPlugin(FactoryFinderResolver.class, myResolver)`.

With Camel Main, a single `ClassResolver` or `FactoryFinderResolver` in the [Registry](registry.md) is detected and used automatically during startup.

## See also

-   [Camel Lifecycle](lifecycle.md)
    
-   [Event Notifier](event-notifier.md)
    
-   [RoutePolicy](route-policy.md)
    
-   [Writing Components](writing-components.md)
    
-   [Inflight Exchanges](inflight-exchanges.md)