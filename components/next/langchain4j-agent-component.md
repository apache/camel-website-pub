# LangChain4j Agent

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Ask a language model, and let it use your Camel routes to find the answer. The model decides which route to call, for example to look up an order. Camel calls the route and gives the result back to the model. This works with OpenAI, Anthropic, Gemini, Mistral, Ollama and others, as the component uses [LangChain4j](https://github.com/langchain4j/langchain4j).

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Preview, since Camel 4.14
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/langchain4j-agent.md), [Quarkus](../../camel-quarkus/next/reference/extensions/langchain4j-agent.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run ollama` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-agent</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-langchain4j-agent-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-langchain4j-agent</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-langchain4j-agent` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (27) | [Component Options](#_generated_component) (28) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

## Example

The first route takes a question over HTTP and asks the model. The second route is a _tool_ that the model can call:

**Java**

```java
from("platform-http:/ask")
    .convertBodyTo(String.class)
    .to("langchain4j-agent:shop?tags=orders");

from("ai-tool:orderStatus?tags=orders"
    + "&description=Gives the status of an order by its number"
    + "&parameter.orderId=integer")
    .setBody(simple("Order ${header.orderId} leaves the house tomorrow"));
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/ask"/>
    <convertBodyTo type="String"/>
    <to uri="langchain4j-agent:shop?tags=orders"/>
  </route>
  <route>
    <from uri="ai-tool:orderStatus?tags=orders&amp;
               description=Gives the status of an order by its number&amp;
               parameter.orderId=integer"/>
    <setBody>
      <simple>Order ${header.orderId} leaves the house tomorrow</simple>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/ask
      steps:
        - convertBodyTo:
            type: String
        - to:
            uri: langchain4j-agent:shop
            parameters:
              tags: orders

- route:
    from:
      uri: ai-tool:orderStatus
      parameters:
        tags: orders
        description: Gives the status of an order by its number
        parameter.orderId: integer
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${header.orderId} leaves the house tomorrow"
```

The model comes from `application.properties`. This one runs on your own machine with Ollama, so it costs nothing:

```properties
camel.component.langchain4j-agent.provider = ollama
camel.component.langchain4j-agent.model-name = qwen3:0.6b
camel.component.langchain4j-agent.base-url = http://localhost:11434
camel.component.langchain4j-agent.timeout = 2m
```

Install [Ollama](https://ollama.com), and get the model with `ollama pull qwen3:0.6b`. Then start the application, and ask:

```bash
curl -H 'Content-Type: text/plain' \
  -d 'What is the status of order 42?' http://localhost:8080/ask
```

The model sees that `orderStatus` can help, and calls it with the number 42:

```
Order 42 leaves the house tomorrow.
```

> **Note**
> The model writes each answer anew, so the words differ from time to time. `qwen3:0.6b` is good for a first try. Use a larger model for real work.

![The route sends a question to the agent. The agent asks the model. The model can ask for a tool, which is a Camel route, an MCP server or a Java method. The agent calls the tool and gives the result to the model, until the model has the answer.](_images/langchain4j-agent-loop.svg)

Use this component when the model needs tools, a memory or checks. For a plain question and answer, [LangChain4j Chat](langchain4j-chat-component.md) is enough. The [LLM Integration Guide](ai-llm-integration-guide.md) compares all components.

## Choose the Model

Name the provider and the model, for all agents of your application:

```properties
camel.component.langchain4j-agent.provider = openai
camel.component.langchain4j-agent.model-name = gpt-6-luna
camel.component.langchain4j-agent.api-key = {{env:OPENAI_API_KEY}}
camel.component.langchain4j-agent.model-properties.reasoningEffort = none
```

You can also set these options on one endpoint, such as `langchain4j-agent:shop?modelName=gpt-6-luna`. Each provider needs its module of LangChain4j as a dependency, with the group `dev.langchain4j`. The Camel CLI adds it for you.

  
| `provider` | Dependency | Good to know |
| --- | --- | --- |
| `ollama` | `langchain4j-ollama` | Needs `baseUrl`, and has no `apiKey` |
| `openai` | `langchain4j-open-ai` | With `baseUrl`, also for other servers with the same API, such as vLLM and LM Studio |
| `anthropic` | `langchain4j-anthropic` |  |
| `gemini` | `langchain4j-google-ai-gemini` |  |
| `vertex-ai` | `langchain4j-vertex-ai` |  |
| `mistral` | `langchain4j-mistral-ai` |  |
| `azure-openai` | `langchain4j-azure-open-ai` | `modelName` is the name of your deployment |
| `bedrock` | `langchain4j-bedrock` | Uses the login of the AWS SDK, and no `apiKey` |
| `hugging-face` | `langchain4j-hugging-face` | `apiKey` is the access token |
| `github` | `langchain4j-github-models` | `apiKey` is the GitHub token |

-   For another provider, set `customProvider` to the name of its LangChain4j class, such as `dev.langchain4j.model.jlama.JlamaChatModel`
    
-   Options that only one provider has begin with `model.`, such as `model.numPredict=512` for Ollama. In `application.properties`, they begin with `camel.component.langchain4j-agent.model-properties.`
    
-   An option that the provider does not know stops the application at the start, with an error
    
-   The model must be able to call tools. The list of models at [ollama.com](https://ollama.com/search?c=tools) shows which ones can
    

> **Note**
> LangChain4j uses the Chat Completions API of OpenAI. There, `gpt-6-luna` only calls tools with `reasoningEffort=none`. The reasoning models of OpenAI also refuse a `temperature` other than their default.

### Four Ways to Set Up an Agent

The options of the provider are enough for a model with tools. For a memory, documents or checks, you need a bean:

 
| Option | When to use it |
| --- | --- |
| `provider` | You only need a model, tools and JSON answers. No Java code |
| `agentConfiguration` | You need more, such as [a memory](#_memory). The bean has the settings, and Camel creates the agent. [All settings](#_agent_configuration) |
| `agent` | You have an agent of your own, a class that implements `Agent`. Camel also takes a bean with the same name as the endpoint, such as `shop` |
| `agentFactory` | The agent is not the same for each message. Camel calls your `AgentFactory` for each one |

When you set more than one, the last one in this table wins. With `agent` and `agentFactory`, the options that change the agent do not work, such as `jsonSchema` and `guardrailTags`.

## What You Send, and What You Get

The body is the question, and afterwards it is the answer, as text. Headers tell the agent more:

**Java**

```java
from("direct:ask")
    .setHeader("CamelLangChain4jAgentSystemMessage",
        constant("You work for a lamp shop. Answer in one short sentence."))
    .to("langchain4j-agent:shop?tags=orders")
    .log("${body}, ${header.CamelLangChain4jAgentTotalTokenCount} tokens");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <setHeader name="CamelLangChain4jAgentSystemMessage">
    <constant>You work for a lamp shop. Answer in one short sentence.</constant>
  </setHeader>
  <to uri="langchain4j-agent:shop?tags=orders"/>
  <log message="${body}, ${header.CamelLangChain4jAgentTotalTokenCount} tokens"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - setHeader:
            name: CamelLangChain4jAgentSystemMessage
            expression:
              constant:
                expression: You work for a lamp shop. Answer in one short sentence.
        - to:
            uri: langchain4j-agent:shop
            parameters:
              tags: orders
        - log:
            message: "${body}, ${header.CamelLangChain4jAgentTotalTokenCount} tokens"
```

 
| Header that you set | What it does |
| --- | --- |
| `CamelLangChain4jAgentSystemMessage` | Tells the model its role and its rules |
| `CamelLangChain4jAgentMemoryId` | The conversation that this message belongs to. See [Remember the Conversation](#_memory) |
| `CamelLangChain4jAgentUserMessage` | The question, when the body is a file. See [Files, Pictures and Audio](others/langchain4j-agent-multimodal.md) |
| `CamelLangChain4jAgentExcludeTags` | Takes tools away for this message. See [Fewer Tools for Some Users](#_exclude_tools) | 
| Header that you get | Value |
| --- | --- |
| `CamelLangChain4jAgentInputTokenCount`, `...OutputTokenCount`, `...TotalTokenCount` | The number of tokens, over all calls of the model for this message. Most providers bill by them |
| `CamelLangChain4jAgentFinishReason` | `STOP` is the normal end. `LENGTH` means that the answer is cut off, or even missing, as it got too long |
| `CamelLangChain4jAgentToolExecutions` | The tools that the model called, with their input and result |
| `CamelLangChain4jAgentSources` | The texts from [your documents](#_rag) |

-   A body from HTTP is a stream. Turn it into text first with `convertBodyTo`, as in the first example
    
-   An empty text fails, and so does a `Map`. Write such a body as JSON first
    
-   From Java, you can also send an `AiAgentBody`, which has the question, the system message and the memory id
    

## Give the Model Tools

 
| Tool | How you add it |
| --- | --- |
| A Camel route | The route starts with [ai-tool](ai-tool-component.md), and the agent has one of its tags: `tags=orders,billing` |
| An MCP server | `mcpServer.time.url=...`. See [MCP Servers as Tools](others/langchain4j-agent-mcp.md) |
| A Java method | `withCustomTools` of the [agent configuration](#_java_tools) |

You can use all three together. The model only knows the name, the description and the parameters of a tool, so write a clear description.

What to know about the route of a tool:

-   Each parameter is a header, such as `orderId`. The other headers and the body of your message are not there
    
-   The exchange properties and variables of your message are there. So keep the name of the user in a property, and check it in the route of the tool. The model cannot change it
    
-   The body at the end is the result. Without one, the model gets `No result`
    

> **Important**
> The model chooses the values of the parameters, and a user can talk it into other values. Check them as you check the input of a web page. See [Authorizing tool calls](ai-tool-component.md#_authorizing_tool_calls).

### When a Tool Fails

When the route of a tool fails, your message goes on. The model gets the text of the exception as the result, and can tell the user that it did not work.

> **Caution**
> This text can have the name of a server or a part of a SQL statement in it. Catch the error in the tool, and give a text of your own:

**Java**

```java
from("ai-tool:stock?tags=orders"
    + "&description=Gives how many of a product we have"
    + "&parameter.product=string")
    .doTry()
        .to("http:stock.example.com/api?httpMethod=GET")
    .doCatch(Exception.class)
        .log("Stock: ${exception.message}")
        .setBody(constant("The stock is not known at the moment"))
    .end();
```

**XML**

```xml
<route>
  <from uri="ai-tool:stock?tags=orders&amp;
             description=Gives how many of a product we have&amp;
             parameter.product=string"/>
  <doTry>
    <to uri="http:stock.example.com/api?httpMethod=GET"/>
    <doCatch>
      <exception>java.lang.Exception</exception>
      <log message="Stock: ${exception.message}"/>
      <setBody>
        <constant>The stock is not known at the moment</constant>
      </setBody>
    </doCatch>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-tool:stock
      parameters:
        tags: orders
        description: Gives how many of a product we have
        parameter.product: string
      steps:
        - doTry:
            steps:
              - to:
                  uri: http:stock.example.com/api
                  parameters:
                    httpMethod: GET
            doCatch:
              - exception:
                  - java.lang.Exception
                steps:
                  - log:
                      message: "Stock: ${exception.message}"
                  - setBody:
                      expression:
                        constant:
                          expression: The stock is not known at the moment
```

### Fewer Tools for Some Users

The header `CamelLangChain4jAgentExcludeTags` takes the tools with these tags away, for one message:

**Java**

```java
from("direct:support")
    .filter(simple("${exchangeProperty.role} != 'admin'"))
        .setHeader("CamelLangChain4jAgentExcludeTags", constant("refunds"))
    .end()
    .to("langchain4j-agent:shop?tags=orders,refunds");
```

**XML**

```xml
<route>
  <from uri="direct:support"/>
  <filter>
    <simple>${exchangeProperty.role} != 'admin'</simple>
    <setHeader name="CamelLangChain4jAgentExcludeTags">
      <constant>refunds</constant>
    </setHeader>
  </filter>
  <to uri="langchain4j-agent:shop?tags=orders,refunds"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:support
      steps:
        - filter:
            expression:
              simple:
                expression: "${exchangeProperty.role} != 'admin'"
            steps:
              - setHeader:
                  name: CamelLangChain4jAgentExcludeTags
                  expression:
                    constant:
                      expression: refunds
        - to:
            uri: langchain4j-agent:shop
            parameters:
              tags: orders,refunds
```

A tool that also has another tag of the agent stays. `CamelLangChain4jAgentExcludeMcpServers` does the same with the names of MCP servers.

### Java Methods as Tools

LangChain4j can also call the methods of a class:

_Java-only: tools in a Java class_

```java
public class PriceTools {
    @Tool("Gives the price of a product in euro")
    public double price(@P(name = "product", value = "Name of the product") String product) {
        return 29.95;
    }
}
```

Add an object of this class to the configuration of the agent:

_Java-only: agent configuration with Java tools_

```java
ChatModel model = OllamaChatModel.builder()
    .baseUrl("http://localhost:11434").modelName("qwen3:0.6b").build();

getContext().getRegistry().bind("shopConfig", new AgentConfiguration()
    .withChatModel(model)
    .withCustomTools(List.of(new PriceTools())));

from("direct:price")
    .to("langchain4j-agent:shop?agentConfiguration=#shopConfig&tags=orders");
```

### Control the Calls

 
| Option | What it does |
| --- | --- |
| `maxToolCallingRoundTrips` | How often the model may ask for tools for one message. After that, the message fails. Without it, the limit of LangChain4j is 100, which can cost a lot |
| `executeToolsConcurrently=true` | When the model asks for more than one tool at once, Camel calls them at the same time |
| `compensateOnToolErrors=true` | When a tool fails, LangChain4j calls the methods with `@CompensateFor` of the Java tools that already ran, so that they can undo their work |
| `toolSearch=true` | For many tools. See [Many Tools](#_tool_search) |

Sometimes a model asks for a tool that does not exist. Then the message fails with `no such tool exists`. To tell the model about it instead:

_Java-only: an answer for an unknown tool_

```java
new AgentConfiguration()
    .withChatModel(model)
    .withHallucinatedToolNameStrategy(request ->
        ToolExecutionResultMessage.from(request, "Unknown tool: " + request.name()));
```

### Many Tools

The model reads the description of each tool with each message. With dozens of tools, this costs tokens, and the model makes more mistakes. With `toolSearch=true`, it gets one tool to search for the others:

**Java**

```java
from("direct:many")
    .to("langchain4j-agent:shop?tags=orders,erp&toolSearch=true"
        + "&toolSearchMaxResults=3");

from("ai-tool:customerAddress?tags=erp&searchable=true"
    + "&description=Gives the address of a customer"
    + "&parameter.customerId=integer")
    .setBody(simple("Customer ${header.customerId} lives in Rome"));
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:many"/>
    <to uri="langchain4j-agent:shop?tags=orders,erp&amp;toolSearch=true&amp;
             toolSearchMaxResults=3"/>
  </route>
  <route>
    <from uri="ai-tool:customerAddress?tags=erp&amp;searchable=true&amp;
               description=Gives the address of a customer&amp;
               parameter.customerId=integer"/>
    <setBody>
      <simple>Customer ${header.customerId} lives in Rome</simple>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:many
      steps:
        - to:
            uri: langchain4j-agent:shop
            parameters:
              tags: orders,erp
              toolSearch: true
              toolSearchMaxResults: 3

- route:
    from:
      uri: ai-tool:customerAddress
      parameters:
        tags: erp
        searchable: true
        description: Gives the address of a customer
        parameter.customerId: integer
      steps:
        - setBody:
            expression:
              simple:
                expression: "Customer ${header.customerId} lives in Rome"
```

-   Only routes with `searchable=true` and the tools of MCP servers are hidden. The others, and the Java methods, stay visible
    
-   The search compares words with the names and the descriptions. `toolSearchStrategy=VECTOR` compares the meaning instead, and needs an embedding model in `toolSearchEmbeddingModel`
    
-   Small models often do not use the search. Test it with your model
    

## Remember the Conversation

By default, the model knows nothing about the message before. A _chat memory_ sends the older messages again each time. This bean keeps the last 20 messages of each conversation:

**Java**

```java
ChatModel model = OllamaChatModel.builder()
    .baseUrl("http://localhost:11434").modelName("qwen3:0.6b").build();
ChatMemoryStore store = new InMemoryChatMemoryStore();

getContext().getRegistry().bind("memoryConfig", new AgentConfiguration()
    .withChatModel(model)
    .withChatMemoryProvider(id -> MessageWindowChatMemory.builder()
        .id(id).maxMessages(20).chatMemoryStore(store).build()));
```

**XML**

```xml
<camel>
  <bean name="memoryConfig" type="org.apache.camel.component.langchain4j.agent.api.AgentConfiguration"
        scriptLanguage="groovy">
    <script>
      import dev.langchain4j.memory.chat.MessageWindowChatMemory
      import dev.langchain4j.model.ollama.OllamaChatModel
      import dev.langchain4j.store.memory.chat.InMemoryChatMemoryStore
      import org.apache.camel.component.langchain4j.agent.api.AgentConfiguration

      def model = OllamaChatModel.builder()
          .baseUrl('http://localhost:11434').modelName('qwen3:0.6b').build()
      def store = new InMemoryChatMemoryStore()
      new AgentConfiguration()
          .withChatModel(model)
          .withChatMemoryProvider { id -> MessageWindowChatMemory.builder()
              .id(id).maxMessages(20).chatMemoryStore(store).build() }
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: memoryConfig
      type: org.apache.camel.component.langchain4j.agent.api.AgentConfiguration
      scriptLanguage: groovy
      script: |
        import dev.langchain4j.memory.chat.MessageWindowChatMemory
        import dev.langchain4j.model.ollama.OllamaChatModel
        import dev.langchain4j.store.memory.chat.InMemoryChatMemoryStore
        import org.apache.camel.component.langchain4j.agent.api.AgentConfiguration

        def model = OllamaChatModel.builder()
            .baseUrl('http://localhost:11434').modelName('qwen3:0.6b').build()
        def store = new InMemoryChatMemoryStore()
        new AgentConfiguration()
            .withChatModel(model)
            .withChatMemoryProvider { id -> MessageWindowChatMemory.builder()
                .id(id).maxMessages(20).chatMemoryStore(store).build() }
```

> **Note**
> The Camel CLI finds the classes of this bean only with `--dep`: `camel run . --dep=camel:langchain4j-agent --dep=dev.langchain4j:langchain4j-ollama:LC4JV`.

The header `CamelLangChain4jAgentMemoryId` says which conversation a message belongs to:

**Java**

```java
from("direct:chat")
    .setHeader("CamelLangChain4jAgentMemoryId",
        simple("${exchangeProperty.customerId}"))
    .to("langchain4j-agent:shop?agentConfiguration=#memoryConfig"
        + "&tags=orders");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <setHeader name="CamelLangChain4jAgentMemoryId">
    <simple>${exchangeProperty.customerId}</simple>
  </setHeader>
  <to uri="langchain4j-agent:shop?agentConfiguration=#memoryConfig&amp;
           tags=orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - setHeader:
            name: CamelLangChain4jAgentMemoryId
            expression:
              simple:
                expression: "${exchangeProperty.customerId}"
        - to:
            uri: langchain4j-agent:shop
            parameters:
              agentConfiguration: "#memoryConfig"
              tags: orders
```

-   You need the `chatMemoryStore`. Camel creates the agent again for each message, so without a store, it forgets everything, and there is no error
    
-   `InMemoryChatMemoryStore` loses all conversations when the application stops. To keep them, write a class that implements `ChatMemoryStore` and saves them in a database, or use one of [LangChain4j](https://docs.langchain4j.dev/integrations/memory-stores/)
    
-   Without the header, the message fails
    

> **Caution**
> Who knows the id of a conversation can read it, by asking the model. Take the id from the login of the user, and not from a header or parameter that the user sends.

## Get JSON Instead of Text

A route can work better with data than with sentences. Describe what you want with a JSON schema, here in the file `order.json`:

```json
{
  "type": "object",
  "properties": {
    "customer": { "type": "string", "description": "Name of the customer" },
    "total": { "type": "number", "description": "Total price in euro" }
  },
  "required": ["customer", "total"]
}
```

This route reads the order out of each text file:

**Java**

```java
from("file:mails?noop=true")
    .setHeader("CamelLangChain4jAgentUserMessage",
        constant("Read the order from this mail"))
    .to("langchain4j-agent:reader?jsonSchema=classpath:order.json")
    .unmarshal().json()
    .log("${body[customer]} pays ${body[total]} euro");
```

**XML**

```xml
<route>
  <from uri="file:mails?noop=true"/>
  <setHeader name="CamelLangChain4jAgentUserMessage">
    <constant>Read the order from this mail</constant>
  </setHeader>
  <to uri="langchain4j-agent:reader?jsonSchema=classpath:order.json"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="${body[customer]} pays ${body[total]} euro"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:mails
      parameters:
        noop: true
      steps:
        - setHeader:
            name: CamelLangChain4jAgentUserMessage
            expression:
              constant:
                expression: Read the order from this mail
        - to:
            uri: langchain4j-agent:reader
            parameters:
              jsonSchema: classpath:order.json
        - unmarshal:
            json: {}
        - log:
            message: "${body[customer]} pays ${body[total]} euro"
```

The mail `Hello, we take two lamps for 59.90 euro in total. Regards, Anna` gives `Anna pays 59.9 euro`.

-   The body is JSON as text. `unmarshal` makes a `Map` of it
    
-   `outputClass=com.example.Order` takes the schema from a Java class instead. Use `unmarshal().json(Order.class)` to get an object of this class. `@JsonProperty(required = true)` and `@Description` on the fields help the model
    
-   Set only one of the two options. They need `provider` or `agentConfiguration`
    
-   The model must support this. Small models can also put a wrong value into the right field, so check the values that matter
    

## Answer from Your Documents (RAG)

The model does not know your documents. With _retrieval-augmented generation_ (RAG), the agent searches them for each question, and sends the best pieces along with it:

_Java-only: agent that searches a vector database_

```java
EmbeddingModel embeddings = OllamaEmbeddingModel.builder()
    .baseUrl("http://localhost:11434").modelName("all-minilm").build();

ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(store)
    .embeddingModel(embeddings)
    .maxResults(3)
    .minScore(0.7)
    .build();

getContext().getRegistry().bind("docsConfig", new AgentConfiguration()
    .withChatModel(model)
    .withRetrievalAugmentor(DefaultRetrievalAugmentor.builder()
        .contentRetriever(retriever).build()));

from("direct:docs")
    .to("langchain4j-agent:docs?agentConfiguration=#docsConfig");
```

-   `store` is the `EmbeddingStore` with your texts. [LangChain4j Ingest](langchain4j-ingest-component.md) fills it
    
-   The header `CamelLangChain4jAgentSources` has the pieces that were found, so that you can show where the answer comes from
    
-   `minScore` leaves out pieces that do not fit. Without it, the model always gets three, even for a question about something else
    
-   A Camel route can do the search too, for example in a SQL database. See [LangChain4j Content Retriever](others/langchain4j-content-retriever.md)
    

## Check Questions and Answers

A _guardrail_ checks the question before the model gets it, or the answer before your route gets it. It can stop a question with a credit card number, for example. You can use ready ones, or write the check as a Camel route. See [Guardrails](others/langchain4j-agent-guardrails.md).

## When the Model Fails

The exchange property `CamelAiErrorCategory` tells what kind of error it was, for all providers:

  
| Category | What happened | What to do |
| --- | --- | --- |
| `RATE_LIMIT` | Too many calls | Wait and try again |
| `SERVER_ERROR` | The provider has a problem, or took longer than `timeout` | Try again |
| `AUTH` | The API key is wrong | Trying again does not help |
| `VALIDATION` | The request is wrong, such as an unknown model, or the moderation stopped the question | Trying again does not help |
| `UNKNOWN` | All others, such as no connection, too many calls of tools, or a guardrail that stopped the message | Look at the exception |

LangChain4j tries some errors again by itself, a few times. This route waits longer, when there were too many calls:

**Java**

```java
onException(Exception.class)
    .onWhen(simple("${exchangeProperty.CamelAiErrorCategory} == 'RATE_LIMIT'"))
    .maximumRedeliveries(3)
    .redeliveryDelay(20000)
    .handled(true)
    .setBody(constant("Please ask again in a few minutes"));

from("direct:busy")
    .to("langchain4j-agent:shop?tags=orders");
```

**XML**

```xml
<route>
  <from uri="direct:busy"/>
  <onException>
    <exception>java.lang.Exception</exception>
    <onWhen>
      <simple>${exchangeProperty.CamelAiErrorCategory} == 'RATE_LIMIT'</simple>
    </onWhen>
    <redeliveryPolicy maximumRedeliveries="3" redeliveryDelay="20000"/>
    <handled>
      <constant>true</constant>
    </handled>
    <setBody>
      <constant>Please ask again in a few minutes</constant>
    </setBody>
  </onException>
  <to uri="langchain4j-agent:shop?tags=orders"/>
</route>
```

**YAML**

```yaml
- onException:
    exception:
      - java.lang.Exception
    onWhen:
      expression:
        simple:
          expression: "${exchangeProperty.CamelAiErrorCategory} == 'RATE_LIMIT'"
    redeliveryPolicy:
      maximumRedeliveries: 3
      redeliveryDelay: "20000"
    handled:
      constant:
        expression: "true"
    steps:
      - setBody:
          expression:
            constant:
              expression: Please ask again in a few minutes
- route:
    from:
      uri: direct:busy
      steps:
        - to:
            uri: langchain4j-agent:shop
            parameters:
              tags: orders
```

> **Caution**
> When Camel sends the message again, the agent starts from the beginning. So a tool that the model called before can run a second time.

For the types of the exceptions, see [LangChain4j Chat](langchain4j-chat-component.md#_error_handling).

## All Settings of an Agent Configuration

`AgentConfiguration` has a method for each setting. The same option on the endpoint wins over it.

 
| Method | What it sets |
| --- | --- |
| `withChatModel` | The model. You always need it |
| `withChatMemoryProvider` | [The memory](#_memory) |
| `withCustomTools` | [Java methods as tools](#_java_tools) |
| `withMcpClients`, `withMcpToolProviderFilter` | [MCP servers](others/langchain4j-agent-mcp.md), and which of their tools to use |
| `withRetrievalAugmentor` | [Your documents](#_rag) |
| `withInputGuardrailClasses`, `withOutputGuardrailClasses`, `withModerationModel` | [The checks](others/langchain4j-agent-guardrails.md) |
| `withMaxToolCallingRoundTrips`, `withExecuteToolsConcurrently`, `withCompensateOnToolErrors` | The same as the options of the endpoint. `withExecuteToolsConcurrently` also takes your own thread pool |
| `withHallucinatedToolNameStrategy`, `withToolArgumentsErrorHandler`, `withToolExecutionErrorHandler` | What the model gets when it asks for an unknown tool, sends wrong parameters, or a tool fails |
| `withAiServicesCustomizer` | Everything else that the `AiServices` builder of LangChain4j can do |

For example, to log each call of a tool:

_Java-only: customizer for the AiServices builder_

```java
new AgentConfiguration()
    .withChatModel(model)
    .withAiServicesCustomizer(builder -> builder
        .beforeToolExecution(t -> log.info("Calling {}", t.request().name()))
        .afterToolExecution(t -> log.info("Result: {}", t.result())));
```

The customizer runs last, so it can replace what Camel has set. For example, do not set a `chatRequestTransformer` there when you use `jsonSchema` or `outputClass`, as Camel needs it to send the schema. The options `guardrailTags`, `guardrailMaxRetries` and `toolSearchStrategy` are applied after it.

## Log In with OAuth

Some companies put a gateway in front of the model, which wants an OAuth token and not an API key. Build the model as a bean, and let Camel get the token:

_Java-only: model with a token from camel-oauth_

```java
ChatModel model = OpenAiChatModel.builder()
    .baseUrl("https://gateway.example.com/v1")
    .modelName("gpt-6-luna")
    .customHeaders(() -> {
        try {
            return Map.of("Authorization", "Bearer "
                + OAuthHelper.resolveOAuthToken(getContext(), "gateway"));
        } catch (Exception e) {
            throw new RuntimeCamelException(e);
        }
    })
    .build();

getContext().getRegistry().bind("gatewayConfig",
    new AgentConfiguration().withChatModel(model));
```

The profile `gateway` is in `application.properties`. You need the dependency `camel-oauth`:

```properties
camel.oauth.gateway.client-id = camel-client
camel.oauth.gateway.client-secret = {{env:CLIENT_SECRET}}
camel.oauth.gateway.token-endpoint = https://login.example.com/token
```

For a login to MCP servers, see [MCP Servers as Tools](others/langchain4j-agent-mcp.md#_oauth).

## More Pages

-   [Guardrails](others/langchain4j-agent-guardrails.md): check questions and answers
    
-   [MCP Servers as Tools](others/langchain4j-agent-mcp.md)
    
-   [Files, Pictures and Audio](others/langchain4j-agent-multimodal.md)
    
-   [LangChain4j with Spring Boot](../../manual/langchain4j-spring-boot-integration.md)
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LangChain4j Agent endpoint is configured using URI syntax:

```
langchain4j-agent:agentId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **agentId** (producer) | **Required** The id of the agent. When none of agent, agentFactory, agentConfiguration and provider is set, the producer looks up the bean of type Agent with this name in the registry. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **agent** (producer) | **Autowired** The agent that answers the messages, an org.apache.camel.component.langchain4j.agent.api.Agent. It takes precedence over agentConfiguration, and agentFactory takes precedence over it. |  | Agent |
| **agentConfiguration** (producer) | **Autowired** The settings of LangChain4j (chat model, chat memory, tools, RAG, guardrails, and so on) from which the producer creates the agent: an AgentWithMemory when a ChatMemoryProvider is set, otherwise an AgentWithoutMemory. The agent and agentFactory options take precedence over it. |  | AgentConfiguration |
| **agentFactory** (producer) | **Autowired** The factory whose createAgent method the producer calls for each message, to create the agent that answers it. It takes precedence over agent and agentConfiguration. |  | AgentFactory |
| **compensateOnToolErrors** (producer) | Whether LangChain4j runs the compensating actions when a tool fails: the methods annotated with @CompensateFor for the tools that already ran. When set, it replaces the value of the agentConfiguration. Only works when Camel creates the agent, from agentConfiguration or provider. |  | Boolean |
| **executeToolsConcurrently** (producer) | Whether LangChain4j runs the tools that the model requests in one response concurrently, on the executor of the agentConfiguration or else on a Camel thread pool; each route tool runs on a copy of the exchange. When set, it replaces the value of the agentConfiguration. Only works when Camel creates the agent, from agentConfiguration or provider. |  | Boolean |
| **guardrailMaxRetries** (producer) | The maximum number of times the output guardrails check an answer of the model, the first one included: a retry or reprompt outcome calls the model again at most this value minus one times. 0 or 1 disable retries. When not set, the max retries of the agentConfiguration (aiServicesCustomizer) apply, else the default of the AI framework: 2 (one retry) in LangChain4j, quarkus.langchain4j.guardrails.max-retries (3) on Quarkus. When set, it wins over both. Only works when Camel creates the agent, from agentConfiguration or provider: with agent, agentFactory or an Agent bean from the registry, the producer fails to start, also when the option is set on the component. A negative value is rejected. |  | Integer |
| **guardrailTags** (producer) | A comma-separated list of guardrail tags. The agent checks each message with the routes that start from an ai-guardrail endpoint with one of these tags: the input routes before the model is called, the output routes on its answer. A tag may have input routes, output routes or both. A tag without any route fails the startup when the agent starts with the context; for an agent route added later, its calls fail until the tag has a route. Requires camel-ai-guardrail on the classpath. Only works when Camel creates the agent, from agentConfiguration or provider: an endpoint with agent or agentFactory, or with an Agent bean from the registry (autowired or looked up by the agent id), fails to start, also when the option is set on the component. |  | String |
| **jsonSchema** (producer) | The JSON schema that the answer of the model must follow, inline or as a resource (classpath:, file:, …​). Camel sends it to the model as the response format, and the body is the answer as JSON text. Only works when Camel creates the agent, from agentConfiguration or provider, and not together with outputClass: otherwise the producer fails to start. |  | String |
| **maxToolCallingRoundTrips** (producer) | The maximum number of tool-calling round trips per message, each one model call and the tools that this call requests. A value above 0 replaces the value of the agentConfiguration; with 0, that value applies, or the LangChain4j default when it is not set either. Only works when Camel creates the agent, from agentConfiguration or provider. | 0 | int |
| **outputClass** (producer) | The Java class, a POJO with public fields or getters, from which Camel derives the JSON schema that the answer of the model must follow. The body is the answer as JSON text, not an instance of the class. Only works when Camel creates the agent, from agentConfiguration or provider, and not together with jsonSchema: otherwise the producer fails to start. |  | Class |
| **tags** (producer) | A comma-separated list of tags. The routes that start from an ai-tool endpoint with one of these tags are offered to the model as tools. The CamelLangChain4jAgentExcludeTags header removes tags from this list for one message. |  | String |
| **toolSearch** (producer) | Whether to leave the route tools with searchable=true and the MCP tools out of the first request to the model, and give the model one search tool (tool\_search\_tool) to find them; the other route tools and the customTools of the agentConfiguration are always sent. It controls what the model sees, not what it may call, and does not search a tool provider set outside Camel. Only works when Camel creates the agent, from agentConfiguration or provider. | false | boolean |
| **toolSearchEmbeddingModel** (producer) | **Autowired** The LangChain4j embedding model that turns the tool descriptions and the search query into vectors. Required when toolSearchStrategy is VECTOR, and not used otherwise. |  | EmbeddingModel |
| **toolSearchMaxResults** (producer) | The maximum number of tools that one call of the search tool returns, at least 1. Route tools and MCP tools are ranked together. | 5 | int |
| **toolSearchStrategy** (producer) | 
How tool search ranks route and MCP tools. 'KEYWORD' matches the tool name and description. 'VECTOR' uses cosine similarity and requires toolSearchEmbeddingModel. Vector search does not fall back to keyword search.

Enum values:

-   KEYWORD
    
-   VECTOR
    





 | KEYWORD | AiToolSearchStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **mcpClients** (advanced) | The MCP (Model Context Protocol) clients, of type dev.langchain4j.mcp.client.McpClient, whose tools are offered to the model, as references to beans in the registry, for example #myMcpClient1,#myMcpClient2. The producer does not close them. |  | List |
| **mcpServer** (advanced) | The MCP servers whose tools are offered to the model, as mcpServer.myServer.myProperty=myValue, where myServer is the name of the server; the producer creates a client per server when it starts and closes it when it stops. The properties are transportType (stdio by default, or http or streamableHttp, which both use the Streamable HTTP transport), command (comma-separated, for stdio), environment.myKey=myValue (for stdio), url (for HTTP), timeout (in seconds, 60 by default), logRequests, logResponses, oauthProfile (the camel-oauth profile that supplies a bearer token for HTTP), and protocolVersion (the MCP protocol version, detected by default; set 2025-11-25 for an older server that stops when the client asks for a newer version). This is a multi-value option with prefix: mcpServer. |  | Map |
| **baseUrl** (model) | The URL of the provider’s API ([http://localhost:11434](http://localhost:11434) for a local Ollama), when the model is created from the provider. The provider’s default when not set. |  | String |
| **modelName** (model) | The name of the model at the provider (qwen2.5, gpt-6-luna, …​), when the model is created from the provider. |  | String |
| **provider** (model) | 

The LangChain4j provider of the chat model that drives the agent, to create the model from the options here (modelName, baseUrl, apiKey, temperature, timeout, and provider-specific model.\* properties) instead of an AgentConfiguration bean. The LangChain4j module of the provider (dev.langchain4j:langchain4j-ollama, …​) must be on the classpath; the Camel CLI downloads it. Ignored when agent, agentFactory or agentConfiguration is set. For a provider not listed, set customProvider instead.

Enum values:

-   ollama
    
-   openai
    
-   anthropic
    
-   azure-openai
    
-   mistral
    
-   gemini
    
-   vertex-ai
    
-   github
    
-   hugging-face
    
-   bedrock
    





 |  | String |
| **temperature** (model) | The sampling temperature of the model, when the model is created from the provider. |  | Double |
| **timeout** (model) | The request timeout of the model (30s, 2m), when the model is created from the provider. |  | Duration |
| **customProvider** (model (advanced)) | The fully qualified class name of the LangChain4j model class of a provider that is not listed in provider (dev.langchain4j.model.jlama.JlamaChatModel), created from the options here through its builder() as a listed provider is. Set either provider or customProvider. |  | String |
| **modelProperties** (model (advanced)) | Provider-specific properties of the model, set on the model’s builder as they are (model.numPredict=512 for Ollama, model.maxTokens=1024 for OpenAI), when the model is created from the provider. This is a multi-value option with prefix: model. |  | Map |
| **apiKey** (security) | The API key or access token of the provider, when the model is created from the provider. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.langchain4j-agent.`

All 28 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **agent** (producer) | **Autowired** The agent that answers the messages, an org.apache.camel.component.langchain4j.agent.api.Agent. It takes precedence over agentConfiguration, and agentFactory takes precedence over it. |  | Agent |
| **agentConfiguration** (producer) | **Autowired** The settings of LangChain4j (chat model, chat memory, tools, RAG, guardrails, and so on) from which the producer creates the agent: an AgentWithMemory when a ChatMemoryProvider is set, otherwise an AgentWithoutMemory. The agent and agentFactory options take precedence over it. |  | AgentConfiguration |
| **agentFactory** (producer) | **Autowired** The factory whose createAgent method the producer calls for each message, to create the agent that answers it. It takes precedence over agent and agentConfiguration. |  | AgentFactory |
| **compensateOnToolErrors** (producer) | Whether LangChain4j runs the compensating actions when a tool fails: the methods annotated with @CompensateFor for the tools that already ran. When set, it replaces the value of the agentConfiguration. Only works when Camel creates the agent, from agentConfiguration or provider. |  | Boolean |
| **configuration** (producer) | The configuration shared by the endpoints. Each endpoint starts from a copy of it. |  | LangChain4jAgentConfiguration |
| **executeToolsConcurrently** (producer) | Whether LangChain4j runs the tools that the model requests in one response concurrently, on the executor of the agentConfiguration or else on a Camel thread pool; each route tool runs on a copy of the exchange. When set, it replaces the value of the agentConfiguration. Only works when Camel creates the agent, from agentConfiguration or provider. |  | Boolean |
| **guardrailMaxRetries** (producer) | The maximum number of times the output guardrails check an answer of the model, the first one included: a retry or reprompt outcome calls the model again at most this value minus one times. 0 or 1 disable retries. When not set, the max retries of the agentConfiguration (aiServicesCustomizer) apply, else the default of the AI framework: 2 (one retry) in LangChain4j, quarkus.langchain4j.guardrails.max-retries (3) on Quarkus. When set, it wins over both. Only works when Camel creates the agent, from agentConfiguration or provider: with agent, agentFactory or an Agent bean from the registry, the producer fails to start, also when the option is set on the component. A negative value is rejected. |  | Integer |
| **guardrailTags** (producer) | A comma-separated list of guardrail tags. The agent checks each message with the routes that start from an ai-guardrail endpoint with one of these tags: the input routes before the model is called, the output routes on its answer. A tag may have input routes, output routes or both. A tag without any route fails the startup when the agent starts with the context; for an agent route added later, its calls fail until the tag has a route. Requires camel-ai-guardrail on the classpath. Only works when Camel creates the agent, from agentConfiguration or provider: an endpoint with agent or agentFactory, or with an Agent bean from the registry (autowired or looked up by the agent id), fails to start, also when the option is set on the component. |  | String |
| **jsonSchema** (producer) | The JSON schema that the answer of the model must follow, inline or as a resource (classpath:, file:, …​). Camel sends it to the model as the response format, and the body is the answer as JSON text. Only works when Camel creates the agent, from agentConfiguration or provider, and not together with outputClass: otherwise the producer fails to start. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxToolCallingRoundTrips** (producer) | The maximum number of tool-calling round trips per message, each one model call and the tools that this call requests. A value above 0 replaces the value of the agentConfiguration; with 0, that value applies, or the LangChain4j default when it is not set either. Only works when Camel creates the agent, from agentConfiguration or provider. | 0 | int |
| **outputClass** (producer) | The Java class, a POJO with public fields or getters, from which Camel derives the JSON schema that the answer of the model must follow. The body is the answer as JSON text, not an instance of the class. Only works when Camel creates the agent, from agentConfiguration or provider, and not together with jsonSchema: otherwise the producer fails to start. |  | Class |
| **tags** (producer) | A comma-separated list of tags. The routes that start from an ai-tool endpoint with one of these tags are offered to the model as tools. The CamelLangChain4jAgentExcludeTags header removes tags from this list for one message. |  | String |
| **toolSearch** (producer) | Whether to leave the route tools with searchable=true and the MCP tools out of the first request to the model, and give the model one search tool (tool\_search\_tool) to find them; the other route tools and the customTools of the agentConfiguration are always sent. It controls what the model sees, not what it may call, and does not search a tool provider set outside Camel. Only works when Camel creates the agent, from agentConfiguration or provider. | false | boolean |
| **toolSearchEmbeddingModel** (producer) | **Autowired** The LangChain4j embedding model that turns the tool descriptions and the search query into vectors. Required when toolSearchStrategy is VECTOR, and not used otherwise. |  | EmbeddingModel |
| **toolSearchMaxResults** (producer) | The maximum number of tools that one call of the search tool returns, at least 1. Route tools and MCP tools are ranked together. | 5 | int |
| **toolSearchStrategy** (producer) | 
How tool search ranks route and MCP tools. 'KEYWORD' matches the tool name and description. 'VECTOR' uses cosine similarity and requires toolSearchEmbeddingModel. Vector search does not fall back to keyword search.

Enum values:

-   KEYWORD
    
-   VECTOR
    





 | KEYWORD | AiToolSearchStrategy |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **mcpClients** (advanced) | The MCP (Model Context Protocol) clients, of type dev.langchain4j.mcp.client.McpClient, whose tools are offered to the model, as references to beans in the registry, for example #myMcpClient1,#myMcpClient2. The producer does not close them. |  | List |
| **mcpServer** (advanced) | The MCP servers whose tools are offered to the model, as mcpServer.myServer.myProperty=myValue, where myServer is the name of the server; the producer creates a client per server when it starts and closes it when it stops. The properties are transportType (stdio by default, or http or streamableHttp, which both use the Streamable HTTP transport), command (comma-separated, for stdio), environment.myKey=myValue (for stdio), url (for HTTP), timeout (in seconds, 60 by default), logRequests, logResponses, oauthProfile (the camel-oauth profile that supplies a bearer token for HTTP), and protocolVersion (the MCP protocol version, detected by default; set 2025-11-25 for an older server that stops when the client asks for a newer version). This is a multi-value option with prefix: mcpServer. |  | Map |
| **baseUrl** (model) | The URL of the provider’s API ([http://localhost:11434](http://localhost:11434) for a local Ollama), when the model is created from the provider. The provider’s default when not set. |  | String |
| **modelName** (model) | The name of the model at the provider (qwen2.5, gpt-6-luna, …​), when the model is created from the provider. |  | String |
| **provider** (model) | 

The LangChain4j provider of the chat model that drives the agent, to create the model from the options here (modelName, baseUrl, apiKey, temperature, timeout, and provider-specific model.\* properties) instead of an AgentConfiguration bean. The LangChain4j module of the provider (dev.langchain4j:langchain4j-ollama, …​) must be on the classpath; the Camel CLI downloads it. Ignored when agent, agentFactory or agentConfiguration is set. For a provider not listed, set customProvider instead.

Enum values:

-   ollama
    
-   openai
    
-   anthropic
    
-   azure-openai
    
-   mistral
    
-   gemini
    
-   vertex-ai
    
-   github
    
-   hugging-face
    
-   bedrock
    





 |  | String |
| **temperature** (model) | The sampling temperature of the model, when the model is created from the provider. |  | Double |
| **timeout** (model) | The request timeout of the model (30s, 2m), when the model is created from the provider. |  | Duration |
| **customProvider** (model (advanced)) | The fully qualified class name of the LangChain4j model class of a provider that is not listed in provider (dev.langchain4j.model.jlama.JlamaChatModel), created from the options here through its builder() as a listed provider is. Set either provider or customProvider. |  | String |
| **modelProperties** (model (advanced)) | Provider-specific properties of the model, set on the model’s builder as they are (model.numPredict=512 for Ollama, model.maxTokens=1024 for OpenAI), when the model is created from the provider. This is a multi-value option with prefix: model. |  | Map |
| **apiKey** (security) | The API key or access token of the provider, when the model is created from the provider. |  | String |

## Message Headers

The LangChain4j Agent component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLangChain4jAgentSystemMessage** (producer) Constant: [`SYSTEM_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#SYSTEM_MESSAGE) | The system message that the agent sends to the model with the user message. Not used when the body is an AiAgentBody, which holds its own system message. |  | String |
| **CamelLangChain4jAgentMemoryId** (producer) Constant: [`MEMORY_ID`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#MEMORY_ID) | The id of the conversation in the chat memory, required by an agent with a ChatMemoryProvider and not used by an agent without one. Not used when the body is an AiAgentBody, which holds its own memory id. |  | Object |
| **CamelLangChain4jAgentUserMessage** (producer) Constant: [`USER_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#USER_MESSAGE) | The text of the user message that goes with a file, bytes or a stream in the body. With a text body, this header replaces the text of the body. Not used when the body is an AiAgentBody. |  | String |
| **CamelLangChain4jAgentMediaType** (producer) Constant: [`MEDIA_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#MEDIA_TYPE) | The media type (MIME type) of a file, bytes or a stream in the body, for example image/png. It takes precedence over the content type headers and over the file name extension. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#CONTENT_TYPE) | The content type of bytes or a stream in the body, read when the CamelLangChain4jAgentMediaType header and the content type headers of the cloud storage components (such as CamelAwsS3ContentType) are not set, before CamelFileContentType. |  | String |
| **CamelFileContentType** (producer) Constant: [`FILE_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#FILE_CONTENT_TYPE) | The content type of a file, bytes or a stream in the body, as the file components set it. Read when the CamelLangChain4jAgentMediaType header is not set, before the file name extension. |  | String |
| **CamelFileName** (producer) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#FILE_NAME) | The name of the file in the body, as the file components set it. Its extension gives the media type of a file, bytes or a stream when no content type header is set. |  | String |
| **CamelLangChain4jAgentExcludeTags** (producer) Constant: [`EXCLUDE_TAGS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#EXCLUDE_TAGS) | A comma-separated list of tags to remove from the tags option for this message. A route tool is still offered when another of its tags remains. |  | String |
| **CamelLangChain4jAgentExcludeMcpServers** (producer) Constant: [`EXCLUDE_MCP_SERVERS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#EXCLUDE_MCP_SERVERS) | A comma-separated list of MCP server names whose tools the model is not offered for this message. The name is the key of the McpClient, or myServer of the mcpServer option. |  | String |
| **CamelLangChain4jAgentFinishReason** (producer) Constant: [`FINISH_REASON`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#FINISH_REASON) | 
The reason why the model stopped generating the answer: STOP, LENGTH, TOOL\_EXECUTION, CONTENT\_FILTER, or OTHER.

Enum values:

-   STOP
    
-   LENGTH
    
-   TOOL\_EXECUTION
    
-   CONTENT\_FILTER
    
-   OTHER
    





 |  | FinishReason |
| **CamelLangChain4jAgentInputTokenCount** (producer) Constant: [`INPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#INPUT_TOKEN_COUNT) | The number of input tokens, summed over all model calls for the message. |  | int |
| **CamelLangChain4jAgentOutputTokenCount** (producer) Constant: [`OUTPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#OUTPUT_TOKEN_COUNT) | The number of output tokens, summed over all model calls for the message. |  | int |
| **CamelLangChain4jAgentTotalTokenCount** (producer) Constant: [`TOTAL_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#TOTAL_TOKEN_COUNT) | The number of input and output tokens, summed over all model calls for the message. |  | int |
| **CamelLangChain4jAgentRequestModel** (producer) Constant: [`REQUEST_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#REQUEST_MODEL) | The name of the model that the request went to, read from the chat model of the agent, or unknown when Camel cannot read it. |  | String |
| **CamelLangChain4jAgentResponseModel** (producer) Constant: [`RESPONSE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#RESPONSE_MODEL) | **Deprecated** The producer does not set it, as the Result of LangChain4j does not hold it. Deprecation note: The LangChain4j agent Result does not expose the response model name; the producer never populates this header. |  | String |
| **CamelLangChain4jAgentSources** (producer) Constant: [`SOURCES`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#SOURCES) | The contents that the retrieval augmentor (RAG) of the agent retrieved for the message, if any. |  | List |
| **CamelLangChain4jAgentToolExecutions** (producer) Constant: [`TOOL_EXECUTIONS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#TOOL_EXECUTIONS) | The tool executions, each with its request and result, that the agent ran for the message, if any. |  | List |
| **CamelLangChain4jAgentModerationFlagged** (producer) Constant: [`MODERATION_FLAGGED`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#MODERATION_FLAGGED) | Set to true when the moderation model of the agent flags the user message, and the exchange fails with a ModerationException. Not set otherwise. |  | Boolean |

## Message Body

The message body at each side of the LangChain4j Agent component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `pojo`, `bytes`, `stream` or `file` | The user message as text, or an AiAgentBody with the user message, the system message, the memory id and a content. Bytes, a stream, a file of the file consumers, a java.io.File or a java.nio.file.Path is sent as an image, audio, video, PDF or text content (JSON, XML and YAML as text), after the text of the CamelLangChain4jAgentUserMessage header or alone without it; bytes and a stream need the CamelLangChain4jAgentMediaType or Content-Type header. A Map or another object fails, and no body fails. |
| **Producer output** | `text` | The answer of the agent as text, also with outputClass or jsonSchema: unmarshal the JSON to read its fields. The token counts, the finish reason, the sources and the tool executions are in headers. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).