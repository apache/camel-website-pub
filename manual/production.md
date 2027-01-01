# Going to Production

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The defaults of Camel suit most applications. This page is about the few that depend on where and how you run it, and that are better changed before the first incident than after it. Start with this file, and then read why:

```properties
# application-prod.properties of a Camel Main application
camel.main.shutdownTimeout = 45              (1)
camel.routecontroller.enabled = true         (2)
camel.management.port = 9876                 (3)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Together with a grace period of the platform that is longer, see <a href="#_stop_without_losing_messages">Stop without losing messages</a>.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>One system that is down does not stop the application from starting, see <a href="#_start_when_a_system_is_down">Start when a system is down</a>.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>Health and metrics on a port of their own, see <a href="#_keep_internal_endpoints_internal">Keep internal endpoints internal</a>.</td></tr></tbody></table>

With Spring Boot and Quarkus, the `camel.main` and `camel.routecontroller` options are the same. The runtime serves health and metrics there, with its own options for the port.

## Checklist

 
| Check | Setting |
| --- | --- |
| [The production profile is on](#_turn_on_the_production_profile) | `CAMEL_MAIN_PROFILE=prod` |
| [Messages in progress are finished when the application stops](#_stop_without_losing_messages) | `terminationGracePeriodSeconds: 60`, longer than `camel.main.shutdownTimeout` |
| [The platform knows if the application is alive and ready](#_let_the_platform_check_the_application) | Probes on `/observe/health/live` and `/observe/health/ready` |
| [Failed messages are retried or kept](#_decide_what_happens_to_failed_messages) | An error handler with redeliveries, and a dead letter queue |
| [No call waits forever](#_limit_every_wait) | The timeouts of each client |
| [The application starts when another system is down](#_start_when_a_system_is_down) | `camel.routecontroller.enabled=true` |
| [The heap fits in the container](#_give_it_the_right_size) | A memory limit, and `-XX:MaxRAMPercentage` |
| [Routes that must run once do so](#_run_more_than_one_instance) | The cluster services, or an idempotent repository that all instances share |
| [You hear about problems first](#_get_an_alert_before_your_users_call) | Alerts on failed messages, messages in progress and routes that are down |
| [Internal endpoints are not public](#_keep_internal_endpoints_internal) | Port `9876` is not in the Service or Ingress |
| Secrets are not in the image | [Vaults](vaults.md), or Kubernetes Secrets as environment variables |

## Turn on the production profile

Without a profile, Camel only warns about an insecure setting, such as a password in plain text or TLS that trusts every certificate. With the `prod` profile, the application does not start:

```bash
CAMEL_MAIN_PROFILE=prod java -jar orders.jar
```

Camel Main then also reads `application-prod.properties`. See [Profiles](profiles.md), and [Security Policy Enforcement](security-policy.md) for what is checked and how to allow an exception.

## Stop without losing messages

When the platform stops an instance, such as for a new version, it sends a `SIGTERM`. Camel then takes no new messages, and finishes the ones in progress, for up to 45 seconds. But **Kubernetes waits only 30 seconds** by default, and then kills the process:

![Timeline of a pod that stops. With the defaults, Kubernetes kills the pod after 30 seconds while Camel would wait up to 45: the connections of the callers break. With a grace period of 60 seconds, Camel completes the messages that need up to 45 seconds, and answers the callers of the rest with an error.](_images/shutdown-grace-period.svg)

Give the platform more time than Camel needs:

```yaml
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 60
```

Or make Camel wait less, when your messages are always fast: `camel.main.shutdownTimeout = 20`.

On Spring Boot, the web server stops first, and can take 30 seconds for its own requests. Then Camel starts its 45 seconds. Count both. With `docker stop`, the time is only 10 seconds: use `docker stop -t 60`.

A message that is only in memory, such as in a [SEDA](../components/4.22.x/seda-component.md) queue, is lost when the process is killed. Whether a broker delivers a message again depends on when it was acknowledged, see [Decide what happens to failed messages](#_decide_what_happens_to_failed_messages). For the shutdown itself, see [Graceful Shutdown](graceful-shutdown.md).

## Let the platform check the application

Add [camel-observability-services](../components/4.22.x/others/observability-services.md), or its Spring Boot starter or Quarkus extension. It serves the health and the metrics on port `9876`. Then tell the platform where to look:

```yaml
livenessProbe:
  httpGet:
    path: /observe/health/live
    port: 9876
readinessProbe:
  httpGet:
    path: /observe/health/ready
    port: 9876
```

For Spring Boot, the paths are `/observe/health/liveness` and `/observe/health/readiness`.

-   **Liveness** is about Camel itself. When it fails, the pod is restarted.
    
-   **Readiness** also covers each route and consumer. When it fails, the pod gets no HTTP traffic.
    

> **Warning**
> One consumer that is down makes the _whole_ application not ready. In an application with an HTTP route and a route that polls an FTP server, the HTTP route gets no traffic while the FTP server is down.

When the routes do not depend on each other, leave the checks of that route out, by its id:

```properties
camel.health.excludePattern = partner
```

Or put the routes in two applications. See [Health Checks](health-check.md).

## Decide what happens to failed messages

By default, Camel does not try again. It logs the error, and gives it back to where the message came from. What happens then is different for each:

  
| From | A message that fails, by default | To get it again |
| --- | --- | --- |
| HTTP | The caller gets an error. | The caller tries again. |
| JMS | **Gone.** It is acknowledged before the route runs, so it is also gone when the process is killed. | `transacted=true`, see [Consumers and Transactions](../components/next/others/jms-consumer.md) |
| Kafka | **Skipped.** Camel logs it, and goes on with the next record. | `breakOnFirstError=true`, see [Kafka](../components/4.22.x/kafka-component.md) |
| File, FTP | The file stays, and the next poll reads it again. | Nothing. Use `moveFailed` to move it away instead. |
| Timer | Gone. The next run is a new message. | Retry in the route. |

[Delivery Guarantees](delivery-guarantees.md) has the same for a crash, and what to set for each.

Then decide for each route:

-   The problem goes away by itself, such as a connection that breaks: try again, with a delay that grows. See [Redelivery](exception-redelivery.md).
    
-   The message is the problem: keep it, for someone to look at. See the [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md).
    
-   The service is down for longer: stop calling it for a while. See the [Circuit Breaker](../components/4.22.x/eips/circuitBreaker-eip.md).
    

A message that is tried again can arrive twice at the other system. When that is a problem, use the [Idempotent Consumer](../components/4.22.x/eips/idempotentConsumer-eip.md).

## Limit every wait

A system that does not answer is worse than one that is down: each message holds a thread, until none is left. Some defaults are long, and some clients wait forever:

  
| Component | Waits for an answer | Set |
| --- | --- | --- |
| [HTTP](../components/4.22.x/http-component.md) | 3 minutes | `responseTimeout`, `connectTimeout` |
| [Netty HTTP](../components/4.22.x/netty-http-component.md) | Forever | `requestTimeout` |
| [Vert.x HTTP Client](../components/4.22.x/vertx-http-component.md) | Forever | `timeout` |
| [FTP](../components/4.22.x/ftp-component.md), [SFTP](../components/4.22.x/sftp-component.md) | 5 minutes | `soTimeout` |
| [JMS](../components/4.22.x/jms-component.md) request and reply | 20 seconds | `requestTimeout` |
| [MongoDB](../components/4.22.x/mongodb-component.md) | Forever | `socketTimeoutMS` |
| [SQL](../components/4.22.x/sql-component.md), [JDBC](../components/4.22.x/jdbc-component.md) | Depends on the driver | The timeouts of the `DataSource`: for a connection of the pool, and for the network |

Set them for all endpoints of a component at once, in milliseconds:

```properties
camel.component.http.connectTimeout = 5000
camel.component.http.responseTimeout = 10000
```

## Start when a system is down

By default, a route that cannot start stops the application. On Kubernetes, the pod then restarts again and again, also when only one of ten routes has the problem. With the supervising route controller, the other routes start, and Camel keeps trying the one that failed:

```properties
camel.routecontroller.enabled = true
```

```text
Routes startup (total:2 started:1 restarting:1 exhausted:0)
    Started api (platform-http:///hello)
    Restarting partner (netty://tcp://0.0.0.0:8095) with BackOff[delay=2000, remove=false]
```

The application is alive, but not ready, until all routes run. To be ready without a route, leave its checks out with `camel.health.excludePattern`, as above. See [Route Controller](route-controller.md).

## Give it the right size

-   **Memory**. In a container, Java uses only a quarter of the memory limit for the heap, unless you say otherwise. For a container that runs one application, `-XX:MaxRAMPercentage=70` is a common start. The rest is for threads, classes and network buffers.
    
-   **Large messages**. A file that is read into memory needs a multiple of its size, times the number of messages at the same time. See [Large payloads](large-payloads.md).
    
-   **Connections**. More threads do not help when they wait for a connection. The pool of the database needs about as many connections as there are messages that use it at the same time.
    

Measure with real messages before you raise a number. See [Performance and Clustering](performance-and-clustering.md).

## Run more than one instance

Look at the `from` of each route:

 
| The route starts with | With several instances |
| --- | --- |
| A queue or topic of a broker, such as Kafka or JMS queues | The instances share the messages. With Kafka, instances above the number of partitions get nothing. |
| HTTP | The load balancer shares the requests. |
| `timer`, `scheduler`, `quartz` | **Runs in every instance.** Let one instance be the leader, see [Clustering](clustering.md). |
| `file`, `ftp`, `sftp` and other polling consumers | **Every instance sees the same files.** Use a read lock with a repository that all share, or a leader. |

A new version is also a moment with two instances, because the new one starts before the old one stops. See [Kubernetes with Spring Boot and Quarkus](kubernetes.md) for how to do this without lost requests.

## Get an alert before your users call

`camel-observability-services` has the metrics at `/observe/metrics`, for Prometheus. Four of them find most problems:

 
| Metric | Alert when |
| --- | --- |
| `camel_exchanges_failed_total` | It grows faster than usual, per route. `rate(camel_exchanges_failed_total[5m])` |
| `camel_exchanges_inflight` | It keeps growing: messages come in faster than they go out, or wait for a system that does not answer. |
| `camel_routes_running_routes` | It is lower than `camel_routes_added_routes`: a route is stopped, or could not start. |
| `camel_exchanges_last_timestamp` | It is older than the longest normal pause, in milliseconds: nothing comes in anymore. No error tells you that. |

Also alert on the length of your dead letter queue. For traces and logs, see [Observability](observability.md).

## Keep internal endpoints internal

The management port has the names of your routes, and metrics about your business. It is for the platform and the monitoring, not for the Internet: leave port `9876` out of the public Service and Ingress.

Do not turn on the developer console (`camel.main.devConsoleEnabled`) or the options for uploading and sending messages (`camel.management.uploadEnabled`, `camel.management.sendEnabled`). The `prod` profile refuses to start with them. See [HTTP Management Server](management-http-server.md).

## Try it before you need it

-   Stop an instance while messages go through it. Are all of them done, or delivered again?
    
-   Make another system slow, or stop it. See [Chaos Testing](chaos-testing.md) for how to do that without touching the system.
    
-   Restart everything at the same time, with one system down.
    
-   Follow the [security advisories](/security/) of Camel, and plan for updates. The LTS releases get fixes for longer, see the [download page](/download/).