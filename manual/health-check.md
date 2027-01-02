# Health Checks

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel can tell whether the application works: Camel itself, the routes, the consumers that read from other systems, and your own checks. Kubernetes and load balancers ask for this on an HTTP endpoint.

## Example

Add [camel-observability-services](../components/4.22.x/others/observability-services.md), or run with `camel run --observe`, and ask for the health on port 9876:

```bash
$ curl http://localhost:9876/observe/health
{
    "status": "DOWN",
    "checks": [
        { "name": "context", "status": "UP" },
        { "name": "route:orders", "status": "UP" },
        { "name": "consumer:orders", "status": "DOWN",
          "message": "Consumer failed polling 11 times route: orders (file://inbox)" }
    ]
}
```

The HTTP status is 200 for `UP`, and 503 for `DOWN`. On the command line, `camel get health` shows the same as a table.

There are three addresses:

 
| Address | Answers |
| --- | --- |
| `/observe/health/ready` | Can the application take work now? For the readiness probe |
| `/observe/health/live` | Does it need a restart? For the liveness probe |
| `/observe/health` | All checks together |
> **Note**
> The port and the path depend on the runtime. With Camel Main and without `camel-observability-services`, the port is `camel.management.port` (8080 by default), see [HTTP Management Server](management-http-server.md). For the probes on Kubernetes, see [Camel on Kubernetes](kubernetes.md).

## The Checks

   
| Check | `DOWN` when | On by default | Liveness |
| --- | --- | --- | --- |
| `context` | Camel has not started, or is stopping | yes | yes |
| `route:<id>` | The route is not started | yes | no |
| `consumer:<id>` | The consumer of the route cannot read, for example the last poll failed | yes | no |
| `producer:<component>-...` | A system that the route sends to does not answer. Only some components have it, such as Kafka and many of AWS. | no | no |
| `route-controller` | The [supervising route controller](route-controller.md) tries a route again, or gave up | yes | no |
| `security-policy` | The configuration breaks a rule of the [security policy](security-policy.md) | yes | no |
| Your own | You decide, see [Writing Your Own Check](#_writing_a_custom_health_check) | yes | no |

-   A route with `autoStartup` set to `false` is always `UP`, as it is you who starts it.
    
-   A producer check is added when the producer starts. For `toD` and with `lazyStartProducer`, this is the first message.
    

## What It Does to a Pod

 
| `DOWN` | Kubernetes |
| --- | --- |
| Readiness | Sends no requests to the pod, until it is `UP` again |
| Liveness | Restarts the pod |

Only `context` is used for liveness. A broker or a database that is down does not restart the pod, which would not help.

> **Important**
> _One_ consumer that cannot read makes the _whole_ application not ready. When the broker is down, the pods get no HTTP requests either, also not for routes that do not need the broker. If you do not want this, turn off the checks for these consumers.

## Turn Checks On and Off

In `application.properties`:

 
| Setting | Effect |
| --- | --- |
| `camel.health.exclude-pattern = consumer:poll` | Leaves out the check of this consumer |
| `camel.health.exclude-pattern = orders*,producer:aws*` | Leaves out the checks of the routes and consumers whose route id starts with `orders`, and all producer checks of AWS |
| `camel.health.consumers-enabled = false` | Leaves out the checks of all consumers |
| `camel.health.routes-enabled = false` | Leaves out the checks of all routes |
| `camel.health.registry-enabled = false` | Leaves out your own checks |
| `camel.health.producers-enabled = true` | Adds the checks of the producers |
| `camel.component.kafka.health-check-consumer-enabled = false` | Leaves out the consumer checks of one component. There is also `health-check-producer-enabled`. |
| `camel.health.enabled = false` | Turns off all health checks |

## How Much the Answer Says

 
| `camel.health.exposure-level` | The answer has |
| --- | --- |
| `default` | The status, and only the checks that are `DOWN` |
| `full` | All checks, and the message of the exception. This is what `camel-observability-services` sets. |
| `oneline` | Only `UP` or `DOWN` |

With Camel Main, you can also ask for more with one request: `?exposureLevel=full`, `?data=true` for the numbers of each check, and `?stackTrace=true` for the exception.

> **Tip**
> The messages can have names of servers and folders in them. Use `oneline` when others can reach the address.

## While the Application Starts

A consumer that polls does not know whether it can read before the first poll is done. Until then, its check has the state from `camel.health.initial-state`:

 
| State | Effect |
| --- | --- |
| `DOWN` (default) | The application gets work only after each consumer has read once. The first poll can take a while: it runs after `initialDelay`. |
| `UP` | The application is ready earlier, and can become `DOWN` when the first poll fails |
| `UNKNOWN` | The check says that it does not know yet |

## Detecting a Poll That Hangs

The health check of a polling consumer (such as file, ftp, sftp, sql, jpa, mail or aws2-s3) reports on the polls that are done: DOWN when the last poll failed, UP when it succeeded. A poll that does not return is not seen, so the check stays UP for as long as that poll hangs: for example a poll that waits in a socket read on a connection that went silent, with a client that has no read timeout (such as the PostgreSQL JDBC driver with its default `socketTimeout=0`).

To detect this, set the endpoint option `healthCheckMaxPollDuration` to how long a poll may run. While a poll is in progress and has been running longer than that, the consumer health check is DOWN:

```java
from("sftp:myserver/inbox?username=scott&password=RAW(tiger)&healthCheckMaxPollDuration=10m")
    .to("direct:process");
```

```
Consumer has been polling for 10m5s, longer than healthCheckMaxPollDuration (10m0s) route: route1 (sftp://myserver/inbox)
```

When the poll is done, the check is UP or DOWN by the result of the poll, as before. The check only reports: it does not interrupt the poll. To end a poll that hangs, configure a read timeout on the client, such as the `soTimeout` option of ftp and sftp, or the `socketTimeout` of the JDBC driver.

The option is off by default (`0`). The value is in milliseconds, or a duration such as `10m`, and does not depend on the `timeUnit` option of the consumer. Set it above the longest poll you expect: a poll includes routing the messages it polled (a batch consumer routes the whole batch within the poll), so a big file, a large batch or a slow query make a poll long without anything being wrong.

The check also applies before the first poll is done, which is otherwise reported with the initial state (see _Configuring Initial State_ above), and to consumers that mark themselves ready before their poll is done. With more than one concurrent poll (the `scheduler.concurrentConsumers` option), the check is DOWN when polls are in progress and none has started for longer than `healthCheckMaxPollDuration`.

## Writing Your Own Check

Extend `AbstractHealthCheck`, and add the check to the [registry](registry.md). Here, `@BindToRegistry` does it. With Spring Boot, use `@Component`.

```java
import java.io.File;
import java.util.Map;

import org.apache.camel.BindToRegistry;
import org.apache.camel.health.HealthCheckResultBuilder;
import org.apache.camel.impl.health.AbstractHealthCheck;

@BindToRegistry("disk")
public class DiskHealthCheck extends AbstractHealthCheck {

    public DiskHealthCheck() {
        super("myapp", "disk");
    }

    @Override
    protected void doCall(HealthCheckResultBuilder builder, Map<String, Object> options) {
        long free = new File(".").getUsableSpace() / (1024 * 1024);
        builder.detail("free.mb", free);
        if (free < 500) {
            builder.message("Only " + free + " MB left on the disk").down();
        } else {
            builder.up();
        }
    }
}
```

Your check is used for readiness only. For a problem that a restart solves, use it for liveness: override `isLiveness` to return `true`, and `isReadiness` to return `false`.

The check runs each time that someone asks, so it must be fast. With Quarkus, you can also write a check with [MicroProfile Health](../components/4.22.x/others/microprofile-health.md).

### Checks in a JAR

To use a check in several applications, put it in a JAR, with `@HealthCheck("disk-check")` from `org.apache.camel.spi.annotations` on the class. The [camel-component-maven-plugin](camel-component-maven-plugin.md) writes the file that Camel needs to find it. In the applications, set:

```properties
camel.main.load-health-checks = true
```

### Change the Results

A bean of the type `HealthCheckResultStrategy` in the registry can change the result of each check: its state, or its details. There can be only one.

### In a Component of Your Own

When you write a component, let its consumer implement `HealthCheckAware`, and return your check. Camel uses it for the checks of the consumers.

## From Java and JMX

`HealthCheckHelper` runs the checks from Java:

```java
for (HealthCheck.Result result : HealthCheckHelper.invokeReadiness(camelContext)) {
    System.out.println(result.getCheck().getId() + " is " + result.getState());
}
```

In JMX, the MBean `DefaultHealthCheck` in the `health` node runs the checks, and turns single ones on and off while the application runs. This needs `camel-management`.

## See Also

-   Complete examples: [Camel Main](https://github.com/apache/camel-examples/tree/main/main-health), [Spring Boot](https://github.com/apache/camel-spring-boot-examples/tree/main/health-checks) and [Quarkus](https://github.com/apache/camel-quarkus-examples/tree/main/observability)
    
-   [Camel on Kubernetes](kubernetes.md)