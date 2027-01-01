# Cache

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Keeps the result of its steps, and uses it for the next message with the same key. Use it for steps that are slow or cost money, such as the call of a web service, when their answer does not change for some time.

-   The key is not in the cache: the steps run, and the body after them goes into the cache.
    
-   The key is in the cache: the steps do not run. The body from the cache is the new body.
    

## Example

The route gets a product from a web service, and keeps the answer for 10 minutes:

**Java**

```java
from("direct:product")
    .cache(simple("product-${header.productId}")).ttl("10m")
        .toD("http://product-service/api/product/${header.productId}")
        .convertBodyTo(String.class)
    .end()
    .to("direct:continue");
```

**XML**

```xml
<route>
  <from uri="direct:product"/>
  <cache ttl="10m">
    <simple>product-${header.productId}</simple>
    <toD uri="http://product-service/api/product/${header.productId}"/>
    <convertBodyTo type="String"/>
  </cache>
  <to uri="direct:continue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:product
      steps:
        - cache:
            expression:
              simple:
                expression: "product-${header.productId}"
            ttl: 10m
            steps:
              - toD:
                  uri: "http://product-service/api/product/${header.productId}"
              - convertBodyTo:
                  type: String
        - to:
            uri: direct:continue
```

![Diagram: from direct:start to a cache by product id, with the call of the product service and the conversion in it, and then the step after the cache](_images/eip/route-cache.png)

Without a `ttl`, the entry stays until the application stops, or until you remove it.

## What You Should Know

 
| What | How it works |
| --- | --- |
| The body | Must be text (`String`) or bytes. A stream, such as the answer of an HTTP call, is stored as bytes. With `convertBodyTo` to a `String`, as in the example, it is the same type from the cache and from the service. |
| An object, such as a `Map` | Is not cached. There is a `WARN` in the log, and the steps run each time. Do the `unmarshal` after the cache. |
| Headers | Are not cached. A header that you set in the steps is missing when the body is from the cache. |
| No body (`null`) | Is only cached with `cacheNull`. |
| No key | When the key is `null`, such as for a missing header, the steps run, and nothing is cached. When it is a part of a text, as in `product-${header.productId}`, all messages without the header have the same key. |
| The steps fail | Nothing is cached, and the next message tries again. But when you handle the error in the steps, with a `doCatch` or `onFallback`, the default value that you set there is cached. Put these around the cache instead. |
| Many messages at the same time | When the key is not in the cache yet, the steps run for each of them. |
| The cache has a problem | The steps run, and a `WARN` is in the log. The message does not fail. |

## Where the Entries Are

By default, each Cache EIP has its own store in memory. It has no limit, and it is empty after a restart. To use another store, such as Redis for all nodes of an application, or [memory with a limit](keyValueRepository.md#_memorykeyvaluerepository), make a bean of a [key-value store](keyValueRepository.md), and set its name:

**Java**

```java
CaffeineKeyValueRepository store = new CaffeineKeyValueRepository();
store.setMaximumSize(10_000);
bindToRegistry("productCache", store);

from("direct:product")
    .cache(simple("product-${header.productId}"))
            .ttl("10m").keyValueRepository("productCache")
        .toD("http://product-service/api/product/${header.productId}")
        .convertBodyTo(String.class)
    .end();
```

**XML**

```xml
<camel>

  <bean name="productCache"
        type="org.apache.camel.component.caffeine.processor.CaffeineKeyValueRepository">
    <properties>
      <property key="maximumSize" value="10000"/>
    </properties>
  </bean>

  <route>
    <from uri="direct:product"/>
    <cache ttl="10m" keyValueRepository="productCache">
      <simple>product-${header.productId}</simple>
      <toD uri="http://product-service/api/product/${header.productId}"/>
      <convertBodyTo type="String"/>
    </cache>
  </route>

</camel>
```

**YAML**

```yaml
- beans:
    - name: productCache
      type: org.apache.camel.component.caffeine.processor.CaffeineKeyValueRepository
      properties:
        maximumSize: 10000
- route:
    from:
      uri: direct:product
      steps:
        - cache:
            expression:
              simple:
                expression: "product-${header.productId}"
            ttl: 10m
            keyValueRepository: productCache
            steps:
              - toD:
                  uri: "http://product-service/api/product/${header.productId}"
              - convertBodyTo:
                  type: String
```

> **Caution**
> When there is exactly one such bean, every Cache EIP uses it, also without `keyValueRepository`. Start the key with a text of its own, such as `product-`. Otherwise, a cache of customers can give you a product with the same number.

## Remove an Entry

When you hear that a product has changed, remove it from the cache. The store is a bean, so call its method `delete` with the key:

**Java**

```java
from("jms:topic:product.changes")
    .bean("productCache", "delete('product-${header.productId}')");
```

**XML**

```xml
<route>
  <from uri="jms:topic:product.changes"/>
  <bean ref="productCache" method="delete('product-${header.productId}')"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:topic:product.changes
      steps:
        - bean:
            ref: productCache
            method: "delete('product-${header.productId}')"
```

The method `clear` removes all entries.

## The EIP or a Cache Component?

Use the Cache EIP to keep the result of some steps. Use a component, such as [Caffeine](../caffeine-cache-component.md), [JCache](../jcache-component.md) or [Infinispan](../infinispan-component.md), when a route must put, get or remove entries itself, or must react to a change of an entry.

## Options

The Cache eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** Expression to compute the cache key. Messages with the same key share the cached result. |  | ExpressionDefinition |
| **keyValueRepository** | Sets the reference name of the KeyValueRepository to use as the cache backing store. If not set, a MemoryKeyValueRepository is auto-created. |  | KeyValueRepository |
| **ttl** | Sets the time-to-live for cached entries. Supports duration syntax (e.g. 10m, 1h) or milliseconds. Default: -1 (no expiration). | \-1 | String |
| **cacheNull** | Whether to cache null results. By default, null message bodies are not cached. | false | Boolean |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Cache EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | The body cached for the key, or, on a cache miss, what its steps end with. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## More Information

-   [The key-value stores](keyValueRepository.md), with a table to choose from
    
-   [State Store](../state-store-component.md), for a store that your routes read and write themselves
    
-   [Idempotent Consumer](idempotentConsumer-eip.md), to skip messages that you already had