# SQL Stored Procedure

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Call a procedure or a function that is stored in your database.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_relational_databases) for relational databases.

-   **Category**: Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/sql.md), [Quarkus](../../camel-quarkus/next/reference/extensions/sql.md) (JVM and native)
-   **Run it locally**: `camel infra run postgres` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-sql</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-sql-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-sql</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-sql` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

This procedure in PostgreSQL takes some pieces of an article from the stock. It gives back the price, and how many are left:

```sql
CREATE TABLE article (id VARCHAR(10) PRIMARY KEY, price NUMERIC(8,2), stock INTEGER);
INSERT INTO article VALUES ('MUG', 12.50, 10);

CREATE PROCEDURE order_article(article_id VARCHAR, amount INTEGER,
                               OUT total NUMERIC, OUT left_over INTEGER)
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE article a SET stock = a.stock - amount WHERE a.id = article_id
    RETURNING a.price * amount, a.stock INTO total, left_over;
END $$;
```

The address has the name of the procedure and all its parameters:

**Java**

```java
from("platform-http:/order/{article}")
    .to("sql-stored:order_article(VARCHAR :#article, INTEGER :#amount,"
        + " OUT NUMERIC total, OUT INTEGER left)")
    .setBody(simple("Costs ${body[total]}, and ${body[left]} are left"));
```

**XML**

```xml
<route>
  <from uri="platform-http:/order/{article}"/>
  <to uri="sql-stored:order_article(VARCHAR :#article, INTEGER :#amount, OUT NUMERIC total, OUT INTEGER left)"/>
  <setBody>
    <simple>Costs ${body[total]}, and ${body[left]} are left</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/order/{article}
      steps:
        - to:
            uri: sql-stored:order_article(VARCHAR :#article, INTEGER :#amount, OUT NUMERIC total, OUT INTEGER left)
        - setBody:
            expression:
              simple:
                expression: "Costs ${body[total]}, and ${body[left]} are left"
```

```properties
camel.beans.shopDb = #class:org.postgresql.ds.PGSimpleDataSource
camel.beans.shopDb.url = jdbc:postgresql://localhost:5432/postgres?escapeSyntaxCallMode=callIfNoReturn
camel.beans.shopDb.user = test
camel.beans.shopDb.password = test
```

```bash
curl 'http://localhost:8080/order/MUG?amount=2'
```

The answer is `Costs 25.00, and 8 are left`.

-   `:#article` takes the value of the header `article`. When the body is a `Map`, it is looked up there first. A value that is missing becomes `NULL`, and the call does not fail
    
-   The body is then a `Map` with the results. `total` and `left` are names that you choose. To keep the body, put the `Map` into a header with `outputHeader`
    
-   Camel finds the `DataSource` by itself when there is only one. Otherwise, name it with `dataSource=#shopDb`. For Spring Boot, Quarkus and connection pools, see [The Database](sql-component.md#_datasource)
    

> **Important**
> On PostgreSQL, a `PROCEDURE` needs `escapeSyntaxCallMode=callIfNoReturn` in the address of the database, as above. A `FUNCTION` needs the default, without this setting. Otherwise, you see `bad SQL grammar`. To call both, use two `DataSource` beans.

## Parameters

Write the parameters in the same order as in the database, with a comma between them:

  
| Kind | You write | Example |
| --- | --- | --- |
| IN | Type and value | `INTEGER :#amount` |
| OUT | `OUT`, type and the name for the result | `OUT NUMERIC total` |
| INOUT | `INOUT`, type, value and the name for the result | `INOUT INTEGER :#amount rest` |

-   The type is a name from `java.sql.Types`, such as `VARCHAR`, `INTEGER`, `NUMERIC`, `DATE` or `BOOLEAN`
    
-   The value is `:#name`, or a [Simple](languages/simple-language.md) expression such as `${body}` or `${header.amount}`
    
-   For an expression with a comma in it, set a header first, and use the header here
    

## Parameters in a File

A long list is easier to read in a file. This is `order.sql`:

```text
order_article(
  VARCHAR :#article,
  INTEGER :#amount,
  OUT NUMERIC total,
  OUT INTEGER left
)
```

The address is then `sql-stored:classpath:order.sql`. With `file:` in place of `classpath:`, it is a file on the disk.

## Many Calls at Once

With `batch=true`, the body is a `List`. Each element is one call, and all calls go to the database together:

**Java**

```java
from("direct:orders")
    .to("sql-stored:add_stock(VARCHAR :#article, INTEGER :#amount)"
        + "?batch=true");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <to uri="sql-stored:add_stock(VARCHAR :#article, INTEGER :#amount)?batch=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: sql-stored:add_stock(VARCHAR :#article, INTEGER :#amount)
            parameters:
              batch: true
```

-   An element is a `Map` such as `{article=MUG, amount=5}`, or another value, which is then `${body}`
    
-   The body stays as it is, and there are no results
    
-   The header `CamelSqlStoredUpdateCount` has the number of changed rows. Many databases do not say it for a procedure, and then it is too low
    

## Timeouts and Connections

`template.queryTimeout=30` stops a call after 30 seconds. In a transaction with a timeout of its own, the rest of that time counts.

For a database that does not answer, for connection pools, and for passwords that change, see [Connections](others/sql-connections.md). It is the same as for SQL, with `camel.component.sql-stored` in place of `camel.component.sql`.

## The exact rules

The rest of the page is for looking up.

## All Parts of a Parameter

 
| You write | What it means |
| --- | --- |
| `DECIMAL(10)` | The type with the scale 10 |
| `org.example.Types.MONEY` | The number of the type is in the field `MONEY` of this class |
| `100` | The number of the type itself, for types that `java.sql.Types` does not have |
| `INTEGER 'mytype' ${header.x}` | With the name of a type that the database defines. It comes after the type, also for `OUT` |
| `'param1' INTEGER ${header.x}` | With a name for an `IN` parameter. Without it, Camel makes one |
| `INOUT INTEGER :#x rest` | `rest` is the name of the parameter and of the result |

-   `:#name` is looked up in this order: as a Simple expression, in the body when it is a `Map`, in the headers, and in the variables
    
-   A Simple function can only have one argument, and no function inside. `${bodyAs(String)}` works, `${replace(a,b)}` does not
    
-   With `batch=true`, the body can also be an `Iterator` or a single `Map`. With `useMessageBodyForTemplate=true`, the elements come from the header `CamelSqlStoredParameters`
    

## URI format

```
sql-stored:template[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (10) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The SQL Stored Procedure endpoint is configured using URI syntax:

```
sql-stored:template
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.sql-stored.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dataSource** (producer) | **Autowired** The DataSource to use to connect to the database, for the endpoints that do not set their own. A DataSource must be set on the component or on the endpoint. |  | DataSource |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **serviceLocationEnabled** (advanced) | Whether to detect the network address location of the database on startup. This information is gathered via reflection on the DataSource, and is vendor specific. This option can be used to turn this off. | true | boolean |
| **allowTemplateFromHeader** (security) | Whether to allow overriding the endpoint-configured stored-procedure template with the CamelSqlStoredTemplate header. Disabled by default; a header-supplied template is resolved with placeholders only, never as a file:/http: resource. This is the default for all sql-stored endpoints and can be overridden per endpoint. | false | boolean |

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