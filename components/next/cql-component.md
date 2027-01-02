# Cassandra CQL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and write the tables of an [Apache Cassandra](https://cassandra.apache.org) database with CQL, the query language of Cassandra.

-   **Category**: Database, Big Data
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/cassandraql.md), [Quarkus](../../camel-quarkus/next/reference/extensions/cassandraql.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run cassandra` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-cassandraql</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-cassandraql-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-cassandraql</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-cassandraql` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (36) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

The first route writes an order. The second one reads all orders every 10 seconds:

**Java**

```java
from("timer:order?repeatCount=1")
    .setBody(constant("{ \"id\": 1, \"customer\": \"anna\" }"))
    .unmarshal().json()
    .to("cql:localhost/camel?cql=INSERT INTO orders (id, customer) VALUES (:id, :customer)");

from("cql:localhost/camel?cql=SELECT * FROM orders&delay=10000")
    .split(body())
        .log("Order ${body.getInt('id')} of ${body.getString('customer')}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:order?repeatCount=1"/>
    <setBody>
      <constant>{ "id": 1, "customer": "anna" }</constant>
    </setBody>
    <unmarshal>
      <json/>
    </unmarshal>
    <to uri="cql:localhost/camel?cql=INSERT INTO orders (id, customer) VALUES (:id, :customer)"/>
  </route>
  <route>
    <from uri="cql:localhost/camel?cql=SELECT * FROM orders&amp;delay=10000"/>
    <split>
      <simple>${body}</simple>
      <log message="Order ${body.getInt('id')} of ${body.getString('customer')}"/>
    </split>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:order
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: '{ "id": 1, "customer": "anna" }'
        - unmarshal:
            json: {}
        - to:
            uri: cql:localhost/camel
            parameters:
              cql: "INSERT INTO orders (id, customer) VALUES (:id, :customer)"
- route:
    from:
      uri: cql:localhost/camel
      parameters:
        cql: SELECT * FROM orders
        delay: 10000
      steps:
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "Order ${body.getInt('id')} of ${body.getString('customer')}"
```

To try it, start Cassandra with the Camel CLI, which needs Docker or Podman, and make a keyspace and a table:

```bash
camel infra run cassandra --background
docker exec camel-cassandra cqlsh -e "
  CREATE KEYSPACE IF NOT EXISTS camel WITH replication =
    {'class': 'SimpleStrategy', 'replication_factor': 1};
  CREATE TABLE camel.orders (id int PRIMARY KEY, customer text)"
camel run orders.camel.yaml
```

This logs `Order 1 of anna` every 10 seconds.

## Connect and log in

The nodes are in the URI, and the login is on the endpoint. The component has no options for it. Keep the values in `application.properties`, and refer to them:

```properties
cassandra.username = orders
cassandra.password = {{env:CASSANDRA_PASSWORD}}
```

**Java**

```java
from("direct:save")
    .to("cql:cassandra1,cassandra2/shop?cql=insert into orders(id) values (?)"
        + "&username={{cassandra.username}}&password=RAW({{cassandra.password}})");
```

**XML**

```xml
<route>
    <from uri="direct:save"/>
    <to uri="cql:cassandra1,cassandra2/shop?cql=insert into orders(id) values (?)&amp;username={{cassandra.username}}&amp;password=RAW({{cassandra.password}})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:save
      steps:
        - to:
            uri: cql:cassandra1,cassandra2/shop
            parameters:
              cql: "insert into orders(id) values (?)"
              username: "{{cassandra.username}}"
              password: "{{cassandra.password}}"
```

With a wrong login, the route does not start. The error looks like a problem of the network: `AllNodesFailedException: Could not reach any contact point`. The reason is at the end of the same line, such as `AuthenticationException`.

**The datacenter**. Cassandra only works with a route that names the right datacenter. The default, `datacenter1`, is the name in a new installation of Cassandra. For another name, set the option `datacenter`. Otherwise the route does not start, and the error is `No node was available to execute the query`. The log has a warning with the right name.

**TLS and other settings** of the driver, such as timeouts, go into the file `application.conf` in the root of the class path:

```hocon
datastax-java-driver {
  basic.request.timeout = 5 seconds
  advanced.ssl-engine-factory {
    class = DefaultSslEngineFactory
    truststore-path = /etc/shop/truststore.jks
    truststore-password = ${TRUSTSTORE_PASSWORD}
  }
}
```

The driver takes `${TRUSTSTORE_PASSWORD}` from an environment variable. Its manual has [all settings](https://docs.datastax.com/en/developer/java-driver/latest/manual/core/configuration/reference/). When your application has a `CqlSession` bean already, use that one with `cql:bean:`.

## The Address

 
| Address | It uses |
| --- | --- |
| `cql:localhost/shop` | One node, with the port 9042, and the keyspace `shop` |
| `cql:node1,node2:9043/shop` | Several nodes to start with, all with the port 9043. The driver finds the other nodes of the cluster by itself |
| `cql:node1` | No keyspace. Then name it in the CQL, such as `SELECT * FROM shop.orders` |
| `cql:bean:shopSession` | A `CqlSession` from the [Registry](../../manual/registry.md), with the keyspace of this session |

Each address without `bean:` opens its own connections to Cassandra. With many different CQL statements, use one bean for all of them:

_Java-only: one session for all endpoints_

```java
@BindToRegistry("shopSession")
public CqlSession shopSession() {
    return CqlSession.builder()
        .addContactPoint(new InetSocketAddress("localhost", 9042))
        .withLocalDatacenter("datacenter1")
        .withKeyspace("shop")
        .build();
}
```

## Values from the Message

Write a marker in the CQL for each value. Camel gives the values to Cassandra apart from the CQL, so you need no quotes around them.

  
| The body | Markers | What happens |
| --- | --- | --- |
| A `Map`, such as JSON that is unmarshalled | `:id`, `:customer` | Each marker takes the value with its name. Capital letters make no difference. Other values of the `Map` are ignored, and a missing one fails the message |
| A `List` or `Object[]` | `?`, `?` | The values are taken in their order |
| Any other value | `?` | This is the one value |
| Nothing, or an empty list | None | The CQL runs without values |

-   **The type must fit the column**. The text `1` for an `int` column fails with `Codec not found for requested operation: [INT <-> java.lang.String]`. Convert it first, such as with `resultType` in the example below.
    
-   **A query without markers needs an empty body**. Otherwise it fails with `Too many variables (expected 0, got 1)`. Set the body to `${null}` before it.
    
-   **For a column of the type `map`**, put your `Map` into a `List`. Otherwise, its entries are taken for markers.
    

This route reads one order, with its number in the header `id`:

**Java**

```java
from("direct:find")
    .setBody(simple("${header.id}", Integer.class))
    .to("cql:localhost/camel?cql=SELECT * FROM orders WHERE id = ?"
        + "&resultSetConversionStrategy=ONE")
    .log("Order of ${body.getString('customer')}");
```

**XML**

```xml
<route>
  <from uri="direct:find"/>
  <setBody>
    <simple resultType="int">${header.id}</simple>
  </setBody>
  <to uri="cql:localhost/camel?cql=SELECT * FROM orders WHERE id = ?&amp;resultSetConversionStrategy=ONE"/>
  <log message="Order of ${body.getString('customer')}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:find
      steps:
        - setBody:
            expression:
              simple:
                expression: "${header.id}"
                resultType: int
        - to:
            uri: cql:localhost/camel
            parameters:
              cql: "SELECT * FROM orders WHERE id = ?"
              resultSetConversionStrategy: ONE
        - log:
            message: "Order of ${body.getString('customer')}"
```

The header `CamelCqlQuery` replaces the `cql` of the endpoint. It is a `String`, or a `SimpleStatement` of the driver, which has its own values. Never put a value from outside into the text of the CQL, use a marker.

## The Result

The new body depends on `resultSetConversionStrategy`:

 
| Option | The new body |
| --- | --- |
| `ALL`, the default | A `List` of all rows |
| `LIMIT_10` | A `List` of 10 rows at most |
| `ONE` | One `Row`, or `null` when there is none |
| `#rows` | What your own `ResultSetConversionStrategy` bean returns |

An `INSERT`, `UPDATE` or `DELETE` also replaces the body, with an empty `List`. To keep the body, call it with the [Wire Tap](eips/wireTap-eip.md), or save the body in a variable first.

Each row is a `Row` object of the driver. Read a column with its type, such as `${body.getString('customer')}`, or turn the rows into JSON.

## Rows as JSON

This step turns the rows into JSON, here `[{"id":1,"customer":"anna"}]`:

**Java**

```java
from("direct:all")
    .setBody(simple("${null}"))
    .to("cql:localhost/camel?cql=SELECT * FROM orders")
    .transformDataType("cassandraql:application-json")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:all"/>
  <setBody>
    <simple>${null}</simple>
  </setBody>
  <to uri="cql:localhost/camel?cql=SELECT * FROM orders"/>
  <transformDataType toType="cassandraql:application-json"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:all
      steps:
        - setBody:
            expression:
              simple:
                expression: "${null}"
        - to:
            uri: cql:localhost/camel
            parameters:
              cql: SELECT * FROM orders
        - transformDataType:
            toType: cassandraql:application-json
        - log:
            message: "${body}"
```

The `cassandraql:application-json` data type transformer converts Cassandra query results to JSON strings. It accepts:

-   A `Row` body — becomes a JSON object with one property per column, in the order of the selected columns. If two selected columns have the same name, the last one wins.
    
-   A `List` or `Iterable` body, such as the `List<Row>` returned by the `ALL` and `LIMIT_[0-9]+` strategies, or a `ResultSet` returned by a custom strategy — becomes a JSON array. An empty list becomes `[]`. A `ResultSet` can be read only once: the transformer reads it to the end, which fetches all its remaining pages.
    
-   A `null` body, for example from the `ONE` strategy when no row matches — stays `null`.
    
-   A `String` or `byte[]` body — passes through unchanged.
    
-   Any other body type passes through unchanged.
    

Column values are mapped as follows:

-   Text, numeric and boolean values — JSON strings, numbers and booleans. `NaN` and infinite floating point values become `null`.
    
-   User defined type values — JSON objects keyed by field name.
    
-   Tuples, lists, sets and vectors — JSON arrays. So are the arrays returned when the `extraTypeCodecs` option registers a `*_LIST_TO_ARRAY` codec.
    
-   Maps — JSON objects. JSON only allows text keys, so each key is first mapped like a value and then written as a string: a `map<int, text>` key `1` becomes `"1"`, and a `tuple<int, int>` key becomes `"[1,2]"`.
    
-   Blobs, including the `byte[]` returned with the `BLOB_TO_ARRAY` codec — Base64 strings.
    
-   Inet addresses — the IP address as a string.
    
-   `uuid`, `timeuuid`, `timestamp`, `date`, `time` and `duration` values — their string representation, for example `2026-01-02T03:04:05Z` for a timestamp.
    
-   A value of any other Java type, such as a POJO returned by a custom codec, fails the transformation with an `IllegalArgumentException`.
    

The transformer sets the `Content-Type` header to `application/json` when it converts a body. It does not set or remove the header when the body passes through.

## Large Results

`ALL` has all rows in memory. To read a big table row by row, return the `ResultSet` itself with a bean of yours, and split it with streaming:

_Java-only: a strategy bean, and a split of the rows_

```java
@BindToRegistry("rows")
public ResultSetConversionStrategy rows() {
    return resultSet -> resultSet;
}

@Override
public void configure() {
    from("timer:export?repeatCount=1")
        .to("cql:localhost/camel?cql=SELECT * FROM orders"
            + "&resultSetConversionStrategy=#rows")
        .split(body()).streaming()
            .to("direct:row");
}
```

The driver reads the next 5,000 rows when your route needs them. To change this number, set `datastax-java-driver.basic.request.page-size` in `application.conf`. A `ResultSet` can be read only once.

## Poll for Rows

With `from`, Camel runs the CQL every 500 milliseconds by default, and sends **all rows** as one message. Use `delay` for another time, in milliseconds. A poll without rows also sends a message, with an empty `List`.

Camel does not remember which rows it has read, and has no option to mark them. So the next poll gets the same rows. For rows that must be done only once, use an [Idempotent Consumer](eips/idempotentConsumer-eip.md) after the split, or delete the rows in your route. A table that is used as a queue gets slow in Cassandra, so use a message broker for that.

## More About Cassandra

 
| Page | What it is about |
| --- | --- |
| [Repositories](others/cql-repositories.md) | Cassandra as the memory of the Idempotent Consumer and the Aggregate EIP |
| [Choose a Store](eips/keyValueRepository.md) | `CassandraKeyValueRepository`, one store for several EIPs |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Cassandra CQL endpoint is configured using URI syntax:

```
cql:beanRef:hosts:port/keyspace
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **beanRef** (common) | The name of a com.datastax.oss.driver.api.core.CqlSession in the registry, written as bean:name in the URI. The endpoint uses the keyspace of this session, not the keyspace in the URI, and does not close the session. The session option replaces it. |  | String |
| **hosts** (common) | The host names or IP addresses of the Cassandra nodes that the driver contacts first, separated by commas. When neither the session option nor a bean is set, the endpoint creates a session from them and closes it when it stops. |  | String |
| **port** (common) | The port of the CQL native protocol, the same for all the nodes in the hosts. If not set, 9042 is used. |  | Integer |
| **keyspace** (common) | The keyspace of the session that the endpoint creates from the hosts, so that the CQL can name tables without their keyspace. It is not used with the session option or a bean. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterName** (common) | **Deprecated** Not used: the component does not pass this value to the driver. Deprecation note: The session builder of the Cassandra Java Driver 4.x has no cluster name setting. |  | String |
| **cql** (common) | The CQL statement that the consumer executes at each poll, and that the producer executes when the CamelCqlQuery header is not set. The producer binds the values of the ? or :name markers from the message body. |  | String |
| **datacenter** (common) | The name of the local datacenter, whose nodes the default load balancing policy of the driver sends the requests to. Used only for the session that the endpoint creates from the hosts. | datacenter1 | String |
| **prepareStatements** (common) | Whether to execute the CQL as a prepared statement. The cql option is prepared once when the consumer or producer starts, and a CQL from the CamelCqlQuery header is prepared for each message. If false, the CQL is sent as a simple statement each time. | true | boolean |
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
| **consistencyLevel** (advanced) | 

The consistency level of the prepared statements: the cql option and a CQL String in the CamelCqlQuery header, when prepareStatements is true. It is not used for a simple statement (prepareStatements=false) or a SimpleStatement in the header. If not set, the driver uses the consistency level of its configuration.

Enum values:

-   ANY
    
-   ONE
    
-   TWO
    
-   THREE
    
-   QUORUM
    
-   ALL
    
-   LOCAL\_ONE
    
-   LOCAL\_QUORUM
    
-   EACH\_QUORUM
    
-   SERIAL
    
-   LOCAL\_SERIAL
    





 |  | DefaultConsistencyLevel |
| **extraTypeCodecs** (advanced) | The extra codecs of the driver (from its ExtraTypeCodecs class) to register, separated by commas: BLOB\_TO\_ARRAY, BOOLEAN\_LIST\_TO\_ARRAY, BYTE\_LIST\_TO\_ARRAY, SHORT\_LIST\_TO\_ARRAY, INT\_LIST\_TO\_ARRAY, LONG\_LIST\_TO\_ARRAY, FLOAT\_LIST\_TO\_ARRAY, DOUBLE\_LIST\_TO\_ARRAY, TIMESTAMP\_UTC, TIMESTAMP\_MILLIS\_SYSTEM, TIMESTAMP\_MILLIS\_UTC, ZONED\_TIMESTAMP\_SYSTEM, ZONED\_TIMESTAMP\_UTC, ZONED\_TIMESTAMP\_PERSISTED, LOCAL\_TIMESTAMP\_SYSTEM or LOCAL\_TIMESTAMP\_UTC. An unknown name fails the start of the endpoint. Used only for the session that the endpoint creates from the hosts. |  | String |
| **loadBalancingPolicyClass** (advanced) | The class of the load balancing policy of the driver (its basic.load-balancing-policy.class setting). A class name without a package, such as DcInferringLoadBalancingPolicy, is one of the policies of the driver; if not set, the driver uses DefaultLoadBalancingPolicy. Used only for the session that the endpoint creates from the hosts. |  | String |
| **resultSetConversionStrategy** (advanced) | How the rows of the result become the message body: ALL for a List of all the com.datastax.oss.driver.api.core.cql.Row objects (the default), ONE for the first Row or null, LIMIT\_n, such as LIMIT\_10, for a List of at most n rows. The names are matched ignoring case. A custom org.apache.camel.component.cassandra.ResultSetConversionStrategy can be set instead. | ALL | ResultSetConversionStrategy |
| **session** (advanced) | To use a custom com.datastax.oss.driver.api.core.CqlSession. When set, the endpoint does not create a session from the hosts or look up a bean, and does not close this session. The options for creating a session, such as keyspace, datacenter, username and password, are not used. |  | CqlSession |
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
| **password** (security) | The password for plain text authentication with the Cassandra nodes. Used only together with the username option, and only for the session that the endpoint creates from the hosts. |  | String |
| **username** (security) | The user name for plain text authentication with the Cassandra nodes. Used only together with the password option, and only for the session that the endpoint creates from the hosts. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.cql.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Cassandra CQL component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelCqlQuery** (producer) Constant: [`CQL_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-cassandraql/latest/org/apache/camel/component/cassandra/CassandraConstants.html#CQL_QUERY) | The CQL statement that the producer executes instead of the cql option: a String, or a com.datastax.oss.driver.api.core.cql.SimpleStatement. An empty String uses the cql option. With prepareStatements, the statement is prepared for each message. |  | Object |
| **CamelCqlResumeAction** (consumer) Constant: [`CASSANDRA_RESUME_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-cassandraql/latest/org/apache/camel/component/cassandra/CassandraConstants.html#CASSANDRA_RESUME_ACTION) | Not a message header: the name of the org.apache.camel.resume.ResumeAction bean that the consumer looks up in the registry when it starts with a resume strategy whose adapter takes a resume action. |  | String |

## Message Body

The message body at each side of the Cassandra CQL component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `list` | One message per poll with the rows of the cql query: a List of the Row of the Cassandra driver, empty when there is none. ONE gives the first Row or null, LIMIT\_n a List of at most n rows.
-   With `resultSetConversionStrategy=ONE`: `pojo` or `null` (`com.datastax.oss.driver.api.core.cql.Row`)
    

Not known when `resultSetConversionStrategy` is set.

 |
| **Producer input** | `any` | The values of the ? placeholders of the CQL (the cql option or the CamelCqlQuery header): an array or a Collection of them, or one value for one placeholder. No body, an empty array or an empty Collection binds none; any other body is one value, so a body left from an earlier step fails a CQL without placeholders. |
| **Producer output** | `list` | The rows: a List of the Row of the Cassandra driver, empty for an insert, update or delete. ONE gives the first Row or null, LIMIT\_n a List of at most n rows.

-   With `resultSetConversionStrategy=ONE`: `pojo` or `null` (`com.datastax.oss.driver.api.core.cql.Row`)
    

Not known when `resultSetConversionStrategy` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).