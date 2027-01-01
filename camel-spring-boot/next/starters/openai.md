# LLM

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send chat, Responses API, embeddings, audio, image, moderation and batch requests to OpenAI or an OpenAI-compatible server with the OpenAI Java SDK, and receive OpenAI webhook events.

## What’s inside

-   [LLM component](../../../components/next/openai-component.md), URI syntax: `llm:operation`
    
-   [OpenAI component](../../../components/next/openai-component.md), URI syntax: `openai:operation`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-openai-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 10 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.openai.api-key | The API key that the endpoints of this component use unless they set the apiKey option. When neither is set, the OPENAI\_API\_KEY environment variable and then the openai.api.key system property are used. |  | String |
| camel.component.openai.audio-model | The model that the audio-transcription and audio-translation endpoints of this component use unless they set the audioModel option. |  | String |
| camel.component.openai.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.openai.base-url | The base URL of the API that the endpoints of this component use unless they set the baseUrl option. | [https://api.openai.com/v1](https://api.openai.com/v1) | String |
| camel.component.openai.bridge-error-handler | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | Boolean |
| camel.component.openai.embedding-model | The model that the embeddings endpoints of this component use unless they set the embeddingModel option. |  | String |
| camel.component.openai.enabled | Whether to enable auto configuration of the openai component. This is enabled by default. |  | Boolean |
| camel.component.openai.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.openai.model | The model that the chat-completion, responses and batch endpoints of this component use unless they set the model option. |  | String |
| camel.component.openai.use-global-ssl-context-parameters | Enable usage of global SSL context parameters | false | Boolean |