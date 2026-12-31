# MyBatis Bean

The MyBatis Bean component allows you to query, insert, update and delete data in a relational database using [MyBatis](http://mybatis.org/) bean annotations.

This component can **only** be used as a producer. If you want to consume from MyBatis, then use the regular **mybatis** component.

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

This component will by default load the MyBatis SqlMapConfig file from the root of the classpath with the expected name of `SqlMapConfig.xml`. If the file is located in another location, you will need to configure the `configurationUri` option on the `MyBatisComponent` component.

## Usage

### Message Body

The value the mapper method returns is set as the body, and is also stored in the header with the key `CamelMyBatisResult`. That is the bean, the `List` or the `Map` of a select (or null when there is no row), and the count of rows of an `INSERT`, `UPDATE` or `DELETE` method that returns an `int`. A `void` method leaves the body as it was, which allows you to continue routing with the original body. With the `outputHeader` option the result is stored in that header instead, and the body is not changed.

## Examples

For example, if you wish to consume beans from a JMS queue and insert them into a database, you could do the following:

**Java**

```java
from("activemq:queue:newAccount")
    .to("mybatis-bean:AccountService:insertBeanAccount");
```

**XML**

```xml
<route>
  <from uri="activemq:queue:newAccount"/>
  <to uri="mybatis-bean:AccountService:insertBeanAccount"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:queue:newAccount
      steps:
        - to:
            uri: mybatis-bean:AccountService:insertBeanAccount
```

Notice we have to specify the bean name and method name, as we need to instruct Camel which kind of operation to invoke.

Where `AccountService` is the type alias for the bean that has the MyBatis bean annotations. You can configure type alias in the SqlMapConfig file:

```xml
    <typeAliases>
        <typeAlias alias="Account" type="org.apache.camel.component.mybatis.Account"/>
        <typeAlias alias="AccountService" type="org.apache.camel.component.mybatis.bean.AccountService"/>
    </typeAliases>
```

On the `AccountService` bean you can declare the MyBatis mappins using annotations as shown:

_Java-only: MyBatis bean annotation mappings_

```java
public interface AccountService {

    @Select("select ACC_ID as id, ACC_FIRST_NAME as firstName, ACC_LAST_NAME as lastName"
        + ", ACC_EMAIL as emailAddress from ACCOUNT where ACC_ID = #{id}")
    Account selectBeanAccountById(@Param("id") int no);

    @Select("select * from ACCOUNT order by ACC_ID")
    @ResultMap("Account.AccountResult")
    List<Account> selectBeanAllAccounts();

    @Insert("insert into ACCOUNT (ACC_ID,ACC_FIRST_NAME,ACC_LAST_NAME,ACC_EMAIL)"
        + " values (#{id}, #{firstName}, #{lastName}, #{emailAddress})")
    void insertBeanAccount(Account account);

}
```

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