# Script

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Runs a script that changes the message, in [Groovy](../languages/groovy-language.md) or another [language](../languages/index.md). Use it for a few lines of code that are not worth a Java class.

## Example

The body is an order as a `Map`. The script adds the total as a header:

**Java**

```java
from("direct:order")
    .script().groovy("""
        def total = body.lines.sum { it.price * it.quantity }
        headers.total = total
        """)
    .to("direct:next");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <script>
    <groovy><![CDATA[
        def total = body.lines.sum { it.price * it.quantity }
        headers.total = total
    ]]></groovy>
  </script>
  <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - script:
            expression:
              groovy:
                expression: |
                  def total = body.lines.sum { it.price * it.quantity }
                  headers.total = total
        - to:
            uri: direct:next
```

In Groovy, a script can use `body`, `headers`, `variables`, `exchange` and `camelContext`. In XML, `CDATA` lets you write `<` and `&` as they are.

## Script, Set Body or Set Header

 
| Use | When |
| --- | --- |
| Script | The script changes the message itself. Its result is dropped, and the body stays. |
| [Set Body](setBody-eip.md) | The result of the script is the new body |
| [Set Header](setHeader-eip.md), [Set Variable](setVariable-eip.md) | The result is a header or a variable |
| [Bean](bean-eip.md) | It is more than a few lines, or you want to test it |

Script is also right for a method that returns nothing, such as a setter. With Set Body, the body would be `null` after it:

**Java**

```java
from("direct:start")
    .script().simple("${body.setStatus('done')}")
    .to("direct:next");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <script>
    <simple>${body.setStatus('done')}</simple>
  </script>
  <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - script:
            expression:
              simple:
                expression: "${body.setStatus('done')}"
        - to:
            uri: direct:next
```

## A Script in Its Own File

Start with `resource:` and `classpath:` or `file:`:

**Java**

```java
from("file:inbox")
    .script().groovy("resource:classpath:scripts/total.groovy")
    .to("direct:next");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <script>
    <groovy>resource:classpath:scripts/total.groovy</groovy>
  </script>
  <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - script:
            expression:
              groovy:
                expression: resource:classpath:scripts/total.groovy
        - to:
            uri: direct:next
```

## Options

The Script eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to evaluate as a script. The script result does not change the message body (use transform instead if that is desired). |  | ExpressionDefinition |

## Message Body

The message body at each side of the Script EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | The EIP does not use the result of the script, but the script can set the body. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).