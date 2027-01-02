# Filter

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Only some of the messages are interesting: the orders above 1,000, or the customers with the level gold. The [Message Filter](https://www.enterpriseintegrationpatterns.com/patterns/messaging/Filter.html) from the [EIP patterns](enterprise-integration-patterns.md) lets these messages through.

![Widget and gadget quotes go through a message filter, and only the widget quotes come out](_images/eip/MessageFilter.gif)

In Camel, the filter works like `if (predicate) { ... }` in Java: the steps in the filter run for a message when the predicate is `true`. After the filter, the route goes on with every message.

-   For more than one condition, or an else part, use [Choice](choice-eip.md).
    
-   To drop the messages that you have processed before, use the [Idempotent Consumer](idempotentConsumer-eip.md).
    

## Example

The [Simple](../languages/simple-language.md) language is a good fit for a condition on a header or on the body:

**Java**

```java
from("direct:a")
    .filter(simple("${header.foo} == 'bar'"))
        .to("direct:bar")
    .end()
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <filter>
        <simple>${header.foo} == 'bar'</simple>
        <to uri="direct:bar"/>
    </filter>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.foo} == 'bar'"
            steps:
              - to:
                  uri: direct:bar
        - to:
            uri: direct:b
```

The route above, drawn by Camel:

![Diagram: from direct:a to a filter with direct:bar in it, for messages where header foo is bar, and then every message goes to direct:b](_images/eip/route-filter.png)

The predicate can be in any [language](../languages/index.md), such as [XPath](../languages/xpath-language.md) for XML:

**Java**

```java
from("direct:start").
        filter().xpath("/person[@name='James']").
        to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <filter>
        <xpath>/person[@name='James']</xpath>
        <to uri="mock:result"/>
    </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            expression:
              xpath:
                expression: "/person[@name='James']"
            steps:
              - to:
                  uri: mock:result
```

Or it is a [method of a bean](../languages/bean-language.md), which returns a `boolean`:

**Java**

```java
from("direct:start")
    .filter().method(MyBean.class, "isGoldCustomer")
      .to("mock:gold")
    .end()
    .to("mock:all");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <filter>
        <method beanType="com.foo.MyBean" method="isGoldCustomer"/>
        <to uri="mock:gold"/>
    </filter>
    <to uri="mock:all"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            expression:
              method:
                method: isGoldCustomer
                beanType: com.foo.MyBean
            steps:
              - to:
                  uri: mock:gold
        - to:
            uri: mock:all
```

_Java-only: the bean_

```java
public class MyBean {

    public boolean isGoldCustomer(@Header("level") String level) {
        return "gold".equals(level);
    }
}
```

## Stopping After the Filter

The filter is only about the steps in it. In the last example, a gold customer goes to `mock:gold` and then to `mock:all`. All others go to `mock:all` only.

When the messages in the filter must not go on, end the filter with a [Stop](stop-eip.md). Now a gold customer goes to `mock:gold` only:

**Java**

```java
from("direct:start")
    .filter().method(MyBean.class, "isGoldCustomer")
      .to("mock:gold")
      .stop()
    .end()
    .to("mock:all");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <filter>
        <method beanType="com.foo.MyBean" method="isGoldCustomer"/>
        <to uri="mock:gold"/>
        <stop/>
    </filter>
    <to uri="mock:all"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            expression:
              method:
                method: isGoldCustomer
                beanType: com.foo.MyBean
            steps:
              - to:
                  uri: mock:gold
              - stop: {}
        - to:
            uri: mock:all
```

When it is the other way round, and only the messages in the filter must go on, put all the next steps in the filter.

## Did the Message Match?

A later step may want to know if the message matched. Give the name of an exchange property as `statusPropertyName`, and the filter stores the result there, `true` or `false`:

**Java**

```java
from("direct:start")
    .filter().method(MyBean.class, "isGoldCustomer").statusPropertyName("gold")
      .to("mock:gold")
    .end()
    .to("mock:all");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <filter statusPropertyName="gold">
        <method beanType="com.foo.MyBean" method="isGoldCustomer"/>
        <to uri="mock:gold"/>
    </filter>
    <to uri="mock:all"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            statusPropertyName: gold
            expression:
              method:
                method: isGoldCustomer
                beanType: com.foo.MyBean
            steps:
              - to:
                  uri: mock:gold
        - to:
            uri: mock:all
```

Here, `mock:all` gets every message with the exchange property `gold`. In Simple, that is `${exchangeProperty.gold}`.

## Options

The Filter eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The predicate expression to evaluate. Messages where the predicate returns false are filtered out and not routed further. |  | ExpressionDefinition |
| **statusPropertyName** | Name of an exchange property to store whether the filter predicate matched or not. The value is stored as a boolean. |  | String |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Filter EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with; the body as it was when the predicate does not match. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).