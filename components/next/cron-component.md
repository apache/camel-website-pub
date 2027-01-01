# Cron

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Starts a route at the times of a cron expression, such as every weekday at 9. This component only has the common part. Another component does the work, and most of the time this is [Quartz](quartz-component.md).

> **Tip**
> Not sure which one is right? See [Which one should I use](../../manual/choosing.md#_something_that_runs_again_and_again) for timers. When you use Quartz anyway, its own component has more options, such as a time zone.

-   **Category**: Scheduling
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/cron.md), [Quarkus](../../camel-quarkus/next/reference/extensions/cron.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-cron</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-cron-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-cron</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-cron` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (3) | [Message Body](#_generated_body)

## Example

This route sends a report from Monday to Friday at 9:

**Java**

```java
from("cron:report?schedule=0+0+9+?+*+MON-FRI")
    .to("bean:report?method=send");
```

**XML**

```xml
<route>
  <from uri="cron:report?schedule=0+0+9+?+*+MON-FRI"/>
  <to uri="bean:report?method=send"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: cron:report
      parameters:
        schedule: "0 0 9 ? * MON-FRI"
      steps:
        - to:
            uri: bean:report
            parameters:
              method: send
```

In the URI, you can write a plus sign for each space, as here.

You need a second JAR, which has the clock:

  
| JAR | When | Limits |
| --- | --- | --- |
| `camel-quartz` | Add it, unless you use Spring Boot. The Camel CLI adds it for you | The numbers of the days are different, see [Cron Expressions](#_cron_expressions) |
| `camel-spring` | Spring Boot has it already, so `camel-cron-starter` is all you need | No year |
> **Note**
> Do not add `camel-quartz` to a Spring Boot application for this component. With both JARs, you have to [choose one](#_choose_the_service). When you want Quartz, use its [own component](quartz-component.md).

Times are in the time zone of the JVM. This is mostly UTC in a container.

## Cron Expressions

 
| Schedule | When |
| --- | --- |
| `` `*/5 * * * *` `` | Every 5 minutes |
| `` `0 9 * * MON-FRI` `` | Monday to Friday at 9 |
| `` `0/10 * * * * ?` `` | Every 10 seconds |
| `` `0 0 2 1 * ?` `` | On the first day of each month at 2 |
| `` `0 0 9 ? * MON-FRI 2030` `` | Monday to Friday at 9, in 2030 only (with Quartz) |

An expression has 5 to 7 parts:

 
| Parts | Order |
| --- | --- |
| 5 (Unix) | minutes, hours, day of month, month, day of week |
| 6 | **seconds**, minutes, hours, day of month, month, day of week |
| 7 | **seconds**, minutes, hours, day of month, month, day of week, **year** |

-   **Write the days as names**, such as `MON-FRI`. In Unix, `1` is Monday. In Quartz, `1` is Sunday.
    
-   **Give only one of the two days**, the day of the month or the day of the week. With Quartz, write `?` for the other one. In the form with 5 parts, `*` works too, when you use names. With `1-5`, the route does not start with Quartz: `Support for specifying both a day-of-week AND a day-of-month parameter is not implemented`.
    
-   With Spring, `*/n` does not work for the day of the week in the form with 5 parts.
    

## Choose the Service

With both JARs, Camel uses the first one on the classpath, and logs a warning. This can be another one in your IDE than in production, and they do not read all schedules the same way: `5` as the day of the week is Friday with Spring, and Thursday with Quartz. Set `cronService` to `quartz` or `spring` to choose:

```properties
camel.component.cron.cron-service=quartz
```

You can also write `camel.component.cron.cronService`. The value can also be the name of your own `CamelCronService` bean. With a name that does not exist, the component does not start.

## Several Instances

Each instance of your application has its own clock, so with three pods, you send three reports. Use the [Master](master-component.md) component with a [cluster service](../../manual/clustering.md), such as `master:report:cron:report?schedule=...`, or run your application as a Kubernetes `CronJob`. Camel K makes a `CronJob` for you, if it can.

## URI Format

```
cron:name?schedule=expression[&options]
```

The name must be different for each route.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Cron endpoint is configured using URI syntax:

```
cron:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (consumer) | **Required** The name of the trigger, which the cron implementation uses to identify its job. With camel-quartz it is the name of the Quartz trigger, which must be unique, and a value of the form group/name also sets the trigger group. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **schedule** (consumer) | **Required** The cron expression of when to trigger, with five to seven parts separated by spaces: seconds (optional), minutes, hours, day of month, month, day of week, and year (optional). A five-part expression has no seconds and follows the Unix cron syntax. camel-spring does not support the year. A + in the value is read as a space. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.cron.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **cronService** (advanced) | The CamelCronService to use. When set, it is the name of a CamelCronService bean in the registry, or the id of a classpath cron service (quartz for camel-quartz, spring for camel-spring). The component fails to start when neither matches. When not set, the only CamelCronService in the registry is used, or else the one from a classpath module. |  | String |

## Message Body

The message body at each side of the Cron component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | No body: the message only starts the route. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).