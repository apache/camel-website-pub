# Spring AI Chat

**Since Camel 4.17**

**Only producer is supported**

The Spring AI Chat component allows you to integrate with any Large Language Model (LLM) supported by [Spring AI](https://docs.spring.io/spring-ai/reference/).

Maven users will need to add the following dependency to their `pom.xml`:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-ai-chat</artifactId>
    <version>x.x.x</version>
</dependency>
```

## URI format

spring-ai-chat:chatId\[?options\]

Where **chatId** can be any string to uniquely identify the endpoint.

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

The Spring AI Chat component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **chatModel** (advanced) | The Spring AI ChatModel for every endpoint of this component that does not set the chatModel option. |  | ChatModel |

## Endpoint Options

The Spring AI Chat endpoint is configured using URI syntax:

spring-ai-chat:chatId

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **chatId** (producer) | A name for the endpoint, which can be any text. It does not change what the endpoint does. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **chatClient** (producer) | **Autowired** The Spring AI ChatClient that sends the requests, used as it is. The systemMessage, advisors, vectorStore, safeguardSensitiveWords, structuredOutputValidation and toolSearch options only apply when the component builds the ChatClient from chatModel, so they are not used with this option. |  | ChatClient |
| **chatModel** (producer) | **Autowired** The Spring AI ChatModel that the component builds the ChatClient from, when chatClient is not set. With chatClient, it only names the model and its provider for GenAI observability. |  | ChatModel |
| **chatOperation** (producer) | 
**Required** The chat operation. CHAT\_SINGLE\_MESSAGE sends the body as the user message (text, a Spring AI Message or media). CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT renders the Spring AI PromptTemplate of the CamelSpringAiChatPromptTemplate header with the variables of the Map in the body, and sends all its messages. CHAT\_MULTIPLE\_MESSAGES sends the List of Spring AI Messages in the body (a String is a UserMessage), such as a conversation history.

Enum values:

-   CHAT\_SINGLE\_MESSAGE
    
-   CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT
    
-   CHAT\_MULTIPLE\_MESSAGES
    





 | CHAT\_SINGLE\_MESSAGE | SpringAiChatOperations |
| **systemMessage** (producer) | The system message of every request, set as the default system text of the ChatClient that the component builds from chatModel, so it is not used with chatClient. The CamelSpringAiChatSystemMessage header replaces it for one request. |  | String |
| **tags** (producer) | Comma-separated tags of the ai-tool routes to offer to the model as tools: every request has the tools of the routes with one of these tags. |  | String |
| **toolNames** (producer) | Comma-separated tool names for selecting tools by name. Names are resolved against a ToolCallbackResolver bound in the registry (Spring Boot applications get Spring AI’s auto-configured one), then against the tools discovered via tags and configured via toolCallbacks, and finally against a ToolCallback bound in the registry under that name. An unresolvable name fails the exchange. |  | String |
| **toolSearch** (producer) | When true, route tools marked searchable and remote MCP tools are omitted from the initial model request and exposed through one synthetic search tool. Directly visible route tools and toolCallbacks stay in the request. Search is a visibility policy, not authorization. Enabling it does not skip MCP tools/list. Camel must build the ChatClient from chatModel. | false | boolean |
| **toolSearchEmbeddingModel** (producer) | **Autowired** Spring AI embedding model used when toolSearchStrategy=VECTOR. Required for vector search. |  | EmbeddingModel |
| **toolSearchMaxResults** (producer) | Maximum number of tools returned by one tool search. Route and MCP tools are ranked together. | 5 | int |
| **toolSearchStrategy** (producer) | 

How tool search ranks route and MCP tools. 'KEYWORD' matches the tool name and description. 'VECTOR' uses cosine similarity and requires toolSearchEmbeddingModel. Vector search does not fall back to keyword search.

Enum values:

-   KEYWORD
    
-   VECTOR
    





 | KEYWORD | AiToolSearchStrategy |
| **userMessage** (producer) | The text of the user message that goes with a media body (byte\[\], File, Path, InputStream or WrappedFile). A media body without this text or the CamelSpringAiChatUserMessage header, which overrides it, fails. Not used with a text body. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **advisors** (advanced) | Spring AI Advisors to add to the ChatClient that the component builds from chatModel, after its own advisors (SimpleLoggerAdvisor, SafeGuardAdvisor, QuestionAnswerAdvisor and StructuredOutputValidationAdvisor); Spring AI runs them by their order. Not used with chatClient. When the list has a memory advisor, such as the session advisors, the component adds no memory advisor of its own (sessionService, chatMemory or chatMemoryVectorStore). |  | List |
| **chatMemory** (advanced) | **Autowired** **Deprecated** Spring AI ChatMemory for keeping the conversation history across requests. The component adds a MessageChatMemoryAdvisor to each request that has the CamelSpringAiChatConversationId header, which selects the conversation; the ChatMemory decides how many messages it keeps. Not used when sessionService is set or when the advisors option has a memory advisor. Deprecation note: Spring AI 2.1 deprecates ChatMemory for removal in Spring AI 3.0. Use sessionService. |  | ChatMemory |
| **chatMemoryVectorStore** (advanced) | Spring AI VectorStore for keeping the conversation history, with semantic search. The component adds a VectorStoreChatMemoryAdvisor to each request that has the CamelSpringAiChatConversationId header: it stores the user and assistant messages of the conversation in the vector store and adds the topK of them most similar to the user message to the system message. Not used when sessionService or chatMemory is set, or when the advisors option has a memory advisor. |  | VectorStore |
| **entityClass** (advanced) | The Java class to convert the answer of the model to, with ChatClient responseEntity: the model is asked for JSON of this class (BeanOutputConverter), and the body is the object. It takes precedence over outputFormat and structuredOutputConverter. When outputClass is not set, structuredOutputValidation validates against the JSON Schema of this class. The CamelSpringAiChatEntityClass header overrides it. |  | Class |
| **maxFileSize** (advanced) | The maximum size in bytes of a File, Path, WrappedFile or InputStream body that is sent as media; a larger one fails the exchange. 0 or less means no limit. A byte\[\] body is not checked. The CamelSpringAiChatMaxFileSize header overrides it. | 1048576 | long |
| **maxTokens** (advanced) | The maximum number of tokens that the model generates in its answer. Not set, the default of the model applies. The CamelSpringAiChatMaxTokens header overrides it. |  | Integer |
| **mcpServer** (advanced) | MCP server configurations. Define servers using prefix notation, where myServer stands for the name of the server: mcpServer.myServer.transportType=streamableHttp|stdio|sse (sse is deprecated), mcpServer.myServer.command=npx (stdio), mcpServer.myServer.args=arg1,arg2 (stdio, comma-separated), mcpServer.myServer.url=http://localhost:8080/mcp (streamableHttp/sse, the URL of the endpoint of the server, path included, such as [http://localhost:8080/sse](http://localhost:8080/sse) for sse), mcpServer.myServer.oauthProfile=myProfile (OAuth profile for HTTP auth, requires camel-oauth). Avoid using MCP with this component and with camel-openai in the same application: the MCP SDK version of this component comes from Spring AI, and that of camel-openai from Camel, which can conflict. This is a multi-value option with prefix: mcpServer. |  | Map |
| **mcpTimeout** (advanced) | Timeout in seconds for MCP operations including tool execution and initialization. | 20 | int |
| **outputClass** (advanced) | The Java class that outputFormat BEAN converts the answer to; required for BEAN. structuredOutputValidation validates the answer against the JSON Schema of this class. The CamelSpringAiChatOutputClass header overrides it for the conversion. |  | Class |
| **outputFormat** (advanced) | Converts the answer of the model to structured output: BEAN to an object of outputClass (BeanOutputConverter), MAP to a Map (MapOutputConverter, from JSON) and LIST to a List of String (ListOutputConverter, from comma-separated values). The body is the converted object and the CamelSpringAiChatResponse header the text of the answer. Not case-sensitive. The CamelSpringAiChatOutputFormat header overrides it; structuredOutputConverter and entityClass take precedence. |  | String |
| **sessionMessageWindow** (advanced) | The number of the newest messages of the session that sessionService sends to the model, extended back to the start of their turn, so that a tool call is never sent without its result. The session keeps every message. 0 sends the whole session. | 20 | int |
| **sessionService** (advanced) | **Autowired** Spring AI SessionService for keeping the conversation history across requests, in a session. The CamelSpringAiChatConversationId header selects the session, which is created on first use. Without the header, no memory is used. When it is set, sessionService is used instead of chatMemory and chatMemoryVectorStore. |  | SessionService |
| **structuredOutputConverter** (advanced) | **Autowired** A Spring AI StructuredOutputConverter, such as BeanOutputConverter, MapOutputConverter or ListOutputConverter, that converts the answer of the model. Its format instructions are added to the user message, and the body is the converted object. It takes precedence over outputFormat; entityClass takes precedence over it. |  | StructuredOutputConverter |
| **structuredOutputValidation** (advanced) | Whether to validate the answer of the model against the JSON Schema of outputClass, or else entityClass, with a Spring AI StructuredOutputValidationAdvisor. While the answer is not valid, the advisor sends the request again with the validation errors added to the user message, up to structuredOutputValidationMaxAttempts times; after the last attempt, the last answer is used as it is. Needs the outputClass or entityClass option, and only applies when the component builds the ChatClient from chatModel. | false | boolean |
| **structuredOutputValidationMaxAttempts** (advanced) | The number of times that the StructuredOutputValidationAdvisor of structuredOutputValidation sends the request again, after the first one, when the answer is not valid. 0 means no retry; a negative value fails. | 3 | int |
| **systemMetadata** (advanced) | Metadata (Spring AI Message metadata) to set on the system message of the systemMessage option and of the CamelSpringAiChatSystemMessage header. The CamelSpringAiChatSystemMetadata header replaces it for the system message of the CamelSpringAiChatSystemMessage header. |  | Map |
| **temperature** (advanced) | The sampling temperature of the model: a higher value gives more random answers, a lower one more focused answers. The range depends on the model. Not set, the default of the model applies. The CamelSpringAiChatTemperature header overrides it. |  | Double |
| **toolCallbacks** (advanced) | **Autowired** Spring AI ToolCallbacks to offer to the model as tools, next to the ai-tool routes of tags; a route tool with the same name takes precedence. For the @Tool methods of a bean, use List.of(MethodToolCallbackProvider.builder().toolObjects(bean).build().getToolCallbacks()). |  | List |
| **toolContext** (advanced) | Values for the Spring AI ToolContext that a tool receives when the model calls it, such as a @Tool method with a ToolContext parameter. The entries of the CamelSpringAiChatToolContext header are added to them and take precedence. |  | Map |
| **topKSampling** (advanced) | The number of most likely tokens that the model picks the next token from (top-k sampling). Not every model supports it. Not set, the default of the model applies. The CamelSpringAiChatTopK header overrides it. Not to be confused with topK, which is for retrieval. |  | Integer |
| **topP** (advanced) | The probability mass, from 0 to 1, of nucleus sampling (top-p): the model picks the next token only from the most likely tokens whose probabilities add up to this value. Not set, the default of the model applies. The CamelSpringAiChatTopP header overrides it. |  | Double |
| **userMetadata** (advanced) | Metadata (Spring AI Message metadata) to set on the user message that CHAT\_SINGLE\_MESSAGE builds from a text or media body. The CamelSpringAiChatUserMetadata header replaces it. |  | Map |
| **ragTemplate** (rag) | The template that adds the documents of the CamelSpringAiChatAugmentedData header to the user message: {context} stands for the texts of the documents, separated by a blank line, and {question} for the text of the user message. Only for CHAT\_SINGLE\_MESSAGE with a text body. vectorStore does not use it. | Context:\\n{context}\\n\\nQuestion: {question} | String |
| **similarityThreshold** (rag) | The minimum similarity score, from 0 to 1, of the documents that the QuestionAnswerAdvisor of vectorStore retrieves. 0 accepts every document. | 0.7 | double |
| **topK** (rag) | The number of documents that the QuestionAnswerAdvisor of vectorStore retrieves, and the number of past messages that the VectorStoreChatMemoryAdvisor of chatMemoryVectorStore retrieves. It must be 0 or more, and more than 0 with chatMemoryVectorStore. | 5 | int |
| **vectorStore** (rag) | **Autowired** Spring AI VectorStore for retrieval augmented generation (RAG). The component adds a QuestionAnswerAdvisor, which searches the vector store with the text of the user message (topK, similarityThreshold) and adds the documents it finds to the user message. Only applies when the component builds the ChatClient from chatModel. |  | VectorStore |
| **safeguardFailureResponse** (security) | The answer that the SafeGuardAdvisor gives when the prompt contains one of safeguardSensitiveWords. Not set, Spring AI’s default answer applies: I’m unable to respond to that due to sensitive content. Could we rephrase or discuss something else?. |  | String |
| **safeguardSensitiveWords** (security) | Comma-separated words that block a request. The component adds a Spring AI SafeGuardAdvisor, which looks for each word in the text of all messages of the prompt (not case-sensitive, also inside other words) and, on a match, answers with safeguardFailureResponse without calling the model. It does not check the answer of the model. Only applies when the component builds the ChatClient from chatModel. |  | String |
| **safeguardOrder** (security (advanced)) | The order of the SafeGuardAdvisor among the advisors: an advisor with a lower order runs first. Not set, Spring AI’s default 0 applies. |  | Integer |

## Message Headers

The Spring AI Chat component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSpringAiChatResponse** (producer) Constant: [`CHAT_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#CHAT_RESPONSE) | The answer of the model as text. With outputFormat or structuredOutputConverter, the body is the converted object and this header the text; with entityClass, it is not set. |  | String |
| **CamelSpringAiInputTokenCount** (producer) Constant: [`INPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#INPUT_TOKEN_COUNT) | The number of input tokens used. |  | Integer |
| **CamelSpringAiOutputTokenCount** (producer) Constant: [`OUTPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#OUTPUT_TOKEN_COUNT) | The number of output tokens used. |  | Integer |
| **CamelSpringAiTotalTokenCount** (producer) Constant: [`TOTAL_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOTAL_TOKEN_COUNT) | The total number of tokens used. |  | Integer |
| **CamelSpringAiChatPromptTemplate** (producer) Constant: [`PROMPT_TEMPLATE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#PROMPT_TEMPLATE) | The Spring AI PromptTemplate of CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT, with {name} placeholders that the Map in the body fills in. Required for that operation. |  | String |
| **CamelSpringAiChatAugmentedData** (producer) Constant: [`AUGMENTED_DATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#AUGMENTED_DATA) | Documents to add to the user message as context (RAG), with ragTemplate. Only for CHAT\_SINGLE\_MESSAGE with a text body. |  | List |
| **CamelSpringAiChatSystemMessage** (producer) Constant: [`SYSTEM_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SYSTEM_MESSAGE) | The system message of this request. It replaces the systemMessage option. |  | String |
| **CamelSpringAiChatTemperature** (producer) Constant: [`TEMPERATURE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TEMPERATURE) | The sampling temperature of the model for this request. It overrides the temperature option. |  | Double |
| **CamelSpringAiChatMaxTokens** (producer) Constant: [`MAX_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MAX_TOKENS) | The maximum number of tokens that the model generates in its answer to this request. It overrides the maxTokens option. |  | Integer |
| **CamelSpringAiChatTopP** (producer) Constant: [`TOP_P`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOP_P) | The probability mass, from 0 to 1, of nucleus sampling (top-p) for this request. It overrides the topP option. |  | Double |
| **CamelSpringAiChatTopK** (producer) Constant: [`TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOP_K) | The number of most likely tokens that the model picks the next token from (top-k sampling) for this request. It overrides the topKSampling option. |  | Integer |
| **CamelSpringAiChatUserMessage** (producer) Constant: [`USER_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#USER_MESSAGE) | The text of the user message that goes with a media body. It overrides the userMessage option. |  | String |
| **CamelSpringAiChatMediaData** (producer) Constant: [`MEDIA_DATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MEDIA_DATA) | Not used: the component reads the media from the message body. |  | byte\[\] |
| **CamelSpringAiChatMediaType** (producer) Constant: [`MEDIA_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MEDIA_TYPE) | The media type (MIME type) of a media body, such as image/png or audio/wav. Without it, a byte\[\] body is image/png, and a file gets the media type of the CamelFileContentType header or of its file name extension. |  | String |
| **CamelSpringAiChatOutputFormat** (producer) Constant: [`OUTPUT_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#OUTPUT_FORMAT) | The output format for this request: BEAN, MAP or LIST, or a Spring AI StructuredOutputConverter. A converter takes precedence over the structuredOutputConverter option, and a format name over the outputFormat option. |  | String |
| **CamelSpringAiChatOutputClass** (producer) Constant: [`OUTPUT_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#OUTPUT_CLASS) | The Java class that the BEAN output format converts the answer to. It overrides the outputClass option. |  | Class |
| **CamelSpringAiChatStructuredOutput** (producer) Constant: [`STRUCTURED_OUTPUT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#STRUCTURED_OUTPUT) | The answer of the model converted by outputFormat or structuredOutputConverter, which is also the body. |  | Object |
| **CamelSpringAiChatSafeguardSensitiveWords** (producer) Constant: [`SAFEGUARD_SENSITIVE_WORDS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SAFEGUARD_SENSITIVE_WORDS) | Comma-separated words that block this request, in addition to the words of the safeguardSensitiveWords option: a SafeGuardAdvisor for this request answers with the failure response, without calling the model, when the prompt contains one of them. The header cannot remove the words of the option. |  | String |
| **CamelSpringAiChatSafeguardFailureResponse** (producer) Constant: [`SAFEGUARD_FAILURE_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SAFEGUARD_FAILURE_RESPONSE) | The answer of the SafeGuardAdvisor of this request when the prompt contains a sensitive word. It overrides the safeguardFailureResponse option. |  | String |
| **CamelSpringAiChatSafeguardOrder** (producer) Constant: [`SAFEGUARD_ORDER`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SAFEGUARD_ORDER) | The order of the SafeGuardAdvisor of this request among the advisors. It overrides the safeguardOrder option. |  | Integer |
| **CamelSpringAiChatAdvisors** (producer) Constant: [`ADVISORS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#ADVISORS) | Spring AI Advisors to add to this request, also with a chatClient. |  | List |
| **CamelSpringAiChatEntityClass** (producer) Constant: [`ENTITY_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#ENTITY_CLASS) | The Java class to convert the answer of the model to, with ChatClient responseEntity. It overrides the entityClass option. |  | Class |
| **CamelSpringAiChatUserMetadata** (producer) Constant: [`USER_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#USER_METADATA) | Metadata to set on the user message that CHAT\_SINGLE\_MESSAGE builds from the body. It replaces the userMetadata option. |  | Map |
| **CamelSpringAiChatSystemMetadata** (producer) Constant: [`SYSTEM_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SYSTEM_METADATA) | Metadata to set on the system message of the CamelSpringAiChatSystemMessage header. It replaces the systemMetadata option. |  | Map |
| **CamelSpringAiChatConversationId** (producer) Constant: [`CONVERSATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#CONVERSATION_ID) | The conversation ID. It selects the session (sessionService) or the conversation (chatMemory, chatMemoryVectorStore), and is passed to every memory advisor, also to those of the advisors option or of a configured chatClient. Session advisors require it. |  | String |
| **CamelSpringAiChatMaxFileSize** (producer) Constant: [`MAX_FILE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MAX_FILE_SIZE) | The maximum size in bytes of a File, Path, WrappedFile or InputStream body that is sent as media; 0 or less means no limit. It overrides the maxFileSize option. |  | Long |
| **CamelSpringAiChatFinishReason** (producer) Constant: [`FINISH_REASON`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#FINISH_REASON) | The reason why the chat response generation stopped (e.g., STOP, LENGTH, TOOL\_CALLS). |  | String |
| **CamelSpringAiChatFinishReasonCategory** (producer) Constant: [`FINISH_REASON_CATEGORY`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#FINISH_REASON_CATEGORY) | 
The category of the finish reason, the same for every provider: COMPLETED, TRUNCATED (a token or length limit), TOOL\_CALL, FILTERED (a content filter, or a refusal of the SafeGuard advisor), OTHER or UNSPECIFIED.

Enum values:

-   COMPLETED
    
-   TRUNCATED
    
-   TOOL\_CALL
    
-   FILTERED
    
-   OTHER
    
-   UNSPECIFIED
    





 |  | String |
| **CamelSpringAiChatReasoning** (producer) Constant: [`REASONING`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#REASONING) | The reasoning of the model for its reply (thinking, thoughts or reasoning content), when the model returns it as text. |  | String |
| **CamelSpringAiChatModelName** (producer) Constant: [`MODEL_NAME`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MODEL_NAME) | The name of the AI model used to generate the response. |  | String |
| **CamelSpringAiChatResponseId** (producer) Constant: [`RESPONSE_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#RESPONSE_ID) | The unique ID of the chat response. |  | String |
| **CamelSpringAiChatResponseMetadata** (producer) Constant: [`RESPONSE_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#RESPONSE_METADATA) | The metadata of the answer as a Map, with the keys that are available: id, model, finishReason, finishReasonCategory, reasoning, usage, rateLimit and promptMetadata. |  | Map |
| **CamelSpringAiChatToolNames** (producer) Constant: [`TOOL_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOOL_NAMES) | Comma-separated names of the tools to offer to the model in this request. It overrides the toolNames option. |  | String |
| **CamelSpringAiChatToolContext** (producer) Constant: [`TOOL_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOOL_CONTEXT) | Values for the Spring AI ToolContext that the tools receive in this request. They are added to the toolContext option and take precedence. |  | Map |
| **CamelFileContentType** (producer) Constant: [`FILE_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#FILE_CONTENT_TYPE) | The media type of a File, Path, InputStream or WrappedFile body that CHAT\_SINGLE\_MESSAGE sends as media, when the CamelSpringAiChatMediaType header is not set, as camel-file and the other file components set it. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#CONTENT_TYPE) | The media type of an InputStream body that CHAT\_SINGLE\_MESSAGE sends as media, when neither the CamelSpringAiChatMediaType nor the CamelFileContentType header is set. |  | String |
| **CamelFileName** (producer) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#FILE_NAME) | The file name of an InputStream body: when no media type header is set, CHAT\_SINGLE\_MESSAGE takes the media type from its extension, and sends the stream as media when it is an image, audio, video or document. |  | String |

## Message Body

The message body at each side of the Spring AI Chat component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The prompt as text, or a UserMessage or another Spring AI Message. A byte\[\] is sent as media (image/png unless the CamelSpringAiChatMediaType header says otherwise), and a WrappedFile of a local file, or a List of them, as media files. A java.io.File, a Path or a stream is sent as media when its media type (from the headers or the file name) is an image, audio, video or document, and as its text otherwise. Media needs userMessage or the CamelSpringAiChatUserMessage header for the text, else it fails. Another body is sent as its text, and no body fails. CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT takes the variables of the template in the CamelSpringAiChatPromptTemplate header as a Map, and CHAT\_MULTIPLE\_MESSAGES a List of Message or String (a String is a UserMessage).

-   With `chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT`: `map`
    
-   With `chatOperation=CHAT_MULTIPLE_MESSAGES`: `list`
    





 |
| **Producer output** | `text` | The answer of the model as text, also in the CamelSpringAiChatResponse header. entityClass makes it an object of that class, and outputFormat an object of outputClass, a Map or a List of texts; the CamelSpringAiChatEntityClass and CamelSpringAiChatOutputFormat headers do the same per message.

With `entityClass` set: an object of the class it names, or null.

-   With `outputFormat=BEAN`: `pojo`, or an object of the class `outputClass` names when it is set
    
-   With `outputFormat=MAP`: `map`
    
-   With `outputFormat=LIST`: `list`
    

Not known when `structuredOutputConverter` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Configuring the ChatModel

The component requires a Spring AI `ChatModel` to be configured. The component automatically creates a `ChatClient` internally and handles all the advanced features for you, including:

-   **Memory**: Automatic conversation history management via session memory (SessionAdvisors), VectorStoreChatMemoryAdvisor, or the deprecated MessageChatMemoryAdvisor
    
-   **VectorStore RAG**: Automatic context retrieval from vector databases via QuestionAnswerAdvisor
    
-   **SafeGuard**: Content filtering based on sensitive words
    
-   **Custom Advisors**: Any additional advisors you configure
    
-   **System Messages**: Default system prompts
    

Simply provide a `ChatModel` bean in your configuration, and the component will take care of the rest.

### Chat Operations

The component supports three types of chat operations:

1.  **CHAT\_SINGLE\_MESSAGE**: Send a simple text message to the LLM
    
2.  **CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT**: Use templates with variable substitution
    
3.  **CHAT\_MULTIPLE\_MESSAGES**: Support conversation history with multiple messages
    

#### Simple Chat (Single Message)

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:test?chatModel=#chatModel"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:test
            parameters:
              chatModel: "#chatModel"
```

_Java-only: ProducerTemplate test API_

```java
String response = template.requestBody("direct:chat", "What is the capital of Italy?", String.class);
```

#### Chat with Prompt Templates

Use the `CHAT_SINGLE_MESSAGE_WITH_PROMPT` operation to leverage Spring AI’s template engine:

_Java-only: ProducerTemplate test API with `Map.of()` and Spring AI constants_

```java
from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel&chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT");

// Usage:
String promptTemplate = "Create a recipe for {{dish}} using {{ingredients}}";
Map<String, Object> variables = Map.of(
    "dish", "pasta carbonara",
    "ingredients", "eggs, cheek lard, parmesan, black pepper"
);

String response = template.requestBodyAndHeader(
    "direct:chat",
    variables,
    SpringAiChatConstants.PROMPT_TEMPLATE,
    promptTemplate,
    String.class
);
```

#### Conversation History (Multiple Messages)

Maintain conversation context by sending multiple messages:

_Java-only: uses Spring AI `Message` types and ProducerTemplate_

```java
import org.springframework.ai.chat.messages.*;

from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel&chatOperation=CHAT_MULTIPLE_MESSAGES");

// Usage:
List<Message> conversation = new ArrayList<>();
conversation.add(new SystemMessage("You are a helpful cooking assistant."));
conversation.add(new UserMessage("What's a good pasta recipe?"));
conversation.add(new AssistantMessage("I recommend pasta carbonara..."));
conversation.add(new UserMessage("Can I make it vegetarian?"));

String response = template.requestBody("direct:chat", conversation, String.class);
```

The list can also hold plain `String` elements: each one is sent as a `UserMessage`. Any other element fails the exchange with an `IllegalArgumentException`.

### Retrieval Augmented Generation (RAG)

RAG allows you to augment prompts with relevant context from your data sources, enabling the LLM to answer questions based on your specific information.

#### Automatic RAG with VectorStore

Configure a VectorStore for automatic context retrieval:

_Java-only: programmatic VectorStore and registry configuration_

```java
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.ai.vectorstore.SimpleVectorStore;

// Create and populate vector store
VectorStore vectorStore = new SimpleVectorStore();
// ... add documents to vector store ...

context.getRegistry().bind("vectorStore", vectorStore);

from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel&vectorStore=#vectorStore&topK=5");
```

The component will automatically:

1.  Take the user’s question
    
2.  Query the VectorStore for the most similar documents (top 5 by default)
    
3.  Augment the prompt with the retrieved context
    
4.  Send the enriched prompt to the LLM
    

#### RAG with Content Enricher Pattern

Use the `SpringAiRagAggregatorStrategy` with Camel’s Content Enricher EIP:

_Java-only: programmatic aggregation strategy configuration_

```java
import org.apache.camel.component.springai.chat.rag.SpringAiRagAggregatorStrategy;

SpringAiRagAggregatorStrategy aggregatorStrategy = new SpringAiRagAggregatorStrategy();

from("direct:chat")
    .enrich("direct:retrieve-context", aggregatorStrategy)
    .to("spring-ai-chat:test?chatModel=#chatModel");

from("direct:retrieve-context")
    .setBody(simple("Retrieved context based on question ${body}"));
```

#### RAG with Headers

Directly provide augmented data via the `AUGMENTED_DATA` header:

_Java-only: uses Spring AI `Document` type and ProducerTemplate_

```java
import org.springframework.ai.document.Document;
import static org.apache.camel.component.springai.chat.SpringAiChatConstants.AUGMENTED_DATA;

List<Document> context = List.of(
    new Document("The Eiffel Tower is located in Paris, France."),
    new Document("It was built in 1889 for the World's Fair.")
);

String response = template.requestBodyAndHeader(
    "direct:chat",
    "Where is the Eiffel Tower located?",
    AUGMENTED_DATA,
    context,
    String.class
);
```

### Controlling Response Parameters

#### Via Endpoint Configuration

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel&temperature=0.8&maxTokens=500");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:test?chatModel=#chatModel&amp;temperature=0.8&amp;maxTokens=500"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:test
            parameters:
              chatModel: "#chatModel"
              temperature: 0.8
              maxTokens: 500
```

### Adding System Messages

System messages provide instructions or context to the LLM. You can configure them via endpoint parameters for default behavior:

_Java-only: route definition with ProducerTemplate usage_

```java
from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel&systemMessage=You are a professional chef specializing in Italian cuisine.");

// Usage:
String response = template.requestBody("direct:chat",
    "What should I cook tonight?", String.class);
```

### Response Headers and Metadata

The component automatically tracks token usage and response metadata, providing them via headers. You can access these headers in your Camel routes:

_Java-only: route with `.log()` header interpolation and ProducerTemplate usage_

```java
from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel")
    .log("Token usage - Input: ${header.CamelSpringAiInputTokenCount}")
    .log("Token usage - Output: ${header.CamelSpringAiOutputTokenCount}")
    .log("Token usage - Total: ${header.CamelSpringAiTotalTokenCount}")
    .log("Finish reason: ${header.CamelSpringAiChatFinishReason}")
    .log("Model used: ${header.CamelSpringAiChatModelName}");

// Usage:
template.requestBody("direct:chat", "Explain quantum computing", String.class);
```

The following headers are set after each chat operation:

**Token Usage Headers:**

-   `CamelSpringAiInputTokenCount` - Number of tokens in the prompt
    
-   `CamelSpringAiOutputTokenCount` - Number of tokens in the response
    
-   `CamelSpringAiTotalTokenCount` - Total tokens used (input + output)
    

**Response Metadata Headers:**

-   `CamelSpringAiChatFinishReason` - Why the generation stopped, as the provider names it (e.g., "STOP", "end\_turn", "LENGTH", "TOOL\_CALLS")
    
-   `CamelSpringAiChatFinishReasonCategory` - The category of the finish reason, the same for every provider: `COMPLETED`, `TRUNCATED`, `TOOL_CALL`, `FILTERED`, `OTHER` or `UNSPECIFIED`
    
-   `CamelSpringAiChatReasoning` - The reasoning of the model for its reply (thinking, thoughts or reasoning content), when the model returns it as text
    
-   `CamelSpringAiChatModelName` - The name of the AI model used for the response
    
-   `CamelSpringAiChatResponseId` - Unique identifier for the response
    
-   `CamelSpringAiChatResponseMetadata` - Full metadata Map containing all available fields
    

> **Note**
> Not all AI models provide all metadata fields. The availability of specific metadata depends on the underlying model and provider. Most models provide at least finish reason and token counts.

The finish reason is named differently by each provider: `stop`, `end_turn` and `STOP` all mean that the model finished its answer. Check `CamelSpringAiChatFinishReasonCategory` instead, so that a route works with any model. For example, an answer cut by the token limit is `TRUNCATED`, and a reply blocked by a content filter, or refused by the SafeGuard advisor (`safeguardSensitiveWords`), is `FILTERED`:

```java
from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel")
    .choice()
        .when(header("CamelSpringAiChatFinishReasonCategory").isEqualTo("TRUNCATED"))
            .log("The answer was cut by the token limit")
        .when(header("CamelSpringAiChatFinishReasonCategory").isEqualTo("FILTERED"))
            .log("The reply was filtered or refused")
    .end();
```

`CamelSpringAiChatReasoning` holds the text of the reasoning parts of the reply, such as the thinking of Anthropic and Bedrock models, the thoughts of Gemini models, or the `reasoning_content` of DeepSeek and OpenAI-compatible servers. A part with only a summary gives its summary, and a redacted part is left out. The header is not set, and is removed if an earlier call set it, when the reply has no reasoning.

### Message Metadata

The component supports attaching metadata to both user and system messages. This is useful for tracking message identifiers, conversation context, priority levels, or other application-specific data.

#### User Message Metadata

You can attach metadata to user messages via headers or endpoint configuration:

-   Java
    
-   XML
    
-   YAML
    

```java
// Using URL parameters - nested property syntax
from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel"
        + "&userMetadata.messageId=msg-123"
        + "&userMetadata.userId=user-456"
        + "&userMetadata.priority=high");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:test?chatModel=#chatModel&amp;userMetadata.messageId=msg-123&amp;userMetadata.userId=user-456&amp;userMetadata.priority=high"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:test
            parameters:
              chatModel: "#chatModel"
              userMetadata.messageId: msg-123
              userMetadata.userId: user-456
              userMetadata.priority: high
```

#### System Message Metadata

Similarly, you can attach metadata to system messages:

-   Java
    
-   XML
    
-   YAML
    

```java
// Using URL parameters - nested property syntax
from("direct:chat")
    .to("spring-ai-chat:test?chatModel=#chatModel"
        + "&systemMetadata.version=1.0"
        + "&systemMetadata.model=gpt-4"
        + "&systemMetadata.promptVersion=2024-01");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:test?chatModel=#chatModel&amp;systemMetadata.version=1.0&amp;systemMetadata.model=gpt-4&amp;systemMetadata.promptVersion=2024-01"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:test
            parameters:
              chatModel: "#chatModel"
              systemMetadata.version: "1.0"
              systemMetadata.model: gpt-4
              systemMetadata.promptVersion: "2024-01"
```

### Conversation Memory

The component provides automatic conversation memory management via Spring AI’s ChatClient and its memory advisors. Three memory strategies are supported:

-   **Session memory** (`sessionService`) - The conversation is a Spring AI session, kept by `SessionAdvisors`
    
-   **VectorStoreChatMemoryAdvisor** (`chatMemoryVectorStore`) - Vector-based semantic memory using VectorStore for long-term retrieval
    
-   **MessageChatMemoryAdvisor** (`chatMemory`, deprecated) - Message-based memory using ChatMemory implementations
    

One memory is used per endpoint: `sessionService`, else `chatMemory`, else `chatMemoryVectorStore`. When `chatMemoryVectorStore` is set with one of the others, it is not used, and a warning is logged. When the `advisors` option has a memory advisor of its own, none of the three is used.

> **Note**
> Memory is only activated when the `CamelSpringAiChatConversationId` header is set on the exchange. Without this header, the memory advisor of the endpoint is not applied, even if `sessionService`, `chatMemory` or `chatMemoryVectorStore` is configured. This allows you to selectively enable memory on a per-request basis. This applies to the memory of the endpoint only: session advisors passed with the `advisors` option need the header on every exchange (see below).

> **Important**
> The conversation id decides whose history is read and appended to, and a session is created for any id on first use, without an access check. Derive it from an authenticated identity, such as the user of the request, and not from a raw field of the request that a caller can choose.

#### Session Memory (SessionService)

Spring AI 2.1 replaces `ChatMemory` with session memory. A session keeps the conversation as a log of events, and the prompt is built from it. Configure a Spring AI `SessionService` with the `sessionService` option. The `CamelSpringAiChatConversationId` header is the session id. A session is created on first use.

_Java-only: programmatic Spring AI `SessionService` setup and ProducerTemplate usage_

```java
// Create the session service on an in-memory repository
SessionService sessionService = DefaultSessionService.builder()
    .sessionRepository(InMemorySessionRepository.builder().build())
    .build();

context.getRegistry().bind("sessionService", sessionService);

// Configure endpoint with session memory
from("direct:chat")
    .to("spring-ai-chat:memory?chatModel=#chatModel&sessionService=#sessionService");

// Conversation ID for isolation: it is the session id
template.requestBodyAndHeader("direct:chat", "My name is Alice",
    SpringAiChatConstants.CONVERSATION_ID, "user-123", String.class);

template.requestBodyAndHeader("direct:chat", "What's my name?",
    SpringAiChatConstants.CONVERSATION_ID, "user-123", String.class); // Will remember: "Alice"
```

`InMemorySessionRepository` is for tests and demos. Its sessions are lost on restart.

In Spring Boot, add `spring-ai-starter-model-session-jdbc`. With a `DataSource`, it creates a `SessionService` on a `JdbcSessionRepository`, and the component autowires it. The `sessionService` option is then used instead of the `ChatMemory` bean that the Spring AI model starters create.

The `sessionMessageWindow` option sets how many of the newest messages of the session go into the prompt. It is 20 by default, as for a `MessageWindowChatMemory`. The window is extended back to the start of its turn, so a tool result is never sent without its tool call. The session keeps every message, only the prompt is windowed. `0` sends the whole session.

A session keeps every event, while a `MessageWindowChatMemory` kept the last 20 messages of a conversation; compaction only changes what the prompt is built from. A `DefaultSessionService` gives a session a time to live of 60 days (`spring.ai.session.time-to-live` in Spring Boot), but expired sessions are only removed when `SessionService.deleteExpiredSessions(Instant)` is called, so plan for the growth of a JDBC store, for example with a route:

_Java-only: remove expired sessions every hour_

```java
from("timer:expiredSessions?period=3600000")
    .process(exchange -> sessionService.deleteExpiredSessions(Instant.now()));
```

The component does not compact the session. To compact it, build the session advisors yourself and pass them with the `advisors` option. The component then adds no memory advisor of its own, and `sessionService` is not used.

_Java-only: session advisors with compaction_

```java
List<Advisor> sessionAdvisors = SessionAdvisors.builder(sessionService)
    .compaction(new TurnCountTrigger(20), WindowCompactionStrategy.builder().lastTurns(10).build())
    .build();

context.getRegistry().bind("sessionAdvisors", sessionAdvisors);

from("direct:chat")
    .to("spring-ai-chat:memory?chatModel=#chatModel&advisors=#sessionAdvisors");
```

The `CamelSpringAiChatConversationId` header is passed to every memory advisor as the conversation id (`MemoryAdvisor.CONVERSATION_ID`, the key that `SessionAdvisors.session` sets). This includes the advisors of the `advisors` option and of a `chatClient` you configure.

Session advisors need the header: without it they fail the exchange with `IllegalStateException: No session ID found in advisor context`. A `MessageChatMemoryAdvisor` instead uses a default conversation id.

The component looks for a memory advisor in the `advisors` option only, not in the default advisors of a `chatClient` you configure. When such a `chatClient` has its own memory advisor, and a `SessionService` or `ChatMemory` bean is autowired (in Spring Boot, the model starters create a `ChatMemory` bean), the endpoint adds its own memory advisor as well, and the conversation is stored twice. Pass the memory advisor with the `advisors` option instead, or turn off autowiring with `autowiredEnabled=false` on the component.

See the [Spring AI Session Memory](https://docs.spring.io/spring-ai/reference/2.1/api/session.html) documentation.

#### Message-based Memory (ChatMemory, deprecated)

Spring AI 2.1 deprecates `ChatMemory`, `MessageWindowChatMemory` and `MessageChatMemoryAdvisor` for removal in Spring AI 3.0. The `chatMemory` option is deprecated, and works until then. Use `sessionService` instead. The conversations stored in a `ChatMemory` are not moved to a session: a session starts empty.

Configure a `ChatMemory` on the endpoint for automatic conversation tracking using traditional message window approach. This strategy keeps a configurable number of recent messages in memory.

_Java-only: programmatic Spring AI `ChatMemory` setup and ProducerTemplate usage_

```java
// Create chat memory with message window
ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(new InMemoryChatMemoryRepository())
    .maxMessages(10)  // Keep last 10 messages
    .build();

context.getRegistry().bind("chatMemory", chatMemory);

// Configure endpoint with memory
from("direct:chat")
    .to("spring-ai-chat:memory?chatModel=#chatModel&chatMemory=#chatMemory");

// Conversation ID for isolation
template.requestBodyAndHeader("direct:chat", "My name is Alice",
    SpringAiChatConstants.CONVERSATION_ID, "user-123", String.class);

template.requestBodyAndHeader("direct:chat", "What's my name?",
    SpringAiChatConstants.CONVERSATION_ID, "user-123", String.class); // Will remember: "Alice"
```

#### Vector-based Semantic Memory (ChatMemoryVectorStore)

For long-term memory with semantic retrieval capabilities, configure a `VectorStore` for chat memory. This strategy uses vector embeddings to enable semantic search over conversation history, making it ideal for retrieving contextually relevant information rather than just recent messages.

_Java-only: programmatic Ollama embedding model and VectorStore setup_

```java
OllamaApi ollamaApi = OllamaApi.builder()
                .baseUrl(OLLAMA.baseUrl())
                .build();

EmbeddingModel embeddingModel = OllamaEmbeddingModel.builder()
        .ollamaApi(ollamaApi)
        .defaultOptions(OllamaEmbeddingOptions.builder()
                .model("embeddinggemma:300m")
                .build())
        .build();

// Create vector store for chat memory
chatMemoryVectorStore = SimpleVectorStore.builder(embeddingModel)
        .build();

// Create vector store for chat memory
VectorStore chatMemoryVectorStore = SimpleVectorStore.builder(embeddingModel)
    .build();

context.getRegistry().bind("chatMemoryVectorStore", chatMemoryVectorStore);

// Configure endpoint with vector memory
from("direct:vector-memory")
    .to("spring-ai-chat:vmem?chatModel=#chatModel&chatMemoryVectorStore=#chatMemoryVectorStore");

// Memory is managed automatically with semantic search
template.requestBodyAndHeader("direct:vector-memory",
    "My favorite programming language is Java",
    SpringAiChatConstants.CONVERSATION_ID, "user-123", String.class);

template.requestBodyAndHeader("direct:vector-memory",
    "What programming language did I mention?",
    SpringAiChatConstants.CONVERSATION_ID, "user-123", String.class); // Will use semantic search to retrieve: "Java"
```

> **Note**
> The component automatically configures conversation isolation using metadata filters, ensuring each conversation ID maintains separate memory context. However, conversation isolation via metadata filtering requires a VectorStore implementation that supports filter expressions.

### Function Calling / Tool Integration

The component integrates with the [AI Tool Component](ai-tool-component.md) to enable LLMs to call Camel routes as functions/tools. This extends the LLM’s capabilities with custom logic, external APIs, database queries, and more.

When you configure the `tags` parameter, the chat component discovers all matching tools from `ai-tool` routes, registers them with Spring AI’s ChatClient, and allows the LLM to call them during conversation.

-   Java
    
-   XML
    
-   YAML
    

```java
// Define tools
from("ai-tool:weather?tags=weather&description=Get current weather for a location")
    .setBody(constant("Sunny"));

from("ai-tool:calculator?tags=math&description=Evaluate mathematical expressions")
    .setBody(constant("42"));

from("ai-tool:stock?tags=finance&description=Get current stock price")
    .setBody(constant("42"));

// Chat endpoints with different tool combinations
from("direct:weatherChat")
    .to("spring-ai-chat:chat?tags=weather&chatClient=#chatClient");

from("direct:mathChat")
    .to("spring-ai-chat:chat?tags=math&chatClient=#chatClient");

from("direct:multiToolChat")
    .to("spring-ai-chat:chat?tags=weather,math,finance&chatClient=#chatClient");
```

```xml
<!-- Define tools -->
<route>
  <from uri="ai-tool:weather?tags=weather&amp;description=Get current weather for a location"/>
  <setBody><constant>Sunny</constant></setBody>
</route>

<route>
  <from uri="ai-tool:calculator?tags=math&amp;description=Evaluate mathematical expressions"/>
  <setBody><constant>42</constant></setBody>
</route>

<route>
  <from uri="ai-tool:stock?tags=finance&amp;description=Get current stock price"/>
  <setBody><constant>42</constant></setBody>
</route>

<!-- Chat endpoints with different tool combinations -->
<route>
  <from uri="direct:weatherChat"/>
  <to uri="spring-ai-chat:chat?tags=weather&amp;chatClient=#chatClient"/>
</route>

<route>
  <from uri="direct:mathChat"/>
  <to uri="spring-ai-chat:chat?tags=math&amp;chatClient=#chatClient"/>
</route>

<route>
  <from uri="direct:multiToolChat"/>
  <to uri="spring-ai-chat:chat?tags=weather,math,finance&amp;chatClient=#chatClient"/>
</route>
```

```yaml
# Define tools
- route:
    from:
      uri: ai-tool:weather
      parameters:
        tags: weather
        description: Get current weather for a location
      steps:
        - setBody:
            constant: Sunny

- route:
    from:
      uri: ai-tool:calculator
      parameters:
        tags: math
        description: Evaluate mathematical expressions
      steps:
        - setBody:
            constant: "42"

- route:
    from:
      uri: ai-tool:stock
      parameters:
        tags: finance
        description: Get current stock price
      steps:
        - setBody:
            constant: "42"

# Chat endpoints with different tool combinations
- route:
    from:
      uri: direct:weatherChat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              tags: weather
              chatClient: "#chatClient"

- route:
    from:
      uri: direct:mathChat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              tags: math
              chatClient: "#chatClient"

- route:
    from:
      uri: direct:multiToolChat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              tags: weather,math,finance
              chatClient: "#chatClient"
```

**How it works:**

1.  LLM analyzes the question and decides which tools to call
    
2.  LLM generates function call requests with parameters
    
3.  Component executes Camel routes with parameters as headers
    
4.  Tool results are sent back to the LLM
    
5.  LLM processes results and generates final response
    
6.  Multiple tool calls can happen in sequence if needed
    

**Tool Definition Parameters:**

-   `tags`: Comma-separated tags for organizing tools (required)
    
-   `description`: What the tool does - shown to the LLM (required for consumer)
    
-   `name`: Tool name (auto-generated from description if not provided)
    
-   `inputType`: Java class for input validation (optional)
    

**Best Practices:**

1.  **Clear Descriptions**: Provide detailed tool descriptions so the LLM knows when to use them
    
2.  **Appropriate Tags**: Organize tools with meaningful tags
    
3.  **Error Handling**: Implement proper error handling in tool routes
    
4.  **Parameter Validation**: Validate input parameters in tool processors
    
5.  **Response Format**: Return clear, concise text responses from tools
    

### Multimodal Support (Images, Audio, and Documents)

The component supports multimodal input for models that support vision, audio, and document capabilities.

The component seamlessly integrates with Camel file components (file, ftp, sftp, smb) through `WrappedFile` support, enabling direct routing from file sources to AI chat. Media can also be sent as byte arrays or as lists of files with appropriate headers.

_Java-only: uses ProducerTemplate, `WrappedFile` aggregation, and Spring AI `UserMessage`/`Media` types_

```java
// Direct file-to-AI pipeline (MIME type auto-detected)
from("file:input-images?noop=true")
    .setHeader(SpringAiChatConstants.USER_MESSAGE, constant("What's in this image?"))
    .to("spring-ai-chat:vision?chatModel=#chatModel");

// With default user message configured
from("direct:vision")
    .to("spring-ai-chat:vision?chatModel=#chatModel&userMessage=Describe this image in detail");

// Byte array input with headers
byte[] imageData = Files.readAllBytes(Paths.get("photo.jpg"));
template.requestBodyAndHeaders("direct:vision", imageData,
    Map.of(USER_MESSAGE, "What objects do you see?", MEDIA_TYPE, "image/jpeg"),
    String.class);

// Multiple files via aggregation (as List<WrappedFile>)
from("file:comparison-images?noop=true")
    .aggregate(constant(true), new GroupedBodyAggregationStrategy())
    .completionSize(2)
    .setHeader(USER_MESSAGE, constant("Compare these images"))
    .to("spring-ai-chat:comparator?chatModel=#chatModel");

// UserMessage with Media for maximum control
Media media = new Media(MimeTypeUtils.IMAGE_PNG, imageData);
UserMessage message = new UserMessage("Analyze this scan", media);
template.requestBody("direct:scan-analyzer", message, String.class);
```

**Supported Input Types:**

-   `String` - Simple text message
    
-   `byte[]` - Single media file (image, audio, etc.)
    
-   `WrappedFile` - Single file from file components
    
-   `List<WrappedFile>` - Multiple files for comparison or analysis
    
-   `java.io.File` or `java.nio.file.Path` - Single media file, when its media type (from the headers or the file extension) is an image, audio, video or document (PDF, Word, Excel); a text file, or one with an unknown extension, is sent as its text
    
-   `InputStream` - Single media file, when the `CamelSpringAiChatMediaType`, `CamelFileContentType` or `Content-Type` header, or the extension in the `CamelFileName` header, gives an image, audio, video or document media type; otherwise the stream is read as text. A media stream is read up to `maxFileSize`
    
-   `UserMessage` - Spring AI UserMessage with text and/or media
    
-   `Message` - Any Spring AI Message type
    
-   `List<Message>` - Full conversation history (CHAT\_MULTIPLE\_MESSAGES operation)
    

Spring AI needs a text with the media, so a media body (`byte[]`, `java.io.File`, `Path`, `InputStream`, `WrappedFile` or `List<WrappedFile>`) needs the `userMessage` option or the `CamelSpringAiChatUserMessage` header; without it the exchange fails with an `IllegalArgumentException` before the media is read.

**MIME Type Detection Priority:**

1.  `CamelSpringAiChatMediaType` header (highest priority)
    
2.  `CamelFileContentType` header from file components
    
3.  Auto-detection from file extension
    
4.  Default to `image/png` if not recognized
    

**Supported File Formats (Auto-Detection):**

-   **Images**: PNG, JPEG, GIF, WebP, BMP, TIFF, SVG
    
-   **Videos**: MP4, WebM, MOV, MKV, FLV, MPEG, WMV, 3GP
    
-   **Audio**: WAV, MP3, OGG, M4A, FLAC
    
-   **Documents**: PDF, CSV, DOC, DOCX, XLS, XLSX, HTML, TXT, Markdown
    

**File Size Validation:**

To prevent out-of-memory errors with large media files, the component validates file sizes before loading them into memory. The default maximum file size is 1MB, configurable via:

-   Java
    
-   XML
    
-   YAML
    

```java
// Configure via endpoint parameter (in bytes)
from("file:uploads")
    .to("spring-ai-chat:vision?chatModel=#chatModel&maxFileSize=5242880"); // 5MB

// Override via header for dynamic control
from("direct:upload")
    .setHeader(SpringAiChatConstants.MAX_FILE_SIZE, constant(10485760L)) // 10MB
    .to("spring-ai-chat:vision?chatModel=#chatModel");

// Disable size checking (not recommended)
from("file:trusted")
    .to("spring-ai-chat:vision?chatModel=#chatModel&maxFileSize=0");
```

```xml
<!-- Configure via endpoint parameter (in bytes) - 5MB -->
<route>
  <from uri="file:uploads"/>
  <to uri="spring-ai-chat:vision?chatModel=#chatModel&amp;maxFileSize=5242880"/>
</route>

<!-- Override via header for dynamic control - 10MB -->
<route>
  <from uri="direct:upload"/>
  <setHeader name="CamelSpringAiChatMaxFileSize">
    <constant>10485760</constant>
  </setHeader>
  <to uri="spring-ai-chat:vision?chatModel=#chatModel"/>
</route>

<!-- Disable size checking (not recommended) -->
<route>
  <from uri="file:trusted"/>
  <to uri="spring-ai-chat:vision?chatModel=#chatModel&amp;maxFileSize=0"/>
</route>
```

```yaml
# Configure via endpoint parameter (in bytes) - 5MB
- route:
    from:
      uri: file:uploads
      steps:
        - to:
            uri: spring-ai-chat:vision
            parameters:
              chatModel: "#chatModel"
              maxFileSize: 5242880

# Override via header for dynamic control - 10MB
- route:
    from:
      uri: direct:upload
      steps:
        - setHeader:
            name: CamelSpringAiChatMaxFileSize
            constant: "10485760"
        - to:
            uri: spring-ai-chat:vision
            parameters:
              chatModel: "#chatModel"

# Disable size checking (not recommended)
- route:
    from:
      uri: file:trusted
      steps:
        - to:
            uri: spring-ai-chat:vision
            parameters:
              chatModel: "#chatModel"
              maxFileSize: 0
```

Files exceeding the configured limit will be rejected with an `IllegalArgumentException`.

### SafeGuard - Content Filtering

The component provides content filtering capabilities through Spring AI’s SafeGuard advisor. SafeGuard checks the prompt for sensitive words before the model is called, and when it finds one, it does not call the model and returns a customizable failure message instead.

This feature is useful for: \* Preventing disclosure of sensitive information (passwords, secrets, API keys) \* Enforcing content policies in customer-facing applications \* Compliance with data protection requirements \* Filtering inappropriate or restricted topics

-   Java
    
-   XML
    
-   YAML
    

```java
// Configure safeguard with sensitive words
from("direct:safeguard")
    .to("spring-ai-chat:test?chatModel=#chatModel"
        + "&safeguardSensitiveWords=password,secret,confidential,api-key"
        + "&safeguardFailureResponse=I cannot provide information containing sensitive words");
```

```xml
<route>
  <from uri="direct:safeguard"/>
  <to uri="spring-ai-chat:test?chatModel=#chatModel&amp;safeguardSensitiveWords=password,secret,confidential,api-key&amp;safeguardFailureResponse=I cannot provide information containing sensitive words"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:safeguard
      steps:
        - to:
            uri: spring-ai-chat:test
            parameters:
              chatModel: "#chatModel"
              safeguardSensitiveWords: "password,secret,confidential,api-key"
              safeguardFailureResponse: "I cannot provide information containing sensitive words"
```

**Configuration Options:**

-   `safeguardSensitiveWords`: Comma-separated list of words that block a request
    
-   `safeguardFailureResponse`: Message returned when sensitive content is detected
    
-   Headers: `CamelSpringAiChatSafeguardSensitiveWords`, `CamelSpringAiChatSafeguardFailureResponse`
    

> **Note**
> SafeGuard checks the text of the messages of the prompt, not the response of the LLM. If any configured sensitive word is found in the prompt, the model is not called and the failure message is the response. The check is case-insensitive and also matches inside other words.

### Structured Output Conversion

The component supports structured output conversion, allowing you to convert LLM responses into typed Java objects, Maps, or Lists. This feature is based on [Spring AI’s Structured Output Converter](https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html).

Three output formats are supported: **BEAN** (Java records/POJOs), **MAP** (key-value structures), and **LIST** (arrays). Each can be configured via converter bean, endpoint parameters, or headers.

The format instructions of the converter are appended to the user message, or to the last user message of a conversation, so the model gets both the question and the format to answer in.

_Java-only: uses Java record definition and ProducerTemplate_

```java
// Bean output - convert to typed Java objects
@JsonPropertyOrder({ "actor", "movies" })
public record ActorFilms(String actor, List<String> movies) {}

from("direct:bean")
    .to("spring-ai-chat:test?chatModel=#chatModel&outputFormat=BEAN&outputClass="
        + ActorFilms.class.getName());

// Map output - convert to key-value structure
from("direct:map")
    .to("spring-ai-chat:test?chatModel=#chatModel&outputFormat=MAP");

// List output - convert to array
from("direct:list")
    .to("spring-ai-chat:test?chatModel=#chatModel&outputFormat=LIST");

// Dynamic conversion via headers
template.requestBodyAndHeader("direct:chat", "List programming languages",
    SpringAiChatConstants.OUTPUT_FORMAT, "LIST", List.class);
```

**Best Practices:**

1.  Use `@JsonPropertyOrder` for consistent property ordering
    
2.  Keep structures simple for better LLM accuracy
    
3.  Validate output (LLMs may occasionally produce unexpected formats)
    
4.  Use lower temperatures (0.1-0.3) for consistent structured output
    

#### Advanced: Using ChatClient Directly

For maximum control, you can provide a pre-configured `ChatClient` instead of a `ChatModel`:

_Java-only: programmatic `ChatClient` builder configuration_

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(new SimpleLoggerAdvisor())
    .defaultSystem("You are a helpful assistant")
    .build();

from("direct:chat")
    .to("spring-ai-chat:client?chatClient=#chatClient");
```

> **Note**
> Most users should use `ChatModel` and let the component handle `ChatClient` creation automatically. Only use this approach if you have specific requirements that cannot be met with standard configuration options.

### Spring @Tool Bean Discovery

In addition to Camel route tools (via `tags`), you can use Spring AI `@Tool`\-annotated beans directly.

#### Camel Spring Boot (Recommended)

When using Camel Spring Boot, Spring AI’s auto-configuration contributes a `ToolCallbackResolver` built from the `ToolCallback` and `ToolCallbackProvider` beans in the application context. Expose your `@Tool`\-annotated bean as a `ToolCallbackProvider` and reference the tool by name using `toolNames`:

_Java-only: Spring `@Component` with `@Tool` annotation_

```java
@Component
public class MyTools {

    @Tool(description = "Get the capital city of a country", name = "getCapital")
    public String getCapital(String country) {
        return switch (country.toLowerCase()) {
            case "france" -> "Paris";
            case "germany" -> "Berlin";
            case "italy" -> "Rome";
            default -> "Unknown";
        };
    }
}

@Bean
ToolCallbackProvider myTools(MyTools myTools) {
    return MethodToolCallbackProvider.builder().toolObjects(myTools).build();
}

// In your route
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel&toolNames=getCapital");
```

> **Note**
> Spring AI 2.0 removed `SpringBeanToolCallbackResolver`, so a bare `@Bean Function<…​>` is no longer resolvable by bean name. Expose tools as `ToolCallback` or `ToolCallbackProvider` beans instead.

#### Without Spring Boot

Outside Spring Boot (e.g., in plain Camel or tests), there is no auto-configured `ToolCallbackResolver`. You need to resolve the callbacks manually and bind them in the registry:

_Java-only: programmatic `ToolCallbackProvider` setup_

```java
ToolCallbackProvider provider = MethodToolCallbackProvider.builder()
    .toolObjects(new MyTools())
    .build();
context.getRegistry().bind("myTools", Arrays.asList(provider.getToolCallbacks()));

from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel&toolCallbacks=#myTools");
```

#### Tool Selection by Name

Select specific tools by name using the `toolNames` parameter, instead of (or in addition to) tag-based discovery. This is useful for selecting individual `@Tool` methods or controlling which tools are available per endpoint:

_Java-only: route definition with dynamic tool selection via ProducerTemplate header_

```java
// Select only the getCapital tool by name
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel&toolNames=getCapital");

// Select tools dynamically at runtime via header
template.requestBodyAndHeader("direct:chat", "What is the capital of France?",
    SpringAiChatConstants.TOOL_NAMES, "getCapital", String.class);
```

Each name is resolved, in order, against a `ToolCallbackResolver` bound in the registry, then against the tools discovered via `tags` and configured via `toolCallbacks`, and finally against a `ToolCallback` bound in the registry under that name. A name that resolves nowhere fails the exchange with an `IllegalArgumentException` listing the available tools. You can combine `toolNames` with `tags` — both tool sources are additive.

### Tool search

`toolSearch=true` omits route tools marked `searchable=true`, and remote MCP tools that already passed the server filters, from the initial model request. A route tool with `searchable=false` stays directly visible, as do `toolCallbacks`. The model finds hidden tools through one synthetic `tool_search_tool`. Route and MCP tools are ranked together, and a match is executed by its original callback. Names discovered for a `CamelSpringAiChatConversationId` stay available on later turns of that conversation. Without that header, discovery lasts for the current request only.

Enabling tool search does not skip MCP `tools/list`. It only reduces the definitions sent to the model. `toolSearch=false` (the default) sends the current combined set, and the `searchable` flag has no effect.

Camel has to build the `ChatClient` from `chatModel`. A prebuilt `chatClient` cannot install the search advisor and fails at startup when `toolSearch=true`. `toolSearchStrategy=VECTOR` requires an autowired `toolSearchEmbeddingModel` and does not fall back to keyword search. Retained discoveries are keyed by `CamelSpringAiChatConversationId`. Sessions expire after 30 minutes of inactivity and each `SpringAiToolSearch` instance retains at most 10,000 sessions, evicting the least-recently-used session at capacity. Expired sessions are purged during later session operations; there is no background cleanup thread.

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              chatModel: "#chatModel"
              tags: erp
              toolSearch: true
              toolSearchMaxResults: 5
```

### Tool Context

Pass contextual data (user ID, session info, tenant ID, etc.) to tools during execution. Tools with a `ToolContext` parameter receive these values automatically:

_Java-only: `@Tool` with `ToolContext` and ProducerTemplate_

```java
// Tool that uses context
@Tool(description = "Get user profile")
public String getUserProfile(@ToolParam(description = "detail level") String detail,
                              ToolContext toolContext) {
    String userId = (String) toolContext.getContext().get("userId");
    return "Profile for user: " + userId;
}

// Via endpoint configuration
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel&toolCallbacks=#myTools"
        + "&toolContext.userId=user-42"
        + "&toolContext.role=admin");

// Via header (overrides endpoint config)
template.request("direct:chat", e -> {
    e.getIn().setBody("Get my profile");
    e.getIn().setHeader(SpringAiChatConstants.TOOL_CONTEXT,
        Map.of("userId", "user-99", "role", "admin"));
});
```

> **Note**
> Tool context works with Spring AI `@Tool` methods and MCP tools. Camel route tools (defined via `ai-tool` consumer) do not receive the `ToolContext`.

### Structured Output Validation

Enable automatic validation of structured output with retry on failure. When the LLM produces invalid output (doesn’t match the expected JSON Schema), the advisor re-prompts the LLM with validation errors:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel"
        + "&outputFormat=BEAN"
        + "&outputClass=com.example.ActorFilms"
        + "&structuredOutputValidation=true"
        + "&structuredOutputValidationMaxAttempts=3");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:chat?chatModel=#chatModel&amp;outputFormat=BEAN&amp;outputClass=com.example.ActorFilms&amp;structuredOutputValidation=true&amp;structuredOutputValidationMaxAttempts=3"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              chatModel: "#chatModel"
              outputFormat: BEAN
              outputClass: com.example.ActorFilms
              structuredOutputValidation: true
              structuredOutputValidationMaxAttempts: 3
```

If the output is still invalid after all retry attempts, the advisor returns the last response as it is. The conversion to `outputClass` or `entityClass` then fails with an exception when it cannot read the output, which propagates to Camel’s error handler:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:chat")
    .doTry()
        .to("spring-ai-chat:chat?chatModel=#chatModel"
            + "&outputFormat=BEAN&outputClass=com.example.ActorFilms"
            + "&structuredOutputValidation=true&structuredOutputValidationMaxAttempts=2")
    .doCatch(Exception.class)
        .log("Structured output validation failed: ${exception.message}")
        .to("direct:fallback")
    .end();
```

```xml
<route>
  <from uri="direct:chat"/>
  <doTry>
    <to uri="spring-ai-chat:chat?chatModel=#chatModel&amp;outputFormat=BEAN&amp;outputClass=com.example.ActorFilms&amp;structuredOutputValidation=true&amp;structuredOutputValidationMaxAttempts=2"/>
    <doCatch>
      <exception>java.lang.Exception</exception>
      <log message="Structured output validation failed: ${exception.message}"/>
      <to uri="direct:fallback"/>
    </doCatch>
  </doTry>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - doTry:
            steps:
              - to:
                  uri: spring-ai-chat:chat
                  parameters:
                    chatModel: "#chatModel"
                    outputFormat: BEAN
                    outputClass: com.example.ActorFilms
                    structuredOutputValidation: true
                    structuredOutputValidationMaxAttempts: 2
            doCatch:
              - exception:
                  - java.lang.Exception
                steps:
                  - log:
                      message: "Structured output validation failed: ${exception.message}"
                  - to:
                      uri: direct:fallback
```

The advisor requires `outputClass` or `entityClass` to be set so it can generate a JSON Schema for validation. A warning is logged if neither is configured.

### MCP Client (Model Context Protocol)

The component supports connecting to MCP servers, enabling the LLM to use tools provided by external MCP-compatible services. This follows the same pattern as the [OpenAI component](openai-component.md)'s MCP support.

Configure MCP servers using the `mcpServer.<name>.<property>` prefix notation. The `transportType` property selects how the component connects to the server:

-   `streamableHttp`: the Streamable HTTP transport of the MCP specification, for remote servers such as the ones served by [Camel MCP Server](others/mcp-server.md). Requires `url`.
    
-   `stdio`: starts the server as a local process and talks to it over standard input and output. Requires `command`, and optionally `args`.
    
-   `sse` (deprecated): the HTTP+SSE transport, for servers that do not support Streamable HTTP yet. Requires `url`.
    

#### Streamable HTTP Transport

-   Java
    
-   XML
    
-   YAML
    

```java
// Connect to an MCP server via Streamable HTTP
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel"
        + "&mcpServer.api.transportType=streamableHttp"
        + "&mcpServer.api.url=http://mcp-server:8080/mcp");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:chat?chatModel=#chatModel&amp;mcpServer.api.transportType=streamableHttp&amp;mcpServer.api.url=http://mcp-server:8080/mcp"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              chatModel: "#chatModel"
              mcpServer.api.transportType: streamableHttp
              mcpServer.api.url: "http://mcp-server:8080/mcp"
```

The `url` is the URL of the MCP endpoint of the server, path included, for example `[http://mcp-server:8080/mcp](http://mcp-server:8080/mcp)` or `[https://example.com/api/mcp](https://example.com/api/mcp)`. When the URL has no path, such as `[http://mcp-server:8080](http://mcp-server:8080)`, the component uses `/mcp`.

#### Stdio Transport

-   Java
    
-   XML
    
-   YAML
    

```java
// Connect to MCP filesystem server via stdio
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel"
        + "&mcpServer.fs.transportType=stdio"
        + "&mcpServer.fs.command=npx"
        + "&mcpServer.fs.args=-y,@modelcontextprotocol/server-filesystem,/tmp");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:chat?chatModel=#chatModel&amp;mcpServer.fs.transportType=stdio&amp;mcpServer.fs.command=npx&amp;mcpServer.fs.args=-y,@modelcontextprotocol/server-filesystem,/tmp"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              chatModel: "#chatModel"
              mcpServer.fs.transportType: stdio
              mcpServer.fs.command: npx
              mcpServer.fs.args: "-y,@modelcontextprotocol/server-filesystem,/tmp"
```

#### SSE Transport (Deprecated)

> **Note**
> The HTTP+SSE transport is deprecated: the MCP specification 2025-03-26 replaced it by Streamable HTTP. Prefer `transportType=streamableHttp` when the server supports it.

-   Java
    
-   XML
    
-   YAML
    

```java
// Connect to MCP server via SSE
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel"
        + "&mcpServer.weather.transportType=sse"
        + "&mcpServer.weather.url=http://mcp-server:3001/sse");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:chat?chatModel=#chatModel&amp;mcpServer.weather.transportType=sse&amp;mcpServer.weather.url=http://mcp-server:3001/sse"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              chatModel: "#chatModel"
              mcpServer.weather.transportType: sse
              mcpServer.weather.url: "http://mcp-server:3001/sse"
```

The `url` is the URL of the SSE endpoint of the server, path included, for example `[http://mcp-server:3001/sse](http://mcp-server:3001/sse)` or `[https://example.com/api/sse](https://example.com/api/sse)`. When the URL has no path, such as `[http://mcp-server:3001](http://mcp-server:3001)`, the component uses `/sse`. The messages go to the endpoint that the server sends on the stream, resolved against the scheme, host and port of the URL. An absolute path, as the MCP SDK servers and quarkus-mcp-server send, works; a path-relative one such as `message?sessionId=…​` from a server on `/custom/sse` goes to `/message`, while some other clients resolve it against the SSE URL (`/custom/message`).

#### Multiple MCP Servers

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel"
        + "&mcpServer.fs.transportType=stdio"
        + "&mcpServer.fs.command=npx"
        + "&mcpServer.fs.args=-y,@modelcontextprotocol/server-filesystem,/tmp"
        + "&mcpServer.weather.transportType=streamableHttp"
        + "&mcpServer.weather.url=http://weather-mcp:8080/mcp");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:chat?chatModel=#chatModel&amp;mcpServer.fs.transportType=stdio&amp;mcpServer.fs.command=npx&amp;mcpServer.fs.args=-y,@modelcontextprotocol/server-filesystem,/tmp&amp;mcpServer.weather.transportType=streamableHttp&amp;mcpServer.weather.url=http://weather-mcp:8080/mcp"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              chatModel: "#chatModel"
              mcpServer.fs.transportType: stdio
              mcpServer.fs.command: npx
              mcpServer.fs.args: "-y,@modelcontextprotocol/server-filesystem,/tmp"
              mcpServer.weather.transportType: streamableHttp
              mcpServer.weather.url: "http://weather-mcp:8080/mcp"
```

#### OAuth Authentication for MCP Servers

For MCP servers requiring authentication, configure an OAuth profile per server. The component sends the token in the `Authorization` header of the `streamableHttp` and `sse` transports. This requires `camel-oauth` on the classpath:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:chat")
    .to("spring-ai-chat:chat?chatModel=#chatModel"
        + "&mcpServer.api.transportType=streamableHttp"
        + "&mcpServer.api.url=https://secure-mcp/mcp"
        + "&mcpServer.api.oauthProfile=keycloak");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="spring-ai-chat:chat?chatModel=#chatModel&amp;mcpServer.api.transportType=streamableHttp&amp;mcpServer.api.url=https://secure-mcp/mcp&amp;mcpServer.api.oauthProfile=keycloak"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: spring-ai-chat:chat
            parameters:
              chatModel: "#chatModel"
              mcpServer.api.transportType: streamableHttp
              mcpServer.api.url: "https://secure-mcp/mcp"
              mcpServer.api.oauthProfile: keycloak
```

With corresponding properties:

```properties
camel.oauth.keycloak.client-id=my-client
camel.oauth.keycloak.client-secret=my-secret
camel.oauth.keycloak.token-endpoint=https://keycloak/realms/myrealm/protocol/openid-connect/token
```

> **Important**
> The Spring AI chat component uses the MCP SDK version managed by the Spring AI BOM. Using this component’s MCP support alongside `camel-openai` MCP support in the same application may cause version conflicts. Choose one approach per application.

### Observability

When using Camel Spring Boot with `spring-boot-starter-actuator`, Spring AI’s built-in observability support is automatically enabled. No additional Camel-side configuration is needed — the `ChatModel` and `ChatClient` calls are instrumented by Spring AI through Micrometer.

Add the actuator dependency to your Spring Boot application:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

This works automatically because the Camel component delegates to Spring AI’s `ChatClient` and `ChatModel`, which are already instrumented. The component itself does not need to add any observation code — Spring AI’s auto-configuration handles everything when actuator is on the classpath.

Refer to the [Spring AI Observability documentation](https://docs.spring.io/spring-ai/reference/observability/index.html) for details on available metrics, tracing, and prompt/completion logging configuration.

#### Camel GenAI observability

When `camel-ai-observability` and a tracing backend (for example `camel-opentelemetry2`) are on the classpath, the producer emits OpenTelemetry spans with `gen_ai.*` attributes per chat call. Enable or disable globally with `camel.aiObservability.enabled` (see [AI Observability](others/ai-observability.md)).

If the endpoint is configured with `chatClient` only (no `chatModel`), Camel tries to resolve the backing `ChatModel` for span metadata by reading a private field on Spring AI’s internal `ChatClientRequestSpec` implementation. That is not public Spring AI API and may break on Spring AI upgrades. When GenAI observability is enabled, configure `chatModel` explicitly alongside `chatClient` so `gen_ai.system` and `gen_ai.request.model` attributes are reliably populated:

```java
from("direct:start")
    .to("spring-ai-chat:chat?chatClient=#chatClient&chatModel=#chatModel");
```

### Request/Response Logging

The component automatically adds Spring AI’s `SimpleLoggerAdvisor` to log requests and responses for debugging. Enable it by setting the logger `org.springframework.ai.chat.client.advisor` to DEBUG level:

```properties
logging.level.org.springframework.ai.chat.client.advisor=DEBUG
```

### Structured error exchange properties

When a Spring AI chat call fails, Camel sets structured metadata on the exchange **before** the Spring AI exception propagates. This works even when GenAI observability is disabled.

 
| Exchange property | Meaning |
| --- | --- |
| `CamelAiErrorCategory` | Coarse category derived from Spring AI retry exceptions: `SERVER_ERROR` for `TransientAiException`, `VALIDATION` for `NonTransientAiException`, or `UNKNOWN` when no mapping applies |
| `CamelAiRetryAfterMillis` | Not populated for Spring AI providers (OpenAI-only today) |

Category-based handling complements matching on Spring AI exception types directly:

```java
onException(Exception.class)
    .process(exchange -> {
        String category = exchange.getProperty("CamelAiErrorCategory", String.class);
        if ("SERVER_ERROR".equals(category)) {
            exchange.getIn().setHeader("Retryable", true);
        }
    })
    .maximumRedeliveries(3)
    .handled(true)
    .to("direct:retry");
```

See [AI LLM integration guide](ai-llm-integration-guide.md#_structured_error_exchange_properties) for a cross-component overview.

## See Also

-   [Spring AI Documentation](https://docs.spring.io/spring-ai/reference/)
    
-   [Spring AI Function Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
    
-   [AI Tool Component](ai-tool-component.md)
    
-   [Spring AI Embeddings Component](spring-ai-embeddings-component.md)
    
-   [Spring AI VectorStore Component](spring-ai-vector-store-component.md)
    
-   [Spring AI Image Component](spring-ai-image-component.md)