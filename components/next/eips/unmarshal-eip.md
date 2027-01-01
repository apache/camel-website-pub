# Unmarshal

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Unmarshal turns text or bytes into a Java object. It is a way to write a [Message Translator](message-translator.md).

![A translator receives an incoming message and sends on the same data in another format](_images/eip/MessageTranslator.gif)

  
| EIP | Goes from | To |
| --- | --- | --- |
| [Marshal](marshal-eip.md) | A Java object, such as a `Map`, a list or an object of your own | Text or bytes, to send or store: JSON, XML, CSV, Avro and so on |
| [Unmarshal](#) | Text or bytes that you received | A Java object |

How this is done depends on the [data format](../dataformats/index.md). Its page has the options, the dependency, and what kind of object it needs or gives.

## Example

The following example reads JSON files from the inbox/json directory. `unmarshal` turns each file into a Map with [Jackson](../dataformats/jackson2-dataformat.md) (a JSON object becomes a Map, a JSON array a List), so the route can read its fields, such as `${body[orderId]}`:

**Java**

```java
from("file:inbox/json")
  .unmarshal().json(JsonLibrary.Jackson)
  .log("Order ${body[orderId]} for customer ${body[customer]}")
  .to("bean:validateOrder");
```

**XML**

```xml
<route>
  <from uri="file:inbox/json"/>
  <unmarshal><json library="Jackson"/></unmarshal>
  <log message="Order ${body[orderId]} for customer ${body[customer]}"/>
  <to uri="bean:validateOrder"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox/json
      steps:
        - unmarshal:
            json:
              library: Jackson
        - log:
            message: "Order ${body[orderId]} for customer ${body[customer]}"
        - to:
            uri: bean:validateOrder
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

Without a body, Unmarshal fails. When `null` is a normal value, set `allowNullBody`: then a message without a body stays as it is, and the route goes on. With `variableReceive`, that variable is set to `null`.

**Java**

```java
from("file:inbox/xml")
  .unmarshal().allowNullBody().jaxb("com.acme.model")
  .to("bean:validateOrder");
```

**XML**

```xml
<route>
    <from uri="file:inbox/xml"/>
    <unmarshal allowNullBody="true">
        <jaxb contextPath="com.acme.model"/>
    </unmarshal>
    <to uri="bean:validateOrder"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox/xml
      steps:
        - unmarshal:
            allowNullBody: true
            jaxb:
              contextPath: com.acme.order
        - to:
            uri: bean:validateOrder
```

## Options

The Unmarshal eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **dataFormatType** | **Required** The data format to use for unmarshalling the message body from a specific format such as JSON, XML, CSV, Avro, Protobuf, etc. back into a Java object. |  | DataFormatDefinition |
| **variableSend** | To use a variable as the source for the message body to send. This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The headers of the current message are still used. |  | String |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **allowNullBody** | Indicates whether null is allowed as value of a body to unmarshall. | false | Boolean |

## Message Body

The message body at each side of the Unmarshal EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what its data format unmarshals | 
With variableSend the variable is sent, and the body is not read.

-   With `variableSend` set: `any`
    





 |
| **EIP output** | what its data format unmarshals to | 

What the data format reads. With variableReceive the result goes into the variable, and the body stays as it was.

-   With `variableReceive` set: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).