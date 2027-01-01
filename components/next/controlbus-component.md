# Control Bus

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The [Control Bus](http://www.eaipatterns.com/ControlBus.html) from the EIP patterns allows for the integration system to be monitored and managed from within the framework.

![A control bus connected to each of the three steps of a message flow, to monitor and manage them while the messages pass](_images/control_bus.png)

Use a Control Bus to manage an enterprise integration system. The Control Bus uses the same messaging mechanism used by the application data, but uses separate channels to transmit data that is relevant to the management of components involved in the message flow.

In Camel, you can manage and monitor the application:

-   using JMX.
    
-   by using a Java API from the `CamelContext`.
    
-   from the `org.apache.camel.api.management` package.
    
-   using the event notifier.
    
-   using the ControlBus component.
    

The ControlBus component provides easy management of Camel applications based on the [Control Bus](#) EIP pattern. For example, by sending a message to an endpoint, you can control the lifecycle of routes, or gather performance statistics.

```
controlbus:command[?options]
```

Where `command` can be any string to identify which type of command to use.

-   **Category**: Core, Monitoring
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.11
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/controlbus.md), [Quarkus](../../camel-quarkus/next/reference/extensions/controlbus.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-controlbus</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-controlbus-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-controlbus</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-controlbus` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (3) | [Message Body](#_generated_body)

## Commands

 
| Command | Description |
| --- | --- |
| `route` | To control routes using the `routeId` and `action` parameter. |
| `language` | Allows you to specify a [Language](language-component.md) to use for evaluating the message body. If there is any result from the evaluation, then the result is put in the message body. |

## Examples

### Using route command

The route command allows you to do common tasks on a given route very easily. For example, to start a route, you can send an empty message to this endpoint:

_Java-only: Java test API (ProducerTemplate)_

```java
template.sendBody("controlbus:route?routeId=foo&action=start", null);
```

In a route, the same command is a `to` step. This route starts the route `foo` five seconds after Camel has started:

```yaml
- route:
    from:
      uri: timer:startFoo
      parameters:
        repeatCount: 1
        delay: 5000
      steps:
        - to:
            uri: controlbus:route
            parameters:
              routeId: foo
              action: start
```

To get the status of the route, you can do:

_Java-only: Java test API (ProducerTemplate)_

```java
String status = template.requestBody("controlbus:route?routeId=foo&action=status", null, String.class);
```

In a route, the status is the message body after the call, such as `Started` or `Stopped`. This route checks every minute that the route `foo` runs, and starts it when it is stopped:

```yaml
- route:
    from:
      uri: timer:watchdog
      parameters:
        period: 60000
      steps:
        - to:
            uri: controlbus:route
            parameters:
              routeId: foo
              action: status
        - filter:
            expression:
              simple:
                expression: "${body} == 'Stopped'"
            steps:
              - log:
                  message: Route foo is stopped, starting it again
              - to:
                  uri: controlbus:route
                  parameters:
                    routeId: foo
                    action: start
```

The `current` route id refers to the route that routes the message, so a route can stop itself:

```yaml
- route:
    from:
      uri: kafka:orders
      steps:
        - to:
            uri: log:orders
        - to:
            uri: controlbus:route
            parameters:
              routeId: current
              action: stop
```

A graceful stop waits for the inflight messages of the route, including the one that asks for the stop. So a `stop`, `suspend`, `restart` or `fail` always runs asynchronously, even without `async=true`, when it targets the current route, a route that called it (such as with `direct`), or the route the message came from. The message continues, and the route stops once it is done. A copy of the message made by an EIP such as Split or Multicast does not know the routes that called the route of that EIP. From such a copy, a stop of one of those routes needs `async=true`, unless it is the route the message came from.

### Getting performance statistics

This requires JMX to be enabled (it is enabled by default) then you can get the performance statistics per route, or for the CamelContext. For example, to get the statistics for a route named foo, we can use:

_Java-only: Java test API (ProducerTemplate)_

```java
String xml = template.requestBody("controlbus:route?routeId=foo&action=stats", null, String.class);
```

The returned statistics is in XML format. It is the same data you can get from JMX with the `dumpRouteStatsAsXml` operation on the `ManagedRouteMBean`. In a route, the XML is the message body. This route writes the statistics of the route `foo` to a file every minute:

```yaml
- route:
    from:
      uri: timer:stats
      parameters:
        period: 60000
      steps:
        - to:
            uri: controlbus:route
            parameters:
              routeId: foo
              action: stats
        - to:
            uri: file:stats
            parameters:
              fileName: "foo-${date:now:yyyyMMddHHmm}.xml"
```

To get statistics for the entire `CamelContext` you just omit the routeId parameter as shown below:

_Java-only: Java test API (ProducerTemplate)_

```java
String xml = template.requestBody("controlbus:route?action=stats", null, String.class);
```

### Using Simple language

You can use the [Simple](languages/simple-language.md) language with the control bus.

The `language` command evaluates the message body as an expression, so it is off by default. To turn it on, list the languages it may use in the `allowedLanguages` option, separated by comma. Set it on the component to apply to every endpoint:

```properties
camel.component.controlbus.allowed-languages = simple
```

Or set it on the endpoint itself, which takes precedence over the list of the component:

```text
controlbus:language:simple?allowedLanguages=simple
```

A `controlbus:language` endpoint whose language is not listed fails when it is created, with an error that names the `allowedLanguages` option. The `route` command does not need this option.

> **Important**
> The body is evaluated as an expression with the full power of the language: only send it text that comes from the route, never the content of a message from an untrusted sender.

With `simple` allowed on the component, to stop a specific route, you can send a message to the `"controlbus:language:simple"` endpoint containing the following message:

_Java-only: Java test API (ProducerTemplate)_

```java
template.sendBody("controlbus:language:simple", "${camelContext.getRouteController().stopRoute('myRoute')}");
```

As this is a void operation, no result is returned. However, if you want the route status, you can use:

_Java-only: Java test API (ProducerTemplate)_

```java
String status = template.requestBody("controlbus:language:simple", "${camelContext.getRouteController().getRouteStatus('myRoute')}", String.class);
```

It’s easier to use the `route` command to control lifecycle of routes. The `language` command allows you to execute a language script that has stronger powers such as [Groovy](languages/groovy-language.md) or to some extend the [Simple](languages/simple-language.md) language.

For example, to shut down Apache Camel itself, you can do:

_Java-only: Java test API (ProducerTemplate)_

```java
template.sendBody("controlbus:language:simple?async=true", "${camelContext.stop()}");
```

We use `async=true` to stop Camel asynchronously as otherwise we would be trying to stop Camel while it was in-flight processing the message we sent to the control bus component.

> **Tip**
> You can also use other languages such as [Groovy](languages/groovy-language.md), etc., when they are listed in the `allowedLanguages` option.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Control Bus endpoint is configured using URI syntax:

```
controlbus:command:language
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **command** (producer) | 
**Required** The command: route runs the route action set in the action option on the route set in the routeId option, and language evaluates the message body as an expression in the language named after it, as in controlbus:language:simple.

Enum values:

-   route
    
-   language
    





 |  | String |
| **language** (producer) | 

The name of the language of the language command, such as simple. The message body is read as text and evaluated as an expression of this language on a copy of the exchange, and a result that is not null replaces the message body. The language must be listed in the allowedLanguages option, otherwise the endpoint fails when it is created.

Enum values:

-   bean
    
-   constant
    
-   datasonnet
    
-   exchangeProperty
    
-   file
    
-   groovy
    
-   header
    
-   hl7terser
    
-   java
    
-   jq
    
-   jsonpath
    
-   mvel
    
-   python
    
-   ref
    
-   simple
    
-   spel
    
-   tokenize
    
-   xpath
    
-   xquery
    
-   xtokenize
    





 |  | Language |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action of the route command: start starts the route, stop stops it gracefully, fail stops it and marks it as failed with the exception of the exchange, or the exception caught by an error handler or doCatch (a RejectedExecutionException when there is none), suspend suspends it (or stops it when its consumer cannot be suspended), resume resumes it, and restart stops it, waits for the restartDelay and starts it. These actions leave the message body unchanged. status sets the message body to the status of the route, such as Started, Stopped or Suspended (unchanged when the route does not exist), and stats sets it to the performance statistics of the route as XML, which needs JMX (camel-management): without JMX the body is a text that says so.

Enum values:

-   start
    
-   stop
    
-   fail
    
-   suspend
    
-   resume
    
-   restart
    
-   status
    
-   stats
    





 |  | String |
| **async** (producer) | Whether to run the task on a thread pool of the component, so the message continues without waiting for it. The result of the task (the status, the statistics or the result of the expression) is then lost and the message body is not changed. A stop, suspend, restart or fail of a route that routes the message (the current route, or a route that called it, such as with direct), or of the route the message came from, always runs asynchronously, as a graceful stop waits for the message to complete. | false | boolean |
| **loggingLevel** (producer) | 

The logging level of the log line that is written when a task is done, with its result, and of the error when a task fails. A failed task does not set an exception on the exchange: the error is only logged, so OFF hides it.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | INFO | LoggingLevel |
| **restartDelay** (producer) | The time in milliseconds that the restart action waits between stopping and starting the route. 0 or less means no wait. | 1000 | int |
| **routeId** (producer) | The id of the route that the route action applies to. The value current means the route that routes the message. Every action needs it, except stats, which gives the statistics of all the routes of the CamelContext when it is empty. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowedLanguages** (security) | The names of the languages the language command may use, separated by comma, such as simple. The language command evaluates the message body as an expression, so it is off until the language is in this list: a controlbus:language endpoint whose language is not listed fails when it is created. The route actions are not affected. When not set, the list of the component is used. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.controlbus.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **allowedLanguages** (security) | The names of the languages the language command may use, separated by comma, such as simple. The language command evaluates the message body as an expression, so it is off until the language is in this list: a controlbus:language endpoint whose language is not listed fails when it is created. The route actions are not affected. An endpoint can set its own list. |  | String |

## Message Body

The message body at each side of the Control Bus component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The route actions do not read the body. The language command evaluates the body as its expression, as text.

-   With `command=language`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `unchanged` | 

The status of the route for action=status, such as Started, and its statistics as XML for action=stats; the result of the expression for the language command. The other actions leave the body unchanged, as does async=true or a task that fails, which is only logged.

-   With `action=status`: `text` or `unchanged`
    
-   With `action=stats`: `text` or `unchanged`
    
-   With `command=language`: `unknown`
    
-   With `async=true`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).