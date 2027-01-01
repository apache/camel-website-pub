# JPA - Storing and Queries

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to JPA Component](../jpa-component.md)

How to store, find, change and delete entities with `to("jpa:...")`.

## Store

 
| The body is | Use |
| --- | --- |
| An entity | `jpa:com.example.Ticket` |
| A list or an array of entities | `jpa:java.util.List`. All are stored in one transaction |
| Something else, such as JSON or a `Map` | It fails. Make an entity of it first, such as with [Unmarshal](../eips/unmarshal-eip.md) or a bean |

Afterwards, the body is the stored entity, with the id from the database.

**New or changed?** When the id is empty or not in the table yet, a new row is made. Otherwise, the row is changed (`merge`). To only make new rows, and to fail when the id exists, use `usePersist=true`. This is also faster, as JPA does not look for the row first.

To delete the entity in the body, use `remove=true`.

## Find One Entity

The body is the id. Afterwards, it is the entity, or empty (`null`) when there is none:

**Java**

```java
from("direct:find")
    .to("jpa:com.example.Ticket?findEntity=true")
    .log("Found ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:find"/>
  <to uri="jpa:com.example.Ticket?findEntity=true"/>
  <log message="Found ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:find
      steps:
        - to:
            uri: jpa:com.example.Ticket
            parameters:
              findEntity: true
        - log:
            message: "Found ${body}"
```

## Run a Query

The result replaces the body. It is a list, which is empty when nothing is found:

**Java**

```java
from("direct:open")
    .to("jpa:com.example.Ticket?query=select t from Ticket t"
        + " where t.status = 'NEW'")
    .log("${body.size} tickets are open");
```

**XML**

```xml
<route>
  <from uri="direct:open"/>
  <to uri="jpa:com.example.Ticket?query=select t from Ticket t where t.status = 'NEW'"/>
  <log message="${body.size} tickets are open"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:open
      steps:
        - to:
            uri: jpa:com.example.Ticket
            parameters:
              query: "select t from Ticket t where t.status = 'NEW'"
        - log:
            message: "${body.size} tickets are open"
```

 
| Option | What it does |
| --- | --- |
| `query` | A query of JPA, with the names of the class and its fields |
| `namedQuery` | The name of a `@NamedQuery` on the entity |
| `nativeQuery` | The SQL of your database. Add `resultClass` with the entity. Without it, you get a list of arrays with the columns |
| `singleResult=true` | You get the entity, and not a list. The route fails when there is none, or more than one |
| `maximumResults`, `firstResult` | How many rows at most, and which one is the first. You can also set them with the headers `CamelJpaMaximumResults` and `CamelJpaFirstResult` |
| `outputTarget=tickets` | Puts the result into the header `tickets`, and keeps the body |

## Use Values From the Message

Write `:name` in the query, and give the value with `parameters.name`. Never put a value into the text of the query with `toD`. Whoever sends the message could then change your query (_SQL injection_).

**Java**

```java
from("direct:byStatus")
    .to("jpa:com.example.Ticket?query=select t from Ticket t"
        + " where t.status = :status"
        + "&parameters.status=${header.status}");
```

**XML**

```xml
<route>
  <from uri="direct:byStatus"/>
  <to uri="jpa:com.example.Ticket?query=select t from Ticket t where t.status = :status&amp;parameters.status=${header.status}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:byStatus
      steps:
        - to:
            uri: jpa:com.example.Ticket
            parameters:
              query: "select t from Ticket t where t.status = :status"
              parameters.status: "${header.status}"
```

When a value is made in the route, put all values as a `Map` into the header `CamelJpaParameters`. Camel takes them as they are. It ignores this header when the endpoint has `parameters`.

**When you read** with `from`, [Poll](../eips/poll-eip.md) or [Poll Enrich](../eips/pollEnrich-eip.md), `${header.status}` is not replaced, as there is no message yet. Use [Enrich](../eips/enrich-eip.md) with the query instead, as it sends a message. With a dynamic address, Poll Enrich replaces it, but then the value is always text, and `&` and a plus sign in it change the address, unless you write `RAW(${header.status})`.

## Change or Delete Many Rows

Use a query with `update` or `delete`. The body is then the number of changed rows:

**Java**

```java
from("direct:closeAll")
    .to("jpa:com.example.Ticket?query=update Ticket t set t.status = 'DONE' where t.status = 'NEW'")
    .log("${body} tickets are closed");
```

**XML**

```xml
<route>
  <from uri="direct:closeAll"/>
  <to uri="jpa:com.example.Ticket?query=update Ticket t set t.status = 'DONE' where t.status = 'NEW'"/>
  <log message="${body} tickets are closed"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:closeAll
      steps:
        - to:
            uri: jpa:com.example.Ticket
            parameters:
              query: "update Ticket t set t.status = 'DONE' where t.status = 'NEW'"
        - log:
            message: "${body} tickets are closed"
```

With `namedQuery`, also set `useExecuteUpdate=true`, as Camel does not know what is in the query.