# Log Data

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write a message to the log as it is at this step: the body, the headers, or all that the exchange has. It can also write how many messages come through.

To write a text of your own, such as `Order 42 is paid`, use the [Log EIP](eips/log-eip.md).

-   **Category**: Core, Monitoring
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 1.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/log.md), [Quarkus](../../camel-quarkus/next/reference/extensions/log.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-log</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-log-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-log</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-log` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (34) | [Component Options](#_generated_component) (4) | [Message Body](#_generated_body)

## Example

**Java**

```java
from("direct:orders")
    .to("log:orders?showHeaders=true");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <to uri="log:orders?showHeaders=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: log:orders
            parameters:
              showHeaders: true
```

```text
INFO  orders : Exchange[Headers: {customer=Ann}, BodyType: String, Body: {"item": "Mug", "password": "secret"}]
```

The name after `log:`, here `orders`, is the name of the logger. Use it in the configuration of your logging to turn the lines on or off.

## What to Log

 
| Option | What you get |
| --- | --- |
| No option | The exchange pattern, the type of the body, and the body |
| `showHeaders=true`, `showProperties=true`, `showVariables=true` | These too |
| `showAll=true&multiline=true` | All that the exchange has, each part on a line of its own. Good to find an error |
| `showCaughtException=true&showStackTrace=true` | The exception, such as in an `onException` or a `doCatch` |
| `plain=true` | Only the body |
| `level=DEBUG` | The line is written only when the logger has the level `DEBUG`. The default is `INFO` |
| `maxChars=500` | The body is cut after this number of characters. The default is 10,000 |

A body that is a stream or a file is not read, as the next step could not read it again. To see it anyway, use `showStreams=true` or `showFiles=true`.

## Count the Messages

With `groupSize` or `groupInterval`, it does not log the messages, but how many there were and how fast:

**Java**

```java
from("direct:orders")
    .to("log:throughput?groupInterval=10000");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <to uri="log:throughput?groupInterval=10000"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: log:throughput
            parameters:
              groupInterval: 10000
```

 
| Option | It writes a line |
| --- | --- |
| `groupSize=100` | For every 100 messages: `Received: 200 messages so far. Last group took: 1018 millis which is: 98.232 messages per second. average: 97.609` |
| `groupInterval=10000` | Every 10 seconds: `Received: 197 new messages, with total 293 so far. Last group took: 2000 millis which is: 98.5 messages per second. average: 97.667` |

With `groupInterval`, there is no line for a time without messages. To have one, use `groupActiveOnly=false`.

## Hide Passwords

With `logMask=true`, the values of JSON fields, XML elements and `key=value` pairs that have a name such as `password` are replaced:

```text
{"item": "Mug", "password": "xxxxx"}
```

Set it on one endpoint with `log:orders?logMask=true`, or for all logging of Camel in `application.properties`:

```properties
camel.main.logMask = true
```

It knows common names only, so other personal data, such as an address, is still written. For your own rules, put a bean of the type `org.apache.camel.spi.MaskingFormatter` with the name `CamelCustomLogMask` in the [Registry](../../manual/registry.md).

## Your Own Format

To write the lines in another way, such as for a log analysis tool, add a bean that implements `ExchangeFormatter`. All log endpoints use it when it is the only one, or when its name is `logFormatter`:

_Java-only: a formatter that writes the id and the size_

```java
package com.foo;

import org.apache.camel.BindToRegistry;
import org.apache.camel.Exchange;
import org.apache.camel.spi.ExchangeFormatter;

@BindToRegistry("logFormatter")
public class ShortFormatter implements ExchangeFormatter {

    @Override
    public String format(Exchange exchange) {
        String body = exchange.getMessage().getBody(String.class);
        return "id=" + exchange.getExchangeId() + " size=" + (body == null ? 0 : body.length());
    }
}
```

```text
INFO  orders : id=3DF2D9F2C0A1F29-0000000000000000 size=37
```

To use it only for some endpoints, remove `@BindToRegistry` from the class, and create a second log component with it, here `shortlog`. Then use `shortlog:orders` in the routes:

**XML**

```xml
<camel>
  <bean name="shortlog" type="org.apache.camel.component.log.LogComponent">
    <properties>
      <property key="exchangeFormatter" value="#class:com.foo.ShortFormatter"/>
    </properties>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: shortlog
      type: org.apache.camel.component.log.LogComponent
      properties:
        exchangeFormatter: "#class:com.foo.ShortFormatter"
```

**Application Properties**

```properties
camel.beans.shortlog = #class:org.apache.camel.component.log.LogComponent
camel.beans.shortlog.exchangeFormatter = #class:com.foo.ShortFormatter
```

The formatter can have options of its own. Each one with a setter can be set in the address, such as `log:orders?prefix=shop`. Then each endpoint needs its own object, so the bean must be a prototype: `@Scope("prototype")` in Spring Boot, `@Dependent` in Quarkus. With Camel only:

_Java-only: a formatter of its own for each endpoint_

```java
context.getRegistry().bindAsPrototype("logFormatter", ExchangeFormatter.class, ShortFormatter::new);
```

### Your Own Logger

Camel writes with [SLF4J](https://www.slf4j.org/), so it uses the logging library of your application. To give an endpoint a logger object, use `log:orders?logger=#myLogger`.

> **Note**
> When the registry has exactly one bean of the type `org.slf4j.Logger`, all log endpoints use it, and the name in the address is not used.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Log Data endpoint is configured using URI syntax:

```
log:loggerName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **loggerName** (producer) | **Required** The name of the SLF4J logger, also called the logging category. It is not used when an org.slf4j.Logger is given, by the logger URI parameter or as the only Logger bean in the registry, or when sourceLocationLoggerName resolves a name. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **groupActiveOnly** (producer) | Whether the groupInterval throughput logging skips an interval in which no new exchanges arrived. If false, it logs the statistics every interval. | true | boolean |
| **groupDelay** (producer) | The delay, in milliseconds, before the groupInterval throughput logging logs its first statistics. | 1000 | Long |
| **groupInterval** (producer) | Turns on throughput logging: instead of each exchange, the endpoint logs statistics (the number of new and total exchanges and the messages per second) every interval, in milliseconds, from a background thread. It is not used when groupSize is set. |  | Long |
| **groupSize** (producer) | Turns on throughput logging: instead of each exchange, the endpoint logs statistics (the number of exchanges and the messages per second) after every groupSize exchanges. It takes precedence over groupInterval, and the formatting options are not used. |  | Integer |
| **level** (producer) | 
The logging level of the log messages. OFF logs nothing.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | INFO | String |
| **logMask** (producer) | Whether to mask sensitive values, such as passwords and passphrases, in the log message. If not set, the logMask setting of the route, or of the CamelContext, is used. A org.apache.camel.spi.MaskingFormatter bean named CamelCustomLogMask in the registry replaces the default masking. |  | Boolean |
| **marker** (producer) | The name of an SLF4J marker to add to each log message. |  | String |
| **plain** (producer) | Whether to log only the body, without the Exchange\[…​\] wrapper and the other parts. The stream, file and maxChars options still apply to the body. | false | boolean |
| **sourceLocationLoggerName** (producer) | Whether to use the source location of the log endpoint in the route, the file or class name and the line number, as the logger name instead of loggerName. If the source location is not known, for example because source location is not enabled, loggerName is used. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **exchangeFormatter** (advanced) | A custom org.apache.camel.spi.ExchangeFormatter that turns the exchange into the log message. When set, the formatting options of the endpoint are not used. If not set, the exchangeFormatter of the component, or a bean named logFormatter in the registry, is used. |  | ExchangeFormatter |
| **maxChars** (formatting) | The maximum number of characters to log. A longer body is cut at this length, and so is a longer log message, or each line of it with multiline. The global option CamelLogDebugBodyMaxChars, when set, replaces this limit for the body. | 10000 | int |
| **multiline** (formatting) | Whether to log each part of the exchange on its own line. | false | boolean |
| **showAll** (formatting) | Show all parts of the exchange: the ID, the route group and route ID, the exchange pattern, all properties, the variables, the headers, the body type and body, the exception or caught exception, and its stack trace. It does not change multiline, maxChars, or the stream, file and Future options. | false | boolean |
| **showAllProperties** (formatting) | Show all of the exchange properties (both internal and custom). | false | boolean |
| **showBody** (formatting) | Show the message body. | true | boolean |
| **showBodyType** (formatting) | Show the body Java type. | true | boolean |
| **showCachedStreams** (formatting) | Whether to log a body that is an org.apache.camel.StreamCache. The stream cache is reset after it is read, so the body can be read again later. If false, a placeholder is logged instead, unless showStreams is true. | true | boolean |
| **showCaughtException** (formatting) | Show the type and message of the exception of the exchange or, if it has none, of the caught exception (not the stack trace). Camel stores a caught exception in the CamelExceptionCaught exchange property, for example when doCatch catches it or onException handles it. | false | boolean |
| **showException** (formatting) | If the exchange has an exception, show the type and message of the exception (not the stack trace). | false | boolean |
| **showExchangeId** (formatting) | Show the unique exchange ID. | false | boolean |
| **showExchangePattern** (formatting) | Show the exchange pattern (InOnly or InOut). When none of the formatting options is set, the endpoint uses the default output of the component, which shows the exchange pattern. Set this option to false to hide it. | false | boolean |
| **showFiles** (formatting) | Whether to log the content of a body that is a file, such as a java.io.File, a java.nio.file.Path or a file of the file or ftp components. If false, a placeholder with the file name is logged instead. | false | boolean |
| **showFuture** (formatting) | Whether to wait for a java.util.concurrent.Future body to complete and log its result. If false, the toString() of the Future is logged. | false | boolean |
| **showHeaders** (formatting) | Show the message headers. | false | boolean |
| **showProperties** (formatting) | Show the exchange properties (only custom). Use showAllProperties to show both internal and custom properties. | false | boolean |
| **showRouteGroup** (formatting) | Show the group of the route, if the route has one. | false | boolean |
| **showRouteId** (formatting) | Show route ID. | false | boolean |
| **showStackTrace** (formatting) | Show the stack trace of the exception that showException, showCaughtException or showAll shows. It has no effect without one of them. | false | boolean |
| **showStreams** (formatting) | Whether to log a body that is a stream, such as a java.io.InputStream or a java.io.Reader, or a stream cache. If false, a placeholder is logged instead. Beware that logging reads the stream, so later steps may not be able to read the body; use stream caching to avoid this. | false | boolean |
| **showVariables** (formatting) | Show the variables of the exchange, if it has any. | false | boolean |
| **skipBodyLineSeparator** (formatting) | Whether to remove the line separators of the operating system from the body, so the body is logged on one line. If false, the body is logged as is. | true | boolean |
| **style** (formatting) | 

The layout of the parts of the log message. Default separates them with a comma, as Label: value. Tab separates them with a tab, as Label: value. Fixed puts each value after a tab and the label padded to 20 characters.

Enum values:

-   Default
    
-   Tab
    
-   Fixed
    





 | Default | OutputStyle |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.log.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **sourceLocationLoggerName** (producer) | Whether the log endpoints use the source location of the endpoint in the route, the file or class name and the line number, as the logger name instead of loggerName. The sourceLocationLoggerName option of an endpoint replaces this option. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **exchangeFormatter** (advanced) | **Autowired** A custom org.apache.camel.spi.ExchangeFormatter for all log endpoints of this component. When set, the formatting options of the endpoints are not used. A bean named logFormatter in the registry takes precedence, and the exchangeFormatter option of an endpoint replaces both. |  | ExchangeFormatter |

## Message Body

The message body at each side of the Log Data component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
 |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).