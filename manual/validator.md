# Validator

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route can declare the type of data that it takes, and ask Camel to check each message with a _validator_ before the first step. A message that is not valid fails, and the steps of the route can rely on the data.

To check a message at one place in one route, use the [Validate](../components/4.22.x/eips/validate-eip.md) EIP or a component such as [Validator](../components/4.22.x/validator-component.md). Declare a validator when several routes take the same type.

## Example

The validator says how to check the type `xml:Order`. The route declares the type, and turns the validation on:

**Java**

```java
validator()
    .type("xml:Order")
    .withUri("validator:order.xsd");

from("file:shop")
    .inputTypeWithValidate("xml:Order")
    .log("Order: ${body}");
```

**XML**

```xml
<camel>
    <validators>
        <endpointValidator uri="validator:order.xsd" type="xml:Order"/>
    </validators>
    <route>
        <from uri="file:shop"/>
        <inputType urn="xml:Order" validate="true"/>
        <log message="Order: ${body}"/>
    </route>
</camel>
```

**YAML**

```yaml
- validators:
    endpointValidator:
      uri: validator:order.xsd
      type: xml:Order
- route:
    inputType:
      urn: xml:Order
      validate: true
    from:
      uri: file:shop
      steps:
        - log:
            message: "Order: ${body}"
```

> **Important**
> Without `validate`, the validator does not run. In Java, use `inputTypeWithValidate`, and `outputTypeWithValidate` for the message that the route returns.

[Transformer](transformer.md#_example) has a longer example, with a second format that Camel transforms first.

## When a message is not valid

The message fails with an `org.apache.camel.ValidationException`, and the first step does not run. The [error handler](error-handler.md) of the route gets the error, so you can handle it with [onException](exception-clause.md):

**Java**

```java
onException(ValidationException.class)
    .handled(true)
    .to("file:invalid");
```

**XML**

```xml
<onException>
    <exception>org.apache.camel.ValidationException</exception>
    <handled>
        <constant>true</constant>
    </handled>
    <to uri="file:invalid"/>
</onException>
```

**YAML**

```yaml
- onException:
    exception:
      - org.apache.camel.ValidationException
    handled:
      constant:
        expression: "true"
    steps:
      - to:
          uri: file:invalid
```

This is for the `inputType`. When the message that the route returns does not match the `outputType`, the route has ended already. Its error handler does not run, and the caller of the route gets the exception.

When a route asks for validation, and there is no validator for the type, each message fails with `No Validator found for 'xml:Order'`.

## When Camel validates

-   **Input:** after a [transformer](transformer.md), when one was needed, and before the first step.
    
-   **Output:** after the last step and a transformer, when the route did not fail.
    

## Data types

A data type is a name with a scheme, such as `xml:Order` or `java:com.example.Order`, see [Data types](transformer.md#_data_type_format). A validator for `xml:Order` checks only this type. A validator for `xml` checks all types that start with `xml:` and have no validator of their own.

## Kinds of validators

   
| Checks with | Java | XML and YAML | Options |
| --- | --- | --- | --- |
| [A predicate](#_predicate_validator_options) | `withExpression` | `predicateValidator` | An expression in one of the [languages](languages.md) |
| [An endpoint](#_endpoint_validator_options) | `withUri` | `endpointValidator` | `uri`, or `ref` for the id of an endpoint |
| [Your own class](#_custom_validator_options) | `withJava`, `withBean` | `customValidator` | `className`, or `ref` for the id of a bean |

Each validator needs a `type`. In Java, `type(Order.class)` is the type `java:` with the name of the class. In YAML, each validator has its own `- validators:` item.

### Predicate

The message is valid when the predicate is true:

**Java**

```java
validator()
    .type("csv:Order")
    .withExpression(simple("${body} starts with 'id,amount'"));
```

**XML**

```xml
<validators>
    <predicateValidator type="csv:Order">
        <simple>${body} starts with 'id,amount'</simple>
    </predicateValidator>
</validators>
```

**YAML**

```yaml
- validators:
    predicateValidator:
      type: csv:Order
      expression:
        simple:
          expression: "${body} starts with 'id,amount'"
```

### Endpoint

The message is valid when the endpoint does not fail. These components check a message:

-   [Validator](../components/4.22.x/validator-component.md): XML with an XML schema
    
-   [JSON Schema Validator](../components/4.22.x/json-validator-component.md): JSON with a JSON schema
    
-   [Bean Validator](../components/4.22.x/bean-validator-component.md): Java objects with annotations
    

**Java**

```java
validator()
    .type("json:Order")
    .withUri("json-validator:order.schema.json");
```

**XML**

```xml
<validators>
    <endpointValidator uri="json-validator:order.schema.json" type="json:Order"/>
</validators>
```

**YAML**

```yaml
- validators:
    endpointValidator:
      uri: json-validator:order.schema.json
      type: json:Order
```

### Your own class

Extend `org.apache.camel.spi.Validator`, and throw a `ValidationException` when the message is not valid:

```java
public class OrderValidator extends Validator {
    @Override
    public void validate(Message message, DataType type) throws ValidationException {
        if (message.getHeader("orderId") == null) {
            throw new ValidationException(message.getExchange(), "The order has no orderId header");
        }
    }
}
```

**Java**

```java
validator()
    .type("json:Order")
    .withJava(OrderValidator.class);
```

**XML**

```xml
<validators>
    <customValidator className="com.example.OrderValidator" type="json:Order"/>
</validators>
```

**YAML**

```yaml
- validators:
    customValidator:
      className: com.example.OrderValidator
      type: json:Order
```

## See also

-   [Transformer](transformer.md): transform the message to the declared type
    
-   [Validate](../components/4.22.x/eips/validate-eip.md): check a message as a step
    
-   [Error Handling and Validation in the Rest DSL](rest-dsl-validation.md): check the requests of a REST API