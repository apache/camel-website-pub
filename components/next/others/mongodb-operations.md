# MongoDB - Operations

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to MongoDB Component](../mongodb-component.md)

Each operation with an example. The documents, queries and changes are JSON here, which works in Java, XML and YAML. In Java, you can also use the builders of MongoDB.

## Read

### The First One That Matches

`findOneByQuery` returns one document, or `null`. With an order, it is for example the newest one:

**Java**

```java
from("direct:newest")
    .setHeader("CamelMongoDbSortBy", constant("{\"_id\": -1}"))
    .setBody(constant("{\"customer\": \"anna\"}"))
    .to("mongodb:shop?database=shop&collection=orders"
        + "&operation=findOneByQuery")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:newest"/>
  <setHeader name="CamelMongoDbSortBy">
    <constant>{"_id": -1}</constant>
  </setHeader>
  <setBody>
    <constant>{"customer": "anna"}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=findOneByQuery"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:newest
      steps:
        - setHeader:
            name: CamelMongoDbSortBy
            expression:
              constant:
                expression: '{"_id": -1}'
        - setBody:
            expression:
              constant:
                expression: '{"customer": "anna"}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: findOneByQuery
        - log:
            message: "${body}"
```

### All That Match

`findAll` returns a list. The header `CamelMongoDbResultPageSize` has the number of documents. See the example in [Find Documents](../mongodb-component.md#_find_documents). In Java, with the builders:

_Java-only: the builders of MongoDB_

```java
from("direct:find")
    .setHeader("CamelMongoDbCriteria", constant(Filters.and(Filters.eq("customer", "anna"), Filters.gt("qty", 1))))
    .setHeader("CamelMongoDbSortBy", constant(Sorts.descending("_id")))
    .setHeader("CamelMongoDbFieldsProjection", constant(Projections.include("customer", "qty")))
    .to("mongodb:shop?database=shop&collection=orders&operation=findAll")
    .log("${body}");
```

### Many Documents

`findAll` and `aggregate` load all documents into memory. For a large result, use `outputType=MongoIterable` with [Split](../eips/split-eip.md), and `streaming`. Then only a few are in memory at a time:

**Java**

```java
from("direct:report")
    .setBody(constant("{}"))
    .setHeader("CamelMongoDbBatchSize", constant(100))
    .to("mongodb:shop?database=shop&collection=orders&operation=findAll&outputType=MongoIterable")
    .split(body()).streaming()
        .log("${body}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:report"/>
  <setBody>
    <constant>{}</constant>
  </setBody>
  <setHeader name="CamelMongoDbBatchSize">
    <constant resultType="int">100</constant>
  </setHeader>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=findAll&amp;outputType=MongoIterable"/>
  <split streaming="true">
    <simple>${body}</simple>
    <log message="${body}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:report
      steps:
        - setBody:
            expression:
              constant:
                expression: "{}"
        - setHeader:
            name: CamelMongoDbBatchSize
            expression:
              constant:
                expression: "100"
                resultType: int
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: findAll
              outputType: MongoIterable
        - split:
            expression:
              simple:
                expression: "${body}"
            streaming: true
            steps:
              - log:
                  message: "${body}"
```

### Count

`count` returns the number of documents that match, as a `Long`. With `{}` as the query, it is all of them:

**Java**

```java
from("direct:count")
    .setBody(constant("{\"customer\": \"anna\"}"))
    .to("mongodb:shop?database=shop&collection=orders&operation=count")
    .log("${body} orders");
```

**XML**

```xml
<route>
  <from uri="direct:count"/>
  <setBody>
    <constant>{"customer": "anna"}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=count"/>
  <log message="${body} orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:count
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"customer": "anna"}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: count
        - log:
            message: "${body} orders"
```

### The Values of a Field

`findDistinct` returns each value of a field once. The name of the field is in a header, and the body can have a query:

**Java**

```java
from("direct:customers")
    .setHeader("CamelMongoDbDistinctQueryField", constant("customer"))
    .setBody(constant("{}"))
    .to("mongodb:shop?database=shop&collection=orders"
        + "&operation=findDistinct")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:customers"/>
  <setHeader name="CamelMongoDbDistinctQueryField">
    <constant>customer</constant>
  </setHeader>
  <setBody>
    <constant>{}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=findDistinct"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:customers
      steps:
        - setHeader:
            name: CamelMongoDbDistinctQueryField
            expression:
              constant:
                expression: customer
        - setBody:
            expression:
              constant:
                expression: "{}"
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: findDistinct
        - log:
            message: "${body}"
```

### Calculate with a Pipeline

`aggregate` takes a list of stages, where each one works on the result of the one before. This is the number of orders for each customer:

**Java**

```java
from("direct:top")
    .setBody(constant("[{\"$group\": {\"_id\": \"$customer\", \"orders\": {\"$sum\": 1}}}, {\"$sort\": {\"orders\": -1}}]"))
    .to("mongodb:shop?database=shop&collection=orders&operation=aggregate")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:top"/>
  <setBody>
    <constant>[{"$group": {"_id": "$customer", "orders": {"$sum": 1}}}, {"$sort": {"orders": -1}}]</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=aggregate"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:top
      steps:
        - setBody:
            expression:
              constant:
                expression: '[{"$group": {"_id": "$customer", "orders": {"$sum": 1}}}, {"$sort": {"orders": -1}}]'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: aggregate
        - log:
            message: "${body}"
```

_Java-only: the builders of MongoDB_

```java
List<Bson> stages = List.of(
        Aggregates.group("$customer", Accumulators.sum("orders", 1)),
        Aggregates.sort(Sorts.descending("orders")));
from("direct:top")
    .setBody(constant(stages))
    .to("mongodb:shop?database=shop&collection=orders&operation=aggregate")
    .log("${body}");
```

## Write

### Add Documents

`insert` adds the document in the body. With a JSON array or a list, it adds all of them. The header `CamelMongoOid` has the new `_id`, or a list of them:

**Java**

```java
from("direct:insert")
    .setBody(constant("[{\"_id\": \"o1\", \"customer\": \"bo\", \"qty\": 1}, {\"_id\": \"o2\", \"customer\": \"carl\", \"qty\": 5}]"))
    .to("mongodb:shop?database=shop&collection=orders&operation=insert")
    .log("Added ${header.CamelMongoOid}");
```

**XML**

```xml
<route>
  <from uri="direct:insert"/>
  <setBody>
    <constant>[{"_id": "o1", "customer": "bo", "qty": 1}, {"_id": "o2", "customer": "carl", "qty": 5}]</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=insert"/>
  <log message="Added ${header.CamelMongoOid}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:insert
      steps:
        - setBody:
            expression:
              constant:
                expression: '[{"_id": "o1", "customer": "bo", "qty": 1}, {"_id": "o2", "customer": "carl", "qty": 5}]'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: insert
        - log:
            message: "Added ${header.CamelMongoOid}"
```

Without an `_id`, MongoDB makes one. When there is a document with this `_id` already, the step fails.

### Replace or Add a Document

`save` replaces the whole document with the same `_id`. When there is none, or your document has no `_id`, it is added:

**Java**

```java
from("direct:save")
    .setBody(constant("{\"_id\": \"o1\", \"customer\": \"bo\", \"qty\": 2}"))
    .to("mongodb:shop?database=shop&collection=orders&operation=save");
```

**XML**

```xml
<route>
  <from uri="direct:save"/>
  <setBody>
    <constant>{"_id": "o1", "customer": "bo", "qty": 2}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=save"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:save
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"_id": "o1", "customer": "bo", "qty": 2}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: save
```

Fields that are not in your document are gone after that. It takes one document, and no list.

### Change Fields

`update` needs a query and the changes. See the example in [Change Documents](../mongodb-component.md#_change_documents), with the query in a header. You can also put both in the body, as a list. The query is first:

**Java**

```java
from("direct:update")
    .setHeader("CamelMongoDbMultiUpdate", constant("true"))
    .setBody(constant("[{\"status\": \"new\"}, {\"$set\": {\"status\": \"sent\"}}]"))
    .to("mongodb:shop?database=shop&collection=orders&operation=update")
    .log("${header.CamelMongoDbRecordsMatched} found, ${header.CamelMongoDbRecordsAffected} changed");
```

**XML**

```xml
<route>
  <from uri="direct:update"/>
  <setHeader name="CamelMongoDbMultiUpdate">
    <constant>true</constant>
  </setHeader>
  <setBody>
    <constant>[{"status": "new"}, {"$set": {"status": "sent"}}]</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=update"/>
  <log message="${header.CamelMongoDbRecordsMatched} found, ${header.CamelMongoDbRecordsAffected} changed"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:update
      steps:
        - setHeader:
            name: CamelMongoDbMultiUpdate
            expression:
              constant:
                expression: true
        - setBody:
            expression:
              constant:
                expression: '[{"status": "new"}, {"$set": {"status": "sent"}}]'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: update
        - log:
            message: "${header.CamelMongoDbRecordsMatched} found, ${header.CamelMongoDbRecordsAffected} changed"
```

The changes need an [update operator](https://www.mongodb.com/docs/manual/reference/mql/update/), such as `$set` or `$inc`.

> **Note**
> A header `CamelMongoDbCriteria` from an earlier step counts too. So remove it, or set it again, before an update. This is easy to forget after `enrich`, when your aggregation strategy copies the headers.

### Delete Documents

`remove` deletes all documents that match the query in the body:

**Java**

```java
from("direct:remove")
    .setBody(constant("{\"status\": \"sent\"}"))
    .to("mongodb:shop?database=shop&collection=orders&operation=remove")
    .log("${header.CamelMongoDbRecordsAffected} deleted");
```

**XML**

```xml
<route>
  <from uri="direct:remove"/>
  <setBody>
    <constant>{"status": "sent"}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=remove"/>
  <log message="${header.CamelMongoDbRecordsAffected} deleted"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:remove
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"status": "sent"}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: remove
        - log:
            message: "${header.CamelMongoDbRecordsAffected} deleted"
```

> **Warning**
> With `{}` as the query, all documents are deleted.

### Change One and Return It

These operations change or delete the first document that matches, and return it in one step. So two instances of your application never get the same one. This route takes the oldest new order:

**Java**

```java
from("direct:next")
    .setHeader("CamelMongoDbCriteria", constant("{\"status\": \"new\"}"))
    .setHeader("CamelMongoDbSortBy", constant("{\"_id\": 1}"))
    .setBody(constant("{\"$set\": {\"status\": \"work\"}}"))
    .to("mongodb:shop?database=shop&collection=orders"
        + "&operation=findOneAndUpdate")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:next"/>
  <setHeader name="CamelMongoDbCriteria">
    <constant>{"status": "new"}</constant>
  </setHeader>
  <setHeader name="CamelMongoDbSortBy">
    <constant>{"_id": 1}</constant>
  </setHeader>
  <setBody>
    <constant>{"$set": {"status": "work"}}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=findOneAndUpdate"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:next
      steps:
        - setHeader:
            name: CamelMongoDbCriteria
            expression:
              constant:
                expression: '{"status": "new"}'
        - setHeader:
            name: CamelMongoDbSortBy
            expression:
              constant:
                expression: '{"_id": 1}'
        - setBody:
            expression:
              constant:
                expression: '{"$set": {"status": "work"}}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: findOneAndUpdate
        - log:
            message: "${body}"
```

  
| Operation | Body | Query |
| --- | --- | --- |
| `findOneAndUpdate` | The changes | The header `CamelMongoDbCriteria`, or a list in the body as with `update` |
| `findOneAndReplace` | The new document | The header `CamelMongoDbCriteria` |
| `findOneAndDelete` | The query | The body |

The body is then the document as it was before, or `null` when none matches. These headers change that:

 
| Header | What it does |
| --- | --- |
| `CamelMongoDbReturnDocumentType` | `AFTER` returns the document after the change |
| `CamelMongoDbUpsert` | `true` adds a document when none matches |
| `CamelMongoDbSortBy` | Which one is the first |
| `CamelMongoDbFieldsProjection` | Only some fields |
| `CamelMongoDbOperationOption` | An object with all options, such as `FindOneAndUpdateOptions` in Java. Then the four headers above are not used |

### Many Writes at Once

`bulkWrite` sends different writes together. The body is a list of `WriteModel`, so it is for Java:

_Java-only: the builders of MongoDB_

```java
from("direct:bulk")
    .process(e -> e.getMessage().setBody(List.of(
            new InsertOneModel<>(new Document("_id", "o3").append("customer", "dora")),
            new UpdateOneModel<>(Filters.eq("_id", "o1"), Updates.set("status", "sent")),
            new DeleteOneModel<>(Filters.eq("_id", "o2")))))
    .to("mongodb:shop?database=shop&collection=orders&operation=bulkWrite")
    .log("${body.insertedCount} added, ${body.modifiedCount} changed, ${body.deletedCount} deleted");
```

The writes run in this order, and stop at the first error. With the header `CamelMongoDbBulkOrdered` set to `false`, the others still run after an error, in any order.

## Ask the Database

`getDbStats` and `getColStats` return figures such as the number of documents and their size. `command` runs any [command](https://www.mongodb.com/docs/manual/reference/command/) of MongoDB. They return one document:

**Java**

```java
from("direct:admin")
    .to("mongodb:shop?database=shop&collection=orders"
        + "&operation=getColStats")
    .log("${body[count]} documents, ${body[size]} bytes")
    .setBody(constant("{\"buildInfo\": 1}"))
    .to("mongodb:shop?database=shop&operation=command")
    .log("MongoDB ${body[version]}");
```

**XML**

```xml
<route>
  <from uri="direct:admin"/>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=getColStats"/>
  <log message="${body[count]} documents, ${body[size]} bytes"/>
  <setBody>
    <constant>{"buildInfo": 1}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;operation=command"/>
  <log message="MongoDB ${body[version]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:admin
      steps:
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: getColStats
        - log:
            message: "${body[count]} documents, ${body[size]} bytes"
        - setBody:
            expression:
              constant:
                expression: '{"buildInfo": 1}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              operation: command
        - log:
            message: "MongoDB ${body[version]}"
```

## Another Collection for Each Message

With `dynamicity=true`, the headers `CamelMongoDbDatabase` and `CamelMongoDbCollection` say where the step works:

**Java**

```java
from("direct:archive")
    .setHeader("CamelMongoDbCollection", constant("archive"))
    .setBody(constant("{\"customer\": \"anna\"}"))
    .to("mongodb:shop?database=shop&collection=orders&operation=insert"
        + "&dynamicity=true");
```

**XML**

```xml
<route>
  <from uri="direct:archive"/>
  <setHeader name="CamelMongoDbCollection">
    <constant>archive</constant>
  </setHeader>
  <setBody>
    <constant>{"customer": "anna"}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=insert&amp;dynamicity=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:archive
      steps:
        - setHeader:
            name: CamelMongoDbCollection
            expression:
              constant:
                expression: archive
        - setBody:
            expression:
              constant:
                expression: '{"customer": "anna"}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: insert
              dynamicity: true
```

Without this option, the two headers are ignored. But the header `CamelMongoDbOperation` always changes the operation. So do not let a sender set headers with the name `CamelMongoDb*`.

To make an index in each of these collections, set the option `collectionIndex`, such as to `{"customer": 1}`.

## What the Body Can Be

Camel converts these for you:

 
| The body is | It becomes |
| --- | --- |
| A text, a file or a stream with a JSON object | A `Document` |
| A text with a JSON array | A list of documents |
| A `Map` | A `Document` |
| A text with 24 hex digits, with `convertBodyTo` | An `ObjectId` |

JSON can have the types of MongoDB, such as `{"$oid": "..."}` and `{"$date": "..."}`, see [Extended JSON](https://www.mongodb.com/docs/manual/reference/mongodb-extended-json/).