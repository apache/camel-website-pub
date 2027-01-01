# Set Header

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sets a header of the message. Many components read headers, such as `CamelFileName` for the name of a file, and send the others with the message, such as in an HTTP request. For several headers, use [Set Headers](setHeaders-eip.md).

For a value that only this route needs, use a [variable](setVariable-eip.md). It is not sent to other systems.

## Example

The value is an [expression](../../../manual/expression.md), here in [Simple](../languages/simple-language.md):

**Java**

```java
from("direct:a")
    .setHeader("randomNumber", simple("${random(1,100)}"))
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <setHeader name="randomNumber">
        <simple>${random(1,100)}</simple>
    </setHeader>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - setHeader:
            name: randomNumber
            expression:
              simple:
                expression: "${random(1,100)}"
        - to:
            uri: direct:b
```

A fixed value is a [constant](../languages/constant-language.md):

**Java**

```java
from("direct:a")
    .setHeader("myHeader", constant("test"))
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <setHeader name="myHeader">
        <constant>test</constant>
    </setHeader>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - setHeader:
            name: myHeader
            expression:
              constant:
                expression: test
        - to:
            uri: direct:b
```

In Java, you can also write `.setHeader("randomNumber").simple("${random(1,100)}")`.

## Copy a Header

This sets the header `foo` to the value of the header `bar`. When there is no header `bar`, the value is `null`.

**Java**

```java
from("direct:a")
    .setHeader("foo", header("bar"))
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <setHeader name="foo">
        <header>bar</header>
    </setHeader>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - setHeader:
            name: foo
            expression:
              header:
                expression: bar
        - to:
            uri: direct:b
```

## Names of Headers

-   Upper and lower case do not matter: `foo` and `Foo` are the same header.
    
-   Names that start with `Camel` are for Camel. Most components do not send them to other systems, so use other names for your own headers.
    
-   The name can have a Simple expression in it, such as `name-${header.id}`.
    

## Options

The Set Header eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **name** | **Required** Name of message header to set a new value. The simple language can be used to define a dynamic evaluated header name. Otherwise a constant name will be used. |  | String |
| **expression** | **Required** The expression whose result is used as the header value. |  | ExpressionDefinition |

## Message Body

The message body at each side of the Set Header EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Sets a header: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).