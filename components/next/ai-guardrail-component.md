# AI Guardrail

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Check what goes to an AI model, and what comes back. A _guardrail_ is a route that looks at the text, and lets it pass, changes it or stops it. So you can block questions with secrets, ask a moderation service, or refuse an answer that is too long. It works with the [LangChain4j Agent](langchain4j-agent-component.md), and with LangChain4j in Java.

-   **Category**: AI
-   **Use it as**: Consumer only (`from`)
-   **Status**: Preview, since Camel 4.25
-   **Runtimes**: Camel Main

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ai-guardrail</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ai-guardrail` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (12) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

## Example

The second route stops a question that has the number of a credit card in it:

**Java**

```java
from("direct:ask")
    .to("langchain4j-agent:support?guardrailTags=support")
    .log("${body}");

from("ai-guardrail:noCards?type=input&tags=support")
    .choice()
        .when(simple("${body} regex '(?s).*([0-9]{4}[ -]?){4}.*'"))
            .setHeader("CamelAiGuardrailOutcome", constant("failure"))
            .setHeader("CamelAiGuardrailMessage",
                constant("Please do not send card numbers"))
        .otherwise()
            .setHeader("CamelAiGuardrailOutcome", constant("success"))
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:ask"/>
    <to uri="langchain4j-agent:support?guardrailTags=support"/>
    <log message="${body}"/>
  </route>
  <route>
    <from uri="ai-guardrail:noCards?type=input&amp;tags=support"/>
    <choice>
      <when>
        <simple>${body} regex '(?s).*([0-9]{4}[ -]?){4}.*'</simple>
        <setHeader name="CamelAiGuardrailOutcome">
          <constant>failure</constant>
        </setHeader>
        <setHeader name="CamelAiGuardrailMessage">
          <constant>Please do not send card numbers</constant>
        </setHeader>
      </when>
      <otherwise>
        <setHeader name="CamelAiGuardrailOutcome">
          <constant>success</constant>
        </setHeader>
      </otherwise>
    </choice>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: langchain4j-agent:support
            parameters:
              guardrailTags: support
        - log:
            message: "${body}"

- route:
    from:
      uri: ai-guardrail:noCards
      parameters:
        type: input
        tags: support
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} regex '(?s).*([0-9]{4}[ -]?){4}.*'"
                steps:
                  - setHeader:
                      name: CamelAiGuardrailOutcome
                      expression:
                        constant:
                          expression: failure
                  - setHeader:
                      name: CamelAiGuardrailMessage
                      expression:
                        constant:
                          expression: Please do not send card numbers
            otherwise:
              steps:
                - setHeader:
                    name: CamelAiGuardrailOutcome
                    expression:
                      constant:
                        expression: success
```

```properties
camel.component.langchain4j-agent.provider = ollama
camel.component.langchain4j-agent.model-name = qwen3:0.6b
```

With a card number, the model is not called. The message fails with `Please do not send card numbers`, and you can handle it with [onException](../../manual/exception-clause.md).

-   `type=input` checks the question, and `type=output` the answer
    
-   `guardrailTags` on the agent takes all guardrails with this tag. When there is none, the agent does not start
    
-   **The route must set an outcome.** Without one, the text is stopped. So a mistake in the route does not let a bad text pass
    

## What a Guardrail Can Say

  
| Outcome | For | What happens |
| --- | --- | --- |
| `success` | both | The text passes as it is |
| `rewrite` | both | The body of the route is the new text |
| `failure` | both | The text is stopped, with the text of `CamelAiGuardrailMessage`. The other guardrails still run, and add their messages |
| `fatal` | both | As `failure`, but no other guardrail runs |
| `retry` | output | The model must answer again |
| `reprompt` | output | As `retry`, and the model also gets the text of `CamelAiGuardrailReprompt` |

The route sets the outcome in the header `CamelAiGuardrailOutcome`.

With several guardrails, the one with the lowest `order` runs first. The next one sees the text that the one before has made. So let a guardrail that stops a text run before one that hides parts of it.

The route also has exchange properties: `CamelAiGuardrailMemoryId` is the ID of the conversation, and `CamelAiGuardrailUserMessage` is the question when you check an answer.

## Let the Model Answer Again

**Java**

```java
from("ai-guardrail:short?type=output&tags=support")
    .choice()
        .when(simple("${body.length} > 500"))
            .setHeader("CamelAiGuardrailOutcome", constant("reprompt"))
            .setHeader("CamelAiGuardrailMessage",
                constant("The answer is too long"))
            .setHeader("CamelAiGuardrailReprompt",
                constant("Answer in one short sentence"))
        .otherwise()
            .setHeader("CamelAiGuardrailOutcome", constant("success"))
    .end();
```

**XML**

```xml
<route>
  <from uri="ai-guardrail:short?type=output&amp;tags=support"/>
  <choice>
    <when>
      <simple>${body.length} > 500</simple>
      <setHeader name="CamelAiGuardrailOutcome">
        <constant>reprompt</constant>
      </setHeader>
      <setHeader name="CamelAiGuardrailMessage">
        <constant>The answer is too long</constant>
      </setHeader>
      <setHeader name="CamelAiGuardrailReprompt">
        <constant>Answer in one short sentence</constant>
      </setHeader>
    </when>
    <otherwise>
      <setHeader name="CamelAiGuardrailOutcome">
        <constant>success</constant>
      </setHeader>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-guardrail:short
      parameters:
        type: output
        tags: support
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body.length} > 500"
                steps:
                  - setHeader:
                      name: CamelAiGuardrailOutcome
                      expression:
                        constant:
                          expression: reprompt
                  - setHeader:
                      name: CamelAiGuardrailMessage
                      expression:
                        constant:
                          expression: The answer is too long
                  - setHeader:
                      name: CamelAiGuardrailReprompt
                      expression:
                        constant:
                          expression: Answer in one short sentence
            otherwise:
              steps:
                - setHeader:
                    name: CamelAiGuardrailOutcome
                    expression:
                      constant:
                        expression: success
```

The model gets a second try. When the answer is still too long, the message fails. For more tries, set `guardrailMaxRetries` on the agent. It counts all answers, so `3` means two more tries. Each one costs time and tokens.

## Do Not Let a Text Pass by Mistake

When the route fails or takes longer than 30 seconds (`timeout`), the text is stopped. But Camel cannot see these mistakes:

-   **`success` is set too early.** Set it as the last step, and only when the check said so
    
-   **An error looks like an answer.** With `throwExceptionOnFailure=false`, an error page of the moderation service is a normal body. Check for the good answer, and not for the bad one
    
-   **A fallback says yes**, such as in `doCatch` or a circuit breaker
    
-   Only text is checked. A question with a picture is stopped, and so is an answer without text
    

## Use It with LangChain4j in Java

_Java-only: the guardrail routes for an AI service of LangChain4j_

```java
Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(chatModel)
    .inputGuardrails(
        new CamelRouteInputGuardrail(camelContext, List.of("support")))
    .outputGuardrails(
        new CamelRouteOutputGuardrail(camelContext, List.of("support")))
    .build();
```

Add the dependencies `camel-langchain4j-core` and `camel-ai-guardrail`. A text that is stopped gives an `InputGuardrailException` or an `OutputGuardrailException`, with the text of `CamelAiGuardrailMessage`. Do not put the checked text into this message, as it can get into a log.

## Watch It

A `failure`, `fatal`, `retry` or `reprompt` result fires an `org.apache.camel.component.ai.guardrail.AiGuardrailEvent`, an `org.apache.camel.ai.AiEvent` (a `CamelEvent` of type `Ai`, provider `ai-guardrail`). It carries the guardrail name, its tags and type, the outcome and a reason (`getReason()`): `FAILURE`, `FATAL`, `RETRY` and `REPROMPT` when the route returned them, or the fail-closed case (`NO_OUTCOME`, `ROUTE_ERROR`, `TIMEOUT`, `REJECTED`, `NOT_RUNNING`, `STOPPED`, `NO_ROUTE`, `REPROMPT_WITHOUT_TEXT`, …​). It never carries the checked text, the message of the route or an exception, as they may quote the text. Register an `EventNotifier` to count or alert on them.

The consumer of each guardrail route counts its calls since it was created or last reset: `CallCount`, `SuccessCount`, `RewriteCount`, `FailureCount`, `FatalCount` (timeouts and rejections included), `RetryCount`, `RepromptCount`, `TimeoutCount` and `RejectedCount`. With `camel-management` they are attributes of the consumer MBean (`org.apache.camel:type=consumers,...`). The JMX operation `resetCounters()` zeroes all of them. The reset is not atomic across the counters under load, like other Camel JMX counters.

## The Exact Rules

### When a text is stopped

These reject the text (fatal):

-   no outcome, unless `implicitSuccess=true`;
    
-   a blank, `null` or unknown outcome;
    
-   `retry` or `reprompt` on an `input` route;
    
-   `reprompt` without a `CamelAiGuardrailReprompt` text (absent or blank);
    
-   `rewrite` without a body;
    
-   a route exception, or a timeout (`timeout`, default 30 seconds, as millis or a duration such as `10s`, time in the queue included);
    
-   an exception handled by the error handler (`onException` with `handled(true)`, dead letter channel), whatever the outcome;
    
-   an exchange marked rollback only, whatever the outcome;
    
-   with `implicitSuccess=true` and no outcome: an exception the route continued or caught (`doCatch`), a failure a redelivery recovered, or a circuit breaker call that did not succeed;
    
-   a call rejected because the route is saturated (`concurrency` running, `queueCapacity` waiting). A call that timed out keeps its place until the route really ends, or while it still waits in the queue, also with virtual threads;
    
-   a route not started (also `autoStartup=false`), stopped or suspended, until it starts;
    
-   a tag of the call with no route of the type of the call.
    

A graceful stop of a route lets the calls already admitted finish; a new call meanwhile is fatal. If the stop times out and is aborted, the route keeps running and accepts calls again. A graceful stop of the context also admits new calls until the route is stopped, so the exchanges still in flight can complete. The message of a fatal names the guardrail, never the exception text, and the component never logs the checked text. The LangChain4j adapters log the cause of a fatal at `DEBUG`, and an exception text may quote the checked text: keep `DEBUG` off for `org.apache.camel.component.langchain4j.core.guardrails` where that matters.

### Rules for retry and reprompt

The rules are the ones of LangChain4j:

-   A `retry` or `reprompt` stops the chain; the later guardrails do not run. The `failure` results of the chain before it are dropped: the next answer is checked by all guardrails again.
    
-   After a `rewrite` earlier in the chain, a `retry` or `reprompt` is fatal ("Retry or reprompt is not allowed after a rewritten output"). After a `rewrite` by an earlier route, it is counted and reported as `fatal`, with the reason `RETRY` or `REPROMPT`. In an `AiServices` chain built by hand, where a rewriting `OutputGuardrail` runs before the `CamelRouteOutputGuardrail`, the route does not know of the rewrite: the call is still counted and reported as `retry` or `reprompt`. This cannot happen with the `OutputGuardrail` classes of `AgentConfiguration#withOutputGuardrailClasses` in the LangChain4j Agent component, as the routes run first.
    
-   The number of attempts is the `maxRetries` of the LangChain4j output guardrails config: the checks of an answer, the first one included (default `2`, one retry; `0` or `1` disables retries). Set it with `AiServices#outputGuardrailsConfig(...)`, `@OutputGuardrails(maxRetries = ...)`, in Quarkus with `quarkus.langchain4j.guardrails.max-retries` (default `3`), or with the `guardrailMaxRetries` option of the [LangChain4j Agent](langchain4j-agent-component.md) component.
    
-   `CamelAiGuardrailUserMessage` stays the user message of the first attempt, also after a `reprompt` from a Camel route. After a `reprompt` from an `OutputGuardrail` class registered via `AgentConfiguration#withOutputGuardrailClasses`, the next route sees the reprompt text.
    
-   When the attempts are exhausted, the call fails with an `OutputGuardrailException` ("The guardrails have reached the maximum number of retries"), with the `CamelAiGuardrailMessage` of the last attempt. The `retry` or `reprompt` of the last attempt is still counted and reported as such, not as `fatal`: watch for `OutputGuardrailException` on the agent call to see the exhausted calls.
    

Each attempt runs the guardrail routes again, so keep them idempotent. A call takes up to `maxRetries` times a model call plus the timeouts of the routes. The reprompt text is sent to the model: never put secrets in it. A route error or a timeout is fatal, never a retry.

### Settings from a bean

The options can also come from an `AiGuardrailConfiguration` bean, given as the `configuration` option of the component or of an endpoint:

-   On the component, an option set on the component wins over the value of the bean, in whatever order the two are set.
    
-   On an endpoint, an option set on the endpoint wins over the value of the bean. An option that neither the endpoint nor the bean sets takes the value of the component.
    

An option set to its default value (for example `implicitSuccess=false`) still counts as set.

```java
from("ai-guardrail:no-ssn?configuration=#supportInputGuardrail&order=10")
    .to("direct:check-ssn");
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AI Guardrail endpoint is configured using URI syntax:

```
ai-guardrail:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (consumer) | **Required** The name of the guardrail, unique per tag. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **implicitSuccess** (consumer) | When true, a route that ends without the CamelAiGuardrailOutcome header passes the text, unless the route failed (an exception it handled, a recovered redelivery, an unsuccessful circuit breaker). By default the outcome is required and a route without one rejects the text (fatal). | false | boolean |
| **order** (consumer) | The guardrails of a tag run by ascending order, then by name. | 0 | int |
| **tags** (consumer) | **Required** Comma-separated tags. CamelRouteInputGuardrail and CamelRouteOutputGuardrail of camel-langchain4j-core, and the guardrailTags option of langchain4j-agent, run the guardrails of their tags. |  | String |
| **timeout** (consumer) | How long a call waits for the route, time in the queue included, in milliseconds or as a duration such as 30s. A timeout rejects the text (fatal). | 30000 | long |
| **type** (consumer) | 
**Required** What the guardrail checks: input (the user text, before the model) or output (the answer of the model).

Enum values:

-   input
    
-   output
    





 |  | AiGuardrailType |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **concurrency** (advanced) | Number of calls the route runs in parallel. | 4 | int |
| **configuration** (advanced) | A configuration bean (#bean) for this endpoint: its values replace the ones of the component, and the options of the endpoint URI replace its values. |  | AiGuardrailConfiguration |
| **queueCapacity** (advanced) | Number of calls that may wait for a free thread. Beyond it a call is rejected (fatal). | 64 | int |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ai-guardrail.`

All 10 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configuration** (consumer) | The configuration that every endpoint starts from. The endpoint copies it, and the options of the endpoint URI replace its values. Setting it merges: the options already set on the component, and a configuration set before, win over the values of the given configuration, so the result does not depend on the order they are bound in (such as from camel.component.ai-guardrail.\* properties). The given configuration is copied, so a shared bean is never modified. |  | AiGuardrailConfiguration |
| **implicitSuccess** (consumer) | When true, a route that ends without the CamelAiGuardrailOutcome header passes the text, unless the route failed (an exception it handled, a recovered redelivery, an unsuccessful circuit breaker). By default the outcome is required and a route without one rejects the text (fatal). | false | boolean |
| **order** (consumer) | The guardrails of a tag run by ascending order, then by name. | 0 | int |
| **tags** (consumer) | **Required** Comma-separated tags. CamelRouteInputGuardrail and CamelRouteOutputGuardrail of camel-langchain4j-core, and the guardrailTags option of langchain4j-agent, run the guardrails of their tags. |  | String |
| **timeout** (consumer) | How long a call waits for the route, time in the queue included, in milliseconds or as a duration such as 30s. A timeout rejects the text (fatal). | 30000 | long |
| **type** (consumer) | 
**Required** What the guardrail checks: input (the user text, before the model) or output (the answer of the model).

Enum values:

-   input
    
-   output
    





 |  | AiGuardrailType |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **concurrency** (advanced) | Number of calls the route runs in parallel. | 4 | int |
| **queueCapacity** (advanced) | Number of calls that may wait for a free thread. Beyond it a call is rejected (fatal). | 64 | int |

## Message Headers

The AI Guardrail component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAiGuardrailOutcome** (consumer) Constant: [`OUTCOME`](https://javadoc.io/doc/org.apache.camel/camel-ai-guardrail/latest/org/apache/camel/component/ai/guardrail/AiGuardrailConstants.html#OUTCOME) | The outcome the guardrail route returns: success, rewrite, failure, fatal, or (output guardrails only) retry or reprompt. Required: absent is fatal, unless the endpoint sets implicitSuccess=true (then absent means success, unless the route failed). A blank or unknown value is always fatal. The body is the new text only with rewrite, and is ignored otherwise. A failure lets the other guardrails of the chain run; fatal stops the chain. Retry and reprompt stop the chain too, and the AI framework calls the model again, up to its max retries. |  | String |
| **CamelAiGuardrailMessage** (consumer) Constant: [`MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-ai-guardrail/latest/org/apache/camel/component/ai/guardrail/AiGuardrailConstants.html#MESSAGE) | The message of a failure, fatal, retry or reprompt outcome. The messages of all failures of a chain are joined by '; '. |  | String |
| **CamelAiGuardrailReprompt** (consumer) Constant: [`REPROMPT`](https://javadoc.io/doc/org.apache.camel/camel-ai-guardrail/latest/org/apache/camel/component/ai/guardrail/AiGuardrailConstants.html#REPROMPT) | The new prompt of a reprompt outcome, sent to the model as a user message for the next attempt. Required with reprompt: absent or blank is fatal. Never put secrets in it. |  | String |

## Message Body

The message body at each side of the AI Guardrail component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` | The text to check: the user text (input) or the answer of the model (output). The context of the call is in exchange properties. |
| **Consumer reply** | `any` | The new text, converted to a String, when the route sets the outcome header to rewrite (no body is fatal then). Ignored with any other outcome. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).