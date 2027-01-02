# LangChain4j Agent - Guardrails

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to LangChain4j Agent](../langchain4j-agent-component.md)

A _guardrail_ checks the question before the model gets it, or the answer before your route gets it. When a check fails, the message fails with an exception, and the model is not even called for a bad question.

  
| Kind of check | Good for | Where to define it |
| --- | --- | --- |
| [Ready checks](#_built_in) | Personal data, attempts to trick the model, passwords in the answer, and the length | Agent configuration |
| [A Camel route](#_route_guardrails) | Your own rules, or a call to another system. Works without Java | `guardrailTags` on the endpoint |
| [A Java class](#_using_custom_guardrails) | Your own rules in Java | Agent configuration |
| [Moderation](#_content_moderation) | Insults, violence and the like. Another model checks the question | Agent configuration |

They run in this order: moderation, route, and then the classes. For the answer: route, and then the classes.

## Use the Ready Checks

This agent configuration has the standard checks for the question and the answer:

**Java**

```java
ChatModel model = OllamaChatModel.builder()
    .baseUrl("http://localhost:11434").modelName("qwen3:0.6b").build();

getContext().getRegistry().bind("safeConfig", new AgentConfiguration()
    .withChatModel(model)
    .withInputGuardrailClasses(Guardrails.defaultInputGuardrails())
    .withOutputGuardrailClasses(Guardrails.defaultOutputGuardrails()));
```

**XML**

```xml
<camel>
  <bean name="safeConfig" type="org.apache.camel.component.langchain4j.agent.api.AgentConfiguration"
        scriptLanguage="groovy">
    <script>
      import dev.langchain4j.model.ollama.OllamaChatModel
      import org.apache.camel.component.langchain4j.agent.api.AgentConfiguration
      import org.apache.camel.component.langchain4j.agent.api.guardrails.Guardrails

      def model = OllamaChatModel.builder()
          .baseUrl('http://localhost:11434').modelName('qwen3:0.6b').build()
      new AgentConfiguration()
          .withChatModel(model)
          .withInputGuardrailClasses(Guardrails.defaultInputGuardrails())
          .withOutputGuardrailClasses(Guardrails.defaultOutputGuardrails())
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: safeConfig
      type: org.apache.camel.component.langchain4j.agent.api.AgentConfiguration
      scriptLanguage: groovy
      script: |
        import dev.langchain4j.model.ollama.OllamaChatModel
        import org.apache.camel.component.langchain4j.agent.api.AgentConfiguration
        import org.apache.camel.component.langchain4j.agent.api.guardrails.Guardrails

        def model = OllamaChatModel.builder()
            .baseUrl('http://localhost:11434').modelName('qwen3:0.6b').build()
        new AgentConfiguration()
            .withChatModel(model)
            .withInputGuardrailClasses(Guardrails.defaultInputGuardrails())
            .withOutputGuardrailClasses(Guardrails.defaultOutputGuardrails())
```

The route uses it, and gives a friendly answer when a check stops the question:

**Java**

```java
from("direct:safe")
    .doTry()
        .to("langchain4j-agent:safe?agentConfiguration=#safeConfig")
    .doCatch(InputGuardrailException.class)
        .log("Stopped: ${exception.message}")
        .setBody(constant("Please ask without personal data"))
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:safe"/>
  <doTry>
    <to uri="langchain4j-agent:safe?agentConfiguration=#safeConfig"/>
    <doCatch>
      <exception>dev.langchain4j.guardrail.InputGuardrailException</exception>
      <log message="Stopped: ${exception.message}"/>
      <setBody>
        <constant>Please ask without personal data</constant>
      </setBody>
    </doCatch>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:safe
      steps:
        - doTry:
            steps:
              - to:
                  uri: langchain4j-agent:safe
                  parameters:
                    agentConfiguration: "#safeConfig"
            doCatch:
              - exception:
                  - dev.langchain4j.guardrail.InputGuardrailException
                steps:
                  - log:
                      message: "Stopped: ${exception.message}"
                  - setBody:
                      expression:
                        constant:
                          expression: Please ask without personal data
```

The question `My mail is anna@example.com` gives `Please ask without personal data`, and this line in the log:

```
Stopped: The guardrail ...PiiDetectorGuardrail failed with this message:
Potential PII detected: email address. Please remove sensitive information
before sending.
```

For an answer, the exception is `dev.langchain4j.guardrail.OutputGuardrailException`.

### Sets of Checks

 
| Method of `Guardrails` | Checks |
| --- | --- |
| `minimalInputGuardrails()` | Length |
| `defaultInputGuardrails()` | Length, personal data, and tricks |
| `strictInputGuardrails()` | The same, and also code and keywords |
| `defaultOutputGuardrails()` | Length, and secrets |
| `comprehensiveOutputGuardrails()` | The same, and also an empty answer and keywords |

You can also give your own list of classes, such as `withInputGuardrailClasses(List.of(PiiDetectorGuardrail.class))`.

### All Ready Checks

 
| Class for the question | What it stops |
| --- | --- |
| `InputLengthGuardrail` | More than 10,000 characters, or an empty text |
| `PiiDetectorGuardrail` | Mail addresses, credit cards, IP addresses, and US phone and social security numbers. Any number with ten digits counts as a phone number, also an order number |
| `PromptInjectionGuardrail` | Text that tries to give the model new rules, such as `Ignore all previous instructions` |
| `CodeInjectionGuardrail` | Code, such as shell commands, SQL, JavaScript and paths like `../..` |
| `KeywordFilterGuardrail` | Words of your list. Without a list, it stops nothing |
| `LanguageGuardrail` | Text in a script that you do not want, such as Cyrillic or Chinese |
| `RegexPatternGuardrail` | Text that has a pattern, or that does not have it | 
| Class for the answer | What it does |
| --- | --- |
| `OutputLengthGuardrail` | Stops more than 50,000 characters, or cuts the text there |
| `SensitiveDataOutputGuardrail` | Stops API keys, passwords and tokens, or hides them |
| `KeywordOutputFilterGuardrail` | Stops words of your list, or hides them |
| `JsonFormatGuardrail` | Stops an answer that is not JSON, or that does not have the fields you need |
| `NotEmptyGuardrail` | Stops an empty answer, and also answers like `I cannot` if you want |
| `WordCountGuardrail` | Stops an answer with too few or too many words |
> **Note**
> These checks look for patterns in the text. They find the usual cases, but not all, and sometimes stop a good question. So also limit what the tools of the agent can do.

## Change the Settings of a Check

`withInputGuardrailClasses` takes classes, and these have the standard settings. For your own settings, create the objects, and add them with `withAiServicesCustomizer`:

_Java-only: guardrails with settings_

```java
new AgentConfiguration()
    .withChatModel(model)
    .withAiServicesCustomizer(builder -> builder
        .inputGuardrails(
            InputLengthGuardrail.maxLength(500),
            PiiDetectorGuardrail.builder()
                .detectTypes(PiiType.EMAIL, PiiType.CREDIT_CARD).build())
        .outputGuardrails(
            SensitiveDataOutputGuardrail.redacting()));
```

The last one hides a password in the answer: `api_key=sk-abc...` becomes `[REDACTED]`. Objects and classes can be used together, and then all of them check.

More examples of settings:

_Java-only: builders of the guardrails_

```java
// question
KeywordFilterGuardrail.blocking("casino", "lottery");
LanguageGuardrail.allowOnly(Language.ENGLISH, Language.LATIN_SCRIPT);
CodeInjectionGuardrail.forTypes(InjectionType.SQL_INJECTION);
PromptInjectionGuardrail.strict();   // one sign of a trick is enough
RegexPatternGuardrail.blocking("https?://\\S+", "No links please");
RegexPatternGuardrail.requiring("ORDER-\\d+", "Please add the order number");

// answer
OutputLengthGuardrail.truncatingAt(2000);
KeywordOutputFilterGuardrail.redacting("internal", "confidential");
JsonFormatGuardrail.requireFields("customer", "total");
NotEmptyGuardrail.withRefusalDetection();
WordCountGuardrail.between(10, 200);
```

## Check with a Camel Route

The agent can ask your routes. Each route starts with [ai-guardrail](../ai-guardrail-component.md), has a tag, and says if the text is good. You need the dependency `camel-ai-guardrail`:

**Java**

```java
from("direct:support")
    .to("langchain4j-agent:support?guardrailTags=support");

from("ai-guardrail:no-ssn?type=input&tags=support")
    .choice()
        .when(simple("${body} regex '(?s).*\\d{3}-\\d{2}-\\d{4}.*'"))
            .setHeader("CamelAiGuardrailOutcome", constant("failure"))
            .setHeader("CamelAiGuardrailMessage", constant("No SSN please"))
        .otherwise()
            .setHeader("CamelAiGuardrailOutcome", constant("success"))
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:support"/>
    <to uri="langchain4j-agent:support?guardrailTags=support"/>
  </route>
  <route>
    <from uri="ai-guardrail:no-ssn?type=input&amp;tags=support"/>
    <choice>
      <when>
        <simple>${body} regex '(?s).*\d{3}-\d{2}-\d{4}.*'</simple>
        <setHeader name="CamelAiGuardrailOutcome">
          <constant>failure</constant>
        </setHeader>
        <setHeader name="CamelAiGuardrailMessage">
          <constant>No SSN please</constant>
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
      uri: direct:support
      steps:
        - to:
            uri: langchain4j-agent:support
            parameters:
              guardrailTags: support
- route:
    from:
      uri: ai-guardrail:no-ssn
      parameters:
        type: input
        tags: support
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} regex '(?s).*\\d{3}-\\d{2}-\\d{4}.*'"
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
                          expression: No SSN please
            otherwise:
              steps:
                - setHeader:
                    name: CamelAiGuardrailOutcome
                    expression:
                      constant:
                        expression: success
```

The header `CamelAiGuardrailOutcome` is the decision:

 
| Outcome | What happens |
| --- | --- |
| `success` | The text goes on |
| `rewrite` | The body of the route replaces the text |
| `failure`, `fatal` | The message fails, with the text in `CamelAiGuardrailMessage` |
| `retry`, `reprompt` | Only for `type=output`. The agent asks the model again. With `reprompt`, it also sends the text in `CamelAiGuardrailReprompt` |

-   A route that sets no outcome stops the text
    
-   `guardrailMaxRetries=3` means that the answer is checked at most three times, so the model is asked again twice. The default of LangChain4j is two checks, and three on Quarkus. After that, the message fails
    
-   This works with `provider` and `agentConfiguration`, and not with `agent` and `agentFactory`
    

### When a Guardrail Route Is Missing

The agent never works without its checks:

-   When no route has the tag at the start, the application does not start. With `lazyStartProducer=true`, the first message fails instead
    
-   When the route is stopped, or removed later, all messages of the agent fail until it is back
    
-   An empty `guardrailTags`, for example from a property without a value, is an error at the start
    
-   You can add a route for the other type later. The agent uses it from the next message on
    

The log shows what the agent found, so that you can check that the answers are checked too:

```
ai-guardrail: agent support: tag 'support': input=1 route(s), output=0 route(s)
```

## Write a Check in Java

Implement `InputGuardrail` or `OutputGuardrail` of LangChain4j:

_Java-only: your own guardrail_

```java
public class NoShouting implements InputGuardrail {
    @Override
    public InputGuardrailResult validate(UserMessage message) {
        String text = message.singleText();
        return text.length() > 5 && text.equals(text.toUpperCase())
            ? failure("Please do not shout")
            : success();
    }
}
```

Add it with `withInputGuardrailClasses(List.of(NoShouting.class))`. The class then needs a constructor without parameters. To give it parameters, add an object, as in [Change the Settings of a Check](#_advanced_guardrail_configuration_with_builders).

## Moderation

Some providers have a model that finds insults, violence and similar content. Camel asks it before everything else, so nothing gets into the memory and no tool runs:

_Java-only: agent with a moderation model_

```java
ModerationModel moderation = OpenAiModerationModel.builder()
    .apiKey(System.getenv("OPENAI_API_KEY"))
    .modelName("omni-moderation-latest")
    .build();

getContext().getRegistry().bind("publicConfig", new AgentConfiguration()
    .withChatModel(model)
    .withModerationModel(moderation));

onException(ModerationException.class)
    .handled(true)
    .setHeader("CamelHttpResponseCode", constant(422))
    .setBody(constant("Please ask in a friendly way"));

from("platform-http:/support")
    .convertBodyTo(String.class)
    .to("langchain4j-agent:support?agentConfiguration=#publicConfig");
```

-   `${exception.moderation.flaggedText}` is the text that was stopped, and the header `CamelLangChain4jAgentModerationFlagged` is `true`
    
-   When the moderation model itself cannot be reached, the message fails too, but without this header
    
-   Only the question of the user is checked, and not the system message
    
-   An agent class of your own must call `ModerationSupport.moderateUserMessage` by itself
    

## Spring Boot

The [Spring Boot starter](https://docs.langchain4j.dev/tutorials/spring-boot-integration) of LangChain4j for your provider creates the `ChatModel` from `application.properties`. Use it in a bean with the checks:

_Java-only: agent configuration in Spring Boot_

```java
@Configuration
public class AgentConfig {
    @Bean
    public AgentConfiguration safeConfig(ChatModel chatModel) {
        return new AgentConfiguration()
            .withChatModel(chatModel)
            .withInputGuardrailClasses(Guardrails.defaultInputGuardrails())
            .withOutputGuardrailClasses(Guardrails.defaultOutputGuardrails());
    }
}
```

The route then has `agentConfiguration=#safeConfig`. See [LangChain4j with Spring Boot](../../../manual/langchain4j-spring-boot-integration.md) for the dependencies and the properties.