# Marshal

The [Marshal](#) and [Unmarshal](unmarshal-eip.md) EIPs are used for [Message Transformation](message-translator.md).

![A translator receives an incoming message and sends on the same data in another format](_images/eip/MessageTranslator.gif)

Camel has support for message transformation using several techniques. One such technique is [Data Formats](../../4.22.x/dataformats/index.md), where marshal and unmarshal come from.

So in other words, the [Marshal](#) and [Unmarshal](unmarshal-eip.md) EIPs are used with [Data Formats](../dataformats/index.md).

-   `marshal`: transforms the message body (such as Java object) into a binary or textual format, ready to be wired over the network.
    
-   `unmarshal`: transforms data in some binary or textual format (such as received over the network) into a Java object; or some other representation according to the data format being used.
    

## Example

The following example sends an order as JSON to a JMS queue. The message body is an object, such as a Map or a POJO, and `marshal` turns it into JSON text with [Jackson](../dataformats/jackson2-dataformat.md):

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:order")
  .marshal().json(JsonLibrary.Jackson)
  .to("jms:queue:order");
```

```xml
<route>
  <from uri="direct:order"/>
  <marshal><json library="Jackson"/></marshal>
  <to uri="jms:queue:order"/>
</route>
```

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

The next example reads XML files from the inbox/xml directory. Each file is then transformed into Java Objects using [JAXB](../dataformats/jaxb-dataformat.md). Then a [Bean](../bean-component.md) is invoked that takes in the Java object.

Then the reverse operation happens to transform the Java objects back into XML also via JAXB, but using the `marshal` operation. And finally, the message is routed to a [JMS](../jms-component.md) queue.

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:inbox/xml")
  .unmarshal().jaxb("com.acme.order")
  .to("bean:validateOrder")
  .marshal().jaxb("com.acme.order")
  .to("jms:queue:order");
```

```xml
<route>
  <from uri="file:inbox/xml"/>
  <unmarshal><jaxb contextPath="com.acme.order"/></unmarshal>
  <to uri="bean:validateOrder"/>
  <marshal><jaxb contextPath="com.acme.order"/></marshal>
  <to uri="jms:queue:order"/>
</route>
```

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

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:order")
  .to("bean:findOrder")
  .marshal().allowNullBody().json()
  .to("mock:result");
```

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