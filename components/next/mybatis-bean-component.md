# MyBatis Bean

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and write the rows of a database with a [MyBatis](https://mybatis.org/mybatis-3/) mapper: a Java interface that has the SQL in annotations. Your route calls its methods.

> **Tip**
> Use this component when your application has such mappers already. See [Which one should I use](../../manual/choosing.md#_relational_databases).

This component can only run a statement in a step. To poll for rows, use `from` with the [MyBatis](mybatis-component.md) component. It can also use the mapper: `mybatis:com.foo.OrderMapper.find`.

-   **Category**: Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.22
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

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (6) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Example

_Java-only: the mapper_

```java
package com.foo;

import java.util.Map;

import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Param;
import org.apache.ibatis.annotations.Select;
import org.apache.ibatis.annotations.Update;

public interface OrderMapper {

    @Insert("INSERT INTO orders (customer) VALUES (#{customer})")
    int add(String customer);

    @Select("SELECT * FROM orders WHERE id = #{id}")
    Map<String, Object> find(int id);

    @Update("UPDATE orders SET customer = #{customer} WHERE id = #{id}")
    int rename(@Param("id") int id, @Param("customer") String customer);
}
```

The routes name the interface and the method. The first one adds an order, and the second one reads the order with the number in the body:

**Java**

```java
from("direct:add")
    .to("mybatis-bean:com.foo.OrderMapper:add")
    .log("${body} row added");

from("direct:find")
    .to("mybatis-bean:com.foo.OrderMapper:find")
    .log("Order of ${body[customer]}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:add"/>
    <to uri="mybatis-bean:com.foo.OrderMapper:add"/>
    <log message="${body} row added"/>
  </route>
  <route>
    <from uri="direct:find"/>
    <to uri="mybatis-bean:com.foo.OrderMapper:find"/>
    <log message="Order of ${body[customer]}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:add
      steps:
        - to:
            uri: mybatis-bean:com.foo.OrderMapper:add
        - log:
            message: "${body} row added"
- route:
    from:
      uri: direct:find
      steps:
        - to:
            uri: mybatis-bean:com.foo.OrderMapper:find
        - log:
            message: "Order of ${body[customer]}"
```

The file `SqlMapConfig.xml` has the connection to the database, and the interface:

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
    <mapper class="com.foo.OrderMapper"/>
  </mappers>
</configuration>
```

To try it, start PostgreSQL with the Camel CLI, which needs Docker or Podman, and make the table:

```bash
camel infra run postgres --background
docker exec camel-postgres psql -U test postgres -c \
  "CREATE TABLE orders (id SERIAL PRIMARY KEY,
    customer VARCHAR(50), status VARCHAR(10) DEFAULT 'NEW')"
camel run orders.camel.yaml OrderMapper.java SqlMapConfig.xml \
  --dep=org.postgresql:postgresql:42.7.8
```

With Spring Boot, or when you have a `DataSource` already, you do not need this file. See [The Database](mybatis-component.md#_mybatis_spring_boot_starter_integration).

## Method and Parameters

A method with one parameter gets the body. Camel converts it to the type of the parameter, such as the text `1` to a number.

For several parameters, write the values in the address:

**Java**

```java
from("direct:rename")
    .to("mybatis-bean:com.foo.OrderMapper:rename(${header.id}, ${body})");
```

**XML**

```xml
<route>
  <from uri="direct:rename"/>
  <to uri="mybatis-bean:com.foo.OrderMapper:rename(${header.id}, ${body})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:rename
      steps:
        - to:
            uri: mybatis-bean:com.foo.OrderMapper:rename(${header.id}, ${body})
```

For a shorter name, add an alias to `SqlMapConfig.xml`, above `<environments>`. Then the address is `mybatis-bean:OrderMapper:add`:

```xml
<typeAliases>
  <typeAlias alias="OrderMapper" type="com.foo.OrderMapper"/>
</typeAliases>
```

## The Result

 
| The method returns | The new body |
| --- | --- |
| A row, a `List` or a `Map` | The same. It is `null` when the select finds no row |
| `int`, for an insert, update or delete | The number of rows |
| `void` | The body stays as it is |

The result is also in the header `CamelMyBatisResult`. With `outputHeader`, it is only in that header, and the body stays.

Each step saves its changes at once. For several steps together, see [Transactions](mybatis-component.md#_participating_in_transactions).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The MyBatis Bean endpoint is configured using URI syntax:

```
mybatis-bean:beanName:methodName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **beanName** (producer) | **Required** The mapper interface to call, as a type alias of the MyBatis configuration or a fully qualified class name. It is not a bean of the Camel registry: the mapper must be registered in the MyBatis configuration. |  | String |
| **methodName** (producer) | **Required** The name of the method of the mapper interface to call. The bean binding of Camel selects the method and converts the parameter to the type that the method declares. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **executorType** (producer) | 
The MyBatis executor type of the session that the producer opens for each message: SIMPLE prepares a new statement for each call, REUSE reuses the prepared statements, and BATCH batches the updates and sends them together when the session is committed. With BATCH, MyBatis returns a fixed placeholder value instead of the count of rows of an insert, update or delete. If not set, the defaultExecutorType of the MyBatis configuration is used.

Enum values:

-   SIMPLE
    
-   REUSE
    
-   BATCH
    





 |  | ExecutorType |
| **inputHeader** (producer) | The name of the header that holds the parameter of the statement, read instead of the message body. If not set, the producer reads the message body. |  | String |
| **outputHeader** (producer) | The name of the header to store the result in, instead of the message body, which then stays unchanged. The producer then does not set the CamelMyBatisResult header, and the consumer puts each polled row, or the List of rows, in this header and leaves the body empty. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.mybatis-bean.`

All 6 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationUri** (producer) | The location of the MyBatis XML configuration file, which the component reads to build the SqlSessionFactory when the sqlSessionFactory option is not set. It is loaded from the classpath, or prefix it with file: or http: for another location. | SqlMapConfig.xml | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **sqlSessionFactory** (advanced) | **Autowired** The org.apache.ibatis.session.SqlSessionFactory that opens the MyBatis sessions of all the endpoints of this component. If not set or autowired, the component builds one from the file of the configurationUri option. |  | SqlSessionFactory |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The MyBatis Bean component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelMyBatisResult** (producer) Constant: [`MYBATIS_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-mybatis/latest/org/apache/camel/component/mybatis/MyBatisConstants.html#MYBATIS_RESULT) | The result that the producer sets: the row or the List of rows of a select, the count of rows of an insert, update or delete (of the last run for a List), or for mybatis-bean what the method returns. A generated key is not in it: MyBatis sets that key on the parameter object. With outputHeader, the result is in that header instead. |  | Object |

## Message Body

The message body at each side of the MyBatis Bean component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The argument of the method of the mapper, converted to its parameter type by the bean binding, so the text 123 fits an int parameter. With inputHeader the argument is that header and the body is not read. |
| **Producer output** | `unknown` | What the method of the mapper returns, as it declares it: a bean, a List of rows, a Map, a value such as the count of an update, or null for no row; also in the CamelMyBatisResult header. A void method leaves the body unchanged. With outputHeader the result goes in that header and the body is unchanged.
Not known when `outputHeader` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).