# Cron

The Cron component is a generic interface component that allows triggering events at a specific time interval specified using the Unix cron syntax (e.g. `0/2 * * * * ?` to trigger an event every two seconds).

As an interface component, the Cron component does not contain a default implementation. Instead, it requires that the users plug the implementation of their choice.

The following standard Camel components support the Cron endpoints:

-   [Camel Quartz](../4.22.x/quartz-component.md)
    
-   [Camel Spring](../4.22.x/spring-summary.md)
    

The Cron component is also supported in **Camel K**, which can use the Kubernetes scheduler to trigger the routes when required by the cron expression. Camel K does not require additional libraries to be plugged when using cron expressions compatible with Kubernetes cron syntax.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_something_that_runs_again_and_again) for timers.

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

Additional libraries may be needed to plug a specific implementation.

## Usage

The component can be used to trigger events at specified times, as in the following example:

**Java**

```java
from("cron:tab?schedule=0/1+*+*+*+*+?")
.setBody().constant("event")
.log("${body}");
```

**XML**

```xml
<route>
    <from uri="cron:tab?schedule=0/1+*+*+*+*+?"/>
    <setBody>
      <constant>event</constant>
    </setBody>
    <to uri="log:info"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: cron:tab
      parameters:
        schedule: "0/1+*+*+*+*+?"
      steps:
        - setBody:
            expression:
              constant:
                expression: event
        - to:
            uri: log:info
```

The schedule expression `0/3+10+*+*+*+?` can be also written as `0/3 10 * * * ?` and triggers an event every three seconds only in the tenth minute of each hour.

Breaking down the parts in the schedule expression(in order):

-   Seconds (optional)
    
-   Minutes
    
-   Hours
    
-   Day of month
    
-   Month
    
-   Day of the week
    
-   Year (optional)
    

Schedule expressions can be made of five to seven parts. When expressions are composed of six parts, the first items is the _Seconds_ part (and year is considered missing).

A five-part expression can also use the Unix cron syntax, with `*` in both day fields (for example `*/5 * * * *`). The day of month and the day of week cannot both be given. With camel-quartz, give the day of week by name (such as `MON-FRI`): a number is used as in Quartz, where Sunday is 1 (0 in Unix), and needs `?` in the day of month. With camel-spring, the day of week cannot use `*/n`, and the year cannot be given: a seven-part expression fails the endpoint with camel-spring, and works with camel-quartz.

Other valid examples of schedule expressions are:

-   `0/2 * * * ?` (Five parts, an event every two minutes)
    
-   `0 0/2 * * * MON-FRI 2030` (Seven parts, an event every two minutes only in the year 2030)
    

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