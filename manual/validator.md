# Validator

A validator checks the message against the data type that a route declares as its _Input Type_ or _Output Type_. The validation is declarative: you declare validators for data types, and a route that declares its input or output type with validation turned on is checked automatically.

When the message is not valid, the validator throws an `org.apache.camel.ValidationException`, which the route handles like any other exception, for example with [onException](exception-clause.md). When no validator is declared for the data type, a `ValidationException` is thrown as well.

## Data type format

```text
scheme:name
```

where **scheme** is the type of data model like `java`, `xml` or `json`, and **name** is the individual data type name.

## Supported Validators

 
| Validator | Description |
| --- | --- |
| Predicate Validator | Validate with an Expression or Predicate |
| Endpoint Validator | Validate by forwarding to an Endpoint of a validation component, such as the Validator or Bean Validator component. |
| Custom Validator | Validate with a custom validator class, which must be a subclass of `org.apache.camel.spi.Validator`. |

## Common Options

All validators have the following common option to specify which data type is supported by the validator. `type` must be specified. In Java, `type(MyOrder.class)` declares the data type `java:` with the class name.

 
| Name | Description |
| --- | --- |
| type | Data type to validate |

## Predicate Validator Options

 
| Name | Description |
| --- | --- |
| expression | Expression or Predicate to be used for validation |

Here is an example to specify a validation predicate:

-   Java
    
-   XML
    
-   YAML
    

```java
validator()
    .type("csv:CSVOrder")
    .withExpression(simple("${body} contains '{name:XOrder}'"));
```

```xml
<validators>
    <predicateValidator type="csv:CSVOrder">
        <simple>${body} contains '{name:XOrder}'</simple>
    </predicateValidator>
</validators>
```

```yaml
- validators:
    predicateValidator:
      type: csv:CSVOrder
      expression:
        simple:
          expression: "${body} contains '{name:XOrder}'"
```

## Endpoint Validator Options

 
| Name | Description |
| --- | --- |
| ref | Reference to the Endpoint ID |
| uri | Endpoint URI |

Here is an example to specify endpoint URI in Java DSL:

-   Java
    
-   XML
    
-   YAML
    

```java
validator()
    .type("xml")
    .withUri("validator:xsd/schema.xsd");
```

```xml
<validators>
    <endpointValidator uri="validator:xsd/schema.xsd" type="xml"/>
</validators>
```

```yaml
- validators:
    endpointValidator:
      type: xml
      uri: validator:xsd/schema.xsd
```

Note that the Endpoint Validator just forwards the message to the specified endpoint. In above example, Camel forwards the message to the `validator:` endpoint, which actually is a [Validator component](../components/4.22.x/validator-component.md). You can also use any other validation component, such as the [Bean Validator component](../components/4.22.x/bean-validator-component.md).

## Custom Validator Options

The validator must be an implementation of `org.apache.camel.spi.Validator`

 
| Name | Description |
| --- | --- |
| ref | Reference to the custom Validator bean ID |
| className | Fully qualified class name of the custom Validator class |

Here is an example to specify custom Validator class (use `withBean("myValidator")` in Java to refer to a bean instead):

-   Java
    
-   XML
    
-   YAML
    

```java
validator()
    .type("json")
    .withJava(com.example.MyCustomValidator.class);
```

```xml
<validators>
    <customValidator className="com.example.MyCustomValidator" type="json"/>
</validators>
```

```yaml
- validators:
    customValidator:
      type: json
      className: com.example.MyCustomValidator
```

## Examples

For example to declare the Endpoint Validator which uses validator component to validate `xml:ABCOrder`, we can do as follows:

-   Java
    
-   XML
    
-   YAML
    

```java
validator()
    .type("xml:ABCOrder")
    .withUri("validator:xsd/schema.xsd");
```

```xml
<validators>
    <endpointValidator uri="validator:xsd/schema.xsd" type="xml:ABCOrder"/>
</validators>
```

```yaml
- validators:
    endpointValidator:
      type: xml:ABCOrder
      uri: "validator:xsd/schema.xsd"
```

If you have the following route definition, above validator will be applied when `direct:abc` endpoint receives the message. Note that `inputTypeWithValidate` is used instead of `inputType` in Java DSL, and the `validate` attribute on the inputType declaration is set to `true` in XML DSL:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:abc")
    .inputTypeWithValidate("xml:ABCOrder")
    .log("${body}");
```

```xml
<route>
    <from uri="direct:abc"/>
    <inputType urn="xml:ABCOrder" validate="true"/>
    <log message="${body}"/>
</route>
```

```yaml
- route:
    inputType:
      urn: xml:ABCOrder
      validate: true
    from:
      uri: direct:abc
      steps:
        - log:
            message: "${body}"
```

## See Also

The [Transformer](transformer.md) is a related functionality.