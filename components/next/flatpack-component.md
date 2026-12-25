# Flatpack

**Since Camel 1.4**

**Both producer and consumer are supported**

The Flatpack component supports fixed width and delimited file parsing via the [FlatPack library](http://flatpack.sourceforge.net).  
**Notice:** This component only supports consuming from flatpack files to Object model. You can not (yet) write from Object model to flatpack format.

## URI format

flatpack:\[delim|fixed\]:flatPackConfig.pzmap.xml\[?options\]

Or for a delimited file handler with no configuration file just use

flatpack:someName\[?options\]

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

The Flatpack component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Flatpack endpoint is configured using URI syntax:

flatpack:type:resourceUri

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **type** (common) | 
The FlatPack parser to use: fixed for fixed-length records, where the PZMAP mapping file gives the length of each column, or delim for delimited records, such as CSV. It is the first part of the path, such as flatpack:fixed:people.pzmap.xml. A path that starts with neither fixed: nor delim:, such as flatpack:foo, is a delimited endpoint without a mapping file, where foo is only a name.

Enum values:

-   fixed
    
-   delim
    





 | delim | FlatpackType |
| **resourceUri** (common) | **Required** The PZMAP mapping file (FlatPack XML) that defines the records and columns, read again for every message. It is loaded as a Camel resource: from the classpath by default, or with a prefix such as file: or http:. Required for fixed. For delim it can be left out, and the first line of the data then gives the column names. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowShortLines** (common) | Whether a line that is shorter than the mapping defines is padded instead of being a parse error: a fixed-length line is padded with spaces to the record length, and a delimited line gets empty values for the missing columns. On a parse error the producer fails with a FlatpackException before it sends any row. Enabling it also sets ignoreParseWarnings of the FlatPack parser, so a delimited line with an odd number of text qualifiers is then left out without failing. | false | boolean |
| **delimiter** (common) | The character between the columns of a delimited record, such as a comma or a semicolon. Not used for fixed. | , | char |
| **ignoreExtraColumns** (common) | Whether a line that is longer than the mapping defines is truncated instead of being a parse error: a fixed-length line is cut to the record length, and the extra columns of a delimited line are dropped. On a parse error the producer fails with a FlatpackException before it sends any row. Enabling it also sets ignoreParseWarnings of the FlatPack parser, so a delimited line with an odd number of text qualifiers is then left out without failing. | false | boolean |
| **ignoreFirstRecord** (common) | Whether to skip the first line of delimited data, such as a line of column names, when a PZMAP mapping file defines the columns. Without a mapping file the first line always gives the column names, and this option is not used. Not used for fixed. | true | boolean |
| **splitRows** (common) | Whether to send each parsed row to the consumer as a separate message, with a DataSet of that one row in the body (it converts to a Map) and the index of the row, starting at 0, in the CamelFlatpackCounter header. If false, the consumer gets one message with the whole DataSet (it converts to a List of Maps), and the header holds the number of rows. Header and trailer records are rows too. | true | boolean |
| **textQualifier** (common) | The text qualifier: the character around a delimited value that contains the delimiter, a line break or the qualifier itself (written twice). The default is the double quote. Not used for fixed. |  | char |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |

## Message Headers

The Flatpack component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFlatpackCounter** (producer) Constant: [`FLATPACK_COUNTER`](https://javadoc.io/doc/org.apache.camel/camel-flatpack/latest/org/apache/camel/component/flatpack/FlatpackConstants.html#FLATPACK_COUNTER) | The index of the row, starting at 0, in each message the consumer receives with splitRows=true. With splitRows=false, the number of rows in the DataSet. |  | int |

## Message Body

The message body at each side of the Flatpack component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`net.sf.flatpack.DataSet`) | The Flatpack DataSet the producer parsed. With splitRows, one message per row, with a DataSet of that one row that converts to a Map. With splitRows=false, the whole DataSet: convert it to a List of Maps. |
| **Producer input** | `text`, `bytes`, `stream` or `file`, as text | The fixed-width or delimited data to parse, such as a file from the file consumer, a java.io.File or a java.nio.file.Path; a Map or a List fails. The rows go to the consumer of the same endpoint, and an exception there fails the producer. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

-   `flatpack:fixed:foo.pzmap.xml` creates a fixed-width endpoint using the `foo.pzmap.xml` file configuration.
    
-   `flatpack:delim:bar.pzmap.xml` creates a delimited endpoint using the `bar.pzmap.xml` file configuration.
    
-   `flatpack:foo` creates a delimited endpoint called `foo` with no file configuration.
    

### Message Body

The component delivers the data in the IN message as a Flatpack `net.sf.flatpack.DataSet` object that has converters for `java.util.Map` or `java.util.List`.  
Usually you want the `Map` if you process one row at a time (`splitRows=true`). Use `List` for the entire content (`splitRows=false`), where each element in the list is a `Map`.  
Each `Map` contains the key for the column name and its corresponding value.

For example, to get the firstname from the sample below:

_Java-only: accessing row data from the exchange body_

```java
  Map row = exchange.getIn().getBody(Map.class);
  String firstName = row.get("FIRSTNAME");
```

With `splitRows=true`, every message has its own read-only `DataSet` with only its row (`org.apache.camel.component.flatpack.DataSetRow`), so the body can go to an asynchronous step (such as `seda` or `wireTap`) before it is converted. Converting it to a `List` gives a `List` with that one row.

With `splitRows=false`, the body is the whole `DataSet` and is not on a row: convert it to a `List`, as converting it to a `Map` fails.

The producer accepts the same bodies as the file consumer sends, and a `java.io.File` or `java.nio.file.Path` too. When the route that consumes the rows fails on a row, the exception fails the producer, and the next rows are not sent.

### Header and Trailer records

The header and trailer notions in Flatpack are supported. However, you **must** use fixed record IDs:

-   `header` for the header record (must be lowercase)
    
-   `trailer` for the trailer record (must be lowercase)
    

The example below illustrates this fact that we have a header and a trailer. You can omit one or both of them if not needed.

```xml
    <RECORD id="header" startPosition="1" endPosition="3" indicator="HBT">
        <COLUMN name="INDICATOR" length="3"/>
        <COLUMN name="DATE" length="8"/>
    </RECORD>

    <COLUMN name="FIRSTNAME" length="35" />
    <COLUMN name="LASTNAME" length="35" />
    <COLUMN name="ADDRESS" length="100" />
    <COLUMN name="CITY" length="100" />
    <COLUMN name="STATE" length="2" />
    <COLUMN name="ZIP" length="5" />

    <RECORD id="trailer" startPosition="1" endPosition="3" indicator="FBT">
        <COLUMN name="INDICATOR" length="3"/>
        <COLUMN name="STATUS" length="7"/>
    </RECORD>
```

### Using as an Endpoint

A common use case is sending a file to this endpoint for further processing in a separate route. For example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file://someDirectory")
    .to("flatpack:foo");

from("flatpack:foo")
    ...
```

```xml
<route>
    <from uri="file://someDirectory"/>
    <to uri="flatpack:foo"/>
</route>

<route>
    <from uri="flatpack:foo"/>
    ...
</route>
```

```yaml
- route:
    from:
      uri: file://someDirectory
      steps:
        - to:
            uri: flatpack:foo

- route:
    from:
      uri: flatpack:foo
      steps:
        - log:
            message: "${body}"
```

You can also convert the payload of each message created to a `Map` for easy Bean Integration

### Flatpack DataFormat

The [Flatpack](#) component ships with the Flatpack data format that can be used to format between fixed width or delimited text messages to a `List` of rows as `Map`.

-   marshal = from `List<Map<String, Object>>` to `OutputStream` (can be converted to `String`)
    
-   unmarshal = from `java.io.InputStream` (such as a `File` or `String`) to a `java.util.List` as an `org.apache.camel.component.flatpack.DataSetList` instance.  
    The result of the operation will contain all the data. If you need to process each row one by one you can split the exchange, using Splitter.
    

**Notice:** The Flatpack library does currently not support header and trailers for the marshal operation.

#### Options

The data format has the following options:

  
| Option | Default | Description |
| --- | --- | --- |
| `definition` | `null` | The flatpack pzmap configuration file. Can be omitted in simpler situations, but its preferred to use the pzmap. |
| `fixed` | `false` | Delimited or fixed. |
| `ignoreFirstRecord` | `true` | Whether the first line is ignored for delimited files (for the column headers). |
| `textQualifier` | `"` | If the text is qualified with a char such as `"`. |
| `delimiter` | `,` | The delimiter char (could be `;` `,` or similar) |
| `parserFactory` | `null` | Uses the default Flatpack parser factory. |
| `allowShortLines` | `false` | Whether unmarshal pads a line that is shorter than the definition defines, instead of leaving it out. |
| `ignoreExtraColumns` | `false` | Whether unmarshal truncates a line that is longer than the definition defines, instead of leaving it out. |

### Using the data format

To use the data format, instantiate an instance and invoke the marshal or unmarshal operation in the route builder:

_Java-only: programmatic FlatpackDataFormat configuration and unmarshal_

```java
  FlatpackDataFormat fp = new FlatpackDataFormat();
  fp.setDefinition("INVENTORY-Delimited.pzmap.xml");
  ...
  from("file:order/in").unmarshal(fp).to("seda:queue:neworder");
```

The sample above will read files from the `order/in` folder and unmarshal the input using the Flatpack configuration file `INVENTORY-Delimited.pzmap.xml` that configures the structure of the files. The result is a `DataSetList` object we store on the SEDA queue.

_Java-only: programmatic FlatpackDataFormat configuration and marshal_

```java
FlatpackDataFormat df = new FlatpackDataFormat();
df.setDefinition("PEOPLE-FixedLength.pzmap.xml");
df.setFixed(true);
df.setIgnoreFirstRecord(false);

from("seda:people").marshal(df).convertBodyTo(String.class).to("jms:queue:people");
```

In the code above we marshal the data from an Object representation as a `List` of rows as `Maps`. The rows as `Map` contains the column name as the key, and the corresponding value. This structure can be created in Java code from e.g., a processor. We marshal the data according to the Flatpack format and convert the result as a `String` object and store it on a JMS queue.

### JSON data type transformer

The `flatpack:application-json` data type transformer converts Flatpack `DataSet` payloads to JSON strings using Camel’s built-in JSON serializer.

With `splitRows=true` (the default), each message carries a single-row `DataSet` (`DataSetRow`) that the transformer converts to a JSON object. With `splitRows=false`, the whole `DataSet` (or `DataSetList`) is converted to a JSON array of objects. A `List` of maps or a `Map` that was already converted by a type converter is also serialized. A `String` or `byte[]` body passes through unchanged.

When the transformer converts a body, it sets the `Content-Type` header to `application/json`.

-   YAML
    

```yaml
- route:
    from:
      uri: flatpack:delim:INVENTORY-Delimited.pzmap.xml?splitRows=false
      steps:
        - transformDataType:
            toType: flatpack:application-json
        - log:
            message: "JSON result: ${body}"
```

### Dependencies

To use Flatpack in your camel routes, you need to add a dependency on **camel-flatpack** which implements this data format.

If you use maven, you could add the following to your `pom.xml`, substituting the version number for the latest release.

```xml
<dependency>
  <groupId>org.apache.camel</groupId>
  <artifactId>camel-flatpack</artifactId>
  <version>x.x.x</version>
</dependency>
```