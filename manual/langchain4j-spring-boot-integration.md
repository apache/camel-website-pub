# LangChain4j Spring Boot Integration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.18**

The LangChain4j project has Spring Boot starters that create a model from the `application.properties`. The LangChain4j components of Camel find that model by themselves, so the route does not have to configure it.

## Do you need the LangChain4j starters?

There are two ways to give a Camel component its model on Spring Boot:

 
| Way | Use it when |
| --- | --- |
| The `provider` option of the Camel component | Only Camel uses the model. It needs no LangChain4j starter, and works the same on Spring Boot, Quarkus and with the Camel CLI. See [Configuring the model by provider](../components/next/langchain4j-agent-component.md#_configuring_the_model_by_provider). |
| A LangChain4j starter, as on this page | Your own Spring beans use the same model, or you want the settings of the starters |

## Add the dependencies

Add the starter of the Camel component, and the LangChain4j starter of your provider:

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-langchain4j-chat-starter</artifactId>
</dependency>
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot4-starter</artifactId>
    <version>${langchain4j-beta-version}</version>
</dependency>
```

Set `langchain4j-beta-version` to the version that your Camel release uses, so there is only one version of LangChain4j in the application. It is the property `langchain4j-beta-version` in the `camel-parent` POM of the release: for example `1.24.0-beta34` for Camel 4.24.

The starters named `spring-boot4` are for Spring Boot 4. These create a chat model:

  
| Provider | Starter | Name of the chat model bean |
| --- | --- | --- |
| OpenAI, and servers with the OpenAI API | `langchain4j-open-ai-spring-boot4-starter` | `openAiChatModel` |
| Ollama | `langchain4j-ollama-spring-boot4-starter` | `ollamaChatModel` |
| Anthropic | `langchain4j-anthropic-spring-boot4-starter` | `anthropicChatModel` |
| Mistral AI | `langchain4j-mistral-ai-spring-boot4-starter` | `mistralAiChatModel` |
| Google Gemini | `langchain4j-google-ai-gemini-spring-boot4-starter` | `googleAiGeminiChatModel` |
| Azure OpenAI | `langchain4j-azure-open-ai-spring-boot4-starter` | `openAiChatModel` |

For any other provider, use the `provider` option of the Camel component, or create the model in a `@Bean` method.

## Configure the model and use it

Configure the model in `application.properties`. Keep the key in an environment variable:

```properties
langchain4j.open-ai.chat-model.api-key = ${OPENAI_API_KEY}
langchain4j.open-ai.chat-model.model-name = gpt-4o-mini
langchain4j.open-ai.chat-model.temperature = 0.7
langchain4j.open-ai.chat-model.timeout = 60s
```

When there is one chat model in the application, Camel uses it. The route sends the body to the model, and gets the answer as the body:

**Java**

```java
@Component
public class ChatRoute extends RouteBuilder {

    @Override
    public void configure() {
        from("direct:chat")
            .to("langchain4j-chat:support")
            .log("Answer: ${body}");
    }
}
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-chat:support"/>
  <log message="Answer: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-chat:support
        - log:
            message: "Answer: ${body}"
```

The [Embeddings](../components/4.22.x/langchain4j-embeddings-component.md) and [Agent](../components/4.22.x/langchain4j-agent-component.md) components have their own pages.

## More than one model

With two starters, such as OpenAI and Ollama, there are two chat models, and Camel does not choose between them. The route then fails to start with `chatModel must be specified`. Name the bean on each endpoint:

**Java**

```java
from("direct:support")
    .to("langchain4j-chat:support?chatModel=#openAiChatModel");

from("direct:internal")
    .to("langchain4j-chat:internal?chatModel=#ollamaChatModel");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:support"/>
    <to uri="langchain4j-chat:support?chatModel=#openAiChatModel"/>
  </route>
  <route>
    <from uri="direct:internal"/>
    <to uri="langchain4j-chat:internal?chatModel=#ollamaChatModel"/>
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
            uri: langchain4j-chat:support
            parameters:
              chatModel: "#openAiChatModel"
- route:
    from:
      uri: direct:internal
      steps:
        - to:
            uri: langchain4j-chat:internal
            parameters:
              chatModel: "#ollamaChatModel"
```

## Create the model yourself

For settings that a starter does not have, create the model in a `@Bean` method. The name of the method is the name of the bean. This one needs the `langchain4j-open-ai` dependency, which the OpenAI starter also brings:

_Java-only: a chat model as a Spring bean_

```java
import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.model.openai.OpenAiChatModel;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ModelConfiguration {

    @Bean
    public ChatModel supportModel() {
        return OpenAiChatModel.builder()
            .apiKey(System.getenv("OPENAI_API_KEY"))
            .modelName("gpt-4o-mini")
            .temperature(0.2)
            .build();
    }
}
```

## When it does not work

 
| What you see | What to do |
| --- | --- |
| `chatModel must be specified` | There is no chat model, or more than one. Check that `api-key` (or `base-url` for Ollama) is set, as the starter creates the model only then. With more than one model, set `chatModel` on the endpoint. |
| No bean with the name of the `chatModel` option | Older examples use `#chatLanguageModel`. Use the names in the table above. |
| The provider refuses the key | Check that the environment variable is set for the process that runs the application. |
| The call times out | Set `langchain4j.open-ai.chat-model.timeout` to a longer time, such as `120s`. |

To see what is sent to the model, set `langchain4j.open-ai.chat-model.log-requests` and `log-responses` to `true`. The log then has the full prompts, so do not leave it on in production.

## See Also

-   [LLM Integration Guide](../components/4.22.x/ai-llm-integration-guide.md), to choose between the AI components
    
-   [LangChain4j Chat Component](../components/4.22.x/langchain4j-chat-component.md)
    
-   [LangChain4j Embeddings Component](../components/4.22.x/langchain4j-embeddings-component.md)
    
-   [LangChain4j Agent Component](../components/4.22.x/langchain4j-agent-component.md)
    
-   [Spring Boot Integration](https://docs.langchain4j.dev/tutorials/spring-boot-integration) in the LangChain4j documentation