# Set Headers

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sets several headers of the message in one step. For one header, use [Set Header](setHeader-eip.md), which also says more about the names.

## Example

Each value is an [expression](../../../manual/expression.md):

**Java**

```java
from("direct:a")
    .setHeaders(
        "randomNumber", simple("${random(1,100)}"),
        "source", constant("web"))
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <setHeaders>
        <setHeader name="randomNumber">
            <simple>${random(1,100)}</simple>
        </setHeader>
        <setHeader name="source">
            <constant>web</constant>
        </setHeader>
    </setHeaders>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - setHeaders:
            headers:
              - name: randomNumber
                expression:
                  simple:
                    expression: "${random(1,100)}"
              - name: source
                expression:
                  constant:
                    expression: web
        - to:
            uri: direct:b
```

## A Header That Needs Another One

The headers are set one after the other, so the second one can use the first one. Here, `bar` is `true` when `foo` is greater than 10:

**Java**

```java
from("direct:a")
    .setHeaders(
        "foo", simple("${body}"),
        "bar", simple("${header.foo} > 10", Boolean.class))
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <setHeaders>
        <setHeader name="foo">
            <simple>${body}</simple>
        </setHeader>
        <setHeader name="bar">
            <simple resultType="java.lang.Boolean">${header.foo} > 10</simple>
        </setHeader>
    </setHeaders>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - setHeaders:
            headers:
              - name: foo
                expression:
                  simple:
                    expression: "${body}"
              - name: bar
                expression:
                  simple:
                    expression: "${header.foo} > 10"
                    resultType: boolean
        - to:
            uri: direct:b
```

## Headers from a Map

In Java, the headers can come from a `Map`:

_Java-only: headers from a Map_

```java
from("direct:a")
    .setHeaders(Map.of("foo", "ABC", "bar", "XYZ"))
    .to("direct:b");
```

When a header needs the value of another one, the order is important. Use a `LinkedHashMap` then.

## Options

The Set Headers eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **headers** | **Required** Contains the headers to be set. |  | List |

## Message Body

The message body at each side of the Set Headers EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Sets headers: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).