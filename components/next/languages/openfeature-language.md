# OpenFeature

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The OpenFeature language evaluates a feature flag as a boolean predicate, for use in EIP constructs such as `filter()`, `choice()`, and `validate()`.

The expression string is the feature flag key.

-   **Category**: Cloud
-   **Use it as**: Expression or predicate: `language` with the name `openfeature`
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/openfeature.md)
-   **Configure it**: `camel.language.openfeature.*` in `application.properties`, see [the options](#_language_configuration)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-openfeature</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-openfeature-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-openfeature` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (3) | [Language Configuration](#_language_configuration) (1) | [Message Body](#_generated_body)

## Usage

As a predicate, the language evaluates the given flag key as a boolean. As an expression, it gives the value of the flag: the text of a string flag or the `Boolean` of a boolean flag, or the `defaultValue` of the endpoint (`false` unless set) when the flag is missing or is another type, see below. It uses the `openfeature:flags` endpoint by default, inheriting component-level configuration such as `flagsResource` or `host`.

The language does not modify the exchange — it reads targeting context from message headers but does not set any properties or headers itself. This means it is safe to use before a producer `to("openfeature:...")` call without leaking settings.

### Filter

**Java**

```java
from("direct:start")
    .filter().language("openfeature", "enrichment-enabled")
        .to("direct:enrich-order")
    .end();
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            expression:
              language:
                language: openfeature
                expression: enrichment-enabled
            steps:
              - to:
                  uri: direct:enrich-order
```

### Choice

**Java**

```java
from("direct:start")
    .choice()
        .when().language("openfeature", "enrichment-enabled")
            .to("direct:enrich-order")
        .otherwise()
            .to("direct:skip-enrichment")
    .end();
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  language:
                    language: openfeature
                    expression: enrichment-enabled
                steps:
                  - to:
                      uri: direct:enrich-order
            otherwise:
              steps:
                - to:
                    uri: direct:skip-enrichment
```

### Expression with setProperty

The language can also be used as an expression to store the evaluation result in an exchange property. This is a lightweight alternative to the component’s `resultProperty` option — it avoids a full `to()` call and keeps the message body untouched:

**Java**

```java
from("direct:start")
    .setHeader("CamelOpenFeatureTargetingKey", simple("${body[order_id]}"))
    .setProperty("routingAlgorithm").language("openfeature", "new-routing-algorithm")
    .toD("direct:route-${exchangeProperty.routingAlgorithm}");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelOpenFeatureTargetingKey
            expression:
              simple:
                expression: "${body[order_id]}"
        - setProperty:
            name: routingAlgorithm
            expression:
              language:
                language: openfeature
                expression: new-routing-algorithm
        - toD:
            uri: "direct:route-${exchangeProperty.routingAlgorithm}"
```

The `language()` expression defaults to variant (string) evaluation, so the property receives the string variant value directly. A boolean flag is evaluated as a boolean instead, and the property receives a `Boolean`. Number and object flags are not supported: they give the `defaultValue` and log a `TYPE_MISMATCH` warning.

## Evaluation context

The language supports the OpenFeature evaluation context — metadata about the current request such as a user ID or customer tier — so the provider can apply targeting rules. The **targeting key** uniquely identifies the subject of the evaluation (e.g. a user or session) and is used by providers for consistent fractional rollouts.

### Via message headers

Set the targeting key and context attributes as message headers before the language evaluates:

-   `CamelOpenFeatureTargetingKey` (header): sets the targeting key for the evaluation.
    
-   `CamelOpenFeatureEvaluationContext` (header): a `Map<String, Object>` of additional context key-value pairs.
    

**Java**

```java
from("direct:start")
    .setHeader("CamelOpenFeatureTargetingKey", constant("user-123"))
    .setHeader("CamelOpenFeatureEvaluationContext", constant(Map.of("customer_tier", "ENTERPRISE")))
    .filter().language("openfeature", "enrichment-enabled")
        .to("direct:enrich-order")
    .end();
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelOpenFeatureTargetingKey
            expression:
              constant:
                expression: user-123
        - setHeader:
            name: CamelOpenFeatureEvaluationContext
            expression:
              groovy:
                expression: "[customer_tier: 'ENTERPRISE']"
        - filter:
            expression:
              language:
                language: openfeature
                expression: enrichment-enabled
            steps:
              - to:
                  uri: direct:enrich-order
```

In YAML, the Groovy expression `[customer_tier: 'ENTERPRISE']` makes the map of the evaluation context.

### Via createPredicate / createExpression

When building a predicate or expression programmatically, pass the targeting key, context map and evaluation type as positional properties. Both `createPredicate` and `createExpression` accept the same positional properties:

  
| Index | Type | Description |
| --- | --- | --- |
| 0 | `String` | Endpoint URI (default: `openfeature:flags`) |
| 1 | `String` | Targeting key |
| 2 | `Map<String, Object>` | Evaluation context key-value pairs |
| 3 | `String` | Evaluation type: `boolean`, `isEnabled`, or `variant` (default: `boolean` for createPredicate, `variant` for createExpression) |

`createPredicate` defaults to boolean evaluation and returns a `Predicate`:

```java
Predicate enrichmentEnabled = context.resolveLanguage("openfeature").createPredicate(
    "enrichment-enabled",
    new Object[] { null, "user-123", Map.of("customer_tier", "ENTERPRISE") });

from("direct:start")
    .filter(enrichmentEnabled)
        .to("direct:enrich-order")
    .end();
```

`createExpression` defaults to variant (string) evaluation and returns an `Expression`, which gives a `Boolean` for a boolean flag. When called with `evaluate(exchange, Boolean.class)`, it automatically switches to boolean evaluation for that call without affecting other callers:

```java
Expression variant = context.resolveLanguage("openfeature").createExpression(
    "hazmat-compliance-v2",
    new Object[] { null, "order-123", Map.of("customer_tier", "ENTERPRISE") });

Object result = variant.evaluate(exchange, Object.class); // returns String, or Boolean for a boolean flag
```

```java
Expression flag = context.resolveLanguage("openfeature").createExpression("enrichment-enabled");

Boolean result = flag.evaluate(exchange, Boolean.class); // returns Boolean
```

Pass `null` for the endpoint URI to use the default (`openfeature:flags`). Pass `null` for the targeting key or context map when not needed.

## Configuration

The language evaluates against a managed `openfeature:` endpoint. The default endpoint URI is `openfeature:flags`. Configure the component to provide flag definitions:

```properties
camel.component.openfeature.flags-resource = classpath:flags.json
```

Or for a remote flagd service:

```properties
camel.component.openfeature.host = localhost
camel.component.openfeature.port = 8013
```

Or with a custom provider bean:

```properties
camel.component.openfeature.provider = #myFlagProvider
```

## OpenFeature Options

The OpenFeature language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **language** (common) |  | `String` | **Required** The name of the language to use. |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

### Configuring the language

The OpenFeature language itself has the following options, which apply to all its expressions. You set them in a configuration file such as `application.properties`, with the option name after the `camel.language.openfeature.` prefix.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **endpoint** (common) | `openfeature:flags` | `String` | The openfeature endpoint that evaluates the flags. It inherits the camel.component.openfeature settings. |

## Message Body

The message body at each side of the OpenFeature language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | Not read: the expression is the flag key, and the targeting key and the context come from headers. |
| **Expression result** | `text` or `value` | The value of a string flag as text, or of a boolean flag as a Boolean, and the defaultValue of the endpoint as text when the flag is missing or is another type. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).