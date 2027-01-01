# Claim Check

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route often replaces the message to call a service, and needs the original message again afterwards. The [Claim Check](https://www.enterpriseintegrationpatterns.com/patterns/messaging/StoreInLibrary.html) from the [EIP patterns](enterprise-integration-patterns.md) puts the message aside, and gets it back later. It works like the cloakroom of a theater: you hand in your coat, get a ticket, and fetch the coat with it after the show.

![The data of a message is put in a data store and replaced by a claim check, which is used later to get the data back into the message](_images/eip/StoreInLibrary.gif)

Claim Check keeps the body **and all the headers** of the message, in memory, for as long as the exchange lives.

To keep only the body, or one header, a [variable](../../../manual/variables.md) is simpler: `setVariable` before the call, and `setBody` from the variable after it. Or let the result of the call go to a variable, with `toV` and its `variableReceive`.

## Example

Here, `mock:b` gets the body `Bye World`, and `mock:c` the original message again:

**Java**

```java
from("direct:start")
    .to("mock:a")
    .claimCheck(ClaimCheckOperation.Push)
    .transform().constant("Bye World")
    .to("mock:b")
    .claimCheck(ClaimCheckOperation.Pop)
    .to("mock:c");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="mock:a"/>
  <claimCheck operation="Push"/>
  <transform>
    <constant>Bye World</constant>
  </transform>
  <to uri="mock:b"/>
  <claimCheck operation="Pop"/>
  <to uri="mock:c"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: mock:a
        - claimCheck:
            operation: Push
        - transform:
            expression:
              constant:
                expression: Bye World
        - to:
            uri: mock:b
        - claimCheck:
            operation: Pop
        - to:
            uri: mock:c
```

## Operations

  
| Operation | Needs a key | What it does |
| --- | --- | --- |
| `Push` | No | Puts the message on a stack |
| `Pop` | No | Gets the last message from the stack, and removes it |
| `Set` | Yes | Stores the message with this key. A message with the same key is replaced. |
| `Get` | Yes | Gets the message with this key. It stays there, so you can get it again. |
| `GetAndRemove` | Yes | Gets the message with this key, and removes it |

When there is no message with the key, or nothing on the stack, the message stays as it is, and there is no error.

`Push` and `Pop` are enough for most routes. With a key, you can store more than one message, and get them back in any order. This route gets the message with the key `foo` twice:

**Java**

```java
from("direct:start")
    .to("mock:a")
    .claimCheck(ClaimCheckOperation.Set, "foo")
    .transform().constant("Bye World")
    .to("mock:b")
    .claimCheck(ClaimCheckOperation.Get, "foo")
    .to("mock:c")
    .transform().constant("Hi World")
    .to("mock:d")
    .claimCheck(ClaimCheckOperation.Get, "foo")
    .to("mock:e");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="mock:a"/>
  <claimCheck operation="Set" key="foo"/>
  <transform>
    <constant>Bye World</constant>
  </transform>
  <to uri="mock:b"/>
  <claimCheck operation="Get" key="foo"/>
  <to uri="mock:c"/>
  <transform>
    <constant>Hi World</constant>
  </transform>
  <to uri="mock:d"/>
  <claimCheck operation="Get" key="foo"/>
  <to uri="mock:e"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: mock:a
        - claimCheck:
            operation: Set
            key: foo
        - transform:
            expression:
              constant:
                expression: Bye World
        - to:
            uri: mock:b
        - claimCheck:
            operation: Get
            key: foo
        - to:
            uri: mock:c
        - transform:
            expression:
              constant:
                expression: Hi World
        - to:
            uri: mock:d
        - claimCheck:
            operation: Get
            key: foo
        - to:
            uri: mock:e
```

### A Key From the Message

The key can use the [Simple](../languages/simple-language.md) language. Here, it is in the header `myKey`:

**Java**

```java
from("direct:start")
    .to("mock:a")
    .claimCheck(ClaimCheckOperation.Set, "${header.myKey}")
    .transform().constant("Bye World")
    .to("mock:b")
    .claimCheck(ClaimCheckOperation.Get, "${header.myKey}")
    .to("mock:c")
    .transform().constant("Hi World")
    .to("mock:d")
    .claimCheck(ClaimCheckOperation.Get, "${header.myKey}")
    .to("mock:e");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <to uri="mock:a"/>
    <claimCheck operation="Set" key="${header.myKey}"/>
    <transform>
        <constant>Bye World</constant>
    </transform>
    <to uri="mock:b"/>
    <claimCheck operation="Get" key="${header.myKey}"/>
    <to uri="mock:c"/>
    <transform>
        <constant>Hi World</constant>
    </transform>
    <to uri="mock:d"/>
    <claimCheck operation="Get" key="${header.myKey}"/>
    <to uri="mock:e"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: mock:a
        - claimCheck:
            operation: Set
            key: "${header.myKey}"
        - transform:
            expression:
              constant:
                expression: Bye World
        - to:
            uri: mock:b
        - claimCheck:
            operation: Get
            key: "${header.myKey}"
        - to:
            uri: mock:c
        - transform:
            expression:
              constant:
                expression: Hi World
        - to:
            uri: mock:d
        - claimCheck:
            operation: Get
            key: "${header.myKey}"
        - to:
            uri: mock:e
```

## What You Get Back

`Get`, `GetAndRemove` and `Pop` merge the stored message into the current one:

-   The body is replaced.
    
-   Headers with the same name are replaced, and removed ones come back.
    
-   Headers that are new since then stay.
    

[Attachments](../others/attachments.md) are not stored.

To get only some of it, use the option `filter`.

### The Filter

 
| Filter | What comes back |
| --- | --- |
| Nothing, or `*` | The body and all headers |
| `body` | Only the body |
| `headers` | Only the headers |
| `header:foo` | Only the header `foo` |
| `header:foo*` | Only the headers that start with `foo` |
| `header:(foo|bar)` | Only the headers `foo` and `bar`: this is a regular expression |
| `body,header:foo*` | The body, and the headers that start with `foo` |
| `-body` | Everything but the body |
| `-header:foo` | Everything but the header `foo` |
| `--header:bar*` | Everything. Then all headers that start with `bar` are removed, also the ones of the current message. |

So `-` leaves out, and `--` removes. Do not use `header:` and `-header:` in the same filter.

This route gets the headers `foo` and `bar` back, and keeps the new body:

**Java**

```java
from("direct:start")
    .to("mock:a")
    .claimCheck(ClaimCheckOperation.Push)
    .transform().constant("Bye World")
    .setHeader("foo", constant(456))
    .removeHeader("bar")
    .to("mock:b")
    // only merge in the message headers foo or bar
    .claimCheck(ClaimCheckOperation.Pop, null, "header:(foo|bar)")
    .to("mock:c");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="mock:a"/>
  <claimCheck operation="Push"/>
  <transform>
    <constant>Bye World</constant>
  </transform>
  <setHeader name="foo">
    <constant>456</constant>
  </setHeader>
  <removeHeader name="bar"/>
  <to uri="mock:b"/>
  <!-- only merge in the message headers foo or bar -->
  <claimCheck operation="Pop" filter="header:(foo|bar)"/>
  <to uri="mock:c"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: mock:a
        - claimCheck:
            operation: Push
        - transform:
            expression:
              constant:
                expression: Bye World
        - setHeader:
            name: foo
            expression:
              constant:
                expression: "456"
        - removeHeader:
            name: bar
        - to:
            uri: mock:b
        - claimCheck:
            operation: Pop
            filter: "header:(foo|bar)"
        - to:
            uri: mock:c
```

## Storing the Messages Elsewhere

The messages are in memory, and only this exchange can get them. That is enough to make a message small for a part of the route. To make a message small while it travels through a queue, store the body in a file, a database or an object store such as [AWS S3](../aws2-s3-component.md), and send only its key.

You can also write your own `org.apache.camel.spi.ClaimCheckRepository`. Set an instance of it as the exchange property `CamelClaimCheckRepository` before the first Claim Check of the route.

## Options

The Claim Check eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **operation** | 
**Required** The claim check operation to use. Get=retrieve, GetAndRemove=retrieve and remove, Set=store with key, Push=store on stack, Pop=retrieve from stack.

Enum values:

-   Get
    
-   GetAndRemove
    
-   Set
    
-   Push
    
-   Pop
    





 |  | ClaimCheckOperation |
| **key** | The unique claim check key to use for Get, GetAndRemove, and Set operations. |  | String |
| **filter** | Specifies a filter to control what data gets merged back when using Get or Pop operations. Use body, headers, header:pattern to include only matching data. |  | String |
| **aggregationStrategy** | Reference to a custom AggregationStrategy to use for merging data back from the claim check repository. |  | AggregationStrategy |
| **aggregationStrategyMethodName** | The method name to use when using a POJO as the AggregationStrategy. |  | String |

## Message Body

The message body at each side of the Claim Check EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | Set and Push keep the body; Get, GetAndRemove and Pop give the body that was stored.
-   With `operation=Set`: `unchanged`
    
-   With `operation=Push`: `unchanged`
    
-   With `operation=Get`: `unknown`
    
-   With `operation=GetAndRemove`: `unknown`
    
-   With `operation=Pop`: `unknown`
    

Not known when `aggregationStrategy` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).