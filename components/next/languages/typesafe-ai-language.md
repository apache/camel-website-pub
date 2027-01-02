# TypeSafe AI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write a yes or no question about a message directly into the route, and let [TypeSafe AI](https://docs.typesafe.ai/api) answer it.

-   **Category**: AI
-   **Use it as**: Expression or predicate: `language` with the name `typesafe-ai`
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/typesafe-ai.md)
-   **Configure it**: `camel.language.typesafe-ai.*` in `application.properties`, see [the options](#_language_configuration)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-typesafe-ai</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-typesafe-ai-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-typesafe-ai` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (3) | [Language Configuration](#_language_configuration) (5) | [Message Body](#_generated_body)

## Example

**Java**

```java
from("direct:filter")
    .filter().language("typesafe-ai", "Does this message request a refund?")
    .to("direct:refund-handler");
```

**XML**

```xml
<route>
  <from uri="direct:filter"/>
  <filter>
    <language language="typesafe-ai">Does this message request a refund?</language>
    <to uri="direct:refund-handler"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:filter
      steps:
        - filter:
            expression:
              language:
                language: typesafe-ai
                expression: "Does this message request a refund?"
            steps:
              - to:
                  uri: direct:refund-handler
```

```properties
camel.component.typesafe-ai.api-key = {{env:TYPESAFE_API_KEY}}
```

-   The question works wherever a condition is allowed, for example in Filter, Choice and Validate
    
-   It is about the body, and the body stays as it is
    
-   Each time, the service is asked again, and this costs
    
-   When the service cannot be reached, the message fails. This is never a no
    

For categories and numbers, or several questions in one call, use the [Semantic](semantic-language.md) language or the [component](../typesafe-ai-component.md).

## Settings

```properties
camel.component.typesafe-ai.api-key={{env:TYPESAFE_API_KEY}}
camel.component.typesafe-ai.model=jev-1.13.0
camel.language.typesafe-ai.endpoint=typesafe-ai:refund
camel.language.typesafe-ai.threshold=0.8
camel.language.typesafe-ai.state=${body}
```

With Camel Main, all settings are configurable from properties; no predicate beans are needed. The expression text is only the question, never an endpoint URI or configuration. Credentials and transport settings belong to the component or selected endpoint.

  
| Language property | Default | Meaning |
| --- | --- | --- |
| `endpoint` | `typesafe-ai:default` | URI of the managed TypeSafe AI endpoint. |
| `threshold` | Endpoint `threshold` (`0.5`) | Probability at or above this value matches outside the uncertainty band. |
| `uncertainty` | Endpoint `uncertainty` (`0`) | Half-width of the inclusive band around the threshold; zero disables it. |
| `uncertainty-policy` | Endpoint `uncertaintyPolicy` (`NonMatch`) | `NonMatch` returns false within the band; `Fail` raises `TypeSafeAiUncertainResultException`. |
| `state` | Endpoint `state` (`${body}`) | Simple expression selecting the state to send: text, a Map or a List. For a stream, bytes or another object, use `${bodyAs(String)}`. |

Prefix these properties with `camel.language.typesafe-ai.`. Unset language properties fall back to the selected endpoint’s configuration, which inherits `camel.component.typesafe-ai.*` defaults. Threshold and both uncertainty-band boundaries must lie in \[0,1\]. For example, threshold `0.5` and uncertainty `0.125` make \[0.375, 0.625\] uncertain, including both boundaries.

The catalog entry describes the generic expression model. Spring Boot’s starter generator currently derives language configuration from those model options, so it needs separate support for TypeSafe AI’s `camel.language.typesafe-ai.*` settings. For property configuration through the default `typesafe-ai:default` endpoint, use `camel.component.typesafe-ai.threshold`, `camel.component.typesafe-ai.uncertainty`, `camel.component.typesafe-ai.uncertainty-policy`, and `camel.component.typesafe-ai.state`, alongside the component credentials and transport settings.

## Other Settings for One Question

In a Choice it is a `when` like any other predicate:

```java
from("direct:route").choice()
    .when().language("typesafe-ai", "Does this message request a refund?")
        .to("direct:refund-handler")
    .otherwise().to("direct:general-handler");
```

XML and YAML use the configured language defaults. Java callers needing per-use settings can use the Language SPI. The optional array positions are endpoint, threshold, uncertainty, uncertainty policy, and state. Null entries inherit the language settings; state can be a Simple string or a thread-safe Camel `Expression`.

```java
Predicate refund = context.resolveLanguage("typesafe-ai").createPredicate(
    "Does this message request a refund?",
    new Object[] { "typesafe-ai:refund", 0.8, 0.05, "Fail", "${header.customerText}" });

from("direct:filter").filter(refund).to("direct:refund-handler");
```

Per-use settings take precedence over language properties and endpoint defaults. Camel initializes route predicates and manages their endpoints. Programmatic callers should call `init(context)` before evaluation. Evaluation does not restart a stopped endpoint.

## Results and failures

Each invocation selects fresh state and replaces `CamelTypeSafeAiResult` with the full response `JsonObject`. It clears the property before evaluation, preventing stale results after a failure. An uncertain result remains available when `TypeSafeAiUncertainResultException` is raised. HTTP, timeout and invalid-response failures propagate through Camel’s normal exception handling. They are distinct from a valid non-match. Repeated conditions, loops and redelivery can each make another request; bound them and account for latency and cost.

## TypeSafe AI Options

The TypeSafe AI language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **language** (common) |  | `String` | **Required** The name of the language to use. |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

### Configuring the language

The TypeSafe AI language itself has the following options, which apply to all its expressions. You set them in a configuration file such as `application.properties`, with the option name after the `camel.language.typesafe-ai.` prefix.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **endpoint** (common) | `typesafe-ai:default` | `String` | The typesafe-ai endpoint that evaluates the questions. It inherits the camel.component.typesafe-ai settings. |
| **threshold** (common) |  | `Number` | Inclusive matching threshold. Falls back to the endpoint threshold. |
| **uncertainty** (common) |  | `Number` | Half-width of the inclusive uncertainty band. Falls back to the endpoint uncertainty. |
| **uncertaintyPolicy** (common) |  | `Enum` | 
Whether an uncertain decision is a non-match or fails. Falls back to the endpoint uncertaintyPolicy.

Enum values:

-   NonMatch
    
-   Fail
    





 |
| **state** (common) |  | `String` | Simple expression selecting state to submit. Falls back to the endpoint state expression. |

## Message Body

The message body at each side of the TypeSafe AI language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `text`, `map` or `list` | The state, the body unless the state option selects another: text, or a Map or a List of JSON values. Another body fails: select ${bodyAs(String)}. |
| **Expression result** | `value` (`java.lang.Boolean`) | Whether the Noul probability reaches the threshold. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).