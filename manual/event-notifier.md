# Event Notifier

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel tells an event notifier when something happens, such as a route that has started or a message that has failed. Use it for an audit log, an alarm, or your own monitoring.

## Example

This notifier writes a line for each message that failed:

_Java-only: an event notifier for failed messages_

```java
@BindToRegistry
public class FailureNotifier extends EventNotifierSupport {

    @Override
    public boolean isEnabled(CamelEvent event) {
        return event instanceof CamelEvent.ExchangeFailedEvent;
    }

    @Override
    public void notify(CamelEvent event) {
        var failed = (CamelEvent.ExchangeFailedEvent) event;
        System.out.println("Failed in route " + failed.getExchange().getFromRouteId()
                + ": " + failed.getCause());
    }
}
```

-   `isEnabled` chooses the events, and `notify` gets only these.
    
-   Camel calls `notify` in the thread that handles the message. The message waits until it returns, so be quick.
    

> **Important**
> An error that the route handles, such as with a [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md) or `handled(true)`, is no `ExchangeFailed` event. Use `ExchangeFailureHandled` for these.

## Add It to Your Application

 
| Runtime | How |
| --- | --- |
| Camel CLI | `@BindToRegistry` on the class, as above |
| Camel Main | `@BindToRegistry` on the class, in a package that Camel scans, or `main.bind("failures", new FailureNotifier())` |
| Spring Boot | `@Component` on the class |
| Java | `context.getManagementStrategy().addEventNotifier(new FailureNotifier())` |

## Do You Need One?

 
| You want | Use |
| --- | --- |
| To handle the events in a route | The [Event](../components/4.22.x/event-component.md) component, such as `from("event:RouteStarted,RouteStopped")` |
| Metrics and dashboards | [Micrometer](../components/4.22.x/micrometer-component.md) |
| The last errors | The [Error Registry](error-registry.md) |
| Code for one route only | A [Route Policy](route-policy.md) |
| To handle errors | An [Error Handler](error-handler.md). A notifier cannot change the message. |

## Choose the Events

There are three ways:

-   Override `isEnabled`, as in the example above.
    
-   Extend `SimpleEventNotifierSupport` instead of `EventNotifierSupport`. You then get the events of the `CamelContext`, the routes and the services, but not those of the messages.
    
-   Turn off whole groups with `setIgnoreCamelContextEvents`, `setIgnoreCamelContextInitEvents`, `setIgnoreRouteEvents`, `setIgnoreServiceEvents`, `setIgnoreExchangeEvents`, `setIgnoreStepEvents` and `setIgnoreAiEvents`.
    

There are several events for each message. When many messages come in, choose only the ones that you need.

## Measure Time

This notifier writes how long each message took, and how long each call to another system took:

_Java-only: measure the time of messages and calls_

```java
@BindToRegistry
public class TimeNotifier extends EventNotifierSupport {

    @Override
    public void notify(CamelEvent event) {
        if (event instanceof CamelEvent.ExchangeCompletedEvent done) {
            System.out.println("Message " + done.getExchange().getExchangeId()
                    + " took " + done.getExchange().getClock().elapsed() + " ms");
        } else if (event instanceof CamelEvent.ExchangeSentEvent sent) {
            System.out.println("Call to " + sent.getEndpoint()
                    + " took " + sent.getTimeTaken() + " ms");
        }
    }
}
```

### When Did It Happen?

`event.getTimestamp()` is `0`, to save time. Turn it on with:

```properties
camel.main.camelEventsTimestampEnabled = true
```

In Java, use `context.getManagementStrategy().getEventFactory().setTimestampEnabled(true)`.

## Get an Event as JSON

`event.toJSon(2)` returns the event as JSON text, and `event.asJSon()` as a `Map`. It has the `type`, the `timestamp` and a `message`, and what fits the event, such as `exchangeId`, `routeId`, `endpointUri` or `exception`.

## All Events

Every event has a type, `event.getType()`, from the `CamelEvent.Type` enum, and implements an interface in `org.apache.camel.spi.CamelEvent` named after the type, such as `CamelEvent.RouteStartedEvent`. The events of a group share a parent interface (`CamelContextEvent`, `RouteEvent`, `ExchangeEvent`, `StepEvent`, `ServiceEvent`), and the events that carry an exception also implement `FailureEvent`, whose `getCause()` returns it.

  
| Group | Type | Fired when |
| --- | --- | --- |
| CamelContext | `CamelContextInitializing`, `CamelContextInitialized` | The CamelContext is being initialized, and has been initialized (before it starts). |
| `CamelContextStarting`, `CamelContextStarted`, `CamelContextStartupFailure` | The CamelContext is starting, has started, or failed to start. |
| `RoutesStarting`, `RoutesStarted`, `RoutesStopping`, `RoutesStopped` | The CamelContext starts or stops all its routes (the `CamelContextRoutesStartingEvent` interface and so on). |
| `CamelContextStopping`, `CamelContextStopped`, `CamelContextStopFailure` | The CamelContext is stopping, has stopped, or failed to stop. |
| `CamelContextSuspending`, `CamelContextSuspended`, `CamelContextResuming`, `CamelContextResumed`, `CamelContextResumeFailure` | The CamelContext is suspended or resumed. |
| `CamelContextReloading`, `CamelContextReloaded`, `CamelContextReloadFailure` | The CamelContext is reloaded by its context reload strategy. |
| Route | `RouteAdded`, `RouteRemoved` | A route is added to or removed from the CamelContext. |
| `RouteStarting`, `RouteStarted` | A route is starting, and has started. |
| `RouteStopping`, `RouteStopped` | A route is stopping, and has stopped. |
| `RouteReloaded` | A route is reloaded after its source changed, such as with `camel run --dev`. `getIndex()` and `getTotal()` give its place in the batch of reloaded routes. |
| `RouteRestarting`, `RouteRestartingFailure` | The supervising route controller starts or restarts a route, and an attempt failed. `isExhausted()` tells that it gives up. |
| Exchange | `ExchangeCreated` | A consumer created a new exchange. |
| `ExchangeCompleted`, `ExchangeFailed` | An exchange is done: successfully (also when its failure was handled), or with an exception. |
| `ExchangeSending`, `ExchangeSent` | An exchange is about to be sent to an endpoint, and has been sent. `ExchangeSentEvent.getTimeTaken()` is the time of the call. |
| `ExchangeRedelivery` | The error handler is about to redeliver an exchange. `getAttempt()` is the attempt number. |
| `ExchangeFailureHandling`, `ExchangeFailureHandled` | The error handler (such as a dead letter channel), a `doCatch` or a Resilience4j circuit breaker fallback starts handling a failure, and has handled it. |
| `ExchangeAsyncProcessingStarted` | Deprecated, and not fired by default. |
| Step | `StepStarted`, `StepCompleted`, `StepFailed` | An exchange enters a [Step](../components/4.22.x/eips/step-eip.md), and the step completes or fails. |
| Service | `ServiceStartupFailure`, `ServiceStopFailure` | A service failed to start or to stop. |
| AI | `Ai` | An AI component reports an event, such as a tool call or an agentic loop (see below). |
| Custom | `Custom` | An event of an application or a component that is not one of the above, such as an authorization decision. |

The events carry more information, for example `ExchangeFailureEvent.isDeadLetterChannel()` or `RouteRestartingEvent.getAttempt()`. See the Javadoc of `org.apache.camel.spi.CamelEvent` for all the methods.

### AI events

The AI components fire events of the type `Ai`, which implement `org.apache.camel.ai.AiEvent`. `getProvider()` names the component, such as `openai`. The events about one exchange also implement `CamelEvent.ExchangeEvent`:

 
| Interface | Fired when |
| --- | --- |
| `AiEvent.AgentLoopStartedEvent` | An agentic loop starts (`getToolCount()`, `getMaxIterations()`). |
| `AiEvent.AgentLoopCompletedEvent` | An agentic loop completes (`getIterationCount()`, `getTotalTokens()`, `getStopReason()`). |
| `AiEvent.ToolCallExecutedEvent` | A tool call has been executed (`getToolName()`, `isSuccess()`, `getDurationMs()`). |
| `AiEvent.ToolCallDeniedEvent` | A tool call is denied by the authorization of the tool route (`getToolName()`, and `getCause()` with the exception). |

Other AI components, such as the AI guardrail, fire `AiEvent` types of their own. AI events are a group of their own: `setIgnoreExchangeEvents(true)` does not drop them, `setIgnoreAiEvents(true)` does.