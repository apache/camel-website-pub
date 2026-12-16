# AI Guardrail

**Since Camel 4.25**

**Only consumer is supported**

The AI Guardrail component makes a Camel route a guardrail: it checks the user text before it reaches an AI model (`type=input`), or the answer of the model (`type=output`). Guardrails are attached by tag, like [AI Tool](ai-tool-component.md) routes.

The outcomes and the chain rules are those of LangChain4j, and the routes run as LangChain4j `InputGuardrail` and `OutputGuardrail`. Use a route for what a guardrail class cannot do, such as asking a moderation service.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ai-guardrail</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

ai-guardrail:name?type=input|output&tags=tag1,tag2\[&order=10\]\[&implicitSuccess=true\]\[&timeout=30000\]
ai-guardrail:name?configuration=#bean

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The AI Guardrail component supports the following options which are listed below.

   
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

## Endpoint Options

The AI Guardrail endpoint is configured using URI syntax:

ai-guardrail:name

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

## Usage

A guardrail route gets the text to check as the body: the user text (`input`) or the answer of the model (`output`). The context is in exchange properties: `CamelAiGuardrailType`, `CamelAiGuardrailName`, `CamelAiGuardrailMemoryId`, `CamelAiGuardrailUserMessage` (`output` only) and `CamelAiGuardrailInvocationParameters`. The route returns its verdict in the `CamelAiGuardrailOutcome` header (trimmed, case-insensitive):

 
| Outcome | Result |
| --- | --- |
| `success` | the text passes unchanged |
| `rewrite` | the body replaces the text (the body is the new text **only** with `rewrite`) |
| `failure` | the text is rejected with `CamelAiGuardrailMessage`; the next guardrails still run |
| `fatal` | the text is rejected with `CamelAiGuardrailMessage`, and no other guardrail runs |
| `retry` | `output` only: the answer is rejected, no other guardrail runs, and the model is called again |
| `reprompt` | `output` only: as `retry`, and the text of `CamelAiGuardrailReprompt` is sent to the model as a new user message |

The guardrails of the tags of a call run by ascending `order`, then by name. A `rewrite` passes the new text to the next guardrail, the `failure` messages are joined by \`; \`.

-   Java
    
-   YAML
    

```java
from("ai-guardrail:moderation?type=input&tags=support")
    .to("http:moderation-service/check")
    .choice()
        .when(jsonpath("$.flagged").isEqualTo(false))
            .setHeader("CamelAiGuardrailOutcome", constant("success"))
        .otherwise()
            .setHeader("CamelAiGuardrailOutcome", constant("failure"))
            .setHeader("CamelAiGuardrailMessage", constant("Rejected by moderation"))
    .end();
```

```yaml
- from:
    uri: ai-guardrail:no-ssn
    parameters:
      type: input
      tags: support
      order: 10
    steps:
      - choice:
          when:
            - simple: "${body} regex '(?s).*\\b\\d{3}-\\d{2}-\\d{4}\\b.*'"
              steps:
                - setHeader:
                    name: CamelAiGuardrailOutcome
                    constant: failure
                - setHeader:
                    name: CamelAiGuardrailMessage
                    constant: SSN is not allowed
          otherwise:
            steps:
              - setHeader:
                  name: CamelAiGuardrailOutcome
                  constant: success
```

### Fail closed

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

### Retry and reprompt

An `output` route can ask the AI framework to call the model again, as the LangChain4j `retry` and `reprompt` results do:

```java
from("ai-guardrail:concise?type=output&tags=support")
    .choice()
        .when(simple("${body.length} > 500"))
            .setHeader("CamelAiGuardrailOutcome", constant("reprompt"))
            .setHeader("CamelAiGuardrailMessage", constant("Answer too long"))
            .setHeader("CamelAiGuardrailReprompt", constant("Answer in at most three sentences"))
        .otherwise()
            .setHeader("CamelAiGuardrailOutcome", constant("success"))
    .end();
```

The rules are the ones of LangChain4j:

-   A `retry` or `reprompt` stops the chain; the later guardrails do not run. The `failure` results of the chain before it are dropped: the next answer is checked by all guardrails again.
    
-   After a `rewrite` earlier in the chain, a `retry` or `reprompt` is fatal ("Retry or reprompt is not allowed after a rewritten output"). After a `rewrite` by an earlier route, it is counted and reported as `fatal`, with the reason `RETRY` or `REPROMPT`. In an `AiServices` chain built by hand, where a rewriting `OutputGuardrail` runs before the `CamelRouteOutputGuardrail`, the route does not know of the rewrite: the call is still counted and reported as `retry` or `reprompt`. This cannot happen with the `OutputGuardrail` classes of `AgentConfiguration#withOutputGuardrailClasses` in the LangChain4j Agent component, as the routes run first.
    
-   The number of attempts is the `maxRetries` of the LangChain4j output guardrails config: the checks of an answer, the first one included (default `2`, one retry; `0` or `1` disables retries). Set it with `AiServices#outputGuardrailsConfig(…​)`, `@OutputGuardrails(maxRetries = …​)`, in Quarkus with `quarkus.langchain4j.guardrails.max-retries` (default `3`), or with the `guardrailMaxRetries` option of the [LangChain4j Agent](langchain4j-agent-component.md) component.
    
-   `CamelAiGuardrailUserMessage` stays the user message of the first attempt, also after a `reprompt` from a Camel route. After a `reprompt` from an `OutputGuardrail` class registered via `AgentConfiguration#withOutputGuardrailClasses`, the next route sees the reprompt text.
    
-   When the attempts are exhausted, the call fails with an `OutputGuardrailException` ("The guardrails have reached the maximum number of retries"), with the `CamelAiGuardrailMessage` of the last attempt. The `retry` or `reprompt` of the last attempt is still counted and reported as such, not as `fatal`: watch for `OutputGuardrailException` on the agent call to see the exhausted calls.
    

Each attempt runs the guardrail routes again, so keep them idempotent. A call takes up to `maxRetries` times a model call plus the timeouts of the routes. The reprompt text is sent to the model: never put secrets in it. A route error or a timeout is fatal, never a retry.

### With a configuration bean

The options can also come from an `AiGuardrailConfiguration` bean, given as the `configuration` option of the component or of an endpoint:

-   On the component, an option set on the component wins over the value of the bean, in whatever order the two are set.
    
-   On an endpoint, an option set on the endpoint wins over the value of the bean. An option that neither the endpoint nor the bean sets takes the value of the component.
    

An option set to its default value (for example `implicitSuccess=false`) still counts as set.

```java
from("ai-guardrail:no-ssn?configuration=#supportInputGuardrail&order=10")
    .to("direct:check-ssn");
```

### Monitoring

A `failure`, `fatal`, `retry` or `reprompt` result fires an `org.apache.camel.component.ai.guardrail.AiGuardrailEvent`, an `org.apache.camel.ai.AiEvent` (a `CamelEvent` of type `Ai`, provider `ai-guardrail`). It carries the guardrail name, its tags and type, the outcome and a reason (`getReason()`): `FAILURE`, `FATAL`, `RETRY` and `REPROMPT` when the route returned them, or the fail-closed case (`NO_OUTCOME`, `ROUTE_ERROR`, `TIMEOUT`, `REJECTED`, `NOT_RUNNING`, `STOPPED`, `NO_ROUTE`, `REPROMPT_WITHOUT_TEXT`, …​). It never carries the checked text, the message of the route or an exception, as they may quote the text. Register an `EventNotifier` to count or alert on them.

The consumer of each guardrail route counts its calls since it was created or last reset: `CallCount`, `SuccessCount`, `RewriteCount`, `FailureCount`, `FatalCount` (timeouts and rejections included), `RetryCount`, `RepromptCount`, `TimeoutCount` and `RejectedCount`. With `camel-management` they are attributes of the consumer MBean (`org.apache.camel:type=consumers,…​`). The JMX operation `resetCounters()` zeroes all of them. The reset is not atomic across the counters under load, like other Camel JMX counters.

### Using the guardrails with LangChain4j

`CamelRouteInputGuardrail` and `CamelRouteOutputGuardrail` of `camel-langchain4j-core` run the routes of their tags. `camel-ai-guardrail` is an optional dependency of `camel-langchain4j-core`: add it next to it.

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .inputGuardrails(new CamelRouteInputGuardrail(camelContext, List.of("support")))
        .outputGuardrails(new CamelRouteOutputGuardrail(camelContext, List.of("support")))
        .build();
```

A rejected text ends the call with the LangChain4j `InputGuardrailException` or `OutputGuardrailException`, whose message carries `CamelAiGuardrailMessage`. Never put the checked text in it.

The routes check text only, and fail closed otherwise (fatal): a user message that is not a single text (for example text and an image, such as a multimodal prompt of the `langchain4j-agent` component), and an answer of the model without text (only tool calls).

### Attaching the guardrails to a LangChain4j agent

The `guardrailTags` option of the [LangChain4j Agent](langchain4j-agent-component.md) component attaches the guardrail routes of its tags to the agent. It is used by agents defined in YAML or XML.

```java
from("direct:support")
    .to("langchain4j-agent:support?agentConfiguration=#supportAgentConfig&guardrailTags=support");
```

Once the context has started all routes, the agent checks the prompt with the tags that have an `input` route, and the answer with the tags that have an `output` route. A route of a type that a tag had none of is picked up at the next call. A tag with no route at all fails the startup when the agent starts with the context; the calls of an agent route added later fail until the tag has a route.

### Pitfalls

The component cannot detect these, and the text passes:

-   an HTTP call with `throwExceptionOnFailure=false`: an error response is a normal message;
    
-   a `success` set unconditionally, or before a step whose failure a `doCatch` catches: set the outcome last;
    
-   a fallback, `doCatch` or `continued(true)` that returns a valid-looking default with an explicit outcome;
    
-   a masking route ordered before a blocking route hides the text from the blocker: give the blocker the lower `order`.