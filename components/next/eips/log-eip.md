# Logger

How can I log the processing of a [Message](message.md)?

Camel provides many ways to log the fact that you are processing a message. Here are just a few examples:

-   You can use the [Log](../log-component.md) component which logs the Message content.
    
-   You can use the [Tracer](../../../manual/tracer.md) that traces logs message flow.
    
-   You can also use a [Processor](../../../manual/processor.md) or [Bean](../../../manual/bean-binding.md) and log from Java code.
    
-   You can use this log EIP.
    

## Options

The Logger eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **message** | **Required** The log message to output. Supports simple language expressions. |  | String |
| **loggingLevel** | 
Sets the logging level to use for the log message. Available levels: TRACE, DEBUG, INFO, WARN, ERROR, OFF.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | INFO | LoggingLevel |
| **logName** | The logger name to use. By default the route id is used. |  | String |
| **marker** | An optional SLF4J marker to use with the log statement. |  | String |
| **logger** | Reference to a custom SLF4J logger instance to use. |  | Logger |
| **logLanguage** | The language to use for evaluating the log message, such as simple or groovy. |  | String |

## Message Body

The message body at each side of the Logger EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Logs the message: the body stays as it was, also when the message logs it. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Logger eip has no exchange properties.

## Difference between Log EIP and Log component

This log EIP is much lighter and meant for logging human logs such as `Starting to do …​` etc. It can only log a message based on the [Simple](../languages/simple-language.md) language.

The [log](../log-component.md) component is meant for logging the message content (body, headers, etc). There are many options on the log component to configure what content to log.

The log component provides fine-grained control over which parts of the exchange are logged or not. However, it’s possible to quickly log a formatted exchange using the Log EIP:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:foo")
  .log("${logExchange}")
  .to("mock:foo");
```

```xml
<route id="foo">
    <from uri="direct:foo"/>
    <log message="${logExchange}"/>
    <to uri="mock:foo"/>
</route>
```

```yaml
- route:
    id: foo
    from:
      uri: direct:foo
      steps:
        - log:
            message: "${logExchange}"
        - to:
            uri: mock:foo
```

## Example

You can use the log EIP which allows you to use [Simple](../languages/simple-language.md) language to construct a dynamic message which gets logged.

For example, you can do

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .log("Processing ${id}")
    .to("bean:foo");
```

```xml
<route>
  <from uri="direct:start"/>
  <log message="Processing ${id}"/>
  <to uri="bean:foo"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Processing ${id}"
        - to:
            uri: bean:foo
```

This will be evaluated using the [Simple](../languages/simple-language.md) to construct the `String` containing the message to be logged.

### Logging message body with streaming

If the message body is stream based, then logging the message body may cause the message body to be empty afterward. For streamed messages, you can use [Stream caching](../../../manual/stream-caching.md) to allow logging the message body and be able to read the message body afterward again.

-   Java
    
-   XML
    
-   YAML
    

In Java DSL the Log EIP has overloaded methods to set the logging level and/or name as well.

```java
from("direct:start")
    .log(LoggingLevel.DEBUG, "Processing ${id}")
    .to("bean:foo");
```

```xml
<route>
    <from uri="direct:start"/>
    <log message="Processing ${id}" loggingLevel="DEBUG"/>
    <to uri="bean:foo"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Processing ${id}"
            loggingLevel: DEBUG
        - to:
            uri: bean:foo
```

And to set a logger name:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .log(LoggingLevel.DEBUG, "com.mycompany.MyCoolRoute", "Processing ${id}")
    .to("bean:foo");
```

```xml
<route>
    <from uri="direct:start"/>
    <log logName="com.mycompany.MyCoolRoute" message="Processing ${id}" loggingLevel="DEBUG"/>
    <to uri="bean:foo"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            logName: com.mycompany.MyCoolRoute
            message: "Processing ${id}"
            loggingLevel: DEBUG
        - to:
            uri: bean:foo
```

In Java DSL the logger instance may be used as well:

_Java-only: using a logger instance directly in Java DSL_

```java
from("direct:start")
    .log(LoggingLevel.DEBUG, org.slf4j.LoggerFactory.getLogger("com.mycompany.mylogger"), "Processing ${id}")
    .to("bean:foo");
```

The Log EIP can also be used to log the file name being processed if you consume files.

-   Java
    
-   XML
    
-   YAML
    

```java
from("file://target/files")
    .log("Processing file ${file:name}")
    .to("bean:foo");
```

```xml
<route>
    <from uri="file://target/files"/>
    <log message="Processing file ${file:name}"/>
    <to uri="bean:foo"/>
</route>
```

```yaml
- route:
    from:
      uri: file://target/files
      steps:
        - log:
            message: "Processing file ${file:name}"
        - to:
            uri: bean:foo
```

## Using custom logger

It is possible to reference an existing logger instance. For example:

-   Java
    
-   XML
    
-   YAML
    

```java
Logger myLogger = org.slf4j.LoggerFactory.getLogger("com.mycompany.mylogger");

from("direct:moo")
    .log(LoggingLevel.INFO, myLogger, "Me Got ${body}")
    .to("bean:foo");
```

```xml
<bean name="myLogger" type="org.slf4j.LoggerFactory" factoryMethod="getLogger">
    <constructors>
        <constructor index="0" value="com.mycompany.mylogger"/>
    </constructors>
</bean>

<route>
    <from uri="direct:moo"/>
    <log message="Me Got ${body}" logger="myLogger"/>
    <to uri="bean:foo"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:moo
      steps:
        - log:
            logger: myLogger
            message: "Me Got ${body}"
        - to:
            uri: bean:foo
- beans:
    - name: myLogger
      type: org.slf4j.LoggerFactory
      factoryMethod: getLogger
      constructors:
        0: com.mycompany.mylogger
```

### Configuring logging name

The log message will be logged at `INFO` level using the route id as the logger name (or source name:line if source location is enabled, see TIP below). So for example, if you have not assigned an id to the route, then Camel will use `route1`, `route2` as the logger name.

As the logger name is the route id, it is not under `org.apache.camel`: a log level that you set for `org.apache.camel` does not apply to it. Without a level for the route id, the level of the root logger decides, so a root level of `WARN` or `ERROR` hides the messages of the Log EIP. Set a `logName` (or the global log name, see below) under a name that your logging configuration enables.

To use `fooRoute` as the route id, you can do:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start").routeId("fooRoute")
    .log("Processing ${id}")
    .to("bean:foo");
```

```xml
<route id="fooRoute">
  <from uri="direct:start"/>
  <log message="Processing ${id}"/>
  <to uri="bean:foo"/>
</route>
```

```yaml
- route:
    id: fooRoute
    from:
      uri: direct:start
      steps:
        - log:
            message: "Processing ${id}"
        - to:
            uri: bean:foo
```

> **Tip**
> If you enable `sourceLocationEnabled=true` on `CamelContext` then Camel will use source _sourceFileName:lineNumber_ as logger name, instead of the route id. This is for example what `camel-jbang` do, to make it easy to see where in the source code the log is located.

#### Using custom logger from the Registry

If the Log EIP has not been configured with a specific logger to use, then Camel will look up in the [Registry](../../../manual/registry.md) if there is a single instance of `org.slf4j.Logger`.

If such an instance exists, then this logger is used if not the behavior defaults to creating a new instance of logger.

### Configuring logging name globally

You can configure a global log name that is used instead of the route id, by setting the global option on the `CamelContext`.

In Java, you can do:

-   Java
    
-   Spring XML
    
-   Application Properties
    

```java
camelContext.getGlobalOptions().put(Exchange.LOG_EIP_NAME, "com.foo.myapp");
```

```xml
<camelContext>
  <globalOptions>
    <globalOption key="CamelLogEipName" value="com.foo.myapp"/>
  </globalOptions>
</camelContext>
```

It is often easier to configure this in the `application.properties` file:

```properties
camel.main.globalOptions[CamelLogEipName] = com.foo.myapp
```

## Masking sensitive information like password

You can enable security masking for logging by setting `logMask` flag to `true`. Note that this option also affects the [Log](../log-component.md) component.

-   Java
    
-   Spring XML
    
-   Application Properties
    

To enable mask in Java DSL at CamelContext level:

```java
camelContext.setLogMask(true);
```

And in XML you set the option on `<camelContext>`:

```xml
<camelContext logMask="true">

</camelContext>
```

It is often easier to configure this in the `application.properties` file:

```properties
camel.main.logMask = true
```

You can also turn it on|off at route level. To enable mask in at route level:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start").logMask()
    .log("Processing ${id}")
    .to("bean:foo");
```

```xml
<route logMask="true">
    <from uri="direct:start"/>
    <log message="Processing ${id}"/>
    <to uri="bean:foo"/>
</route>
```

```yaml
- route:
    logMask: true
    from:
      uri: direct:start
      steps:
        - log:
            message: "Processing ${id}"
        - to:
            uri: bean:foo
```

### Using custom masking formatter

`org.apache.camel.support.processor.DefaultMaskingFormatter` is used for the masking by default. If you want to use a custom masking formatter, put it into registry with the name `CamelCustomLogMask`. Note that the masking formatter must implement `org.apache.camel.spi.MaskingFormatter`.

The know set of keywords to mask is gathered from all the different component options that are marked as secret. The list is generated into the source code in `org.apache.camel.util.SensitiveUtils`. At this time of writing, there are more than 65 different keywords.

In addition to name-based masking, `DefaultMaskingFormatter` also masks two value shapes that have no sensitive key name: URI userinfo passwords (`scheme://user:password@host`) and PEM private-key blocks (`-----BEGIN … PRIVATE KEY-----`). Certificates and public keys are left unchanged.

Custom keywords can be added as shown:

_Java-only: registering a custom masking formatter with additional keywords_

```java
DefaultMaskingFormatter formatter = new DefaultMaskingFormatter();
formatter.addKeyword("mySpecialKeyword");
formatter.addKeyword("verySecret");

camelContext.getRegistry().bind(MaskingFormatter.CUSTOM_LOG_MASK_REF, formatter);
```