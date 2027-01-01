# Validate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Checks a message before the route works with it. When it is not valid, the route stops with an error.

## Example

The condition is a [predicate](../../../manual/predicate.md), here in [Simple](../languages/simple-language.md):

**Java**

```java
from("direct:order")
    .validate(simple("${header.amount} > 0"))
    .to("direct:next");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <validate>
    <simple>${header.amount} > 0</simple>
  </validate>
  <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - validate:
            expression:
              simple:
                expression: "${header.amount} > 0"
        - to:
            uri: direct:next
```

A regular expression can check the body, here for lines such as `ABC-1234`:

**Java**

```java
from("direct:line")
    .validate(simple("${body} regex '[A-Z]{3}-[0-9]{4}'"))
    .to("direct:next");
```

**XML**

```xml
<route>
  <from uri="direct:line"/>
  <validate>
    <simple>${body} regex '[A-Z]{3}-[0-9]{4}'</simple>
  </validate>
  <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:line
      steps:
        - validate:
            expression:
              simple:
                expression: "${body} regex '[A-Z]{3}-[0-9]{4}'"
        - to:
            uri: direct:next
```

## When the Message Is Not Valid

The message fails with a `PredicateValidationException`, and the [error handler](../../../manual/error-handler.md) of the route handles it. A web service can answer with the status 400, _Bad Request_:

**Java**

```java
onException(PredicateValidationException.class)
    .handled(true)
    .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(400))
    .setBody(constant("The amount must be greater than 0"));

from("platform-http:/order")
    .validate(simple("${header.amount} > 0"))
    .to("direct:next");
```

**XML**

```xml
<camel>

  <routeConfiguration>
    <onException>
      <exception>org.apache.camel.support.processor.PredicateValidationException</exception>
      <handled>
        <constant>true</constant>
      </handled>
      <setHeader name="CamelHttpResponseCode">
        <constant>400</constant>
      </setHeader>
      <setBody>
        <constant>The amount must be greater than 0</constant>
      </setBody>
    </onException>
  </routeConfiguration>

  <route>
    <from uri="platform-http:/order"/>
    <validate>
      <simple>${header.amount} > 0</simple>
    </validate>
    <to uri="direct:next"/>
  </route>

</camel>
```

**YAML**

```yaml
- onException:
    exception:
      - org.apache.camel.support.processor.PredicateValidationException
    handled:
      constant:
        expression: "true"
    steps:
      - setHeader:
          name: CamelHttpResponseCode
          expression:
            constant:
              expression: "400"
      - setBody:
          expression:
            constant:
              expression: The amount must be greater than 0
- route:
    from:
      uri: platform-http:/order
      steps:
        - validate:
            expression:
              simple:
                expression: "${header.amount} > 0"
        - to:
            uri: direct:next
```

To fail with an exception of your own, write a class that implements `PredicateExceptionFactory`, and give the name of the bean as `predicateExceptionFactory`.

## Other Ways to Check a Message

 
| Use | When |
| --- | --- |
| [Filter](filter-eip.md) | A message that does not match is not an error, and is only left out |
| [JSON Schema Validator](../json-validator-component.md), [Validator](../validator-component.md) | You have a schema for the JSON or XML document |
| [Bean Validator](../bean-validator-component.md) | The body is a Java object with annotations such as `@NotNull` |

## Options

The Validate eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The predicate expression to validate against the current message. If the predicate returns false, a PredicateValidationException is thrown. |  | ExpressionDefinition |
| **predicateExceptionFactory** | Reference to a custom PredicateExceptionFactory for creating the exception when validation fails. By default Camel throws PredicateValidationException. |  | PredicateExceptionFactory |

## Message Body

The message body at each side of the Validate EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Fails the exchange when the predicate does not match: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).