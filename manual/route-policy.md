# Route Policy

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route policy watches a route, and can start, stop or suspend it. For example, it stops taking orders from a queue while the order service is down, so that the orders wait in the queue instead of failing.

## Example

When 5 orders fail within a minute because there is no connection, this route takes no more orders. After 10 seconds, it tries again:

**Java**

```java
ThrottlingExceptionRoutePolicy policy = new ThrottlingExceptionRoutePolicy();
policy.setFailureThreshold(5);
policy.setFailureWindow(60000);
policy.setHalfOpenAfter(10000);
policy.setExceptions("java.net.ConnectException");

from("jms:queue:orders").routeId("orders")
    .routePolicy(policy)
    .to("http:orders.example.com/orders");
```

**XML**

```xml
<camel>
  <bean name="ordersPolicy"
        type="org.apache.camel.throttling.ThrottlingExceptionRoutePolicy">
      <properties>
          <property key="failureThreshold" value="5"/>
          <property key="failureWindow" value="60000"/>
          <property key="halfOpenAfter" value="10000"/>
          <property key="exceptions" value="java.net.ConnectException"/>
      </properties>
  </bean>
  <route id="orders" routePolicyRef="ordersPolicy">
      <from uri="jms:queue:orders"/>
      <to uri="http:orders.example.com/orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: ordersPolicy
      type: org.apache.camel.throttling.ThrottlingExceptionRoutePolicy
      properties:
        failureThreshold: 5
        failureWindow: 60000
        halfOpenAfter: 10000
        exceptions: java.net.ConnectException
- route:
    id: orders
    routePolicyRef: ordersPolicy
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: http:orders.example.com/orders
```

In XML and YAML, the policy is a bean, and the route names it. A route can have more than one, such as `routePolicyRef="ordersPolicy,nightPolicy"`, or `.routePolicy(ordersPolicy, nightPolicy)` in Java.

## Which Policy to Use

 
| The route should run | Use |
| --- | --- |
| Only while the system behind it works | [ThrottlingExceptionRoutePolicy](#_throttlingexceptionroutepolicy) |
| Only while it does not have too many messages at once | [ThrottlingInflightRoutePolicy](#_throttlinginflightroutepolicy) |
| At certain hours, such as from 8:00 to 18:00 | [ScheduledRoutePolicy](#_scheduledroutepolicy) |
| For a number of messages or seconds | [DurationRoutePolicy](#_stop_after_a_number_of_messages) |
| On one node of a cluster only | A `ClusteredRoutePolicy`, see [Clustering](clustering.md) |
| When your own code says so | [Your own policy](#_write_your_own) |

To limit how many messages a route handles in a second, use the [Throttle](../components/4.22.x/eips/throttle-eip.md) EIP. To protect one call in a route, use the [Circuit Breaker](../components/4.22.x/eips/circuitBreaker-eip.md) EIP.

## Stop While a System Is Down

The `ThrottlingExceptionRoutePolicy` is a circuit breaker for the start of the route:

1.  **Closed**: the route runs. The policy counts the messages that fail.
    
2.  **Open**: when `failureThreshold` messages have failed within `failureWindow`, the route is suspended. The messages wait where they are, such as in the queue.
    
3.  **Half open**: after `halfOpenAfter`, the route takes messages again. When the next one is fine, the circuit is closed. When it fails, the circuit is open again.
    

  
| Option | Default | What it does |
| --- | --- | --- |
| `failureThreshold` | `50` | How many failed messages open the circuit |
| `failureWindow` | `60000` | In which time they must fail, in milliseconds |
| `halfOpenAfter` | `30000` | How long the circuit stays open, in milliseconds |
| `exceptions` |  | Count only these exceptions, as class names with a comma between them. Camel looks at the causes of the exception, too. |
| `halfOpenHandler` |  | Your own `ThrottlingExceptionHalfOpenHandler`, which checks whether the system is back. The policy then does not try with a message. |
| `stateLoggingLevel` | `DEBUG` | Set it to `INFO` to see in the log when the circuit opens and closes |
| `keepOpen` | `false` | The circuit never closes. For tests only. |
> **Warning**
> A message whose error is handled does not count. With a [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md) or with `onException(...).handled(true)`, the circuit never opens. Use `onException(...).handled(false).to("jms:queue:failed")` to send the message to a queue for errors and still count it.

## Stop While There Are Too Many Messages

The `ThrottlingInflightRoutePolicy` suspends the route when too many messages are in it, and resumes it when most of them are done. This helps when a route takes messages faster than it can handle them, such as with [SEDA](../components/4.22.x/seda-component.md) in the middle:

_Java-only: suspend the route at more than 100 messages in Camel_

```java
ThrottlingInflightRoutePolicy policy = new ThrottlingInflightRoutePolicy();
policy.setScope(ThrottlingInflightRoutePolicy.ThrottlingScope.Context);
policy.setMaxInflightExchanges(100);
policy.setResumePercentOfMax(50);

from("jms:queue:orders").routePolicy(policy)
    .to("seda:work");
```

  
| Option | Default | What it does |
| --- | --- | --- |
| `maxInflightExchanges` | `1000` | Suspend the route at more messages than this |
| `resumePercentOfMax` | `70` | Resume it at this percentage of the maximum |
| `scope` | `Route` | `Route` counts the messages of this route, `Context` those of all routes |
| `loggingLevel` | `INFO` | The level of the log lines |

The policy counts each time a message is done, and no message ever waits for it. So it can be a few messages more than the maximum. The Throttle EIP is exact, and lets messages wait.

A route can have this policy and the one for exceptions. The route then runs when both allow it.

## Run at Certain Hours

The policies `CronScheduledRoutePolicy` and `SimpleScheduledRoutePolicy` of `camel-quartz` start and stop, or suspend and resume, a route at given times. See [Scheduled Route Policy](scheduled-route-policy.md).

## Stop After a Number of Messages

The `org.apache.camel.impl.engine.DurationRoutePolicy` stops the route after `maxMessages` messages, or `maxSeconds` seconds. Set at least one of them. For something else than stopping the route, set `action` to `SUSPEND_ROUTE`, `SUSPEND_ALL_ROUTES` or `STOP_CAMEL_CONTEXT`.

To stop the whole application when its work is done, use the [options of Camel Main](camel-main.md) instead.

## Write Your Own

Extend `RoutePolicySupport`, and override the methods that you need. This policy writes how long each message took:

_Java-only: a policy with your own code_

```java
@BindToRegistry("timePolicy")
public class TimePolicy extends RoutePolicySupport {

    @Override
    public void onExchangeDone(Route route, Exchange exchange) {
        long millis = exchange.getClock().elapsed();
        System.out.println(route.getId() + " took " + millis + " ms");
    }
}
```

 
| Method | Camel calls it |
| --- | --- |
| `onInit`, `onRemove` | Once, when the route is created and removed |
| `onStart`, `onStop` | When the route starts and stops |
| `onSuspend`, `onResume` | When the route is suspended and resumed |
| `onExchangeBegin`, `onExchangeDone` | For each message, before the first step and when it is done, also with an error |

To control the route, call `suspendOrStopConsumer(route.getConsumer())` and `resumeOrStartConsumer(route.getConsumer())`.

## A Policy for All Routes

With a `RoutePolicyFactory`, you do not have to set the policy on each route. Camel asks the factory for a policy once for each route. This one gives a policy to the routes of the [group](route-group.md) `audit` only:

_Java-only: a policy for all routes of a group_

```java
public class AuditPolicyFactory implements RoutePolicyFactory {

    @Override
    public RoutePolicy createRoutePolicy(
            CamelContext camelContext, String routeId, NamedNode route) {

        String group = ((RouteDefinition) route).getGroup();
        return "audit".equals(group) ? new TimePolicy() : null;
    }
}
```

 
| Runtime | How to add the factory |
| --- | --- |
| Camel Main, Camel CLI | In Java, `context.addRoutePolicyFactory(new AuditPolicyFactory())` in a class that implements [CamelConfiguration](camelcontext.md). In XML and YAML, as a bean. `@BindToRegistry` on the class is not enough. |
| Spring Boot | `@Component` on the class |
| Quarkus | `@ApplicationScoped` on the class |

You can have more than one factory.