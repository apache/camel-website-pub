# Semantic TypeSafe AI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.24**

This is the expert of the [Semantic](../languages/semantic-language.md) language that asks [TypeSafe AI](https://docs.typesafe.ai/api). It answers questions about a text, or about data in a `Map` or `List`.

## Example

**Java**

```java
import static org.apache.camel.semantic.SemanticEvaluationsBuilder.semanticEvaluations;

semanticEvaluations(this)
    .evaluation("urgent").expert("decisions").type("boolean")
        .instructions("Does this message need an answer today?")
    .register();

from("direct:message")
    .filter(simple("${semantic('urgent')}"))
        .to("direct:phone")
    .end();
```

**XML**

```xml
<routes>
  <semantic>
    <evaluation name="urgent" expert="decisions" type="boolean">
      <instructions>Does this message need an answer today?</instructions>
    </evaluation>
  </semantic>
  <route>
    <from uri="direct:message"/>
    <filter>
      <simple>${semantic('urgent')}</simple>
      <to uri="direct:phone"/>
    </filter>
  </route>
</routes>
```

**YAML**

```yaml
- semantic:
    evaluation:
      urgent:
        expert: decisions
        type: boolean
        instructions: Does this message need an answer today?
- route:
    from:
      uri: direct:message
      steps:
        - filter:
            expression:
              simple:
                expression: "${semantic('urgent')}"
            steps:
              - to:
                  uri: direct:phone
```

```properties
camel.beans.decisions = #class:org.apache.camel.component.typesafeai.TypeSafeAiSemanticAdapter
camel.component.typesafe-ai.api-key = {{env:TYPESAFE_API_KEY}}
```

The bean uses the settings of the [TypeSafe AI](../typesafe-ai-component.md) component, such as the model and the time-out. How to ask for a category or a number is on the page of the [Semantic](../languages/semantic-language.md) language.

In Java, you can also bind `new TypeSafeAiSemanticAdapter()` in the registry of Camel.

## Dependency

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-semantic-typesafe-ai</artifactId>
    <version>x.x.x</version>
</dependency>
```

This dependency includes `camel-semantic` and `camel-typesafe-ai`. Configure credentials, base URL, API path, model, timeout and concurrency using [the TypeSafe AI component options](../typesafe-ai-component.md). The adapter keeps its Java class name `org.apache.camel.component.typesafeai.TypeSafeAiSemanticAdapter`.

For the Camel CLI, add the expert dependency explicitly:

```bash
camel run route.yaml --dep=camel-semantic-typesafe-ai
```

## Spring Boot

Keep `org.apache.camel.springboot:camel-typesafe-ai-starter` for the component and TypeSafe AI language auto-configuration, and add the `org.apache.camel:camel-semantic-typesafe-ai` dependency shown above when using the Semantic expert. Use matching Camel and Camel Spring Boot versions. The component starter no longer brings in the Semantic adapter transitively.

Register the expert as a named Spring bean, retaining the name referenced by the evaluations:

```java
import org.apache.camel.component.typesafeai.TypeSafeAiSemanticAdapter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration(proxyBeanMethods = false)
public class ExpertConfiguration {
    @Bean
    public TypeSafeAiSemanticAdapter decisions() {
        return new TypeSafeAiSemanticAdapter();
    }
}
```

The expert uses the component’s `camel.component.typesafe-ai.*` configuration. No dedicated Semantic starter is required, and adding the expert dependency does not automatically select an expert.

## The exact rules

The rest of the page is for looking up.

Its static expert contract exposes `boolean`, `choice` and `score` operations. The adapter requires instructions and validates the supplied criteria or score levels before transport is initialized. For Boolean evaluations it applies the requested `threshold`, `uncertainty` and `uncertaintyPolicy` once and returns both the typed verdict and the provider probability. Omitted policy parameters use this adapter’s defaults: threshold `0.5`, no uncertainty band, and failure for uncertain results. The semantic runtime validates the result and does not apply a second policy. Named boolean, choice and score evaluations use the common contract and inherit the TypeSafe AI component’s credentials, model and transport settings without requiring a TypeSafe AI endpoint in the route.

## Supported input

The expert accepts a `String`, `Map` or `List`. Structured state may contain nested maps and lists, strings, finite numbers, booleans and null values; object keys must be strings. Text parts such as `{type: text, text: hello}` remain structured application state. Binary objects and explicit image, audio or video parts are rejected, including parts nested inside structured state. Direct adapter calls and batches apply the same checks before HTTP. The reserved `$semanticInput` envelope is rejected, including nested envelopes and text-only envelopes. A string beginning with `data:image/` or a selected body with an image `Content-Type` declares image input and is rejected. Ordinary strings mentioning media and plain base64 text remain text. Use an image-capable expert such as [Semantic OpenAI](semantic-openai.md) for images. No input is stringified, stripped or sent to a preprocessing service.

A media part is identified by a media discriminator and payload, such as `{type: image_url, image_url: {url: ...}}`, `{type: input_audio, input_audio: {data: ..., format: wav}}`, `{type: file, file: {file_data: ...}}`, `{type: binary, bytes: [...]}`, or `{mimeType: image/png, data: ...}`. MIME declarations with `data` or `bytes` reject image, audio and video content and the binary types `application/octet-stream`, `application/pdf`, `application/zip` and `application/gzip`. Other application MIME labels are not assumed to represent binary data. Ordinary text mentioning media, a URL in text, and application fields named `image`, `audio` or `video` do not alone declare media content. Application records such as `{type: document, url: ..., source: legal}` remain structured data. Generic `image`, `audio`, `video` and `binary` type labels with ordinary `url`, `source` or `data` fields also remain application state, for example `{type: image, url: ..., sku: 42}`. A MIME label with a URL alone is metadata. Generic media type labels require media-specific payload fields, `bytes`, or an explicitly typed `source` before they are treated as media parts. File and document parts require file-specific payload fields (such as `file_data` or `file_url`) or a structured `source` with an explicit `type: base64` and `data`, or `type: url` and `url`.

## Operations and batching

The expert exposes `boolean`, `choice` and `score` with the existing TypeSafe AI criteria and probability semantics. Explicit batches evaluate one shared state in one provider request and return named typed results. Invalid input or definitions fail before that request; provider errors and uncertainty failures propagate through the common Semantic contract.