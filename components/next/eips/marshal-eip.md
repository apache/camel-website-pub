# Marshal

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Marshal turns a Java object into text or bytes. It is a way to write a [Message Translator](message-translator.md).

![A translator receives an incoming message and sends on the same data in another format](_images/eip/MessageTranslator.gif)

  
| EIP | Goes from | To |
| --- | --- | --- |
| [Marshal](#) | A Java object, such as a `Map`, a list or an object of your own | Text or bytes, to send or store: JSON, XML, CSV, Avro and so on |
| [Unmarshal](unmarshal-eip.md) | Text or bytes that you received | A Java object |

How this is done depends on the [data format](../dataformats/index.md). Its page has the options, the dependency, and what kind of object it needs or gives.

## Example

The following example sends an order as JSON to a JMS queue. The message body is an object, such as a Map or a POJO, and `marshal` turns it into JSON text with [Jackson](../dataformats/jackson2-dataformat.md):

**Java**

```java
from("direct:order")
  .marshal().json(JsonLibrary.Jackson)
  .to("jms:queue:order");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <marshal><json library="Jackson"/></marshal>
  <to uri="jms:queue:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - marshal:
            json:
              library: Jackson
        - to:
            uri: jms:queue:order
```

Many routes use both. This one reads XML files as Java objects with [JAXB](../dataformats/jaxb-dataformat.md), calls a [bean](../bean-component.md) with the object, and sends it as XML to a [JMS](../jms-component.md) queue:

**Java**

```java
from("file:inbox/xml")
  .unmarshal().jaxb("com.acme.order")
  .to("bean:validateOrder")
  .marshal().jaxb("com.acme.order")
  .to("jms:queue:order");
```

**XML**

```xml
<route>
  <from uri="file:inbox/xml"/>
  <unmarshal><jaxb contextPath="com.acme.order"/></unmarshal>
  <to uri="bean:validateOrder"/>
  <marshal><jaxb contextPath="com.acme.order"/></marshal>
  <to uri="jms:queue:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox/xml
      steps:
        - unmarshal:
            jaxb:
              contextPath: com.acme.order
        - to:
            uri: bean:validateOrder
        - marshal:
            jaxb:
              contextPath: com.acme.order
        - to:
            uri: jms:queue:order
```

## Allow Null Body

By default, a `null` body is marshalled by the data format, and what that gives depends on the data format: JSON gives the text `null`, CSV an empty text. When `null` is a normal value of the body, for example a lookup that found nothing, use the option `allowNullBody` to skip the marshalling: the body then stays `null`.

**Java**

```java
from("direct:order")
  .to("bean:findOrder")
  .marshal().allowNullBody().json()
  .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:order"/>
    <to uri="bean:findOrder"/>
    <marshal allowNullBody="true">
        <json/>
    </marshal>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: bean:findOrder
        - marshal:
            allowNullBody: true
            json: {}
        - to:
            uri: mock:result
```

## Options

The Marshal eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **dataFormatType** | **Required** The data format to use for marshalling the message body into a specific format such as JSON, XML, CSV, Avro, Protobuf, etc. |  | DataFormatDefinition |
| **variableSend** | To use a variable as the source for the message body to send. This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The headers of the current message are still used. |  | String |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **allowNullBody** | Indicates whether a null body is skipped instead of marshalled. By default the data format marshals the null, and what that gives depends on the data format (JSON gives the text null). When true, a null body is not marshalled and the body stays null. | false | Boolean |

## Message Body

The message body at each side of the Marshal EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what its data format marshals | 
With variableSend the variable is sent, and the body is not read.

-   With `variableSend` set: `any`
    





 |
| **EIP output** | what its data format marshals to | 

What the data format writes. With variableReceive the result goes into the variable, and the body stays as it was.

-   With `variableReceive` set: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).