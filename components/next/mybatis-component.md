# MyBatis

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and write the rows of a database with [MyBatis](https://mybatis.org/mybatis-3/). The SQL is in mapper files, and your route uses the name of a statement.

> **Tip**
> Use this component when your application has MyBatis mappers already. Otherwise, the [SQL](sql-component.md) component needs fewer files. See [Which one should I use](../../manual/choosing.md#_relational_databases).

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.7
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/mybatis.md), [Quarkus](../../camel-quarkus/next/reference/extensions/mybatis.md) (JVM and native)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-mybatis</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-mybatis-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mybatis</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-mybatis` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (32) | [Component Options](#_generated_component) (7) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

The first route writes an order. The second one looks for new orders, and marks each one as done:

**Java**

```java
from("timer:order?repeatCount=1")
    .setBody(constant("anna"))
    .to("mybatis:insertOrder?statementType=Insert");

from("mybatis:newOrders?onConsume=markDone")
    .log("Order ${body[id]} of ${body[customer]}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:order?repeatCount=1"/>
    <setBody>
      <constant>anna</constant>
    </setBody>
    <to uri="mybatis:insertOrder?statementType=Insert"/>
  </route>
  <route>
    <from uri="mybatis:newOrders?onConsume=markDone"/>
    <log message="Order ${body[id]} of ${body[customer]}"/>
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
                expression: anna
        - to:
            uri: mybatis:insertOrder
            parameters:
              statementType: Insert
- route:
    from:
      uri: mybatis:newOrders
      parameters:
        onConsume: markDone
      steps:
        - log:
            message: "Order ${body[id]} of ${body[customer]}"
```

The names `insertOrder`, `newOrders` and `markDone` are in the mapper file, `orders-mapper.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
    "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="orders">
  <insert id="insertOrder">
    INSERT INTO orders (customer) VALUES (#{customer})
  </insert>
  <select id="newOrders" resultType="map">
    SELECT * FROM orders WHERE status = 'NEW' ORDER BY id
  </select>
  <update id="markDone">
    UPDATE orders SET status = 'DONE' WHERE id = #{id}
  </update>
</mapper>
```

The file `SqlMapConfig.xml` has the connection to the database, and the list of the mapper files:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
    "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
  <environments default="main">
    <environment id="main">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="org.postgresql.Driver"/>
        <property name="url" value="jdbc:postgresql://localhost:5432/postgres"/>
        <property name="username" value="test"/>
        <property name="password" value="test"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper resource="orders-mapper.xml"/>
  </mappers>
</configuration>
```

To try it, start PostgreSQL with the Camel CLI, which needs Docker or Podman, and make the table:

```bash
camel infra run postgres --background
docker exec camel-postgres psql -U test postgres -c \
  "CREATE TABLE orders (id SERIAL PRIMARY KEY,
    customer VARCHAR(50), status VARCHAR(10) DEFAULT 'NEW')"
camel run orders.camel.yaml SqlMapConfig.xml orders-mapper.xml \
  --dep=org.postgresql:postgresql:42.7.8
```

This logs `Order 1 of anna`.

## The Database

 
| You have | What to do |
| --- | --- |
| The file `SqlMapConfig.xml` | Put it in the root of the class path, such as `src/main/resources`. For another name or place, set `camel.component.mybatis.configurationUri`, for example to `file:/etc/shop/mybatis.xml` |
| Spring Boot | Add `mybatis-spring-boot-starter` of MyBatis, next to `camel-mybatis-starter`. Camel then uses its `SqlSessionFactory`, and you need no `SqlMapConfig.xml` |
| A `DataSource` already | Make a bean of the type `SqlSessionFactory`. When there is only one, Camel finds it by itself |

On Spring Boot, these dependencies and properties are all you need:

```xml
<dependency>
  <groupId>org.apache.camel.springboot</groupId>
  <artifactId>camel-mybatis-starter</artifactId>
</dependency>
<dependency>
  <groupId>org.mybatis.spring.boot</groupId>
  <artifactId>mybatis-spring-boot-starter</artifactId>
  <version>4.1.0</version>
</dependency>
```

```properties
spring.datasource.url = jdbc:postgresql://localhost:5432/postgres
spring.datasource.username = test
spring.datasource.password = test
mybatis.mapper-locations = classpath:orders-mapper.xml
```

Without Spring, this makes the bean from a `DataSource` of the registry:

_Java-only: a SqlSessionFactory that uses your DataSource_

```java
public class MyBatisConfig {

    @BindToRegistry("sqlSessionFactory")
    public SqlSessionFactory sqlSessionFactory(DataSource dataSource) {
        Configuration config = new Configuration(
            new Environment("main", new JdbcTransactionFactory(), dataSource));
        config.addMapper(OrderMapper.class);
        return new SqlSessionFactoryBuilder().build(config);
    }
}
```

Here, `OrderMapper` is an interface with the SQL in annotations, as on the page of [MyBatis Bean](mybatis-bean-component.md).

## Statement Types

To run a statement in a step, you must set `statementType`. Without it, the route does not start.

  
| `statementType` | What it does | Afterwards |
| --- | --- | --- |
| `SelectOne` | Reads one row. It fails when there are more | The body is the row, or `null` when there is none |
| `SelectList` | Reads all rows | The body is a `List`, which can be empty |
| `Insert`, `Update`, `Delete` | Runs the statement. When the body is a `List` or an array, it runs once for each item | The body stays as it is. The header `CamelMyBatisResult` has the number of rows, for a `List` only those of the last item |
| `InsertList`, `UpdateList`, `DeleteList` | Runs the statement once, and gives it the whole `List` | The same. The header has the number of all rows |

**The parameter** of the statement is the body:

-   From a `Map`, such as JSON that is unmarshalled, or from an object of your class, `#{customer}` takes the value with this name.
    
-   From a single value, such as a text or a number, any name works.
    
-   The type must fit the column. PostgreSQL does not accept the text `1` for a number, so convert it first.
    
-   When the body is `null`, and an `Insert`, `Update` or `Delete` has a parameter, the message fails. So no row is changed by mistake.
    

With `inputHeader`, the parameter comes from a header. With `outputHeader`, the result goes into a header, and the body stays.

### Your Own Classes

To get objects in place of a `Map` for each row, set `resultType` in the mapper file to your class, such as `resultType="com.foo.Order"`. MyBatis sets the properties with the names of the columns.

## Many Rows at Once

There are two ways to write a `List` of rows fast.

**One big statement**. Use `InsertList`, `UpdateList` or `DeleteList`, and go through the list with `<foreach>` in the mapper file:

```xml
<insert id="insertOrders">
  INSERT INTO orders (customer) VALUES
  <foreach item="order" collection="list" separator=",">
    (#{order.customer})
  </foreach>
</insert>

<delete id="deleteOrders">
  DELETE FROM orders WHERE id IN
  <foreach item="id" collection="list" open="(" separator="," close=")">
    #{id}
  </foreach>
</delete>
```

**Java**

```java
from("direct:orders")
    .to("mybatis:insertOrders?statementType=InsertList");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <to uri="mybatis:insertOrders?statementType=InsertList"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: mybatis:insertOrders
            parameters:
              statementType: InsertList
```

The name `list` in `collection="list"` is fixed for a body that is a `List`. An empty list gives SQL that is not valid, so leave such a message out first. See [dynamic SQL](https://mybatis.org/mybatis-3/dynamic-sql.html) for more.

**Many small statements**. Keep the normal statement and `statementType=Insert`, and add `executorType=BATCH`. MyBatis then sends them together. In this mode, the number in `CamelMyBatisResult` has no meaning.

## Poll for Rows

With `from("mybatis:newOrders")`, Camel runs the select every 500 milliseconds, and sends each row through your route. Use `delay=60000` for every minute.

The same rows come again at the next poll, until something changes them. This is what `onConsume` is for. It runs an update after your route, with the row as its parameter. In the example above, `markDone` takes the `id` of the row. Separate several statements with commas.

 
| What happens | The row |
| --- | --- |
| Your route succeeds | `onConsume` runs, and the row does not come again |
| Your route fails | `onConsume` does not run. The row comes again at every poll. For a row that can never succeed, handle the error, such as with `onException` and `handled(true)`. Then `onConsume` runs |
| The application crashes after the route, or `onConsume` fails | The row comes again, and your route does its work twice. See [Transactions](#_participating_in_transactions) |
| Two instances of your application | Both can get the same row. Let only one of them poll, with the [Master](master-component.md) component |

-   `useIterator=false` sends all rows as one `List`.
    
-   `maxMessagesPerPoll=100` sends at most 100 rows in a poll. The select still reads all, so add a `LIMIT` to the SQL of a big table.
    

To read rows at a fixed time, or when a message comes, start with another component, such as a [Timer](timer-component.md) or [Quartz](quartz-component.md), and use `SelectList` as a step:

**Java**

```java
from("timer:report?period=30000")
    .to("mybatis:newOrders?statementType=SelectList")
    .log("${body.size} new orders");
```

**XML**

```xml
<route>
  <from uri="timer:report?period=30000"/>
  <to uri="mybatis:newOrders?statementType=SelectList"/>
  <log message="${body.size} new orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:report
      parameters:
        period: 30000
      steps:
        - to:
            uri: mybatis:newOrders
            parameters:
              statementType: SelectList
        - log:
            message: "${body.size} new orders"
```

## Transactions

Without a transaction, each `mybatis` step saves its changes at once. When a later step fails, they stay.

On Spring Boot with `mybatis-spring-boot-starter`, add `transacted` to the route. Then all statements are saved together at the end, or none of them:

**Java**

```java
from("direct:order")
    .transacted()
    .to("mybatis:insertOrder?statementType=Insert")
    .to("mybatis:insertBill?statementType=Insert");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <transacted/>
  <to uri="mybatis:insertOrder?statementType=Insert"/>
  <to uri="mybatis:insertBill?statementType=Insert"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - transacted: {}
        - to:
            uri: mybatis:insertOrder
            parameters:
              statementType: Insert
        - to:
            uri: mybatis:insertBill
            parameters:
              statementType: Insert
```

Nothing else is needed, as Spring Boot makes the transaction manager. See [Transactional Client](eips/transactional-client.md).

**When you poll for rows**, `onConsume` is not in this transaction: it runs after it. To save the work of your route and the new status together, use an `Update` step in place of `onConsume`:

**Java**

```java
from("mybatis:newOrders")
    .transacted()
    .to("mybatis:insertBill?statementType=Insert")
    .to("mybatis:markDone?statementType=Update");
```

**XML**

```xml
<route>
  <from uri="mybatis:newOrders"/>
  <transacted/>
  <to uri="mybatis:insertBill?statementType=Insert"/>
  <to uri="mybatis:markDone?statementType=Update"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mybatis:newOrders
      steps:
        - transacted: {}
        - to:
            uri: mybatis:insertBill
            parameters:
              statementType: Insert
        - to:
            uri: mybatis:markDone
            parameters:
              statementType: Update
```

> **Warning**
> The option `transacted=true` of the endpoint does not start a transaction. It only stops the poll at the first row that fails. So a row that always fails holds up all rows after it.

## When It Does Not Work

 
| Error | Reason |
| --- | --- |
| `statementType must be specified` | A step needs `statementType`. Only `from` works without it |
| `Cannot find resource: SqlMapConfig.xml` | The file is not in the root of the class path, and there is no `SqlSessionFactory`. Camel looks for it at the start |
| `Mapped Statements collection does not contain value for insertOrdr` | No mapper file has this name. It is only checked when a message comes, so a wrong name does not stop the start. When two mapper files have the same name, write the namespace too: `mybatis:orders.insertOrder` |
| `The message body is null, but the MyBatis statement markDone has parameters` | An earlier step has left no body, such as a `SelectOne` that found nothing |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The MyBatis endpoint is configured using URI syntax:

```
mybatis:statement
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **statement** (common) | **Required** The ID of the mapped statement to run, as a mapper XML file or a mapper annotation of the MyBatis configuration declares it, for example selectAllAccounts, or qualified by its namespace. The consumer runs it as a select without parameter on each poll, and the producer as the statementType option says. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **outputHeader** (common) | The name of the header to store the result in, instead of the message body, which then stays unchanged. The producer then does not set the CamelMyBatisResult header, and the consumer puts each polled row, or the List of rows, in this header and leaves the body empty. |  | String |
| **maxMessagesPerPoll** (consumer) | The maximum number of exchanges that the consumer processes in one poll. The select still reads all the rows, the other rows are not routed in that poll, and the next poll runs the select again. A value of 0 or less means no limit. | 0 | int |
| **onConsume** (consumer) | The ID of the mapped statement that the consumer runs as an update after an exchange is processed successfully, with the row (or the List of rows) as parameter, for example to mark the row as processed. Separate several statements with commas. A failed or rollback only exchange does not run it, so the next poll selects the row again. |  | String |
| **routeEmptyResultSet** (consumer) | Whether the consumer routes an exchange with an empty List when the select returns no rows. It applies only when useIterator is false; otherwise no rows means no exchange. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **transacted** (consumer) | Whether the consumer stops processing the other rows of the poll when an exchange fails or is marked rollback only, and fails the poll with that exception. It does not start a transaction: the select and the onConsume statements each run in their own MyBatis session. | false | boolean |
| **useIterator** (consumer) | Whether the consumer routes each row of the select in its own exchange. If false, it routes all the rows of a poll as one List in one exchange. | true | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **processingStrategy** (consumer (advanced)) | A custom org.apache.camel.component.mybatis.MyBatisProcessingStrategy that runs the select of a poll and the onConsume statements. The default runs the select with selectList and each onConsume statement with update, each in its own SqlSession. |  | MyBatisProcessingStrategy |
| **executorType** (producer) | 

The MyBatis executor type of the session that the producer opens for each message: SIMPLE prepares a new statement for each call, REUSE reuses the prepared statements, and BATCH batches the updates and sends them together when the session is committed. With BATCH, MyBatis returns a fixed placeholder value instead of the count of rows of an insert, update or delete. If not set, the defaultExecutorType of the MyBatis configuration is used.

Enum values:

-   SIMPLE
    
-   REUSE
    
-   BATCH
    





 |  | ExecutorType |
| **inputHeader** (producer) | The name of the header that holds the parameter of the statement, read instead of the message body. If not set, the producer reads the message body. |  | String |
| **statementType** (producer) | 

The kind of operation that the producer runs the statement as. The producer requires it. SelectOne fails when the select returns more than one row. Insert, Update and Delete run the statement once per element when the parameter is a Collection, an array or an Iterator, while InsertList, UpdateList and DeleteList run it once with the whole List, for a foreach in the statement.

Enum values:

-   SelectOne
    
-   SelectList
    
-   Insert
    
-   InsertList
    
-   Update
    
-   UpdateList
    
-   Delete
    
-   DeleteList
    





 |  | StatementType |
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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.mybatis.`

All 7 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationUri** (common) | The location of the MyBatis XML configuration file, which the component reads to build the SqlSessionFactory when the sqlSessionFactory option is not set. It is loaded from the classpath, or prefix it with file: or http: for another location. | SqlMapConfig.xml | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **sqlSessionFactory** (advanced) | **Autowired** The org.apache.ibatis.session.SqlSessionFactory that opens the MyBatis sessions of all the endpoints of this component. If not set or autowired, the component builds one from the file of the configurationUri option. |  | SqlSessionFactory |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The MyBatis component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelMyBatisResult** (producer) Constant: [`MYBATIS_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-mybatis/latest/org/apache/camel/component/mybatis/MyBatisConstants.html#MYBATIS_RESULT) | The result that the producer sets: the row or the List of rows of a select, the count of rows of an insert, update or delete (of the last run for a List), or for mybatis-bean what the method returns. A generated key is not in it: MyBatis sets that key on the parameter object. With outputHeader, the result is in that header instead. |  | Object |
| **CamelMyBatisStatementName** (common) Constant: [`MYBATIS_STATEMENT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-mybatis/latest/org/apache/camel/component/mybatis/MyBatisConstants.html#MYBATIS_STATEMENT_NAME) | The ID of the mapped statement that ran, from the statement option, for example insertAccount. The consumer and the producer set it. |  | String |

## Message Body

The message body at each side of the MyBatis component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | One row of the select per message, as the resultType or resultMap of the statement maps it: a bean, a Map or a single value, and null for a row of only nulls. With useIterator=false a List of all the rows in one message; with outputHeader the row goes in that header and the body is null.
-   With `useIterator=false`: `list`
    

Not known when `outputHeader` is set.

 |
| **Producer input** | `any` | The parameter of the statement, given to MyBatis as it is, without type conversion: it must fit the parameterType, so the text 123 fails an int parameter. A bean or a Map for several parameters; no body runs the statement without one. Insert, Update and Delete run once per element of a List, an array or an Iterator, the List variants once with the whole List. With inputHeader the parameter is that header and the body is not read. |
| **Producer output** | `unknown` | By the statementType, which the producer needs: SelectOne gives the one row as the statement maps it (a bean, a Map or a value), or null for no row; SelectList a List of the rows. Insert, Update and Delete leave the body unchanged, with the count of rows in the CamelMyBatisResult header. With outputHeader the result goes in that header and the body is unchanged.

-   With `statementType=SelectOne`: `unknown`
    
-   With `statementType=SelectList`: `list`
    
-   With `statementType=Insert`: `unchanged`
    
-   With `statementType=InsertList`: `unchanged`
    
-   With `statementType=Update`: `unchanged`
    
-   With `statementType=UpdateList`: `unchanged`
    
-   With `statementType=Delete`: `unchanged`
    
-   With `statementType=DeleteList`: `unchanged`
    

Not known when `outputHeader` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).