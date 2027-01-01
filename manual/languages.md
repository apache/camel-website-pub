# Languages

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A language reads or calculates a value from the message, such as the country of an order. You use it in the places where a route takes an [expression](expression.md) (a value) or a [predicate](predicate.md) (true or false).

## Example

This route uses four languages: _constant_ for the body, _jsonpath_ for the id and in the filter, _jq_ to add up the pieces, and _simple_ in the text of the log:

**Java**

```java
from("timer:orders?repeatCount=1")
    .setBody(constant("{\"id\": \"ORD-1001\", \"country\": \"DK\", \"items\": [{\"sku\": \"A1\", \"qty\": 2}, {\"sku\": \"B7\", \"qty\": 1}]}"))
    .setHeader("orderId", jsonpath("$.id"))
    .setHeader("pieces", jq("[.items[].qty] | add"))
    .filter(jsonpath("$[?(@.country == 'DK')]"))
        .log("${header.orderId}: ${header.pieces} pieces")
    .end();
```

**XML**

```xml
<route>
  <from uri="timer:orders?repeatCount=1"/>
  <setBody>
    <constant>{"id": "ORD-1001", "country": "DK", "items": [{"sku": "A1", "qty": 2}, {"sku": "B7", "qty": 1}]}</constant>
  </setBody>
  <setHeader name="orderId">
    <jsonpath>$.id</jsonpath>
  </setHeader>
  <setHeader name="pieces">
    <jq>[.items[].qty] | add</jq>
  </setHeader>
  <filter>
    <jsonpath>$[?(@.country == 'DK')]</jsonpath>
    <log message="${header.orderId}: ${header.pieces} pieces"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:orders
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"id": "ORD-1001", "country": "DK", "items": [{"sku": "A1", "qty": 2}, {"sku": "B7", "qty": 1}]}'
        - setHeader:
            name: orderId
            expression:
              jsonpath:
                expression: $.id
        - setHeader:
            name: pieces
            expression:
              jq:
                expression: "[.items[].qty] | add"
        - filter:
            expression:
              jsonpath:
                expression: $[?(@.country == 'DK')]
            steps:
              - log:
                  message: "${header.orderId}: ${header.pieces} pieces"
```

```text
ORD-1001: 3 pieces
```

## Which Language

There are more than 25, see the [list of languages](../components/4.22.x/languages/index.md). These are the usual ones:

 
| You need | Language |
| --- | --- |
| Headers, properties, variables, simple comparisons, text with values in it | [simple](../components/4.22.x/languages/simple-language.md), which needs no extra dependency |
| A value from JSON | [jq](../components/4.22.x/languages/jq-language.md) or [jsonpath](../components/4.22.x/languages/jsonpath-language.md) |
| A value from XML | [xpath](../components/4.22.x/languages/xpath-language.md) |
| A few lines of code | [groovy](../components/4.22.x/languages/groovy-language.md) or [python](../components/4.22.x/languages/python-language.md) |
| A Java method | [bean method](../components/4.22.x/languages/bean-language.md) |
| To split a large file by line or by a token | [tokenize](../components/4.22.x/languages/tokenize-language.md) or [xtokenize](../components/4.22.x/languages/xtokenize-language.md) |
| A field of an HL7 message | [hl7terser](../components/4.22.x/languages/hl7terser-language.md) |

The guide [Which one should I use](choosing.md#_reading_a_value_from_a_message) compares those that read JSON and XML, with the dependency of each. [Expression](expression.md) has the rest: the type of the result, what happens when there is no value, and how to keep a long expression in a file.

Template engines, such as Velocity and Freemarker, are components: see [Template Engines](template-engines.md).

## Outside of a Route

Most languages also have [annotations for the parameters](bean-binding.md#_expressions_as_parameters) of a Java method, such as `@Simple`, `@JsonPath` and `@XPath`.

Some languages have options that you can set for all routes in `application.properties`, with `camel.language.` and the name of the language. For example, a message fails when _jsonpath_ does not find the field. With this line, the result is empty instead:

```properties
camel.language.jsonpath.suppressExceptions = true
```

## Your Own Language

This section is for authors of components. A language can use the existing generic `LanguageExpression` without adding a dedicated expression model to Camel core. Register its implementation with `@Language(value = "myLanguage", modelName = "language")` and provide class-level `@Metadata` with `title`, `description`, `label`, and `firstVersion`. The package plugin generates its discovery entry and catalog metadata using the generic model. Existing languages retain their named core models by default.

Use `language("myLanguage", "expression")` in Java, `<language language="myLanguage">` in XML, or the generic `language:` expression in YAML. This registration does not add a native XML element, YAML key or Java builder method for the language. Configure language settings separately through Camel Main’s `camel.language.myLanguage.*` binding or its Language SPI.

The catalog entry describes the generic expression model, not the implementation’s global configuration properties. Downstream generators that derive configuration classes from language model options need separate support for those implementation settings.