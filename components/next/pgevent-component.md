# PostgreSQL Event

**Since Camel 2.15**

**Both producer and consumer are supported**

This is a component for Apache Camel that allows for Producing/Consuming PostgreSQL notifications with the LISTEN/NOTIFY commands. It needs PostgreSQL 9.0 or newer, as the producer calls `pg_notify`.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-pgevent</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

The pgevent component uses the following two styles of endpoint URI notation:

pgevent://host:port/database/channel\[?parameters\]
pgevent:///database/channel?datasource=#myDataSource\[&parameters\]

The port can be left out (`pgevent://host/database/channel`) and is then 5432. With only the database and the channel (`pgevent:database/channel`), the host is localhost and the port 5432. With the `datasource` option, the connection comes from the data source, and the host and port are not used.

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

The PostgreSQL Event component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The PostgreSQL Event endpoint is configured using URI syntax:

pgevent:host:port/database/channel

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | The host name or IP address of the PostgreSQL server. Not used when datasource is set. | localhost | String |
| **port** (common) | The TCP port of the PostgreSQL server. Not used when datasource is set. | 5432 | Integer |
| **database** (common) | **Required** The name of the database to connect to. Not used when datasource is set. |  | String |
| **channel** (common) | **Required** The name of the channel that the consumer listens on (LISTEN) and that the producer sends the notifications to (pg\_notify). The name is case-sensitive: the consumer and the producer both use it as it is given (a NOTIFY with an unquoted name from another client is folded to lower case by PostgreSQL). The consumer accepts only letters, digits and underscores, not starting with a digit. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **reconnectDelay** (consumer (advanced)) | The interval in milliseconds between the attempts of the consumer to connect again after the driver reports that the connection to the database is lost. The first attempt is made after one second, and the attempts go on until one succeeds or the consumer stops. Notifications sent while the consumer is not connected are lost. A failure to connect when the consumer starts is not retried. | 5000 | int |
| **workerPool** (consumer (advanced)) | A custom thread pool to process the received notifications, instead of the pool that the consumer creates. Camel does not shut it down when the consumer stops. |  | ExecutorService |
| **workerPoolCoreSize** (consumer (advanced)) | The number of core threads of the worker pool that the consumer creates to process the received notifications. Not used when workerPool is set. | 1 | int |
| **workerPoolMaxSize** (consumer (advanced)) | The maximum number of threads of the worker pool that the consumer creates. Threads above the core size are only added when the task queue of the pool (1000 tasks with the default thread pool profile) is full. Not used when workerPool is set. | 10 | int |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **datasource** (advanced) | The DataSource to get the database connection from, instead of connecting to host, port and database with user and pass. It must hand out connections of the pgjdbc-ng driver (com.impossibl.postgres.api.jdbc.PGConnection, or a wrapper of one); connections of the PostgreSQL JDBC driver (org.postgresql) are not supported. The consumer and the producer each keep one connection while they run. |  | DataSource |
| **pass** (security) | The password of the user. Not used when datasource is set. |  | String |
| **user** (security) | The user name to log in to PostgreSQL with. Not used when datasource is set. | postgres | String |

## Message Headers

The PostgreSQL Event component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **channel** (consumer) Constant: [`HEADER_CHANNEL`](https://javadoc.io/doc/org.apache.camel/camel-pgevent/latest/org/apache/camel/component/pgevent/PgEventConstants.html#HEADER_CHANNEL) | The name of the channel that the notification was received on, as PostgreSQL reports it. |  | String |

## Message Body

The message body at each side of the PostgreSQL Event component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`) | The payload of the notification as a String, empty when it was sent without one; the channel is in the channel header. |
| **Producer input** | `any` | The payload of the notification, converted to a String: text, or bytes, a stream or a file of it; a Map or a POJO is sent as its toString(), so marshal it first. PostgreSQL takes a payload of less than 8000 bytes, and no body sends an empty payload. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Listening and notifying

The consumer listens on a channel (`LISTEN`), and the message body is the payload of each notification. The producer sends the message body as the payload of a notification on the channel (`NOTIFY`):

```yaml
- route:
    from:
      uri: pgevent://localhost:5432/mydb/orders
      parameters:
        user: postgres
        pass: "{{pg.password}}"
      steps:
        - log:
            message: "Notification on channel orders: ${body}"
- route:
    from:
      uri: timer:notify
      parameters:
        period: 5000
      steps:
        - setBody:
            expression:
              simple:
                expression: "new order at ${date:now:HH:mm:ss}"
        - to:
            uri: pgevent://localhost:5432/mydb/orders
            parameters:
              user: postgres
              pass: "{{pg.password}}"
```

### Common problems

#### Unable to connect to PostgreSQL database using DataSource

Using the driver provided by PostgreSQL itself (`jdbc:postgresql:/…​`) when using a DataSource to connect to a PostgreSQL database does not work.

Please use the pgjdbc-ng driver (`jdbc:pgsql:/…​`) instead.