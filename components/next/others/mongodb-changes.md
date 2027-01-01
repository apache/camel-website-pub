# MongoDB - Read Changes

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to MongoDB Component](../mongodb-component.md)

Get each new, changed or deleted document at once, as a message in your route.

## Which Way

  
|  | Change streams | Tailable cursor |
| --- | --- | --- |
| Option | `consumerType=changeStreams` | `consumerType=tailable`, the default |
| You get | New, changed and deleted documents | Only new documents |
| Needs | A replica set or a sharded cluster | A capped collection, which has a fixed size and loses its oldest documents |

Use change streams, unless you have a capped collection already. For both, the collection must be there when the route starts. And two instances of your application both get all documents. To let only one of them read, use the [Master](../master-component.md) component.

## Change Streams

This route gets each change, with the whole document:

**Java**

```java
from("mongodb:shop?database=shop&collection=orders"
        + "&consumerType=changeStreams&fullDocument=updateLookup")
    .log("${header.CamelMongoDbStreamOperationType} of ${header._id}: ${body}");
```

**XML**

```xml
<route>
  <from uri="mongodb:shop?database=shop&amp;collection=orders&amp;consumerType=changeStreams&amp;fullDocument=updateLookup"/>
  <log message="${header.CamelMongoDbStreamOperationType} of ${header._id}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mongodb:shop
      parameters:
        database: shop
        collection: orders
        consumerType: changeStreams
        fullDocument: updateLookup
      steps:
        - log:
            message: "${header.CamelMongoDbStreamOperationType} of ${header._id}: ${body}"
```

The header `CamelMongoDbStreamOperationType` says what has happened, and `_id` is the id of the document:

 
| Type | The body |
| --- | --- |
| `insert`, `replace` | The whole document |
| `update` | The whole document as it is now, with `fullDocument=updateLookup`. Without this option, it is `null` |
| `delete` | Only the `_id` |
| Others, such as `drop` | `null` |

### Only Some Changes

The option `streamFilter` takes a `$match` stage. The fields of the document are below `fullDocument`:

**Java**

```java
from("mongodb:shop?database=shop&collection=orders"
        + "&consumerType=changeStreams"
        + "&streamFilter={'$match': {'operationType': 'insert', 'fullDocument.customer': 'anna'}}")
    .log("New order of anna: ${body}");
```

**XML**

```xml
<route>
  <from uri="mongodb:shop?database=shop&amp;collection=orders&amp;consumerType=changeStreams&amp;streamFilter={'$match': {'operationType': 'insert', 'fullDocument.customer': 'anna'}}"/>
  <log message="New order of anna: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mongodb:shop
      parameters:
        database: shop
        collection: orders
        consumerType: changeStreams
        streamFilter: "{'$match': {'operationType': 'insert', 'fullDocument.customer': 'anna'}}"
      steps:
        - log:
            message: "New order of anna: ${body}"
```

## Go On After a Restart

> **Warning**
> By default, a change stream starts with the next change. All changes while your application was stopped are lost for it.

![What a change stream reads after a restart. Changes 1 and 2 are read, then your application is stopped, and changes 3 and 4 come. With a repository, the place after change 2 is stored, so after the start, the application reads 3, 4 and 5. Without a repository, it reads only change 5, and 3 and 4 are lost](../_images/mongodb-change-stream.svg)

To read them, store the place in the stream, which is called the resume token. Give the route an `id`, as it is a part of the key:

**Java**

```java
@BindToRegistry("places")
public FileStateRepository places() {
    return FileStateRepository.fileStateRepository(new File("/var/data/places.dat"));
}

@Override
public void configure() {
    from("mongodb:shop?database=shop&collection=orders&consumerType=changeStreams"
            + "&changeStreamTokenRepository=#places").id("new-orders")
        .log("${body}");
}
```

**XML**

```xml
<camel>
  <bean name="places" type="org.apache.camel.support.processor.state.FileStateRepository">
    <properties>
      <property key="fileName" value="/var/data/places.dat"/>
    </properties>
  </bean>
  <route id="new-orders">
    <from uri="mongodb:shop?database=shop&amp;collection=orders&amp;consumerType=changeStreams&amp;changeStreamTokenRepository=#places"/>
    <log message="${body}"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: places
      type: org.apache.camel.support.processor.state.FileStateRepository
      properties:
        fileName: /var/data/places.dat
- route:
    id: new-orders
    from:
      uri: mongodb:shop
      parameters:
        database: shop
        collection: orders
        consumerType: changeStreams
        changeStreamTokenRepository: "#places"
      steps:
        - log:
            message: "${body}"
```

-   **When a message fails**, its place is not stored. But the route goes on, and the place of the next good message is stored. So the failed one is not read again. Use the [Dead Letter Channel](../eips/dead-letter-channel.md) to keep it.
    
-   **Do not stop for too long.** MongoDB keeps its changes only for some time (the oplog). When the place is no longer there, Camel writes a `WARN`, and starts with the next change.
    
-   **When your collection is quiet**, Camel still stores a new place from time to time, as the other collections fill the oplog.
    
-   **To start at a place that you know**, set `changeStreamToken` to the token as JSON. It only counts until a place is stored. To use it again, delete the stored one.
    

### With the Resume EIP

You can also use the [Resume Strategies](../eips/resume-strategies.md) EIP, when your other routes use it too:

_Java-only: the resume strategy of MongoDB_

```java
MongoDbResumeStrategyConfigurationBuilder strategy = MongoDbResumeStrategyConfigurationBuilder.newBuilder()
        .withStateRepository(places)
        .withResumeCache(new CaffeineCache<>(100));

from("mongodb:shop?database=shop&collection=orders&consumerType=changeStreams").id("new-orders")
    .resumable().configuration(strategy)
    .log("${body}");
```

It only gets the places of messages, and not the ones of a quiet collection.

## Capped Collections

A capped collection has a fixed size. When it is full, MongoDB removes the oldest documents. Camel can wait for new documents at its end, like `tail -f` does with a file. Make one in the MongoDB shell:

```javascript
db.createCollection("events", { capped: true, size: 1000000 })
```

MongoDB can close the connection at any time. To go on at the right place, Camel needs a field that is higher in each new document, such as a number or a time. Set its name in `tailTrackIncreasingField`. It must be a field at the top of the document:

**Java**

```java
from("mongodb:shop?database=shop&collection=events"
        + "&tailTrackIncreasingField=seq&persistentTailTracking=true"
        + "&persistentId=new-events")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="mongodb:shop?database=shop&amp;collection=events&amp;tailTrackIncreasingField=seq&amp;persistentTailTracking=true&amp;persistentId=new-events"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mongodb:shop
      parameters:
        database: shop
        collection: events
        tailTrackIncreasingField: seq
        persistentTailTracking: true
        persistentId: new-events
      steps:
        - log:
            message: "${body}"
```

### After a Restart

Without `persistentTailTracking=true`, Camel reads the whole collection again after a restart. With it, the last value is stored in MongoDB.

 
| Option | Description |
| --- | --- |
| `persistentId` | A name for this consumer. Give each one its own |
| `tailTrackDb`, `tailTrackCollection`, `tailTrackField` | Where the value is stored. By default, this is the field `lastTrackingValue` of the collection `camelTailTracking` in the same database |
| `cursorRegenerationDelay` | How long Camel waits before it reads again after MongoDB has closed the connection, by default 1 second |

The value is stored when Camel stops, and each time it reads again. So after a crash, some documents can come twice.

## When the Route Stops

Each consumer has its own thread. When a route stops while MongoDB does not answer, Camel waits up to 10 seconds for this thread. Then it writes a `WARN`, and goes on without it. A message that is in the route is finished first.