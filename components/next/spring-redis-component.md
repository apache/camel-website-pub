# Spring Redis

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Save and read data in [Redis](https://redis.io/), run its other commands, and receive the messages of its channels.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_remembering_something) for caches. To keep the groups of the [Aggregate](eips/aggregate-eip.md) EIP in Redis, use [camel-redis](others/redis.md).

-   **Category**: Cache
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.11
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/spring-redis.md), [Quarkus](../../camel-quarkus/next/reference/extensions/spring-redis.md) (JVM only)
-   **Run it locally**: `camel infra run redis` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-redis</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-redis-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-spring-redis</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-spring-redis` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (13) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (30) | [Message Body](#_generated_body)

## Example

This route saves a value, and reads it again:

**Java**

```java
from("timer:stock?repeatCount=1")
    .setHeader("CamelRedis.Key", constant("stock:mug"))
    .setHeader("CamelRedis.Value", constant("12"))
    .to("spring-redis:localhost:6379?command=SET&serializer=#text")
    .to("spring-redis:localhost:6379?command=GET&serializer=#text")
    .log("In stock: ${body}");
```

**XML**

```xml
<route>
  <from uri="timer:stock?repeatCount=1"/>
  <setHeader name="CamelRedis.Key">
    <constant>stock:mug</constant>
  </setHeader>
  <setHeader name="CamelRedis.Value">
    <constant>12</constant>
  </setHeader>
  <to uri="spring-redis:localhost:6379?command=SET&amp;serializer=#text"/>
  <to uri="spring-redis:localhost:6379?command=GET&amp;serializer=#text"/>
  <log message="In stock: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:stock
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: CamelRedis.Key
            expression:
              constant:
                expression: "stock:mug"
        - setHeader:
            name: CamelRedis.Value
            expression:
              constant:
                expression: "12"
        - to:
            uri: spring-redis:localhost:6379
            parameters:
              command: SET
              serializer: "#text"
        - to:
            uri: spring-redis:localhost:6379
            parameters:
              command: GET
              serializer: "#text"
        - log:
            message: "In stock: ${body}"
```

The command is an option of the endpoint. Its values, such as the key, come from headers, and **not** from the body.

The `serializer` is a bean. This line in `application.properties` makes it:

```properties
camel.beans.text = #class:org.springframework.data.redis.serializer.StringRedisSerializer
```

It stores keys and values as text. Without it, they are Java objects that only Java applications can read, see [Text or Java Objects](#_text_or_java_objects).

To try it, start Redis with the Camel CLI. It needs Docker or Podman:

```bash
camel infra run redis --background
camel run stock.camel.yaml application.properties
```

This logs `In stock: 12`.

## Connect and Log In

Without a password, the host and the port in the address are enough. There is no option for a password. For a server with a login, make a bean with the connection:

**Java**

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.PropertyInject;
import org.springframework.data.redis.connection.RedisStandaloneConfiguration;
import org.springframework.data.redis.connection.jedis.JedisConnectionFactory;

public class RedisBeans {

    @BindToRegistry(value = "redisConnection", initMethod = "afterPropertiesSet", destroyMethod = "destroy")
    public JedisConnectionFactory redisConnection(@PropertyInject("redis.password") String password) {
        RedisStandaloneConfiguration config = new RedisStandaloneConfiguration("redis.example.com", 6379);
        config.setPassword(password);
        return new JedisConnectionFactory(config);
    }
}
```

**XML**

```xml
<camel>
  <bean name="redisPassword" type="org.springframework.data.redis.connection.RedisPassword" factoryMethod="of">
    <constructors>
      <constructor index="0" value="{{redis.password}}"/>
    </constructors>
  </bean>
  <bean name="redisConfig" type="org.springframework.data.redis.connection.RedisStandaloneConfiguration">
    <properties>
      <property key="hostName" value="redis.example.com"/>
      <property key="port" value="6379"/>
      <property key="password" value="#bean:redisPassword"/>
    </properties>
  </bean>
  <bean name="redisConnection" type="org.springframework.data.redis.connection.jedis.JedisConnectionFactory"
    initMethod="afterPropertiesSet" destroyMethod="destroy">
    <constructors>
      <constructor index="0" value="#bean:redisConfig"/>
    </constructors>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: redisPassword
      type: org.springframework.data.redis.connection.RedisPassword
      factoryMethod: of
      constructors:
        0: "{{redis.password}}"
    - name: redisConfig
      type: org.springframework.data.redis.connection.RedisStandaloneConfiguration
      properties:
        hostName: redis.example.com
        port: 6379
        password: "#bean:redisPassword"
    - name: redisConnection
      type: org.springframework.data.redis.connection.jedis.JedisConnectionFactory
      constructors:
        0: "#bean:redisConfig"
      initMethod: afterPropertiesSet
      destroyMethod: destroy
```

Put the password into `application.properties`:

```properties
redis.password = {{env:REDIS_PASSWORD}}
# only for the Camel CLI: the classes of the beans are needed before the routes are read
camel.jbang.dependencies = camel:spring-redis
```

Then name the bean on each endpoint, such as `spring-redis:redis.example.com:6379?command=GET&connectionFactory=#redisConnection`. The host and the port of the address are not used any more, but you must still write them.

**On Spring Boot**, add `spring-boot-starter-data-redis`, and set `spring.data.redis.host` and `spring.data.redis.password`. Then Spring Boot makes the bean, and its name is `redisConnectionFactory`.

The bean is also the place for a user name, another database, TLS, a cluster or sentinels, see the [documentation of Spring Data Redis](https://docs.spring.io/spring-data/redis/reference/redis/connection-modes.html).

## Run a Command

Set the headers that the command needs, and send the message. These are the most used commands:

  
| What you want | Command and headers | The new body |
| --- | --- | --- |
| Save a value | `SET` with `CamelRedis.Key` and `CamelRedis.Value` | The body stays as it is |
| Save a value for some time | `SETEX`, also with `CamelRedis.Timeout` in seconds | The body stays as it is |
| Read a value | `GET` with `CamelRedis.Key` | The value, or `null` when there is none |
| Save it only when it is new | `SETNX` with `CamelRedis.Key` and `CamelRedis.Value` | `true` when it was saved, and `false` when the key was there already |
| Count | `INCR` with `CamelRedis.Key` | The new number |
| Delete keys | `DEL` with `CamelRedis.Keys`, separated by commas | The body stays as it is |
| Save the fields of an object | `HMSET` with `CamelRedis.Key` and a `Map` in `CamelRedis.Values` | The body stays as it is |
| Read all fields of an object | `HGETALL` with `CamelRedis.Key` | A `Map`, which is empty when there is none |
| Add to the end of a list | `RPUSH` with `CamelRedis.Key` and `CamelRedis.Value` | The length of the list |

There are about 100 more in [All Commands](others/spring-redis-commands.md).

-   **To choose the command at runtime**, set the header `CamelRedis.Command`. It replaces the option. Do not take it from outside your application.
    
-   **Headers stay** on the message after the command. So the `GET` of the example finds the key of the `SET`. Remove them when a later step must not see them.
    

This route uses Redis as a cache. It asks the service only when the value is not there, and keeps the answer for 60 seconds:

**Java**

```java
from("direct:price")
    .setVariable("sku", body())
    .setHeader("CamelRedis.Key", simple("price:${body}"))
    .to("spring-redis:localhost:6379?command=GET&serializer=#text")
    .filter(body().isNull())
        .setBody(variable("sku"))
        .to("bean:prices?method=find")
        .setHeader("CamelRedis.Value", bodyAs(String.class))
        .setHeader("CamelRedis.Timeout", constant(60))
        .to("spring-redis:localhost:6379?command=SETEX&serializer=#text")
    .end()
    .log("Price: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <setVariable name="sku">
    <simple>${body}</simple>
  </setVariable>
  <setHeader name="CamelRedis.Key">
    <simple>price:${body}</simple>
  </setHeader>
  <to uri="spring-redis:localhost:6379?command=GET&amp;serializer=#text"/>
  <filter>
    <simple>${body} == null</simple>
    <setBody>
      <variable>sku</variable>
    </setBody>
    <to uri="bean:prices?method=find"/>
    <setHeader name="CamelRedis.Value">
      <simple>${bodyAs(String)}</simple>
    </setHeader>
    <setHeader name="CamelRedis.Timeout">
      <constant>60</constant>
    </setHeader>
    <to uri="spring-redis:localhost:6379?command=SETEX&amp;serializer=#text"/>
  </filter>
  <log message="Price: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - setVariable:
            name: sku
            expression:
              simple:
                expression: "${body}"
        - setHeader:
            name: CamelRedis.Key
            expression:
              simple:
                expression: "price:${body}"
        - to:
            uri: spring-redis:localhost:6379
            parameters:
              command: GET
              serializer: "#text"
        - filter:
            expression:
              simple:
                expression: "${body} == null"
            steps:
              - setBody:
                  expression:
                    variable:
                      expression: sku
              - to:
                  uri: bean:prices
                  parameters:
                    method: find
              - setHeader:
                  name: CamelRedis.Value
                  expression:
                    simple:
                      expression: "${bodyAs(String)}"
              - setHeader:
                  name: CamelRedis.Timeout
                  expression:
                    constant:
                      expression: 60
              - to:
                  uri: spring-redis:localhost:6379
                  parameters:
                    command: SETEX
                    serializer: "#text"
        - log:
            message: "Price: ${body}"
```

The [Cache EIP](eips/cache-eip.md) does the same with fewer steps, and can use Redis too.

## Text or Java Objects

The `serializer` decides what is in Redis. Use the same one on all endpoints that read or write a key.

  
| `serializer` | Keys and values | Good to know |
| --- | --- | --- |
| A `StringRedisSerializer` bean | Text | Other applications and `redis-cli` can read them. The value must be a `String`, so convert a number, or write an object as JSON first |
| None, the default | Java serialization | The value can be any `Serializable` object. Only Java applications with the same classes can read it. A key like `stock:mug` is not found with `redis-cli`, and `KEYS` with a pattern such as `stock:*` finds nothing |

With the default, a class of your own is only read when you allow it, such as with `deserializationFilter=com.foo.**;java.**;!*`. By default, only the classes of Java and Camel are allowed.

For text keys and Java objects as values, make a `RedisTemplate`, and use it with the option `redisTemplate` in place of `serializer`:

_Java-only: a template with text keys_

```java
@BindToRegistry("stockTemplate")
public RedisTemplate<String, Object> stockTemplate(
        RedisConnectionFactory connection) {
    RedisTemplate<String, Object> template = new RedisTemplate<>();
    template.setConnectionFactory(connection);
    template.setKeySerializer(new StringRedisSerializer());
    template.setHashKeySerializer(new StringRedisSerializer());
    template.afterPropertiesSet();
    return template;
}
```

This template reads Java objects without the `deserializationFilter`. So use it only when nobody else can write to your Redis.

## Publish and Subscribe

The first route sends the body to the channel `orders`. The second one gets all messages of this channel:

**Java**

```java
from("direct:order")
    .setHeader("CamelRedis.Channel", constant("orders"))
    .setHeader("CamelRedis.Message", simple("${body}"))
    .to("spring-redis:localhost:6379?command=PUBLISH&serializer=#text");

from("spring-redis:localhost:6379?command=SUBSCRIBE&channels=orders"
        + "&serializer=#text")
    .log("New order: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:order"/>
    <setHeader name="CamelRedis.Channel">
      <constant>orders</constant>
    </setHeader>
    <setHeader name="CamelRedis.Message">
      <simple>${body}</simple>
    </setHeader>
    <to uri="spring-redis:localhost:6379?command=PUBLISH&amp;serializer=#text"/>
  </route>
  <route>
    <from uri="spring-redis:localhost:6379?command=SUBSCRIBE&amp;channels=orders&amp;serializer=#text"/>
    <log message="New order: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelRedis.Channel
            expression:
              constant:
                expression: orders
        - setHeader:
            name: CamelRedis.Message
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: spring-redis:localhost:6379
            parameters:
              command: PUBLISH
              serializer: "#text"
- route:
    from:
      uri: spring-redis:localhost:6379
      parameters:
        command: SUBSCRIBE
        channels: orders
        serializer: "#text"
      steps:
        - log:
            message: "New order: ${body}"
```

`from` needs `command=SUBSCRIBE`, and the names in `channels`, separated by commas. With `command=PSUBSCRIBE`, they are patterns, such as `orders.*`.

> **Warning**
> Redis does not keep these messages. When your application is down, or your route fails, the message is **lost**. And each instance of your application gets all messages. For work that must be done, use a [message broker](../../manual/choosing.md#_message_brokers).

Set the `serializer` here too. Without it, a text that another application has sent comes as `byte[]`.

## Idempotent Repository

The [Idempotent Consumer](eips/idempotentConsumer-eip.md) can remember in Redis which messages it has seen. Then all instances of your application know it, also after a restart. Here each order number is remembered for a day:

**Java**

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.component.redis.processor.idempotent.SpringRedisStringIdempotentRepository;
import org.springframework.data.redis.connection.jedis.JedisConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;

public class OrderRoute extends RouteBuilder {

    @BindToRegistry(value = "redisConnection",
                    initMethod = "afterPropertiesSet", destroyMethod = "destroy")
    public JedisConnectionFactory redisConnection() {
        return new JedisConnectionFactory();
    }

    @BindToRegistry("seen")
    public SpringRedisStringIdempotentRepository seen(JedisConnectionFactory connection) {
        var repo = new SpringRedisStringIdempotentRepository(
                new StringRedisTemplate(connection), "orders");
        repo.setExpiry(86400);
        return repo;
    }

    @Override
    public void configure() {
        from("direct:order")
            .idempotentConsumer(header("orderId")).idempotentRepository("seen")
                .log("New order: ${body}");
    }
}
```

**XML**

```xml
<camel>
  <bean name="redisConnection" type="org.springframework.data.redis.connection.jedis.JedisConnectionFactory"
    initMethod="afterPropertiesSet" destroyMethod="destroy"/>
  <bean name="redisText" type="org.springframework.data.redis.core.StringRedisTemplate">
    <constructors>
      <constructor index="0" value="#bean:redisConnection"/>
    </constructors>
  </bean>
  <bean name="seen" type="org.apache.camel.component.redis.processor.idempotent.SpringRedisStringIdempotentRepository">
    <constructors>
      <constructor index="0" value="#bean:redisText"/>
      <constructor index="1" value="orders"/>
    </constructors>
    <properties>
      <property key="expiry" value="86400"/>
    </properties>
  </bean>
  <route>
    <from uri="direct:order"/>
    <idempotentConsumer idempotentRepository="seen">
      <header>orderId</header>
      <log message="New order: ${body}"/>
    </idempotentConsumer>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: redisConnection
      type: org.springframework.data.redis.connection.jedis.JedisConnectionFactory
      initMethod: afterPropertiesSet
      destroyMethod: destroy
    - name: redisText
      type: org.springframework.data.redis.core.StringRedisTemplate
      constructors:
        0: "#bean:redisConnection"
    - name: seen
      type: org.apache.camel.component.redis.processor.idempotent.SpringRedisStringIdempotentRepository
      constructors:
        0: "#bean:redisText"
        1: orders
      properties:
        expiry: 86400
- route:
    from:
      uri: direct:order
      steps:
        - idempotentConsumer:
            idempotentRepository: seen
            expression:
              header:
                expression: orderId
            steps:
              - log:
                  message: "New order: ${body}"
```

With the Camel CLI, run it with `--dep=camel-spring-redis`, as no route here uses `spring-redis:`. `JedisConnectionFactory` without values connects to `localhost:6379`. For another server, see [Connect and Log In](#_connect_and_log_in).

 
| Class | What it does |
| --- | --- |
| `SpringRedisStringIdempotentRepository` | Saves a key for each message, such as `orders:17`. Redis deletes it after `expiry`, which is in seconds. Without it, the keys stay for ever |
| `SpringRedisIdempotentRepository` | Saves all keys in one set, for ever. So it only gets bigger |
> **Caution**
> The option `flushOnStartup` deletes **all** data of the Redis database when your application starts, and not only the data of the repository.

## When It Does Not Work

 
| The error has | Reason |
| --- | --- |
| `NOAUTH Authentication required` | The endpoint has no `connectionFactory`, or the bean has no password |
| `WRONGPASS` | The password or the user is wrong |
| `java.lang.Integer cannot be cast to class java.lang.String` | With a `StringRedisSerializer`, the value must be a `String` |
| `Unsupported Command SET` | A `from` needs `command=SUBSCRIBE` or `command=PSUBSCRIBE` |
| `unknown command 'JSON.SET'` | The JSON commands need Redis 8 |
| No error, but `GET` gives `null` | The key was written with another `serializer` |

## More About Spring Redis

 
| Page | What it is about |
| --- | --- |
| [All Commands](others/spring-redis-commands.md) | The headers and the result of each command |
| [JSON Documents](others/spring-redis-json.md) | Read and change a part of a JSON document in Redis 8 |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Spring Redis endpoint is configured using URI syntax:

```
spring-redis:host:port
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The host name or IP address of the Redis server. The endpoint connects to it with the JedisConnectionFactory that it creates when connectionFactory is not set, and does not use it otherwise. If not set, localhost is used. | localhost | String |
| **port** (common) | **Required** The port of the Redis server. The endpoint connects to it with the JedisConnectionFactory that it creates when connectionFactory is not set, and does not use it otherwise. If not set, 6379 is used. | 6379 | Integer |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **command** (common) | 
The Redis command that the producer runs, such as GET, SET or HSET. The CamelRedis.Command header replaces this option for a message. The consumer needs SUBSCRIBE or PSUBSCRIBE and fails to start with any other command, including the default SET. The producer fails a message with SUBSCRIBE, PSUBSCRIBE or a server command that it does not run, such as AUTH, FLUSHDB, INFO or SELECT.

Enum values:

-   PING
    
-   SET
    
-   GET
    
-   QUIT
    
-   EXISTS
    
-   DEL
    
-   TYPE
    
-   FLUSHDB
    
-   KEYS
    
-   RANDOMKEY
    
-   RENAME
    
-   RENAMENX
    
-   RENAMEX
    
-   DBSIZE
    
-   EXPIRE
    
-   EXPIREAT
    
-   TTL
    
-   SELECT
    
-   MOVE
    
-   FLUSHALL
    
-   GETSET
    
-   MGET
    
-   SETNX
    
-   SETEX
    
-   MSET
    
-   MSETNX
    
-   DECRBY
    
-   DECR
    
-   INCRBY
    
-   INCR
    
-   APPEND
    
-   SUBSTR
    
-   HSET
    
-   HGET
    
-   HSETNX
    
-   HMSET
    
-   HMGET
    
-   HINCRBY
    
-   HEXISTS
    
-   HDEL
    
-   HLEN
    
-   HKEYS
    
-   HVALS
    
-   HGETALL
    
-   RPUSH
    
-   LPUSH
    
-   LLEN
    
-   LRANGE
    
-   LTRIM
    
-   LINDEX
    
-   LSET
    
-   LREM
    
-   LPOP
    
-   RPOP
    
-   RPOPLPUSH
    
-   SADD
    
-   SMEMBERS
    
-   SREM
    
-   SPOP
    
-   SMOVE
    
-   SCARD
    
-   SISMEMBER
    
-   SINTER
    
-   SINTERSTORE
    
-   SUNION
    
-   SUNIONSTORE
    
-   SDIFF
    
-   SDIFFSTORE
    
-   SRANDMEMBER
    
-   ZADD
    
-   ZRANGE
    
-   ZREM
    
-   ZINCRBY
    
-   ZRANK
    
-   ZREVRANK
    
-   ZREVRANGE
    
-   ZCARD
    
-   ZSCORE
    
-   MULTI
    
-   DISCARD
    
-   EXEC
    
-   WATCH
    
-   UNWATCH
    
-   SORT
    
-   BLPOP
    
-   BRPOP
    
-   AUTH
    
-   SUBSCRIBE
    
-   PUBLISH
    
-   UNSUBSCRIBE
    
-   PSUBSCRIBE
    
-   PUNSUBSCRIBE
    
-   ZCOUNT
    
-   ZRANGEBYSCORE
    
-   ZREVRANGEBYSCORE
    
-   ZREMRANGEBYRANK
    
-   ZREMRANGEBYSCORE
    
-   ZUNIONSTORE
    
-   ZINTERSTORE
    
-   SAVE
    
-   BGSAVE
    
-   BGREWRITEAOF
    
-   LASTSAVE
    
-   SHUTDOWN
    
-   INFO
    
-   MONITOR
    
-   SLAVEOF
    
-   CONFIG
    
-   STRLEN
    
-   SYNC
    
-   LPUSHX
    
-   PERSIST
    
-   RPUSHX
    
-   ECHO
    
-   LINSERT
    
-   DEBUG
    
-   BRPOPLPUSH
    
-   SETBIT
    
-   GETBIT
    
-   SETRANGE
    
-   GETRANGE
    
-   PEXPIRE
    
-   PEXPIREAT
    
-   GEOADD
    
-   GEODIST
    
-   GEOHASH
    
-   GEOPOS
    
-   GEORADIUS
    
-   GEORADIUSBYMEMBER
    
-   JSON\_SET
    
-   JSON\_GET
    
-   JSON\_DEL
    
-   JSON\_MERGE
    





 | SET | Command |
| **connectionFactory** (common) | The org.springframework.data.redis.connection.RedisConnectionFactory that connects to Redis. The endpoint uses it for the RedisTemplate and the listener container that it creates, and then does not use host and port. If not set, the endpoint creates a JedisConnectionFactory for host and port, and destroys it when the endpoint shuts down. |  | RedisConnectionFactory |
| **serializer** (common) | The org.springframework.data.redis.serializer.RedisSerializer for keys and values. The endpoint sets it as the default serializer of the RedisTemplate that it creates, and the consumer deserializes the body of each message with it. If not set, a JdkSerializationRedisSerializer is used, which stores keys and values in Java serialized form: use a StringRedisSerializer to work with text. The producer does not use it when a redisTemplate is set. |  | RedisSerializer |
| **channels** (consumer) | The channels that the consumer subscribes to, separated by comma. With the PSUBSCRIBE command they are patterns, such as news.\*, and with SUBSCRIBE channel names. Required by the consumer. The producer does not use it: PUBLISH takes the channel from the CamelRedis.Channel header. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **listenerContainer** (consumer (advanced)) | The org.springframework.data.redis.listener.RedisMessageListenerContainer that the consumer subscribes to the channels with. If not set, the endpoint creates and starts one on connectionFactory, and destroys it when the endpoint shuts down. |  | RedisMessageListenerContainer |
| **redisTemplate** (producer) | The org.springframework.data.redis.core.RedisTemplate that the producer runs the commands with, which also decides how keys and values are serialized. If not set, the redisTemplate of the component is used, and if that is not set either, the endpoint creates a RedisTemplate from connectionFactory and serializer. The consumer does not use it. |  | RedisTemplate |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **deserializationFilter** (security) | An ObjectInputFilter pattern, in jdk.serialFilter syntax, that the default JdkSerializationRedisSerializer applies when it deserializes a value: the body of a message that the consumer receives, and a value that the producer reads with the RedisTemplate that the endpoint creates. If not set, the JVM-wide jdk.serialFilter is used when present, otherwise a default filter that rejects java.net.**, allows only java.**, javax. **and org.apache.camel.**, and limits the depth, references and size of the object graph. Not used when serializer is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.spring-redis.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **redisTemplate** (common) | **Autowired** The org.springframework.data.redis.core.RedisTemplate that the producers of the endpoints of this component run the commands with, unless an endpoint sets its own redisTemplate. Autowired from the registry when it has exactly one RedisTemplate. |  | RedisTemplate |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Spring Redis component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelRedis.Command** (producer) Constant: [`COMMAND`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#COMMAND) | The name of the Redis command that the producer runs, such as GET or HSET, in any case. Replaces the command option for this message. |  | String |
| **CamelRedis.Key** (producer) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#KEY) | The key that the command works on, used by most commands, such as GET, SET, HSET, LPUSH, SADD and ZADD. For SDIFF, SINTER, SUNION, their STORE forms, ZINTERSTORE and ZUNIONSTORE, the first key, which is combined with the keys of the CamelRedis.Keys header. |  | String |
| **CamelRedis.Keys** (producer) Constant: [`KEYS`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#KEYS) | The keys to delete for DEL and to watch for WATCH, and for SDIFF, SINTER, SUNION, their STORE forms, ZINTERSTORE and ZUNIONSTORE the keys that are combined with the key of the CamelRedis.Key header. A collection of keys, or a String with one key or several keys separated by comma. |  | Collection or String |
| **CamelRedis.Field** (producer) Constant: [`FIELD`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#FIELD) | The field of the hash for HDEL, HEXISTS, HGET, HINCRBY, HSET and HSETNX. |  | String |
| **CamelRedis.Fields** (producer) Constant: [`FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#FIELDS) | The fields of the hash to read for HMGET, and the keys to read for MGET. |  | Collection |
| **CamelRedis.Value** (producer) Constant: [`VALUE`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#VALUE) | The value for the commands that store, add or look up one value or member, such as SET, SETNX, GETSET, HSET, LPUSH, SADD, SISMEMBER, ZADD and GEOADD. It is a Long for INCRBY, DECRBY and HINCRBY, a Boolean for SETBIT, the new name of the key for RENAME and RENAMENX, and text for APPEND and ECHO. The serializer of the RedisTemplate writes it, so with the default JDK serializer it must be Serializable. For JSON\_SET and JSON\_MERGE it is JSON text, which is sent to Redis without the serializer. |  | Object |
| **CamelRedis.Values** (producer) Constant: [`VALUES`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#VALUES) | A Map of keys to values for MSET and MSETNX, and of fields to values for HMSET. For GEODIST, a Collection whose first two elements are the members to measure the distance between. |  | Map |
| **CamelRedis.Start** (producer) Constant: [`START`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#START) | The index of the first element for LRANGE, LTRIM, ZRANGE, ZREVRANGE and ZREMRANGEBYRANK, the offset of the first byte for GETRANGE, and the minimum score for ZREMRANGEBYSCORE when CamelRedis.Min is not set. Indexes start at 0, and a negative index counts from the end. |  | Long |
| **CamelRedis.End** (producer) Constant: [`END`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#END) | The index of the last element, inclusive, for LRANGE, LTRIM, ZRANGE, ZREVRANGE and ZREMRANGEBYRANK, the offset of the last byte for GETRANGE, and the maximum score for ZREMRANGEBYSCORE when CamelRedis.Max is not set. Indexes start at 0, and a negative index counts from the end, so -1 is the last element. |  | Long |
| **CamelRedis.Timeout** (producer) Constant: [`TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#TIMEOUT) | The time to live of the key in seconds for EXPIRE and SETEX, and in milliseconds for PEXPIRE. For BLPOP, BRPOP and BRPOPLPUSH, how many seconds to wait for an element while the list is empty. |  | Long |
| **CamelRedis.Offset** (producer) Constant: [`OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#OFFSET) | The offset of the bit for GETBIT and SETBIT, and the offset in bytes where SETRANGE writes the value. |  | Long |
| **CamelRedis.Destination** (producer) Constant: [`DESTINATION`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#DESTINATION) | The key that receives the result for RPOPLPUSH, BRPOPLPUSH, SMOVE, SDIFFSTORE, SINTERSTORE, SUNIONSTORE, ZINTERSTORE and ZUNIONSTORE. |  | String |
| **CamelRedis.Channel** (common) Constant: [`CHANNEL`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#CHANNEL) | The channel that PUBLISH posts the message to. The consumer sets it to the name of the channel that the message was received on. |  | String |
| **CamelRedis.Message** (producer) Constant: [`MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#MESSAGE) | The message that PUBLISH posts to the channel of the CamelRedis.Channel header. The serializer of the RedisTemplate writes it, so with the default JDK serializer it must be Serializable. |  | Object |
| **CamelRedis.Index** (producer) Constant: [`INDEX`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#INDEX) | The index of the element of the list for LINDEX and LSET. Indexes start at 0, and a negative index counts from the end, so -1 is the last element. |  | Long |
| **CamelRedis.Position** (producer) Constant: [`POSITION`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#POSITION) | Where LINSERT inserts the value: BEFORE or AFTER the pivot, in upper case. |  | String |
| **CamelRedis.Pivot** (producer) Constant: [`PIVOT`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#PIVOT) | The element of the list that LINSERT inserts the value before or after. |  | String |
| **CamelRedis.Count** (producer) Constant: [`COUNT`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#COUNT) | For LREM, how many elements equal to the value to remove: a positive count removes from the head, a negative count from the tail, and 0 removes all of them. For GEORADIUS and GEORADIUSBYMEMBER, the maximum number of members to return; if not set, all of them are returned. |  | Long |
| **CamelRedis.Timestamp** (producer) Constant: [`TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#TIMESTAMP) | The time when the key expires, in seconds since the epoch for EXPIREAT and in milliseconds since the epoch for PEXPIREAT. |  | Long |
| **CamelRedis.Pattern** (common) Constant: [`PATTERN`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#PATTERN) | The glob-style pattern of the keys that KEYS returns, such as user:\*. With the PSUBSCRIBE command, the consumer sets it, as a byte array, to the pattern of the channels option that the channel of the message matched. |  | byte\[\] or String |
| **CamelRedis.Db** (producer) Constant: [`DB`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#DB) | The index of the database that MOVE moves the key to. |  | Integer |
| **CamelRedis.Score** (producer) Constant: [`SCORE`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#SCORE) | The score of the member that ZADD adds. |  | Double |
| **CamelRedis.Min** (producer) Constant: [`MIN`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#MIN) | The minimum score, inclusive, for ZCOUNT, ZRANGEBYSCORE, ZREVRANGEBYSCORE and ZREMRANGEBYSCORE. |  | Double |
| **CamelRedis.Max** (producer) Constant: [`MAX`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#MAX) | The maximum score, inclusive, for ZCOUNT, ZRANGEBYSCORE, ZREVRANGEBYSCORE and ZREMRANGEBYSCORE. |  | Double |
| **CamelRedis.Increment** (producer) Constant: [`INCREMENT`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#INCREMENT) | The amount that ZINCRBY adds to the score of the member. |  | Double |
| **CamelRedis.WithScore** (producer) Constant: [`WITHSCORE`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#WITHSCORE) | Whether ZRANGE and ZREVRANGE return the members together with their scores, as a Set of ZSetOperations.TypedTuple. If not set or false, they return the members only. |  | Boolean |
| **CamelRedis.Latitude** (producer) Constant: [`LATITUDE`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#LATITUDE) | The latitude of the member that GEOADD adds, and of the center of the area that GEORADIUS searches. |  | Double |
| **CamelRedis.Longitude** (producer) Constant: [`LONGITUDE`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#LONGITUDE) | The longitude of the member that GEOADD adds, and of the center of the area that GEORADIUS searches. |  | Double |
| **CamelRedis.Radius** (producer) Constant: [`RADIUS`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#RADIUS) | The radius in meters of the area that GEORADIUS and GEORADIUSBYMEMBER search. |  | Double |
| **CamelRedis.Path** (producer) Constant: [`PATH`](https://javadoc.io/doc/org.apache.camel/camel-spring-redis/latest/org/apache/camel/component/redis/RedisConstants.html#PATH) | The JSONPath of the values that JSON\_SET, JSON\_GET, JSON\_DEL and JSON\_MERGE work on, such as $.address.city. It starts with $, the root of the document. If not set, they work on the whole document. JSON\_GET returns a JSON array with all the matches when it is set, and the document itself when it is not. |  | String |

## Message Body

The message body at each side of the Spring Redis component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | The message as the serializer reads it: with the default JDK serializer the Java object the publisher serialized, such as the String a PUBLISH of this component sent, with the channel in the CamelRedis.Channel header. A message the serializer cannot read, such as text from redis-cli, is given as its raw bytes: set a StringRedisSerializer as the serializer to receive text. |
| **Producer input** | `any` | The body is not used: the key, the value and the other arguments of the command come from headers, such as CamelRedis.Key and CamelRedis.Value, or CamelRedis.Channel and CamelRedis.Message for PUBLISH. Set CamelRedis.Value from the body to store the body: with the default serializer it must be Serializable, so a stream fails. For JSON\_SET and JSON\_MERGE it is JSON text, which can be a stream. |
| **Producer output** | `unchanged` | The result of the command, which the CamelRedis.Command header can pick instead of the command option: SET, the default, PUBLISH and the other commands without a result keep the body; a Boolean or a number for those that test, count or increment, a Set or a List for those that read several members, a Map for HGETALL, JSON text for JSON\_GET, and the stored object, which can be anything, for GET, HGET, LINDEX, LPOP, RPOP, SPOP and the other commands that read or pop one value: these are not known. These set the body to null when there is no value, such as GET of a missing key. An unknown command, or one the producer does not run, fails.
-   With `command=SET`: `unchanged`
    
-   With `command=SETEX`: `unchanged`
    
-   With `command=MSET`: `unchanged`
    
-   With `command=HSET`: `unchanged`
    
-   With `command=HMSET`: `unchanged`
    
-   With `command=HDEL`: `unchanged`
    
-   With `command=DEL`: `unchanged`
    
-   With `command=PUBLISH`: `unchanged`
    
-   With `command=LSET`: `unchanged`
    
-   With `command=LTRIM`: `unchanged`
    
-   With `command=RENAME`: `unchanged`
    
-   With `command=EXISTS`: `value` (`java.lang.Boolean`)
    
-   With `command=EXPIRE`: `value` (`java.lang.Boolean`)
    
-   With `command=SETNX`: `value` (`java.lang.Boolean`)
    
-   With `command=MSETNX`: `value` (`java.lang.Boolean`)
    
-   With `command=HEXISTS`: `value` (`java.lang.Boolean`)
    
-   With `command=SISMEMBER`: `value` (`java.lang.Boolean`)
    
-   With `command=INCR`: `value` (`java.lang.Long`)
    
-   With `command=INCRBY`: `value` (`java.lang.Long`)
    
-   With `command=DECR`: `value` (`java.lang.Long`)
    
-   With `command=DECRBY`: `value` (`java.lang.Long`)
    
-   With `command=LPUSH`: `value` (`java.lang.Long`)
    
-   With `command=RPUSH`: `value` (`java.lang.Long`)
    
-   With `command=LLEN`: `value` (`java.lang.Long`)
    
-   With `command=SADD`: `value` (`java.lang.Long`)
    
-   With `command=SREM`: `value` (`java.lang.Long`)
    
-   With `command=SCARD`: `value` (`java.lang.Long`)
    
-   With `command=HLEN`: `value` (`java.lang.Long`)
    
-   With `command=TTL`: `value` (`java.lang.Long`)
    
-   With `command=PING`: `text` (`java.lang.String`)
    
-   With `command=ECHO`: `text` (`java.lang.String`)
    
-   With `command=HGETALL`: `map`
    
-   With `command=KEYS`: `list`
    
-   With `command=HKEYS`: `list`
    
-   With `command=HVALS`: `list`
    
-   With `command=SMEMBERS`: `list`
    
-   With `command=ZRANGE`: `list`
    
-   With `command=ZREVRANGE`: `list`
    
-   With `command=LRANGE`: `list`
    
-   With `command=MGET`: `list`
    
-   With `command=HMGET`: `list`
    
-   With `command=JSON_SET`: `value` (`java.lang.Boolean`)
    
-   With `command=JSON_MERGE`: `value` (`java.lang.Boolean`)
    
-   With `command=JSON_DEL`: `value` (`java.lang.Long`)
    
-   With `command=JSON_GET`: `text` (`java.lang.String`)
    

Not known when `command` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).