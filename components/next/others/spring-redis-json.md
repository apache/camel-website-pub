# Spring Redis - JSON Documents

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Spring Redis Component](../spring-redis-component.md)

Redis can keep a JSON document as JSON, and not only as text. Then a command can read or change a part of it.

This needs Redis 8 or later, or an older server with the RedisJSON module 2.0 or later (2.6 for `JSON_MERGE`), such as Redis Stack. The Redis of `camel infra run redis` is older. To try the examples, start Redis 8:

```bash
docker run --rm -p 6379:6379 redis:8
```

## Save and Read a Document

**Java**

```java
from("direct:save-user")
    .setHeader("CamelRedis.Key", simple("user:${header.userId}"))
    .setHeader("CamelRedis.Value", constant("{\"name\": \"Ada\", \"address\": {\"city\": \"London\"}}"))
    .to("spring-redis:localhost:6379?command=JSON_SET&serializer=#text");

from("direct:read-user")
    .setHeader("CamelRedis.Key", simple("user:${header.userId}"))
    .to("spring-redis:localhost:6379?command=JSON_GET&serializer=#text")
    .log("The user is ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:save-user"/>
    <setHeader name="CamelRedis.Key">
      <simple>user:${header.userId}</simple>
    </setHeader>
    <setHeader name="CamelRedis.Value">
      <constant>{"name": "Ada", "address": {"city": "London"}}</constant>
    </setHeader>
    <to uri="spring-redis:localhost:6379?command=JSON_SET&amp;serializer=#text"/>
  </route>
  <route>
    <from uri="direct:read-user"/>
    <setHeader name="CamelRedis.Key">
      <simple>user:${header.userId}</simple>
    </setHeader>
    <to uri="spring-redis:localhost:6379?command=JSON_GET&amp;serializer=#text"/>
    <log message="The user is ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:save-user
      steps:
        - setHeader:
            name: CamelRedis.Key
            expression:
              simple:
                expression: "user:${header.userId}"
        - setHeader:
            name: CamelRedis.Value
            expression:
              constant:
                expression: '{"name": "Ada", "address": {"city": "London"}}'
        - to:
            uri: spring-redis:localhost:6379
            parameters:
              command: JSON_SET
              serializer: "#text"
- route:
    from:
      uri: direct:read-user
      steps:
        - setHeader:
            name: CamelRedis.Key
            expression:
              simple:
                expression: "user:${header.userId}"
        - to:
            uri: spring-redis:localhost:6379
            parameters:
              command: JSON_GET
              serializer: "#text"
        - log:
            message: "The user is ${body}"
```

The bean `text` is a `StringRedisSerializer`, as in the [first example](../spring-redis-component.md#_examples). It is for the key here. Without it, another application does not find the document.

The value is JSON text. Write a `Map` or a Java object as JSON first, such as with `marshal`. A text in JSON needs its quotes: `"Ada"`. Without them, the command fails.

## Work with a Part of a Document

The header `CamelRedis.Path` names a part of the document. It is a [JSONPath](https://redis.io/docs/latest/develop/data-types/json/path/) that starts with `$`:

**Java**

```java
from("direct:move-user")
    .setHeader("CamelRedis.Key", simple("user:${header.userId}"))
    .setHeader("CamelRedis.Path", constant("$.address"))
    .setHeader("CamelRedis.Value", constant("{\"city\": \"Paris\", \"zip\": \"75001\"}"))
    .to("spring-redis:localhost:6379?command=JSON_MERGE&serializer=#text");

from("direct:forget-address")
    .setHeader("CamelRedis.Key", simple("user:${header.userId}"))
    .setHeader("CamelRedis.Path", constant("$.address"))
    .to("spring-redis:localhost:6379?command=JSON_DEL&serializer=#text");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:move-user"/>
    <setHeader name="CamelRedis.Key">
      <simple>user:${header.userId}</simple>
    </setHeader>
    <setHeader name="CamelRedis.Path">
      <constant>$.address</constant>
    </setHeader>
    <setHeader name="CamelRedis.Value">
      <constant>{"city": "Paris", "zip": "75001"}</constant>
    </setHeader>
    <to uri="spring-redis:localhost:6379?command=JSON_MERGE&amp;serializer=#text"/>
  </route>
  <route>
    <from uri="direct:forget-address"/>
    <setHeader name="CamelRedis.Key">
      <simple>user:${header.userId}</simple>
    </setHeader>
    <setHeader name="CamelRedis.Path">
      <constant>$.address</constant>
    </setHeader>
    <to uri="spring-redis:localhost:6379?command=JSON_DEL&amp;serializer=#text"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:move-user
      steps:
        - setHeader:
            name: CamelRedis.Key
            expression:
              simple:
                expression: "user:${header.userId}"
        - setHeader:
            name: CamelRedis.Path
            expression:
              constant:
                expression: "$.address"
        - setHeader:
            name: CamelRedis.Value
            expression:
              constant:
                expression: '{"city": "Paris", "zip": "75001"}'
        - to:
            uri: spring-redis:localhost:6379
            parameters:
              command: JSON_MERGE
              serializer: "#text"
- route:
    from:
      uri: direct:forget-address
      steps:
        - setHeader:
            name: CamelRedis.Key
            expression:
              simple:
                expression: "user:${header.userId}"
        - setHeader:
            name: CamelRedis.Path
            expression:
              constant:
                expression: "$.address"
        - to:
            uri: spring-redis:localhost:6379
            parameters:
              command: JSON_DEL
              serializer: "#text"
```

  
| Command | What it does with a path | The new body |
| --- | --- | --- |
| `JSON_GET` | Reads all values that the path finds | Always a JSON array, such as `["Ada"]` for `$.name`, and `[]` when there is none |
| `JSON_SET` | Replaces the value at the path | `true`, or `false` when the path has no place in the document. Redis does not make the parents of a path |
| `JSON_MERGE` | Adds and replaces the fields that your value has, and deletes those that are `null` in it | The same as `JSON_SET` |
| `JSON_DEL` | Deletes the values that the path finds | How many values were deleted |

Without a path, a command works on the whole document. `JSON_GET` then returns the document itself, or `null` when the key does not exist.

## Good to Know

-   `EXISTS`, `EXPIRE` and `DEL` also work on a document.
    
-   A key that `SET` has written is not a JSON document, so `JSON_GET` fails for it.
    
-   In a Spring transaction, with a `redisTemplate` that supports it, the commands that write are sent at the end. So they have no result yet, and the body stays as it is. `JSON_GET` still returns the old document.