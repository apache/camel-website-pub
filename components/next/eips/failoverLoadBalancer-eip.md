# Failover Load Balancer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sends the message to the first endpoint. When this fails, it tries the next one, until one works. It is a policy of the [Load Balance](loadBalance-eip.md) EIP.

## Example

The route calls `service1`. When it is down, the route calls `service2`, and then `service3`:

**Java**

```java
from("direct:start")
    .loadBalance().failover()
        .to("http:service1")
        .to("http:service2")
        .to("http:service3")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <loadBalance>
    <failoverLoadBalancer/>
    <to uri="http:service1"/>
    <to uri="http:service2"/>
    <to uri="http:service3"/>
  </loadBalance>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - loadBalance:
            failoverLoadBalancer: {}
            steps:
              - to:
                  uri: http:service1
              - to:
                  uri: http:service2
              - to:
                  uri: http:service3
```

The route above, drawn by Camel:

![Diagram: from direct:start to a load balancer with service1, service2 and service3 next to each other](_images/eip/route-failoverLoadBalancer.png)

-   Each endpoint gets the original message, also when the one before has changed it.
    
-   When all of them fail, the exchange fails with the exception of the last one.
    
-   The error handler works for each endpoint. With 2 redeliveries, for example, Camel calls `service1` three times before it goes to `service2`. To go to the next one at once, set `inheritErrorHandler` to `false`, as in the examples below. The error handler then only sees when all of them fail, and tries the whole list again.
    

> **Tip**
> This calls `service1` for each message, also while it is down. To skip it for some time, use a circuit breaker for each service. See [Circuit breaker per endpoint in a failover load balancer](circuitBreaker-eip.md#_circuit_breaker_per_endpoint_in_a_failover_load_balancer).

## Where to Start

  
| Mode | The next message starts at | Good for |
| --- | --- | --- |
| The default | The first endpoint | A main service, and others only as a reserve |
| `roundRobin` | The endpoint after the last one that was used | Services that are all the same, to also spread the load |
| `sticky` | The last endpoint that worked | A main service and a reserve, without a slow call of the one that is down for each message |

### Round Robin

With `roundRobin`, Camel starts again with the first endpoint after the last one, so set a limit:

**Java**

```java
from("direct:start")
    .loadBalance().failover(5, false, true)
        .to("http:service1")
        .to("http:service2")
        .to("http:service3")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <loadBalance>
    <failoverLoadBalancer roundRobin="true" inheritErrorHandler="false"
                          maximumFailoverAttempts="5"/>
    <to uri="http:service1"/>
    <to uri="http:service2"/>
    <to uri="http:service3"/>
  </loadBalance>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - loadBalance:
            failoverLoadBalancer:
              roundRobin: true
              inheritErrorHandler: false
              maximumFailoverAttempts: "5"
            steps:
              - to:
                  uri: http:service1
              - to:
                  uri: http:service2
              - to:
                  uri: http:service3
```

In Java, the values are `maximumFailoverAttempts`, `inheritErrorHandler` and `roundRobin`. With 5, Camel tries 6 times: the first call, and 5 more.

Without a limit, Camel never gives up. When all the endpoints have failed for a message, it waits one second, and then starts again with the first one. To wait for another time, set `roundRobinDelay`, such as `5s`. With a limit, there is no wait, unless you set this option.

> **Warning**
> Without a limit, a message never ends while all the endpoints are down. New messages can come in at the same time, and all of them wait in memory.

### Sticky

When `service1` is down and `service2` works, the next messages go to `service2` at once. Camel stays there until `service2` fails, also when `service1` works again:

**Java**

```java
from("direct:start")
    .loadBalance().failover(-1, false, false, true)
        .to("http:service1")
        .to("http:service2")
        .to("http:service3")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <loadBalance>
    <failoverLoadBalancer sticky="true" inheritErrorHandler="false"/>
    <to uri="http:service1"/>
    <to uri="http:service2"/>
    <to uri="http:service3"/>
  </loadBalance>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - loadBalance:
            failoverLoadBalancer:
              sticky: true
              inheritErrorHandler: false
            steps:
              - to:
                  uri: http:service1
              - to:
                  uri: http:service2
              - to:
                  uri: http:service3
```

In Java, `sticky` is the fourth value.

## Only for Some Exceptions

By default, every exception goes to the next endpoint. Often, this makes no sense for some of them: when the message itself is wrong, `service2` does not accept it either. Give the exceptions that go to the next endpoint. For all others, the exchange fails at once:

**Java**

```java
from("direct:start")
    .loadBalance().failover(ConnectException.class,
            SocketTimeoutException.class)
        .to("http:service1")
        .to("http:service2")
        .to("http:service3")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <loadBalance>
    <failoverLoadBalancer>
      <exception>java.net.ConnectException</exception>
      <exception>java.net.SocketTimeoutException</exception>
    </failoverLoadBalancer>
    <to uri="http:service1"/>
    <to uri="http:service2"/>
    <to uri="http:service3"/>
  </loadBalance>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - loadBalance:
            failoverLoadBalancer:
              exception:
                - java.net.ConnectException
                - java.net.SocketTimeoutException
            steps:
              - to:
                  uri: http:service1
              - to:
                  uri: http:service2
              - to:
                  uri: http:service3
```

As with [`onException`](../../../manual/exception-clause.md), Camel also looks at the causes of the exception, and subclasses count too.

### For Some HTTP Status Codes

Each status code outside of 200 to 299 is an `HttpOperationFailedException`. To only go to the next service for errors of the server, tell the endpoint that the codes below 500 are fine:

```text
http:service1?okStatusCodeRange=200-499
```

After the load balancer, the header `CamelHttpResponseCode` has the status code, for the answers from 300 to 499 that the route must handle now.

## Options

The Failover Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **exception** | A list of class names for specific exceptions to monitor. If no exceptions are configured then all exceptions are monitored. |  | List |
| **roundRobin** | Whether to use round robin mode. If enabled, the load balancer keeps state and continues with the next endpoint in a round robin fashion. If not, it always starts from the first endpoint for every message. | false | Boolean |
| **sticky** | Whether to use sticky mode. If enabled, the load balancer keeps state and continues with the last known good endpoint. | false | Boolean |
| **maximumFailoverAttempts** | A value to indicate after X failover attempts we should exhaust (give up). Use -1 to indicate never give up and continuously try to failover. Use 0 to never failover. Use e.g. 3 to failover at most 3 times before giving up. | \-1 | String |
| **roundRobinDelay** | Delay before round robin starts again with the first endpoint, when all endpoints have failed for the message. The default is 1 second when the load balancer never gives up, and no delay when maximumFailoverAttempts is set. Use 0 for no delay. |  | String |
| **inheritErrorHandler** | Whether to inherit the error handler. If turned off, the load balancer will fail over immediately on an error instead of waiting for Camel error handler to exhaust retries. | true | Boolean |