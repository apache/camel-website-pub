# Set Body

Camel supports the [Message Translator](http://www.enterpriseintegrationpatterns.com/MessageTranslator.html) from the [EIP patterns](enterprise-integration-patterns.md).

![A translator receives an incoming message and sends on the same data in another format](_images/eip/MessageTranslator.gif)

The [Message Translator](message-translator.md) can be done in different ways in Camel:

-   Using [Transform](transform-eip.md) or [Set Body](#) in the DSL
    
-   Calling a [Processor](../../../manual/processor.md) or [bean](../../../manual/bean-integration.md) to perform the transformation
    
-   Using template-based [Components](../index.md), with the template being the source for how the message is translated
    
-   Messages can also be transformed using [Data Format](../../../manual/data-format.md) to marshal and unmarshal messages in different encodings.
    

This page is documenting the first approach by using Set Body EIP.

## Options

The Set Body eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression whose result is used as the new message body. |  | ExpressionDefinition |

## Message Body

The message body at each side of the Set Body EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what its expression reads | 
 |
| **EIP output** | the result of its expression | The result of the expression, in the language of the expression. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Examples

You can use a [Set Body](#) which uses an [Expression](../../../manual/expression.md) to do the transformation:

In the example below, we prepend Hello to the message body using the [Simple](../../4.22.x/languages/simple-language.md) language:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:cheese")
    .setBody(simple("Hello ${body}"))
    .to("log:hello");
```

```xml
<route>
    <from uri="direct:cheese"/>
    <setBody>
        <simple>Hello ${body}</simple>
    </setBody>
    <to uri="log:hello"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:cheese
      steps:
        - setBody:
            expression:
              simple:
                expression: "Hello ${body}"
        - to:
            uri: log:hello
```

## What is the difference between Transform and Set Body?

The Transform EIP always sets the result on the OUT message body.

Set Body sets the result accordingly to the [Exchange Pattern](../../../manual/exchange-pattern.md) on the `Exchange`.