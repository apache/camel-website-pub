# Timer

**Since Camel 1.0**

**Only consumer is supported**

The Timer component is used to generate message exchanges when a timer fires. You can only consume events from this endpoint.

## URI format

timer:name\[?options\]

Where `name` is the name of the `Timer` object, which is created and shared across endpoints. So if you use the same name for all your timer endpoints, only one `Timer` object and thread will be used.

> **Note**
> The _IN_ body of the generated exchange is `null`. Therefore, calling `exchange.getIn().getBody()` returns `null`.

> **Tip**
> **Advanced Scheduler**
>
> See also the [Quartz](quartz-component.md) component that supports much more advanced scheduling.

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The Timer component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **includeMetadata** (consumer) | Whether to include metadata in the exchange: the exchange properties CamelTimerCounter (the fire count, 1 on the first fire), CamelTimerName, CamelTimerPeriod, CamelTimerFiredTime and CamelTimerTime (when the time option is set), and the headers CamelTimerFiredTime and CamelMessageTimestamp. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Timer endpoint is configured using URI syntax:

timer:timerName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **timerName** (consumer) | **Required** The name of the timer. The consumers with the same timer name and the same daemon option share one java.util.Timer, whose thread is named after the timer. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **delay** (consumer) | The time in milliseconds to wait before the first fire. The time option replaces it. A negative value fires the messages one after the other as fast as possible on a thread of its own, without the timer, and ignores the period, time and fixedRate options. | 1000 | long |
| **fixedRate** (consumer) | Whether to schedule the fires at a fixed rate instead of with a fixed delay. At a fixed rate each fire is planned from the time of the first fire, so the fires after a late one come in quick succession to catch up. With a fixed delay each fire is planned one period after the previous fire started. | false | boolean |
| **includeMetadata** (consumer) | Whether to include metadata in the exchange: the exchange properties CamelTimerCounter (the fire count, 1 on the first fire), CamelTimerName, CamelTimerPeriod, CamelTimerFiredTime and CamelTimerTime (when the time option is set), and the headers CamelTimerFiredTime and CamelMessageTimestamp. | false | boolean |
| **period** (consumer) | The time in milliseconds between two fires. A value of 0 or less fires only once. | 1000 | long |
| **repeatCount** (consumer) | Specifies a maximum limit for the number of fires. Therefore, if you set it to 1, the timer will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. |  | long |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **daemon** (advanced) | Specifies whether the thread associated with the timer endpoint runs as a daemon. The default value is true. | true | boolean |
| **pattern** (advanced) | The java.text.SimpleDateFormat pattern to parse the time option with, instead of the default patterns. |  | String |
| **synchronous** (advanced) | Whether the consumer processes each exchange synchronously, so the firing thread waits until the route has completed it. If false, the next fire can start while an asynchronous step of the route still processes the previous exchange. | false | boolean |
| **time** (advanced) | The date and time of the first fire, which replaces the delay option. In a URI the value is parsed in the default time zone of the JVM with the pattern yyyy-MM-dd’T’HH:mm:ss, or yyyy-MM-dd HH:mm:ss if it has no T, unless the pattern option is set. |  | Date |
| **timer** (advanced) | A custom java.util.Timer to schedule the fires on, instead of the timer that the component shares between the consumers of the same timer name. The daemon option is not used, and Camel does not cancel this timer. The period, delay, fixedRate and time options still set the schedule of the fires. |  | Timer |
| **runLoggingLevel** (scheduler) | 

The logging level of the log lines that the consumer writes when the timer task of a fire starts and completes. Not used when the delay is negative.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |

## Message Headers

The Timer component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelTimerFiredTime** (consumer) Constant: [`HEADER_FIRED_TIME`](https://javadoc.io/doc/org.apache.camel/camel-timer/latest/org/apache/camel/component/timer/TimerConstants.html#HEADER_FIRED_TIME) | The time when the timer fired. Set only when the includeMetadata option is enabled. |  | Date |
| **CamelMessageTimestamp** (consumer) Constant: [`HEADER_MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-timer/latest/org/apache/camel/component/timer/TimerConstants.html#HEADER_MESSAGE_TIMESTAMP) | The time when the timer fired, in milliseconds since the epoch. Set only when the includeMetadata option is enabled. |  | long |

## Message Body

The message body at each side of the Timer component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | No body: the message only starts the route. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Exchange Properties

With `includeMetadata=true`, when the timer fires, the consumer adds the following information as properties to the `Exchange`:

  
| Name | Type | Description |
| --- | --- | --- |
| `Exchange.TIMER_NAME` | `String` | The value of the `timerName` option. |
| `Exchange.TIMER_TIME` | `Date` | The value of the `time` option. |
| `Exchange.TIMER_PERIOD` | `long` | The value of the `period` option. |
| `Exchange.TIMER_FIRED_TIME` | `Date` | The time when the consumer fired. |
| `Exchange.TIMER_COUNTER` | `Long` | The current fire counter. Starts from 1. |

`Exchange.TIMER_TIME` is only set when the `time` option is set. The consumer also sets the headers `CamelTimerFiredTime` (a `Date`) and `CamelMessageTimestamp` (the same time, in milliseconds since the epoch).

With the default `includeMetadata=false` (since Camel 4.1), the consumer sets none of these properties, nor the headers.

### Long-running routes and overlapping fires

Each timer name has one `java.util.Timer` with one thread, and the route runs on that thread. A fire does not start while the route still processes the previous one on that thread. So when the route takes longer than `period`, the next fire starts as soon as the route completes. With the default fixed delay, each fire is planned one `period` after the previous fire started. With `fixedRate=true`, the fires that are late come in quick succession to catch up.

The routes that use the same timer name also share its thread: a slow route delays the fires of the other routes. Give a route that must not wait for the others a timer name of its own.

When a step of the route continues asynchronously on another thread, the timer thread is free again, and the next fire can start while the previous exchange is still routed. Set `synchronous=true` to let the timer thread wait until the route has completed the exchange.

### Firing on one node of a cluster

Each instance of the application runs its own timer. To fire on one node of a cluster only, use the [Master](master-component.md) component with a cluster service (see [Clustering](../../manual/clustering.md)), for example `from("master:myLock:timer:job?period=600000")`.

## Example

To set up a route that generates an event every 60 seconds:

-   Java
    
-   XML
    
-   YAML
    

```java
from("timer://foo?fixedRate=true&period=60000").to("bean:myBean?method=someMethodName");
```

```xml
<route>
  <from uri="timer://foo?fixedRate=true&amp;period=60000"/>
  <to uri="bean:myBean?method=someMethodName"/>
</route>
```

```yaml
- route:
    from:
      uri: timer:foo
      parameters:
        fixedRate: true
        period: 60000
      steps:
        - to:
            uri: bean:myBean
            parameters:
              method: someMethodName
```

The above route will generate an event and then invoke the `someMethodName` method on the bean called `myBean` in the Registry.

### Firing as soon as possible

You may want to fire messages in a Camel route as soon as possible, you can use a negative delay:

-   Java
    
-   XML
    
-   YAML
    

```java
from("timer://foo?delay=-1").to("bean:myBean?method=someMethodName");
```

```xml
<route>
  <from uri="timer://foo?delay=-1"/>
  <to uri="bean:myBean?method=someMethodName"/>
</route>
```

```yaml
- route:
    from:
      uri: timer:foo
      parameters:
        delay: -1
      steps:
        - to:
            uri: bean:myBean
            parameters:
              method: someMethodName
```

In this way, the timer will fire messages immediately.

You can also specify a `repeatCount` parameter in conjunction with a negative delay to stop firing messages after a fixed number has been reached.

If you don’t specify a `repeatCount` then the timer will continue firing messages until the route will be stopped.

### Firing only once

You may want to fire a message in a Camel route only once, such as when starting the route. To do that, you use the `repeatCount` option as shown:

-   Java
    
-   XML
    
-   YAML
    

```java
from("timer://foo?repeatCount=1").to("bean:myBean?method=someMethodName");
```

```xml
<route>
  <from uri="timer://foo?repeatCount=1"/>
  <to uri="bean:myBean?method=someMethodName"/>
</route>
```

```yaml
- route:
    from:
      uri: timer:foo
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: bean:myBean
            parameters:
              method: someMethodName
```