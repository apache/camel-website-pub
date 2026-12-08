# SQL Stored Procedure

**Since Camel 2.17**

**Only producer is supported**

The SQL Stored component allows you to work with databases using JDBC Stored Procedure queries. This component is an extension to the [SQL Component](sql-component.md) but specialized for calling stored procedures.

This component uses `spring-jdbc` behind the scenes for the actual SQL handling.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-sql</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

The SQL component uses the following endpoint URI notation:

sql-stored:template\[?options\]

Where template is the stored procedure template, where you declare the name of the stored procedure and the IN, INOUT, and OUT arguments.

You can also refer to the template in an external file on the file system or classpath such as:

sql-stored:classpath:sql/myprocedure.sql\[?options\]

Where `sql/myprocedure.sql` is a plain text file in the classpath with the template, as show:

```sql
SUBNUMBERS(
  INTEGER :#num,
  INTEGER :#num2,
  INOUT INTEGER :#num3 out1,
  OUT INTEGER out2
)
```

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

The SQL Stored Procedure component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dataSource** (producer) | **Autowired** The DataSource to use to connect to the database, for the endpoints that do not set their own. A DataSource must be set on the component or on the endpoint. |  | DataSource |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **serviceLocationEnabled** (advanced) | Whether to detect the network address location of the database on startup. This information is gathered via reflection on the DataSource, and is vendor specific. This option can be used to turn this off. | true | boolean |
| **allowTemplateFromHeader** (security) | Whether to allow overriding the endpoint-configured stored-procedure template with the CamelSqlStoredTemplate header. Disabled by default; a header-supplied template is resolved with placeholders only, never as a file:/http: resource. This is the default for all sql-stored endpoints and can be overridden per endpoint. | false | boolean |

## Endpoint Options

The SQL Stored Procedure endpoint is configured using URI syntax:

sql-stored:template

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **template** (producer) | **Required** The stored procedure to call: its name and its parameters in parentheses, for example STOREDSAMPLE(INTEGER $\\{header.num1}, INTEGER :#num2, INOUT INTEGER :#num3 result1, OUT INTEGER result2). An IN parameter is a SQL type (a java.sql.Types name or a number) and its value (a Simple expression, or :#name); an OUT parameter is a SQL type and the name of its value in the result; INOUT combines both. Prefix it with file: or classpath: to load the template from a resource. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **batch** (producer) | Whether to call the stored procedure once for each item of the message body (or of the CamelSqlStoredParameters header with useMessageBodyForTemplate), as one JDBC batch. The body is a List or an Iterator of items, typically Maps with the values of the IN parameters; a single Map is one item. Only IN parameters are supported. The body is not changed, and the CamelSqlStoredUpdateCount header holds the sum of the update counts. | false | boolean |
| **dataSource** (producer) | The DataSource to use to connect to the database. It takes precedence over the DataSource of the component. |  | DataSource |
| **function** (producer) | Whether the stored procedure is a function: Spring JDBC calls it as \\{? = call name(…​)}, and the first parameter of the template, declared as OUT, receives the return value. | false | boolean |
| **noop** (producer) | Whether the producer leaves the message body unchanged instead of setting the result (the Map of the OUT parameters) in it. The CamelSqlStoredUpdateCount header is still set. Takes precedence over outputHeader. | false | boolean |
| **outputHeader** (producer) | The name of a header to store the result (the Map of the OUT parameters) in instead of the message body, which is then not changed. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **templateOptions** (advanced) | Properties of the Spring JdbcTemplate that calls the stored procedure, such as template.queryTimeout (in seconds) and template.maxRows. This is a multi-value option with prefix: template. |  | Map |
| **allowTemplateFromHeader** (security) | Whether to allow overriding the endpoint-configured stored-procedure template with the CamelSqlStoredTemplate header. Disabled by default; a header-supplied template is resolved with placeholders only, never as a file:, http:, https: or classpath: resource. The $\\{…​} values in it are evaluated as Simple expressions. | false | boolean |
| **useMessageBodyForTemplate** (security) | Whether the producer calls the template in the message body instead of the template of the endpoint; it is not loaded as a resource. The IN parameters then take their values from the CamelSqlStoredParameters header instead of the body. The $\\{…​} values in the template are evaluated as Simple expressions, so enable it only when the message body is trusted, since it lets a message choose the stored procedure and its arguments. | false | boolean |

## Message Headers

The SQL Stored Procedure component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSqlStoredTemplate** (producer) Constant: [`SQL_STORED_TEMPLATE`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/stored/SqlStoredConstants.html#SQL_STORED_TEMPLATE) | The stored-procedure template to execute. This header is ignored unless the endpoint enables allowTemplateFromHeader=true (disabled by default); when enabled it overrides the endpoint-configured template. |  | String |
| **CamelSqlStoredParameters** (producer) Constant: [`SQL_STORED_PARAMETERS`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/stored/SqlStoredConstants.html#SQL_STORED_PARAMETERS) | The values of the IN and INOUT parameters with useMessageBodyForTemplate=true, used instead of the message body: what a :#name parameter reads, typically a Map. With batch=true, a List or an Iterator with such values for each item. |  | Iterator |
| **CamelSqlStoredUpdateCount** (producer) Constant: [`SQL_STORED_UPDATE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/stored/SqlStoredConstants.html#SQL_STORED_UPDATE_COUNT) | The update count that the call returns (the #update-count-1 entry of the Spring JDBC result), when the stored procedure returns one. With batch=true, the sum of the update counts of the batch items; an item the JDBC driver returns no count for (Statement.SUCCESS\_NO\_INFO) is not counted, so the value can be lower than the number of rows updated, or 0. |  | Integer |

## Message Body

The message body at each side of the SQL Stored Procedure component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
What the expressions of the IN parameters read: a :#name parameter takes its value from a Map body, or else from the header. With batch, a List or an Iterator of such bodies, one batch item each (a single Map is one batch item); with useMessageBodyForTemplate, the template as text, with the parameters in the CamelSqlStoredParameters header.

-   With `batch=true`: `list`, `iterator` or `map`
    
-   With `useMessageBodyForTemplate=true`: `text`
    





 |
| **Producer output** | `map` (`java.util.Map<String, Object>`) | A Map of the names of the OUT and INOUT parameters and their values, with a result set the procedure returns under #result-set-1 (a List of Maps) and the update count under #update-count-1, which is also in the CamelSqlStoredUpdateCount header. With outputHeader the Map is in that header and the body is unchanged; batch leaves the body unchanged, with the total of the known update counts in the header.

-   With `noop=true`: `unchanged`
    
-   With `batch=true`: `unchanged`
    

Not known when `outputHeader` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Declaring the stored procedure template

The template is declared using a syntax that would be similar to a Java method signature. The name of the stored procedure, and then the arguments enclosed in parentheses. An example explains this well:

_XML-only: stored procedure call with IN, INOUT and OUT parameters_

```xml
<to uri="sql-stored:STOREDSAMPLE(INTEGER ${headers.num1},INTEGER ${headers.num2},INOUT INTEGER ${headers.num3} result1,OUT INTEGER result2)"/>
```

The arguments are declared by a type and then a mapping to the Camel message using simple expression. So, in this example, the first two parameters are `IN` values of `INTEGER` type, mapped to the message headers. The third parameter is `INOUT`, meaning it accepts an `INTEGER` and then returns a different `INTEGER` result. The last parameter is the `OUT` value, also an `INTEGER` type.

In SQL terms, the stored procedure could be declared as:

```sql
CREATE PROCEDURE STOREDSAMPLE(VALUE1 INTEGER, VALUE2 INTEGER, INOUT RESULT1 INTEGER, OUT RESULT2 INTEGER)
```

In a YAML route, the result is a `Map` in the message body, with the values of the INOUT and OUT parameters by their names. The YAML example reads the headers with the `:#` syntax, which has the same effect as `${headers.num1}` (see IN Parameters below):

```yaml
- route:
    from:
      uri: direct:calculate
      steps:
        - to:
            uri: "sql-stored:STOREDSAMPLE(INTEGER :#num1,INTEGER :#num2,INOUT INTEGER :#num3 result1,OUT INTEGER result2)"
        - log:
            message: "result1: ${body[result1]}, result2: ${body[result2]}"
```

#### IN Parameters

IN parameters take four parts separated by a space: parameter name, SQL type (with scale), type name, and value source.

Parameter name is optional and will be auto generated if not provided. It must be given between quotes(').

SQL type is required and can be an integer (positive or negative) or reference to integer field in some class. If SQL type contains a dot, then the component tries to resolve that class and read the given field. For example, SQL type `com.Foo.INTEGER` is read from the field `INTEGER` of class `com.Foo`. If the type doesn’t contain a dot then class to resolve the integer value will be `java.sql.Types`. Type can be postfixed by scale for example `DECIMAL(10)` would mean `java.sql.Types.DECIMAL` with scale 10.

Type name is optional and must be given between quotes(').

Value source is required. Value source populates the parameter value from the Exchange. It can be either a Simple expression or header location i.e. `:#<header name>`. For example, the Simple expression `${header.val}` would mean that parameter value will be read from the header `val`. Header location expression `:#val` would have identical effect.

The Simple expression may use functions with a single argument, such as `${val(1)}` or `${bodyAs(String)}`. However, the template is not a full Simple expression: functions with multiple, comma-separated arguments (such as `${replace(a,b)}`) and nested functions are not supported, as the comma is used to separate the parameters of the stored procedure. If you need such expressions, then compute the value beforehand, for example into a header, and refer to it with `${header.name}`.

When using named parameters, Camel will look up the names in the given precedence:

1.  from a [Simple](languages/simple-language.md) expressions
    
2.  from message body if it is a `java.util.Map`
    
3.  from message headers
    
4.  from exchange variables
    

_XML-only: stored procedure call with named parameter, custom SQL type and scale_

```xml
<to uri="sql-stored:MYFUNC('param1' org.example.Types.INTEGER(10) ${header.srcValue})"/>
```

URI means that the stored procedure will be called with parameter name `param1`, it’s SQL type is read from field `INTEGER` of class `org.example.Types` and scale will be set to 10. The input value for the parameter is passed from the header `srcValue`.

_XML-only: stored procedure call with explicit SQL type number and type name_

```xml
<to uri="sql-stored:MYFUNC('param1' 100 'mytypename' ${header.srcValue})"/>
```

URI is identical to previous on except SQL-type is 100 and type name is _mytypename_.

Actual call will be done using org.springframework.jdbc.core.SqlParameter.

#### OUT Parameters

OUT parameters work similarly IN parameters and contain three parts: SQL type(with scale), type name, and output parameter name.

SQL type works the same as IN parameters.

Type name is optional and also works the same as IN parameters.

The output parameter name is the name of the OUT parameter, and the key of its value in the result. The result is a `Map` in the message body, or in the header that the `outputHeader` option names.

_XML-only: stored procedure call with OUT parameter_

```xml
<to uri="sql-stored:MYFUNC(OUT org.example.Types.DECIMAL(10) outheader1)"/>
```

URI means that the OUT parameter’s name is `outheader1`, and its value is in the result under the key `outheader1`.

_XML-only: stored procedure call with OUT parameter and custom type name_

```xml
<to uri="sql-stored:MYFUNC(OUT org.example.Types.NUMERIC(10) 'mytype' outheader1)"/>
```

This is identical to previous one but type name will be `mytype`.

Actual call will be done using `org.springframework.jdbc.core.SqlOutParameter`.

#### INOUT Parameters

INOUT parameters are a combination of all of the above. They receive a value from the exchange, and return a value in the result. The only caveat is that the IN parameter’s "name" is skipped. Instead, the OUT parameter’s _name_ defines both the SQL parameter name, and the key of the value in the result.

_XML-only: stored procedure call with INOUT parameter_

```xml
<to uri="sql-stored:MYFUNC(INOUT DECIMAL(10) ${headers.inheader} outheader)"/>
```

Actual call will be done using org.springframework.jdbc.core.SqlInOutParameter.

#### Query Timeout

You can configure query timeout (via `template.queryTimeout`) on statements used for query processing as shown:

_XML-only: stored procedure call with query timeout_

```xml
<to uri="sql-stored:MYFUNC(INOUT DECIMAL(10) ${headers.inheader} outheader)?template.queryTimeout=5000"/>
```

This will be overridden by the remaining transaction timeout when executing within a transaction that has a timeout specified at the transaction level.

#### Batch

With `batch=true` the stored procedure is called once for each batch item, and all calls are sent to the database as one JDBC batch. The batch items are taken from the message body (or from the `CamelSqlStoredParameters` header when `useMessageBodyForTemplate=true`):

-   a `List` or an `Iterator`, where each element is one batch item, typically a `Map` with the values of the IN parameters.
    
-   a single `Map`, which is one batch item.
    

The parameters are evaluated for each batch item: `:#name` reads `name` from the item, and a simple expression such as `${body}` is evaluated with the batch item as the message body.

_XML-only: stored procedure call in batch mode_

```xml
<to uri="sql-stored:BATCHFN(INTEGER :#num)?batch=true"/>
```

The message body is not changed, and the `CamelSqlStoredUpdateCount` header holds the sum of the update counts of the batch items. A JDBC driver may not know the update count of an item and return `Statement.SUCCESS_NO_INFO` instead (HSQLDB does this for stored procedure calls). Such an item is not counted, so the header can be lower than the number of rows updated, or `0`.

### Camel SQL Starter

A starter module is available to spring-boot users. When using the starter, the `DataSource` can be directly configured using spring-boot properties.

```properties
# Example for a mysql datasource
spring.datasource.url=jdbc:mysql://localhost/test
spring.datasource.username=dbuser
spring.datasource.password=dbpass
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
```

To use this feature, add the following dependencies to your spring boot pom.xml file:

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-sql-starter</artifactId>
    <version>${camel.version}</version> <!-- use the same version as your Camel core version -->
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
    <version>${spring-boot-version}</version>
</dependency>
```

You should also include the specific database driver, if needed.

## Secret Rotation

The SQL Stored component implements `SecretRotationAware`. When a secret rotation event is triggered (e.g. by a vault provider), the component evicts stale connections from its connection pools. This covers the component-level DataSource as well as any DataSources resolved by active endpoints (e.g. `sql-stored:…​?dataSource=#myDs`), with identity-based deduplication so each pool is evicted at most once.

> **Note**
> When a `camel.component.sql-stored.*` option uses a placeholder value, Camel Main replaces the component instance on reload. In that case the endpoint DataSources are matched against the old component instance and are skipped; only the component-level `dataSource` (if configured directly on the new component) is evicted.

> **Note**
> The eviction is triggered by any context reload (vault rotation, JMX `onReload` operation, `camel cmd reload`, load-on-demand), not only by vault secret rotation events. These pools are often shared with non-Camel code, so applications that trigger context reloads for other reasons should be aware that pool connections will be evicted.

Currently HikariCP and Agroal (Quarkus default) pools are supported for active eviction. HikariCP pools are evicted via `softEvictConnections()` called through `getHikariPoolMXBean()` via reflection — JMX registration (`registerMbeans=true`) is **not** required. Agroal pools are evicted via `flush(GRACEFUL)` called on `AgroalDataSource` via reflection. Other pool implementations are not actively evicted — existing connections will be replaced as they expire or are validated by the pool.

> **Note**
> The pool eviction uses reflection to avoid compile-time dependencies on pool libraries. In GraalVM native mode (e.g. Quarkus native), the reflected classes and methods need to be registered for reflection: `HikariDataSource.getHikariPoolMXBean()`, `HikariPoolMXBean.softEvictConnections()` for HikariCP, and `AgroalDataSource.flush(FlushMode)` for Agroal.

> **Important**
> The eviction only closes existing connections — it does **not** update the pool’s credentials. For pools configured with a static password (e.g. Spring Boot `spring.datasource.password`), the pool will re-open connections using the _old_ credentials. This feature works out of the box only with pools that resolve credentials dynamically, such as `HikariCredentialsProvider` (HikariCP 7.0 or later), the AWS JDBC wrapper secrets plugin, or a custom `DataSource` that fetches credentials from a vault at connect time.