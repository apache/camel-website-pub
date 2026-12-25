# IBM watsonx.ai

**Since Camel 4.18**

**Only producer is supported**

The IBM watsonx.ai component allows you to interact with IBM watsonx.ai foundation models for text generation, chat, embeddings, reranking, content detection (PII/HAP), document processing, and other AI capabilities using the [IBM watsonx.ai API](https://cloud.ibm.com/apidocs/watsonx-ai).

This component is built on top of the [IBM watsonx.ai Java SDK](https://github.com/IBM/watsonx-ai-java-sdk).

## Prerequisites

You must have a valid IBM Cloud account with access to watsonx.ai services. More information is available at [IBM watsonx.ai](https://www.ibm.com/products/watsonx-ai).

To use this component, you need:

1.  An IBM Cloud account
    
2.  Access to watsonx.ai services
    
3.  An API key from IBM Cloud IAM
    
4.  A project ID or deployment space ID
    
5.  (optional) IBM Content Object Storage connection to watsonx
    

## URI Format

ibm-watsonx-ai:label\[?options\]

You can append query options to the URI in the following format:

`?option=value&option2=value&…​`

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

The IBM watsonx.ai component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **baseUrl** (common) | The watsonx.ai API URL of the region, such as [https://us-south.ml.cloud.ibm.com](https://us-south.ml.cloud.ibm.com) or [https://eu-de.ml.cloud.ibm.com](https://eu-de.ml.cloud.ibm.com). The endpoint does not start without it, unless its operation is runTool or listTools, which call the wxUrl instead, or processToolCalls, which runs locally. |  | String |
| **projectId** (common) | The ID of the watsonx.ai project in which the operations of foundation models (textGeneration, chat, embedding, rerank, tokenize, forecast and their streaming variants), detection, text extraction and text classification run. Set projectId or spaceId. deploymentInfo looks the deployment up in this project when no space ID is set. |  | String |
| **spaceId** (common) | The ID of the deployment space, in the place of projectId, in which the same operations run. deploymentInfo looks the deployment up in this space; there the CamelIBMWatsonxAiSpaceId header overrides it. |  | String |
| **wxUrl** (common) | The watsonx.ai platform (WX) API URL of the region, such as [https://api.dataplatform.cloud.ibm.com/wx](https://api.dataplatform.cloud.ibm.com/wx) or [https://api.eu-de.dataplatform.cloud.ibm.com/wx](https://api.eu-de.dataplatform.cloud.ibm.com/wx), which runTool and listTools call. Required for these two operations. |  | String |
| **autoRotationCorrection** (producer) | Whether text extraction and classification correct the rotation of the pages. |  | Boolean |
| **classificationMode** (producer) | 
How text classification classifies: exact (the document type) or binary (whether it is one).

Enum values:

-   exact
    
-   binary
    





 |  | String |
| **configuration** (producer) | The configuration that the endpoints share. Each endpoint starts from a copy of it, and its URI options override the copied values. |  | WatsonxAiConfiguration |
| **cosUrl** (producer) | The endpoint URL of the IBM Cloud Object Storage region of the document and result buckets, such as [https://s3.us-south.cloud-object-storage.appdomain.cloud](https://s3.us-south.cloud-object-storage.appdomain.cloud). Required for text extraction and text classification. |  | String |
| **deploymentId** (producer) | The ID of the deployment of deploymentInfo, deploymentGenerate, deploymentChat and deploymentForecast. The CamelIBMWatsonxAiDeploymentId header overrides it; when neither is set, these operations fail. |  | String |
| **detectHap** (producer) | Whether detect looks for hate, abuse and profanity (HAP), when neither the detectors option nor the CamelIBMWatsonxAiDetectors header is set. When neither detectPii nor detectHap is set, detect uses both detectors. |  | Boolean |
| **detectionThreshold** (producer) | The threshold (0 to 1) of the detectors of detect, detectContext and detectGenerated, but the PII detector, which takes none. The defaults of watsonx.ai apply when not set. |  | Double |
| **detectors** (producer) | The detectors, comma separated, in the place of detectPii and detectHap: hap, pii and granite\_guardian for detect, context\_relevance and faithfulness for detectContext (default context\_relevance), answer\_relevance for detectGenerated (default answer\_relevance). The detectionThreshold applies to all but pii. |  | String |
| **detectPii** (producer) | Whether detect looks for personal identifiable information (PII), when neither the detectors option nor the CamelIBMWatsonxAiDetectors header is set. When neither detectPii nor detectHap is set, detect uses both detectors. |  | Boolean |
| **documentBucket** (producer) | The Cloud Object Storage bucket of the documents of text extraction and text classification: the upload operations upload into it, and the operations with a file path read the document from it. Required for these operations. |  | String |
| **documentConnectionId** (producer) | The ID of the connection asset, in the project or space, that gives watsonx.ai access to the documentBucket. Required for text extraction and text classification. |  | String |
| **documentLanguages** (producer) | The languages of the documents of text extraction and classification, comma separated ISO 639 codes, such as en,fr. |  | String |
| **embeddedImages** (producer) | 

What text extraction does with the images of the document.

Enum values:

-   disabled
    
-   enabled\_placeholder
    
-   enabled\_text
    
-   enabled\_verbalization
    
-   enabled\_verbalization\_all
    





 |  | String |
| **extractionMode** (producer) | 

The quality of text extraction: standard or high\_quality.

Enum values:

-   standard
    
-   high\_quality
    





 |  | String |
| **extractionOutputs** (producer) | The outputs of text extraction, comma separated: md (the default), json, html, plain\_text, page\_images. The operations that return the text (AndFetch) take one output, but page\_images. |  | String |
| **frequencyPenalty** (producer) | The penalty of chat for tokens in proportion to how often they already appear, from -2 to 2: positive values make the answer repeat itself less. There is no header for it. |  | Double |
| **governanceInstanceId** (producer) | The watsonx.governance instance that runs the detectors of detectContext and detectGenerated (and of detect, in the place of the project or space), which IBM Cloud requires for them. |  | String |
| **guidedChoice** (producer) | Guided decoding of chat: the answer is one of these comma separated choices. |  | String |
| **guidedGrammar** (producer) | Guided decoding of chat: the answer follows this context free grammar (EBNF). |  | String |
| **guidedRegex** (producer) | Guided decoding of chat: the answer matches this regular expression. |  | String |
| **includeReasoning** (producer) | Whether watsonx.ai returns the reasoning of the model, in the CamelIBMWatsonxAiReasoningContent header. |  | Boolean |
| **jsonSchema** (producer) | A JSON schema (as JSON text) that the chat answer follows (the json\_schema response format). |  | String |
| **jsonSchemaStrict** (producer) | Whether the chat answer must follow the jsonSchema strictly. | true | Boolean |
| **kvpMode** (producer) | 

The key-value pair extraction of text extraction: disabled, invoice, ubill or generic\_with\_semantic. When not set, text extraction extracts no key-value pairs.

Enum values:

-   disabled
    
-   invoice
    
-   ubill
    
-   generic\_with\_semantic
    





 |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxCompletionTokens** (producer) | The maximum number of tokens of the answer of chat, chatStreaming and deploymentChat. The CamelIBMWatsonxAiMaxNewTokens header overrides it. |  | Integer |
| **maxNewTokens** (producer) | The maximum number of tokens that textGeneration, textGenerationStreaming and deploymentGenerate generate. Chat uses maxCompletionTokens instead. The CamelIBMWatsonxAiMaxNewTokens header overrides it. |  | Integer |
| **modelId** (producer) | The ID of the foundation model, such as ibm/granite-4-h-small, of textGeneration, chat, embedding, rerank, tokenize, forecast and their streaming variants. The CamelIBMWatsonxAiModelId header overrides it for chat and chatStreaming. The deployment operations use the model of the deployment instead. |  | String |
| **moderationGraniteGuardian** (producer) | Chat guardrail: whether watsonx.ai checks the input with Granite Guardian (watsonx.ai applies it to the input only). |  | Boolean |
| **moderationHap** (producer) | Chat guardrail: whether watsonx.ai checks the input and the answer for hate, abuse and profanity (HAP). |  | Boolean |
| **moderationPii** (producer) | Chat guardrail: whether watsonx.ai checks the input and the answer for personal identifiable information (PII). |  | Boolean |
| **moderationThreshold** (producer) | The threshold (0 to 1) of the HAP and Granite Guardian chat guardrails. | 0.5 | Float |
| **numberOfChoices** (producer) | How many answers chat generates for the request (n). The body is the first one, and the CamelIBMWatsonxAiAssistantMessages header has them all. |  | Integer |
| **ocrMode** (producer) | 

The optical character recognition of text extraction and classification: auto, disabled, enabled or forced.

Enum values:

-   auto
    
-   disabled
    
-   enabled
    
-   forced
    





 |  | String |
| **operation** (producer) | 

The operation to perform. The CamelIBMWatsonxAiOperation header overrides it; when neither is set, the exchange fails.

Enum values:

-   textGeneration
    
-   textGenerationStreaming
    
-   chat
    
-   chatStreaming
    
-   embedding
    
-   rerank
    
-   tokenize
    
-   textExtraction
    
-   textExtractionFetch
    
-   textExtractionUpload
    
-   textExtractionUploadAndFetch
    
-   textExtractionAndFetch
    
-   textExtractionUploadFile
    
-   textExtractionReadFile
    
-   textExtractionDeleteFile
    
-   textExtractionDeleteRequest
    
-   textClassification
    
-   textClassificationFetch
    
-   textClassificationUpload
    
-   textClassificationUploadAndFetch
    
-   textClassificationAndFetch
    
-   textClassificationUploadFile
    
-   textClassificationDeleteFile
    
-   textClassificationDeleteRequest
    
-   detect
    
-   detectContext
    
-   detectGenerated
    
-   forecast
    
-   listModels
    
-   listTasks
    
-   deploymentInfo
    
-   deploymentGenerate
    
-   deploymentChat
    
-   deploymentForecast
    
-   runTool
    
-   listTools
    
-   processToolCalls
    





 |  | WatsonxAiOperations |
| **outputDpi** (producer) | The resolution, in dots per inch, of the images that text extraction outputs. |  | Integer |
| **outputTokens** (producer) | Whether text extraction gives the tokens of the text, with their positions. |  | Boolean |
| **predictionLength** (producer) | The number of time steps to forecast (forecast and deploymentForecast). The model forecasts its own default length when not set. |  | Integer |
| **presencePenalty** (producer) | The penalty of chat for any token that already appeared, from -2 to 2: positive values make the model move on to new topics. There is no header for it. |  | Double |
| **processingTimeout** (producer) | How long the text extraction and classification operations that wait (AndFetch) wait for the result, in milliseconds. Defaults to the timeout of the endpoint. |  | Long |
| **reasoningEffort** (producer) | 

How much the model of chat reasons: low, medium or high, for the models that support it.

Enum values:

-   low
    
-   medium
    
-   high
    





 |  | String |
| **removeOutputFile** (producer) | Whether the text extraction operations that wait (AndFetch) remove the output file from Cloud Object Storage once read (asynchronously). |  | Boolean |
| **removeUploadedFile** (producer) | Whether the operations that upload and wait (UploadAndFetch) remove the uploaded document from Cloud Object Storage once the result is read (asynchronously). |  | Boolean |
| **repetitionPenalty** (producer) | The penalty of text generation for repeating tokens it already generated: 1 means no penalty, and higher values repeat less. Chat does not use it (see frequencyPenalty). The CamelIBMWatsonxAiRepetitionPenalty header overrides it. |  | Double |
| **rerankTopN** (producer) | The number of best ranked inputs that rerank returns. The CamelIBMWatsonxAiRerankTopN header overrides it. |  | Integer |
| **responseFormat** (producer) | 

The format of the chat answer: text, or json for a JSON object. Set jsonSchema for an answer that follows a JSON schema.

Enum values:

-   text
    
-   json
    





 |  | String |
| **resultBucket** (producer) | The Cloud Object Storage bucket where text extraction writes its output files, which textExtractionReadFile and textExtractionDeleteFile read and delete unless the CamelIBMWatsonxAiBucketName header names another bucket. Required for text extraction. |  | String |
| **resultConnectionId** (producer) | The ID of the connection asset, in the project or space, that gives watsonx.ai access to the resultBucket. Required for text extraction. |  | String |
| **returnDocuments** (producer) | Whether each result of rerank includes its input text, besides its index and score. |  | Boolean |
| **seed** (producer) | The random seed of chat sampling, for repeatable answers. |  | Integer |
| **stop** (producer) | Comma separated sequences that stop the generation of the chat answer. |  | String |
| **streamEndpoint** (producer) | The endpoint URI, such as seda:chunks, that receives each chunk of textGenerationStreaming and chatStreaming as a message when the CamelIBMWatsonxAiStreamConsumer header is not set. The chunks are sent from the threads of the watsonx.ai SDK, with the exchange ID of the streaming exchange in the CamelCorrelationId header. |  | String |
| **temperature** (producer) | The sampling temperature of text generation and chat (the streaming and deployment operations included), from 0 to 2: higher values give more random text. The CamelIBMWatsonxAiTemperature header overrides it. |  | Double |
| **thinking** (producer) | Whether the model of chat reasons before it answers, for the models that support it (chat template thinking). |  | Boolean |
| **thinkingTags** (producer) | For models that write their reasoning in the answer between tags: the tag of the reasoning, and optionally the tag of the answer after a comma, such as think,response. The reasoning goes to the CamelIBMWatsonxAiReasoningContent header and the answer to the body. |  | String |
| **toolChoice** (producer) | How the model chooses the tools of chat: auto (the model decides), required (the model must call a tool), none (the model must not call a tool), or the name of the tool the model must call. |  | String |
| **topK** (producer) | The top-k sampling of text generation: the model picks the next token from this number of most likely tokens. Chat does not use it. The CamelIBMWatsonxAiTopK header overrides it. |  | Integer |
| **topP** (producer) | The nucleus sampling of text generation and chat: the model picks the next token from the most likely tokens whose probabilities add up to this value (0 to 1). The CamelIBMWatsonxAiTopP header overrides it. |  | Double |
| **truncateInputTokens** (producer) | The maximum number of tokens of each input text of embedding: a longer input is truncated from the end, so that the request does not fail. |  | Integer |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **logRequests** (advanced) | Whether to log HTTP requests to the watsonx.ai API. | false | Boolean |
| **logResponses** (advanced) | Whether to log HTTP responses from the watsonx.ai API. | false | Boolean |
| **timeout** (advanced) | The timeout of each HTTP request to watsonx.ai and to IBM Cloud IAM, in milliseconds; the watsonx.ai SDK uses 60 seconds when not set. The streaming operations wait for the end of the stream at most this timeout and 30 seconds more. |  | Long |
| **apiKey** (security) | The IBM Cloud API key, exchanged at IBM Cloud IAM for an access token that is sent to watsonx.ai. Required unless oauthProfile or authenticator is set, or the operation is processToolCalls, which runs locally; when several are set, authenticator is used first, then oauthProfile. |  | String |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token of the configured identity provider is sent to watsonx.ai as a Bearer token instead of an IBM Cloud API key, and obtained again when it expires. Requires camel-oauth on the classpath. |  | String |
| **verifySsl** (security) | Whether the watsonx.ai SDK verifies the TLS certificates of watsonx.ai, IBM Cloud IAM and Cloud Object Storage. Set it to false only for testing, as the connections then accept any certificate. | true | Boolean |
| **authenticator** (security (advanced)) | A custom authenticator of the watsonx.ai SDK (com.ibm.watsonx.ai.core.auth.Authenticator) that gives the token of every request, such as a CP4DAuthenticator for watsonx.ai software on Cloud Pak for Data. When set, apiKey and oauthProfile are not used. |  | Authenticator |

## Endpoint Options

The IBM watsonx.ai endpoint is configured using URI syntax:

ibm-watsonx-ai:label

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. It is not sent to watsonx.ai. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **baseUrl** (common) | The watsonx.ai API URL of the region, such as [https://us-south.ml.cloud.ibm.com](https://us-south.ml.cloud.ibm.com) or [https://eu-de.ml.cloud.ibm.com](https://eu-de.ml.cloud.ibm.com). The endpoint does not start without it, unless its operation is runTool or listTools, which call the wxUrl instead, or processToolCalls, which runs locally. |  | String |
| **projectId** (common) | The ID of the watsonx.ai project in which the operations of foundation models (textGeneration, chat, embedding, rerank, tokenize, forecast and their streaming variants), detection, text extraction and text classification run. Set projectId or spaceId. deploymentInfo looks the deployment up in this project when no space ID is set. |  | String |
| **spaceId** (common) | The ID of the deployment space, in the place of projectId, in which the same operations run. deploymentInfo looks the deployment up in this space; there the CamelIBMWatsonxAiSpaceId header overrides it. |  | String |
| **wxUrl** (common) | The watsonx.ai platform (WX) API URL of the region, such as [https://api.dataplatform.cloud.ibm.com/wx](https://api.dataplatform.cloud.ibm.com/wx) or [https://api.eu-de.dataplatform.cloud.ibm.com/wx](https://api.eu-de.dataplatform.cloud.ibm.com/wx), which runTool and listTools call. Required for these two operations. |  | String |
| **autoRotationCorrection** (producer) | Whether text extraction and classification correct the rotation of the pages. |  | Boolean |
| **classificationMode** (producer) | 
How text classification classifies: exact (the document type) or binary (whether it is one).

Enum values:

-   exact
    
-   binary
    





 |  | String |
| **cosUrl** (producer) | The endpoint URL of the IBM Cloud Object Storage region of the document and result buckets, such as [https://s3.us-south.cloud-object-storage.appdomain.cloud](https://s3.us-south.cloud-object-storage.appdomain.cloud). Required for text extraction and text classification. |  | String |
| **deploymentId** (producer) | The ID of the deployment of deploymentInfo, deploymentGenerate, deploymentChat and deploymentForecast. The CamelIBMWatsonxAiDeploymentId header overrides it; when neither is set, these operations fail. |  | String |
| **detectHap** (producer) | Whether detect looks for hate, abuse and profanity (HAP), when neither the detectors option nor the CamelIBMWatsonxAiDetectors header is set. When neither detectPii nor detectHap is set, detect uses both detectors. |  | Boolean |
| **detectionThreshold** (producer) | The threshold (0 to 1) of the detectors of detect, detectContext and detectGenerated, but the PII detector, which takes none. The defaults of watsonx.ai apply when not set. |  | Double |
| **detectors** (producer) | The detectors, comma separated, in the place of detectPii and detectHap: hap, pii and granite\_guardian for detect, context\_relevance and faithfulness for detectContext (default context\_relevance), answer\_relevance for detectGenerated (default answer\_relevance). The detectionThreshold applies to all but pii. |  | String |
| **detectPii** (producer) | Whether detect looks for personal identifiable information (PII), when neither the detectors option nor the CamelIBMWatsonxAiDetectors header is set. When neither detectPii nor detectHap is set, detect uses both detectors. |  | Boolean |
| **documentBucket** (producer) | The Cloud Object Storage bucket of the documents of text extraction and text classification: the upload operations upload into it, and the operations with a file path read the document from it. Required for these operations. |  | String |
| **documentConnectionId** (producer) | The ID of the connection asset, in the project or space, that gives watsonx.ai access to the documentBucket. Required for text extraction and text classification. |  | String |
| **documentLanguages** (producer) | The languages of the documents of text extraction and classification, comma separated ISO 639 codes, such as en,fr. |  | String |
| **embeddedImages** (producer) | 

What text extraction does with the images of the document.

Enum values:

-   disabled
    
-   enabled\_placeholder
    
-   enabled\_text
    
-   enabled\_verbalization
    
-   enabled\_verbalization\_all
    





 |  | String |
| **extractionMode** (producer) | 

The quality of text extraction: standard or high\_quality.

Enum values:

-   standard
    
-   high\_quality
    





 |  | String |
| **extractionOutputs** (producer) | The outputs of text extraction, comma separated: md (the default), json, html, plain\_text, page\_images. The operations that return the text (AndFetch) take one output, but page\_images. |  | String |
| **frequencyPenalty** (producer) | The penalty of chat for tokens in proportion to how often they already appear, from -2 to 2: positive values make the answer repeat itself less. There is no header for it. |  | Double |
| **governanceInstanceId** (producer) | The watsonx.governance instance that runs the detectors of detectContext and detectGenerated (and of detect, in the place of the project or space), which IBM Cloud requires for them. |  | String |
| **guidedChoice** (producer) | Guided decoding of chat: the answer is one of these comma separated choices. |  | String |
| **guidedGrammar** (producer) | Guided decoding of chat: the answer follows this context free grammar (EBNF). |  | String |
| **guidedRegex** (producer) | Guided decoding of chat: the answer matches this regular expression. |  | String |
| **includeReasoning** (producer) | Whether watsonx.ai returns the reasoning of the model, in the CamelIBMWatsonxAiReasoningContent header. |  | Boolean |
| **jsonSchema** (producer) | A JSON schema (as JSON text) that the chat answer follows (the json\_schema response format). |  | String |
| **jsonSchemaStrict** (producer) | Whether the chat answer must follow the jsonSchema strictly. | true | Boolean |
| **kvpMode** (producer) | 

The key-value pair extraction of text extraction: disabled, invoice, ubill or generic\_with\_semantic. When not set, text extraction extracts no key-value pairs.

Enum values:

-   disabled
    
-   invoice
    
-   ubill
    
-   generic\_with\_semantic
    





 |  | String |
| **maxCompletionTokens** (producer) | The maximum number of tokens of the answer of chat, chatStreaming and deploymentChat. The CamelIBMWatsonxAiMaxNewTokens header overrides it. |  | Integer |
| **maxNewTokens** (producer) | The maximum number of tokens that textGeneration, textGenerationStreaming and deploymentGenerate generate. Chat uses maxCompletionTokens instead. The CamelIBMWatsonxAiMaxNewTokens header overrides it. |  | Integer |
| **modelId** (producer) | The ID of the foundation model, such as ibm/granite-4-h-small, of textGeneration, chat, embedding, rerank, tokenize, forecast and their streaming variants. The CamelIBMWatsonxAiModelId header overrides it for chat and chatStreaming. The deployment operations use the model of the deployment instead. |  | String |
| **moderationGraniteGuardian** (producer) | Chat guardrail: whether watsonx.ai checks the input with Granite Guardian (watsonx.ai applies it to the input only). |  | Boolean |
| **moderationHap** (producer) | Chat guardrail: whether watsonx.ai checks the input and the answer for hate, abuse and profanity (HAP). |  | Boolean |
| **moderationPii** (producer) | Chat guardrail: whether watsonx.ai checks the input and the answer for personal identifiable information (PII). |  | Boolean |
| **moderationThreshold** (producer) | The threshold (0 to 1) of the HAP and Granite Guardian chat guardrails. | 0.5 | Float |
| **numberOfChoices** (producer) | How many answers chat generates for the request (n). The body is the first one, and the CamelIBMWatsonxAiAssistantMessages header has them all. |  | Integer |
| **ocrMode** (producer) | 

The optical character recognition of text extraction and classification: auto, disabled, enabled or forced.

Enum values:

-   auto
    
-   disabled
    
-   enabled
    
-   forced
    





 |  | String |
| **operation** (producer) | 

The operation to perform. The CamelIBMWatsonxAiOperation header overrides it; when neither is set, the exchange fails.

Enum values:

-   textGeneration
    
-   textGenerationStreaming
    
-   chat
    
-   chatStreaming
    
-   embedding
    
-   rerank
    
-   tokenize
    
-   textExtraction
    
-   textExtractionFetch
    
-   textExtractionUpload
    
-   textExtractionUploadAndFetch
    
-   textExtractionAndFetch
    
-   textExtractionUploadFile
    
-   textExtractionReadFile
    
-   textExtractionDeleteFile
    
-   textExtractionDeleteRequest
    
-   textClassification
    
-   textClassificationFetch
    
-   textClassificationUpload
    
-   textClassificationUploadAndFetch
    
-   textClassificationAndFetch
    
-   textClassificationUploadFile
    
-   textClassificationDeleteFile
    
-   textClassificationDeleteRequest
    
-   detect
    
-   detectContext
    
-   detectGenerated
    
-   forecast
    
-   listModels
    
-   listTasks
    
-   deploymentInfo
    
-   deploymentGenerate
    
-   deploymentChat
    
-   deploymentForecast
    
-   runTool
    
-   listTools
    
-   processToolCalls
    





 |  | WatsonxAiOperations |
| **outputDpi** (producer) | The resolution, in dots per inch, of the images that text extraction outputs. |  | Integer |
| **outputTokens** (producer) | Whether text extraction gives the tokens of the text, with their positions. |  | Boolean |
| **predictionLength** (producer) | The number of time steps to forecast (forecast and deploymentForecast). The model forecasts its own default length when not set. |  | Integer |
| **presencePenalty** (producer) | The penalty of chat for any token that already appeared, from -2 to 2: positive values make the model move on to new topics. There is no header for it. |  | Double |
| **processingTimeout** (producer) | How long the text extraction and classification operations that wait (AndFetch) wait for the result, in milliseconds. Defaults to the timeout of the endpoint. |  | Long |
| **reasoningEffort** (producer) | 

How much the model of chat reasons: low, medium or high, for the models that support it.

Enum values:

-   low
    
-   medium
    
-   high
    





 |  | String |
| **removeOutputFile** (producer) | Whether the text extraction operations that wait (AndFetch) remove the output file from Cloud Object Storage once read (asynchronously). |  | Boolean |
| **removeUploadedFile** (producer) | Whether the operations that upload and wait (UploadAndFetch) remove the uploaded document from Cloud Object Storage once the result is read (asynchronously). |  | Boolean |
| **repetitionPenalty** (producer) | The penalty of text generation for repeating tokens it already generated: 1 means no penalty, and higher values repeat less. Chat does not use it (see frequencyPenalty). The CamelIBMWatsonxAiRepetitionPenalty header overrides it. |  | Double |
| **rerankTopN** (producer) | The number of best ranked inputs that rerank returns. The CamelIBMWatsonxAiRerankTopN header overrides it. |  | Integer |
| **responseFormat** (producer) | 

The format of the chat answer: text, or json for a JSON object. Set jsonSchema for an answer that follows a JSON schema.

Enum values:

-   text
    
-   json
    





 |  | String |
| **resultBucket** (producer) | The Cloud Object Storage bucket where text extraction writes its output files, which textExtractionReadFile and textExtractionDeleteFile read and delete unless the CamelIBMWatsonxAiBucketName header names another bucket. Required for text extraction. |  | String |
| **resultConnectionId** (producer) | The ID of the connection asset, in the project or space, that gives watsonx.ai access to the resultBucket. Required for text extraction. |  | String |
| **returnDocuments** (producer) | Whether each result of rerank includes its input text, besides its index and score. |  | Boolean |
| **seed** (producer) | The random seed of chat sampling, for repeatable answers. |  | Integer |
| **stop** (producer) | Comma separated sequences that stop the generation of the chat answer. |  | String |
| **streamEndpoint** (producer) | The endpoint URI, such as seda:chunks, that receives each chunk of textGenerationStreaming and chatStreaming as a message when the CamelIBMWatsonxAiStreamConsumer header is not set. The chunks are sent from the threads of the watsonx.ai SDK, with the exchange ID of the streaming exchange in the CamelCorrelationId header. |  | String |
| **temperature** (producer) | The sampling temperature of text generation and chat (the streaming and deployment operations included), from 0 to 2: higher values give more random text. The CamelIBMWatsonxAiTemperature header overrides it. |  | Double |
| **thinking** (producer) | Whether the model of chat reasons before it answers, for the models that support it (chat template thinking). |  | Boolean |
| **thinkingTags** (producer) | For models that write their reasoning in the answer between tags: the tag of the reasoning, and optionally the tag of the answer after a comma, such as think,response. The reasoning goes to the CamelIBMWatsonxAiReasoningContent header and the answer to the body. |  | String |
| **toolChoice** (producer) | How the model chooses the tools of chat: auto (the model decides), required (the model must call a tool), none (the model must not call a tool), or the name of the tool the model must call. |  | String |
| **topK** (producer) | The top-k sampling of text generation: the model picks the next token from this number of most likely tokens. Chat does not use it. The CamelIBMWatsonxAiTopK header overrides it. |  | Integer |
| **topP** (producer) | The nucleus sampling of text generation and chat: the model picks the next token from the most likely tokens whose probabilities add up to this value (0 to 1). The CamelIBMWatsonxAiTopP header overrides it. |  | Double |
| **truncateInputTokens** (producer) | The maximum number of tokens of each input text of embedding: a longer input is truncated from the end, so that the request does not fail. |  | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **logRequests** (advanced) | Whether to log HTTP requests to the watsonx.ai API. | false | Boolean |
| **logResponses** (advanced) | Whether to log HTTP responses from the watsonx.ai API. | false | Boolean |
| **timeout** (advanced) | The timeout of each HTTP request to watsonx.ai and to IBM Cloud IAM, in milliseconds; the watsonx.ai SDK uses 60 seconds when not set. The streaming operations wait for the end of the stream at most this timeout and 30 seconds more. |  | Long |
| **apiKey** (security) | The IBM Cloud API key, exchanged at IBM Cloud IAM for an access token that is sent to watsonx.ai. Required unless oauthProfile or authenticator is set, or the operation is processToolCalls, which runs locally; when several are set, authenticator is used first, then oauthProfile. |  | String |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token of the configured identity provider is sent to watsonx.ai as a Bearer token instead of an IBM Cloud API key, and obtained again when it expires. Requires camel-oauth on the classpath. |  | String |
| **verifySsl** (security) | Whether the watsonx.ai SDK verifies the TLS certificates of watsonx.ai, IBM Cloud IAM and Cloud Object Storage. Set it to false only for testing, as the connections then accept any certificate. | true | Boolean |
| **authenticator** (security (advanced)) | A custom authenticator of the watsonx.ai SDK (com.ibm.watsonx.ai.core.auth.Authenticator) that gives the token of every request, such as a CP4DAuthenticator for watsonx.ai software on Cloud Pak for Data. When set, apiKey and oauthProfile are not used. |  | Authenticator |

## Message Headers

The IBM watsonx.ai component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIBMWatsonxAiOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#OPERATION) | 
The operation to perform. Overrides the operation option.

Enum values:

-   textGeneration
    
-   textGenerationStreaming
    
-   chat
    
-   chatStreaming
    
-   embedding
    
-   rerank
    
-   tokenize
    
-   textExtraction
    
-   textExtractionFetch
    
-   textExtractionUpload
    
-   textExtractionUploadAndFetch
    
-   textExtractionAndFetch
    
-   textExtractionUploadFile
    
-   textExtractionReadFile
    
-   textExtractionDeleteFile
    
-   textExtractionDeleteRequest
    
-   textClassification
    
-   textClassificationFetch
    
-   textClassificationUpload
    
-   textClassificationUploadAndFetch
    
-   textClassificationAndFetch
    
-   textClassificationUploadFile
    
-   textClassificationDeleteFile
    
-   textClassificationDeleteRequest
    
-   detect
    
-   detectContext
    
-   detectGenerated
    
-   forecast
    
-   listModels
    
-   listTasks
    
-   deploymentInfo
    
-   deploymentGenerate
    
-   deploymentChat
    
-   deploymentForecast
    
-   runTool
    
-   listTools
    
-   processToolCalls
    





 |  | WatsonxAiOperations |
| **CamelIBMWatsonxAiInput** (producer) Constant: [`INPUT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#INPUT) | The input text, in the place of the body, of textGeneration, textGenerationStreaming, tokenize, deploymentGenerate, detect, detectContext and detectGenerated (for which it is the generated text). |  | String |
| **CamelIBMWatsonxAiInputs** (producer) Constant: [`INPUTS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#INPUTS) | The input texts, in the place of the body, of embedding (the texts to embed) and rerank (the texts to rank), as a List of Strings. |  | List |
| **CamelIBMWatsonxAiGeneratedText** (producer) Constant: [`GENERATED_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#GENERATED_TEXT) | The generated text of textGeneration, deploymentGenerate, chat, deploymentChat and the streaming operations, which is also the body. For chat, the content of the first answer. |  | String |
| **CamelIBMWatsonxAiModelId** (producer) Constant: [`MODEL_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#MODEL_ID) | The model of chat and chatStreaming for this request, overriding the modelId option. |  | String |
| **CamelIBMWatsonxAiResponseModelId** (producer) Constant: [`RESPONSE_MODEL_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#RESPONSE_MODEL_ID) | The model that answered chat, chatStreaming, deploymentChat, embedding, rerank, tokenize, forecast and deploymentForecast. |  | String |
| **CamelIBMWatsonxAiDeploymentId** (producer) Constant: [`DEPLOYMENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DEPLOYMENT_ID) | The ID of the deployment of the deployment operations. Overrides the deploymentId option. |  | String |
| **CamelIBMWatsonxAiSpaceId** (producer) Constant: [`SPACE_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#SPACE_ID) | The ID of the deployment space in which deploymentInfo looks the deployment up. Overrides the spaceId option for deploymentInfo only. |  | String |
| **CamelIBMWatsonxAiDeploymentName** (producer) Constant: [`DEPLOYMENT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DEPLOYMENT_NAME) | The name of the deployment, set by deploymentInfo. |  | String |
| **CamelIBMWatsonxAiDeploymentAssetType** (producer) Constant: [`DEPLOYMENT_ASSET_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DEPLOYMENT_ASSET_TYPE) | The type of the asset that the deployment serves, set by deploymentInfo. |  | String |
| **CamelIBMWatsonxAiDeploymentStatus** (producer) Constant: [`DEPLOYMENT_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DEPLOYMENT_STATUS) | The state of the deployment, set by deploymentInfo. |  | String |
| **CamelIBMWatsonxAiTemperature** (producer) Constant: [`TEMPERATURE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TEMPERATURE) | The sampling temperature of text generation and chat. Overrides the temperature option. |  | Double |
| **CamelIBMWatsonxAiMaxNewTokens** (producer) Constant: [`MAX_NEW_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#MAX_NEW_TOKENS) | The maximum number of tokens to generate. Overrides the maxNewTokens option for text generation and the maxCompletionTokens option for chat. |  | Integer |
| **CamelIBMWatsonxAiTopP** (producer) Constant: [`TOP_P`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOP_P) | The nucleus sampling of text generation and chat. Overrides the topP option. |  | Double |
| **CamelIBMWatsonxAiTopK** (producer) Constant: [`TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOP_K) | The top-k sampling of text generation. Overrides the topK option. |  | Integer |
| **CamelIBMWatsonxAiRepetitionPenalty** (producer) Constant: [`REPETITION_PENALTY`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#REPETITION_PENALTY) | The repetition penalty of text generation. Overrides the repetitionPenalty option. |  | Double |
| **CamelIBMWatsonxAiMessages** (producer) Constant: [`MESSAGES`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#MESSAGES) | The chat messages (ChatMessage objects, or Strings as user messages) to send, in the place of the body. When the model answers chat with tool calls, chat sets it to the messages it sent, which processToolCalls extends with the tool calls and the tool results, so the next chat sends the whole conversation. |  | List |
| **CamelIBMWatsonxAiSystemMessage** (producer) Constant: [`SYSTEM_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#SYSTEM_MESSAGE) | The system message of chat, chatStreaming and deploymentChat, sent before the user message when the CamelIBMWatsonxAiMessages header is not set. Ignored when the body is a ChatMessage or a List of messages. |  | String |
| **CamelIBMWatsonxAiUserMessage** (producer) Constant: [`USER_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#USER_MESSAGE) | The user message of chat, chatStreaming and deploymentChat, in the place of the body, when the CamelIBMWatsonxAiMessages header is not set. |  | String |
| **CamelIBMWatsonxAiTools** (producer) Constant: [`TOOLS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOOLS) | The tools that the model of chat, chatStreaming and deploymentChat may call, as a List of com.ibm.watsonx.ai.chat.model.Tool. |  | List |
| **CamelIBMWatsonxAiToolChoice** (producer) Constant: [`TOOL_CHOICE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOOL_CHOICE) | How the model chooses the tools of chat, overriding the toolChoice option: auto, required, none, or the name of the tool the model must call. |  | String |
| **CamelIBMWatsonxAiResponseFormat** (producer) Constant: [`RESPONSE_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#RESPONSE_FORMAT) | The format of the chat answer, overriding the responseFormat and jsonSchema options: text or json. |  | String |
| **CamelIBMWatsonxAiJsonSchema** (producer) Constant: [`JSON_SCHEMA`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#JSON_SCHEMA) | The JSON schema the chat answer follows, overriding the jsonSchema and responseFormat options: JSON text or a Map. |  | Object |
| **CamelIBMWatsonxAiGuidedChoice** (producer) Constant: [`GUIDED_CHOICE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#GUIDED_CHOICE) | Guided decoding of chat, overriding the guidedChoice option: the choices of the answer, as a List or comma separated. |  | List |
| **CamelIBMWatsonxAiSeed** (producer) Constant: [`SEED`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#SEED) | The random seed of chat sampling, overriding the seed option. |  | Integer |
| **CamelIBMWatsonxAiStop** (producer) Constant: [`STOP`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#STOP) | The stop sequences of chat, overriding the stop option: a List, or comma separated. |  | List |
| **CamelIBMWatsonxAiReasoningEffort** (producer) Constant: [`REASONING_EFFORT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#REASONING_EFFORT) | How much the model of chat reasons, overriding the reasoningEffort option: low, medium or high. |  | String |
| **CamelIBMWatsonxAiReasoningContent** (producer) Constant: [`REASONING_CONTENT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#REASONING_CONTENT) | The reasoning of the model that preceded the chat answer, when it gives one. |  | String |
| **CamelIBMWatsonxAiRefusal** (producer) Constant: [`REFUSAL`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#REFUSAL) | The refusal of the model to answer, when it refuses. |  | String |
| **CamelIBMWatsonxAiAssistantMessages** (producer) Constant: [`ASSISTANT_MESSAGES`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#ASSISTANT_MESSAGES) | All the answers of chat when it generates more than one (numberOfChoices), the body being the first. |  | List |
| **CamelIBMWatsonxAiModerationResults** (producer) Constant: [`MODERATION_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#MODERATION_RESULTS) | The findings of the chat guardrails (moderationHap, moderationPii, moderationGraniteGuardian), by detector. |  | Map |
| **CamelIBMWatsonxAiEmbeddings** (producer) Constant: [`EMBEDDINGS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#EMBEDDINGS) | The embedding vectors of embedding, one List of Floats per input, which is also the body. |  | List |
| **CamelIBMWatsonxAiRerankQuery** (producer) Constant: [`RERANK_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#RERANK_QUERY) | The query that rerank ranks the inputs against. Required for rerank. |  | String |
| **CamelIBMWatsonxAiRerankTopN** (producer) Constant: [`RERANK_TOP_N`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#RERANK_TOP_N) | The number of best ranked inputs that rerank returns. Overrides the rerankTopN option. |  | Integer |
| **CamelIBMWatsonxAiTokenCount** (producer) Constant: [`TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOKEN_COUNT) | The number of tokens of the input of tokenize, which is also the body. |  | Integer |
| **CamelIBMWatsonxAiTokens** (producer) Constant: [`TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOKENS) | The tokens of the input of tokenize. |  | List |
| **CamelIBMWatsonxAiFile** (producer) Constant: [`FILE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FILE) | The local file that the upload operations of text extraction and text classification upload, when the body is not a file. |  | File |
| **CamelIBMWatsonxAiFileName** (producer) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FILE_NAME) | The name of the document that the upload operations upload when the body is not a file, else taken from the CamelAwsS3Key, CamelAzureStorageBlobBlobName or CamelFileName header. For textExtractionReadFile, textExtractionDeleteFile and textClassificationDeleteFile, the name of the file to read or delete, in the place of the body. |  | String |
| **CamelAwsS3Key** (producer) Constant: [`AWS_S3_KEY`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#AWS_S3_KEY) | The key of the object that camel-aws2-s3 read. The upload operations of text extraction and text classification take the name of the document from its last path segment when the body is not a file and CamelIBMWatsonxAiFileName is not set. |  | String |
| **CamelAzureStorageBlobBlobName** (producer) Constant: [`AZURE_STORAGE_BLOB_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#AZURE_STORAGE_BLOB_NAME) | The name of the blob that camel-azure-storage-blob read. The upload operations of text extraction and text classification take the name of the document from its last path segment when the body is not a file and neither CamelIBMWatsonxAiFileName nor CamelAwsS3Key is set. |  | String |
| **CamelFileName** (producer) Constant: [`CAMEL_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#CAMEL_FILE_NAME) | The name of the file, such as the one camel-file sets. The upload operations of text extraction and text classification take the name of the document from its last path segment when the body is not a file and none of CamelIBMWatsonxAiFileName, CamelAwsS3Key and CamelAzureStorageBlobBlobName is set. |  | String |
| **CamelIBMWatsonxAiFilePath** (producer) Constant: [`FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FILE_PATH) | The path of the document in the documentBucket that textExtraction, textExtractionAndFetch, textClassification and textClassificationAndFetch process, in the place of the body. |  | String |
| **CamelIBMWatsonxAiOutputFileName** (producer) Constant: [`OUTPUT_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#OUTPUT_FILE_NAME) | The name of the output file of text extraction, in the result bucket. |  | String |
| **CamelIBMWatsonxAiExtractionId** (producer) Constant: [`EXTRACTION_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#EXTRACTION_ID) | The ID of the text extraction request: set by textExtraction, textExtractionUpload and textExtractionFetch, and read by textExtractionFetch and textExtractionDeleteRequest in the place of the body. |  | String |
| **CamelIBMWatsonxAiExtractionStatus** (producer) Constant: [`EXTRACTION_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#EXTRACTION_STATUS) | The status of the text extraction request, such as submitted, running, completed or failed, set by textExtraction, textExtractionUpload and textExtractionFetch. |  | String |
| **CamelIBMWatsonxAiExtractedText** (producer) Constant: [`EXTRACTED_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#EXTRACTED_TEXT) | The extracted text of textExtractionUploadAndFetch and textExtractionAndFetch, which is also the body. |  | String |
| **CamelIBMWatsonxAiBucketName** (producer) Constant: [`BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#BUCKET_NAME) | The Cloud Object Storage bucket of the file that textExtractionReadFile, textExtractionDeleteFile (default the resultBucket) and textClassificationDeleteFile (default the documentBucket) read or delete. |  | String |
| **CamelIBMWatsonxAiUploadSuccess** (producer) Constant: [`UPLOAD_SUCCESS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#UPLOAD_SUCCESS) | Whether textExtractionUploadFile or textClassificationUploadFile uploaded the file, which is also the body. |  | Boolean |
| **CamelIBMWatsonxAiDeleteSuccess** (producer) Constant: [`DELETE_SUCCESS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DELETE_SUCCESS) | Whether the DeleteFile or DeleteRequest operation of text extraction or text classification deleted the file or the request, which is also the body. |  | Boolean |
| **CamelIBMWatsonxAiClassificationId** (producer) Constant: [`CLASSIFICATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#CLASSIFICATION_ID) | The ID of the text classification request: set by textClassification, textClassificationUpload and textClassificationFetch, and read by textClassificationFetch and textClassificationDeleteRequest in the place of the body. |  | String |
| **CamelIBMWatsonxAiClassificationStatus** (producer) Constant: [`CLASSIFICATION_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#CLASSIFICATION_STATUS) | The status of the text classification request, such as submitted, running, completed or failed, set by the text classification operations that start, fetch or wait for it. |  | String |
| **CamelIBMWatsonxAiClassificationResult** (producer) Constant: [`CLASSIFICATION_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#CLASSIFICATION_RESULT) | The document type that text classification found, set by textClassificationFetch and the AndFetch operations of text classification. |  | String |
| **CamelIBMWatsonxAiDocumentClassified** (producer) Constant: [`DOCUMENT_CLASSIFIED`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DOCUMENT_CLASSIFIED) | Whether text classification classified the document, set by textClassificationFetch and the AndFetch operations of text classification. |  | Boolean |
| **CamelIBMWatsonxAiErrorMessage** (producer) Constant: [`ERROR_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#ERROR_MESSAGE) | The error message of a failed text extraction or text classification request, set by textExtractionFetch and textClassificationFetch. |  | String |
| **CamelIBMWatsonxAiErrorCode** (producer) Constant: [`ERROR_CODE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#ERROR_CODE) | The error code of a failed text extraction or text classification request, set by textExtractionFetch and textClassificationFetch. |  | String |
| **CamelIBMWatsonxAiDetectors** (producer) Constant: [`DETECTORS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DETECTORS) | The detectors of detect, detectContext and detectGenerated, as a List of com.ibm.watsonx.ai.detection.detector.BaseDetector. Overrides the detectors, detectPii and detectHap options. |  | List |
| **CamelIBMWatsonxAiDetectionContext** (producer) Constant: [`DETECTION_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DETECTION_CONTEXT) | The context of detectContext: the documents, as a List of texts or URLs, or one String. |  | List |
| **CamelIBMWatsonxAiDetectionPrompt** (producer) Constant: [`DETECTION_PROMPT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DETECTION_PROMPT) | The prompt that the generated text of the body of detectGenerated answers. |  | String |
| **CamelIBMWatsonxAiDetected** (producer) Constant: [`DETECTED`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DETECTED) | Whether harmful content was detected: true when a detector found something, not counting a Granite Guardian answer of No. |  | Boolean |
| **CamelIBMWatsonxAiDetectionResults** (producer) Constant: [`DETECTION_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DETECTION_RESULTS) | Detection results grouped by type: the detection, score and text (and start and end for detect, evidence for detectContext) of each. |  | Map |
| **CamelIBMWatsonxAiDetectionCount** (producer) Constant: [`DETECTION_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#DETECTION_COUNT) | Count of the detections that watsonx.ai returned, including Granite Guardian answers of No. |  | Integer |
| **CamelIBMWatsonxAiStreamConsumer** (producer) Constant: [`STREAM_CONSUMER`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#STREAM_CONSUMER) | The java.util.function.Consumer of String that receives each chunk of textGenerationStreaming and chatStreaming. Overrides the streamEndpoint option; one of them is required for these operations. |  | Consumer |
| **CamelCorrelationId** (producer) Constant: [`CORRELATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#CORRELATION_ID) | The exchange ID of the exchange of textGenerationStreaming or chatStreaming. Set on each message that carries a chunk to the streamEndpoint, not on the exchange of the producer. |  | String |
| **CamelIBMWatsonxAiInputTokenCount** (producer) Constant: [`INPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#INPUT_TOKEN_COUNT) | The number of tokens of the input, set by text generation, chat, embedding and rerank. |  | Integer |
| **CamelIBMWatsonxAiOutputTokenCount** (producer) Constant: [`OUTPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#OUTPUT_TOKEN_COUNT) | The number of tokens that text generation or chat generated. |  | Integer |
| **CamelIBMWatsonxAiStopReason** (producer) Constant: [`STOP_REASON`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#STOP_REASON) | Why the model stopped generating, as watsonx.ai reports it, such as max\_tokens or eos\_token for text generation and stop, length or tool\_calls for chat. |  | String |
| **CamelIBMWatsonxAiForecastInputSchema** (producer) Constant: [`FORECAST_INPUT_SCHEMA`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FORECAST_INPUT_SCHEMA) | The input schema for time series forecast: an InputSchema, or a Map with the keys timestamp\_column, id\_columns, freq and target\_columns (a List or a comma separated String for the columns). |  | InputSchema |
| **CamelIBMWatsonxAiForecastData** (producer) Constant: [`FORECAST_DATA`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FORECAST_DATA) | The forecast data: a ForecastData, or a Map of column name to the List of its values. |  | ForecastData |
| **CamelIBMWatsonxAiForecastPredictionLength** (producer) Constant: [`FORECAST_PREDICTION_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FORECAST_PREDICTION_LENGTH) | The number of time steps to forecast, overriding the predictionLength option. |  | Integer |
| **CamelIBMWatsonxAiForecastFutureData** (producer) Constant: [`FORECAST_FUTURE_DATA`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FORECAST_FUTURE_DATA) | The known future values of the exogenous columns, for deploymentForecast only: a ForecastData, or a Map of column name to the List of its values. |  | ForecastData |
| **CamelIBMWatsonxAiForecastResults** (producer) Constant: [`FORECAST_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FORECAST_RESULTS) | The forecast of forecast and deploymentForecast, which is also the body. |  | List |
| **CamelIBMWatsonxAiForecastInputDataPoints** (producer) Constant: [`FORECAST_INPUT_DATA_POINTS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FORECAST_INPUT_DATA_POINTS) | The number of data points that forecast or deploymentForecast received. |  | Integer |
| **CamelIBMWatsonxAiForecastOutputDataPoints** (producer) Constant: [`FORECAST_OUTPUT_DATA_POINTS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FORECAST_OUTPUT_DATA_POINTS) | The number of data points that forecast or deploymentForecast returned. |  | Integer |
| **CamelIBMWatsonxAiFoundationModels** (producer) Constant: [`FOUNDATION_MODELS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FOUNDATION_MODELS) | The foundation models that listModels returns, which are also the body. |  | List |
| **CamelIBMWatsonxAiFoundationModelTasks** (producer) Constant: [`FOUNDATION_MODEL_TASKS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FOUNDATION_MODEL_TASKS) | The tasks of the foundation models that listTasks returns, which are also the body. |  | List |
| **CamelIBMWatsonxAiFoundationModelFilter** (producer) Constant: [`FOUNDATION_MODEL_FILTER`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FOUNDATION_MODEL_FILTER) | The filter of listModels, in the syntax of the filters parameter of watsonx.ai, such as function\_text\_chat, modelid\_ibm/granite-4-h-small or function\_rerank,!function\_embedding:and (or a com.ibm.watsonx.ai.foundationmodel.filter.Filter). |  | String |
| **CamelIBMWatsonxAiFoundationModelTechPreview** (producer) Constant: [`FOUNDATION_MODEL_TECH_PREVIEW`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#FOUNDATION_MODEL_TECH_PREVIEW) | Whether listModels includes the tech preview models. |  | Boolean |
| **CamelIBMWatsonxAiToolName** (producer) Constant: [`TOOL_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOOL_NAME) | The name of the utility tool that runTool runs with the body as its input, such as GoogleSearch or Wikipedia. Required for runTool unless the CamelIBMWatsonxAiToolRequest header is set. |  | String |
| **CamelIBMWatsonxAiToolRequest** (producer) Constant: [`TOOL_REQUEST`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOOL_REQUEST) | The complete request of runTool, in the place of the CamelIBMWatsonxAiToolName and CamelIBMWatsonxAiToolConfig headers and the body. |  | ToolRequest |
| **CamelIBMWatsonxAiToolConfig** (producer) Constant: [`TOOL_CONFIG`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOOL_CONFIG) | The configuration of the utility tool, as a Map, when runTool builds the request from the CamelIBMWatsonxAiToolName header. |  | Map |
| **CamelIBMWatsonxAiUtilityTools** (producer) Constant: [`UTILITY_TOOLS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#UTILITY_TOOLS) | The utility tools that listTools returns, which are also the body. |  | List |
| **CamelIBMWatsonxAiToolRegistry** (producer) Constant: [`TOOL_REGISTRY`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOOL_REGISTRY) | The tool registry that processToolCalls runs the tool calls of the model with. Required for processToolCalls, which keeps it on the message for the next chat. |  | ToolRegistry |
| **CamelIBMWatsonxAiToolCalls** (producer) Constant: [`TOOL_CALLS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#TOOL_CALLS) | The tool calls of the answer of chat, chatStreaming or deploymentChat. Removed when the answer has none, and by processToolCalls once it ran them. |  | List |
| **CamelIBMWatsonxAiHasToolCalls** (producer) Constant: [`HAS_TOOL_CALLS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#HAS_TOOL_CALLS) | Whether the answer of chat, chatStreaming or deploymentChat calls tools. processToolCalls sets it to false once it ran them. |  | Boolean |
| **CamelIBMWatsonxAiAssistantMessage** (producer) Constant: [`ASSISTANT_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watsonx-ai/latest/org/apache/camel/component/ibm/watsonx/ai/WatsonxAiConstants.html#ASSISTANT_MESSAGE) | The first answer of chat, chatStreaming or deploymentChat, with its tool calls. processToolCalls reads it, which it requires, and removes it. |  | AssistantMessage |

## Message Body

The message body at each side of the IBM watsonx.ai component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The prompt or text for textGeneration, tokenize, detect, detectContext (the input), detectGenerated (the generated text) and deploymentGenerate, the file path, ID or file name for the text extraction and classification operations that do not upload, read as text unless a header such as CamelIBMWatsonxAiInput gives it: a Map or a POJO fails, as Camel reads it only as its toString(). chat, chatStreaming and deploymentChat take the user message, read as text the same way, a ChatMessage, or the conversation as a List of ChatMessage in which a String is a user message (any other element fails); embedding and rerank take one text, read as text the same way, or a List of Strings. The upload operations take a file, a stream or bytes, with the CamelIBMWatsonxAiFileName header unless it is a file. runTool takes a Map (structured) or a String; forecast a TimeSeriesRequest unless the CamelIBMWatsonxAiForecastInputSchema and CamelIBMWatsonxAiForecastData headers give it.

-   With `operation=chat`: `text`, `bytes`, `stream` or `list`
    
-   With `operation=chatStreaming`: `text`, `bytes`, `stream` or `list`
    
-   With `operation=deploymentChat`: `text`, `bytes`, `stream` or `list`
    
-   With `operation=embedding`: `text`, `bytes`, `stream` or `list`
    
-   With `operation=rerank`: `text`, `bytes`, `stream` or `list`
    
-   With `operation=textExtractionUpload`: `file`, `stream`, `bytes` or `text`
    
-   With `operation=textExtractionUploadAndFetch`: `file`, `stream`, `bytes` or `text`
    
-   With `operation=textExtractionUploadFile`: `file`, `stream`, `bytes` or `text`
    
-   With `operation=textClassificationUpload`: `file`, `stream`, `bytes` or `text`
    
-   With `operation=textClassificationUploadAndFetch`: `file`, `stream`, `bytes` or `text`
    
-   With `operation=textClassificationUploadFile`: `file`, `stream`, `bytes` or `text`
    
-   With `operation=runTool`: `text` or `map`
    





 |
| **Producer output** | `text` (`java.lang.String`) | 

The generated text for textGeneration, chat, deploymentGenerate, deploymentChat and the streaming operations, the extracted text for textExtractionUploadAndFetch and textExtractionReadFile, the tool output for runTool, with token counts and the stop reason in headers; textExtractionAndFetch gives the extracted text. embedding gives a List with one List of Floats per input, even for one input; rerank, detect, forecast and the list operations a List of results of the watsonx.ai SDK; tokenize the token count; the uploadFile and delete operations a Boolean. detectContext and detectGenerated give a List of results of the SDK. processToolCalls leaves the body and puts the messages in the CamelIBMWatsonxAiMessages header.

-   With `operation=embedding`: `list`
    
-   With `operation=rerank`: `list`
    
-   With `operation=tokenize`: `value` (`java.lang.Integer`)
    
-   With `operation=detect`: `list`
    
-   With `operation=detectContext`: `list`
    
-   With `operation=detectGenerated`: `list`
    
-   With `operation=forecast`: `list`
    
-   With `operation=deploymentForecast`: `list`
    
-   With `operation=listModels`: `list`
    
-   With `operation=listTasks`: `list`
    
-   With `operation=listTools`: `list`
    
-   With `operation=textExtraction`: `pojo` (`com.ibm.watsonx.ai.textprocessing.textextraction.TextExtractionResponse`)
    
-   With `operation=textExtractionFetch`: `pojo` (`com.ibm.watsonx.ai.textprocessing.textextraction.TextExtractionResponse`)
    
-   With `operation=textExtractionUpload`: `pojo` (`com.ibm.watsonx.ai.textprocessing.textextraction.TextExtractionResponse`)
    
-   With `operation=textExtractionUploadFile`: `value` (`java.lang.Boolean`)
    
-   With `operation=textExtractionDeleteFile`: `value` (`java.lang.Boolean`)
    
-   With `operation=textExtractionDeleteRequest`: `value` (`java.lang.Boolean`)
    
-   With `operation=textClassification`: `pojo` (`com.ibm.watsonx.ai.textprocessing.textclassification.TextClassificationResponse`)
    
-   With `operation=textClassificationFetch`: `pojo` (`com.ibm.watsonx.ai.textprocessing.textclassification.TextClassificationResponse`)
    
-   With `operation=textClassificationUpload`: `pojo` (`com.ibm.watsonx.ai.textprocessing.textclassification.TextClassificationResponse`)
    
-   With `operation=textClassificationUploadAndFetch`: `pojo` (`com.ibm.watsonx.ai.textprocessing.textclassification.TextClassificationResponse$ClassificationResult`)
    
-   With `operation=textClassificationAndFetch`: `pojo` (`com.ibm.watsonx.ai.textprocessing.textclassification.TextClassificationResponse$ClassificationResult`)
    
-   With `operation=textClassificationUploadFile`: `value` (`java.lang.Boolean`)
    
-   With `operation=textClassificationDeleteFile`: `value` (`java.lang.Boolean`)
    
-   With `operation=textClassificationDeleteRequest`: `value` (`java.lang.Boolean`)
    
-   With `operation=deploymentInfo`: `pojo` (`com.ibm.watsonx.ai.deployment.DeploymentResource`)
    
-   With `operation=processToolCalls`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Required watsonx.ai component options

You must provide the following options to use this component:

-   `apiKey` - Your IBM Cloud API key for authentication (or `oauthProfile` or `authenticator`, see [Authentication](#_authentication))
    
-   `baseUrl` - The watsonx.ai endpoint URL of your region, such as `[https://us-south.ml.cloud.ibm.com](https://us-south.ml.cloud.ibm.com)` (Dallas) or `[https://eu-de.ml.cloud.ibm.com](https://eu-de.ml.cloud.ibm.com)` (Frankfurt)
    
-   `projectId` or `spaceId` - Your IBM Cloud project or deployment space ID
    
-   `modelId` - The foundation model ID (for model-specific operations)
    
-   (optional) `documentConnectionId`, `documentBucket`, `cosUrl` - needed by services like `textExtraction` or `textClassification`
    
-   (optional) `wxUrl` - For hosted IBM tools
    

## Authentication

The endpoint authenticates in one of three ways. All the services of an endpoint share its authenticator, and so its access token.

-   `apiKey`: an IBM Cloud API key, which the endpoint exchanges at IBM Cloud IAM for an access token, renewed before it expires. This is the usual way for watsonx.ai on IBM Cloud.
    
-   `oauthProfile`: the access token of an OAuth 2.0 Client Credentials profile of `camel-oauth`, sent to watsonx.ai as a `Bearer` token. The identity provider must issue tokens that watsonx.ai accepts, such as an API gateway in front of watsonx.ai or a watsonx.ai software installation that trusts the identity provider: IBM Cloud IAM itself does not offer the Client Credentials grant.
    
-   `authenticator`: any `com.ibm.watsonx.ai.core.auth.Authenticator` of the watsonx.ai SDK, given as a bean reference, such as a `CP4DAuthenticator` for watsonx.ai software on Cloud Pak for Data.
    

### OAuth profile

Set the `oauthProfile` parameter to acquire an access token via the OAuth 2.0 Client Credentials grant. This requires `camel-oauth` on the classpath. The token is asked again for every request: `camel-oauth` caches it until it expires and then obtains a new one, so a long-running route keeps working. The endpoint fails to start when the profile cannot give a token.

```properties
camel.oauth.myidp.client-id=my-client
camel.oauth.myidp.client-secret=my-secret
camel.oauth.myidp.token-endpoint=https://idp.example.com/oauth2/token
```

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:generate")
    .to("ibm-watsonx-ai:myLabel?oauthProfile=myidp&baseUrl={{ibm.watsonx.base-url}}&projectId=my-project&modelId=ibm/granite-4-h-small");
```

```xml
<route>
  <from uri="direct:generate"/>
  <to uri="ibm-watsonx-ai:myLabel?oauthProfile=myidp&amp;baseUrl={{ibm.watsonx.base-url}}&amp;projectId=my-project&amp;modelId=ibm/granite-4-h-small"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:generate
      steps:
        - to:
            uri: ibm-watsonx-ai:myLabel
            parameters:
              oauthProfile: myidp
              baseUrl: "{{ibm.watsonx.base-url}}"
              projectId: my-project
              modelId: ibm/granite-4-h-small
```

### Custom authenticator

The `authenticator` option takes an authenticator of the watsonx.ai SDK, for example to call watsonx.ai software on Cloud Pak for Data:

```java
import com.ibm.watsonx.ai.core.auth.cp4d.AuthMode;
import com.ibm.watsonx.ai.core.auth.cp4d.CP4DAuthenticator;

@BindToRegistry("cp4d")
public CP4DAuthenticator cp4d() {
    return CP4DAuthenticator.builder()
        .baseUrl("https://cpd.example.com")
        .username("admin")
        .apiKey("my-api-key")
        .authMode(AuthMode.ZEN_API_KEY)
        .build();
}

from("direct:chat")
    .to("ibm-watsonx-ai:chat?authenticator=#cp4d&baseUrl=https://cpd.example.com&projectId=my-project"
        + "&modelId=ibm/granite-4-h-small&operation=chat");
```

## Security Considerations

### Sensitive Data Logging

> **Warning**
> When the `logRequests` option is enabled, HTTP requests to the watsonx.ai API may be logged, which can expose sensitive data including your API key. Only enable request logging in development or debugging scenarios, and ensure logs are properly secured. Never enable request logging in production environments where logs might be accessible to unauthorized parties.

## Usage

### Supported Operations

The IBM watsonx.ai component provides the following operations:

#### Text Generation (Deprecated, use chat instead)

-   `textGeneration` - Generate text from a prompt
    
-   `textGenerationStreaming` - Generate text with streaming responses
    

#### Chat

-   `chat` - Chat with conversation history supporting system, user, and assistant messages
    
-   `chatStreaming` - Chat with streaming responses via callback consumer (the `CamelIBMWatsonxAiStreamConsumer` header) or the `streamEndpoint` option
    

The messages come from the `CamelIBMWatsonxAiMessages` header when it is set. Otherwise the message body gives them: a `List` is the conversation, in which each element is a `ChatMessage` or a `String` (a user message), and any other element fails; a single `ChatMessage` is a conversation of one message; any other body is the user message, read as text (so a `String`, a `byte[]` or an `InputStream` works), after the system message of the `CamelIBMWatsonxAiSystemMessage` header if that is set. The `CamelIBMWatsonxAiUserMessage` header takes the place of the body. `deploymentChat` reads its messages the same way.

#### Embeddings

-   `embedding` - Generate embeddings for text inputs (single or batch)
    

The texts come from the `CamelIBMWatsonxAiInputs` header, or from the message body: a `List` of `String`, or one text, read as text (so a `String`, a `byte[]` or an `InputStream` works).

#### Reranking

-   `rerank` - Rerank documents by relevance to a query
    

The query comes from the `CamelIBMWatsonxAiRerankQuery` header, and the documents from the `CamelIBMWatsonxAiInputs` header or the message body, as for `embedding`.

#### Tokenization

-   `tokenize` - Count and retrieve tokens for text
    

#### Content Detection

-   `detect` - Detect PII (Personal Identifiable Information) and HAP (Harmful, Abusive, Profane) content in text, or risks with Granite Guardian
    
-   `detectContext` - Grade how relevant the context (documents, as texts or URLs) is to the input of the body (`context_relevance`), or how faithful the body is to the context (`faithfulness`)
    
-   `detectGenerated` - Grade how relevant the generated text of the body is to its prompt (`answer_relevance`)
    

The `detectors` option names the detectors, such as `granite_guardian` for `detect`. In IBM Cloud, the detectors of `detectContext` and `detectGenerated` run in a watsonx.governance instance, given by the `governanceInstanceId` option: with a project or space only, watsonx.ai answers `detector_not_accessible`.

#### Document Processing

Text Extraction operations:

-   `textExtraction` - Start text extraction from documents stored in Cloud Object Storage
    
-   `textExtractionFetch` - Fetch text extraction results by job ID
    
-   `textExtractionUpload` - Upload a local file and start extraction
    
-   `textExtractionUploadAndFetch` - Upload, extract, and return text synchronously
    
-   `textExtractionAndFetch` - Extract a document already in the document bucket and return its text synchronously
    
-   `textExtractionUploadFile` - Upload file to COS without starting extraction
    
-   `textExtractionReadFile` - Read file from COS result bucket
    
-   `textExtractionDeleteFile` - Delete file from COS
    
-   `textExtractionDeleteRequest` - Delete extraction job
    

Text Classification operations:

-   `textClassification` - Start document classification for documents in Cloud Object Storage
    
-   `textClassificationFetch` - Fetch classification results by job ID
    
-   `textClassificationUpload` - Upload a local file and start classification
    
-   `textClassificationUploadAndFetch` - Upload, classify, and return result synchronously
    
-   `textClassificationAndFetch` - Classify a document already in the document bucket and return the result synchronously
    

The options of the text extraction (`extractionOutputs`, `extractionMode`, `ocrMode`, `documentLanguages`, `autoRotationCorrection`, `embeddedImages`, `outputDpi`, `outputTokens`, `kvpMode`) and classification (`classificationMode`, `ocrMode`, `documentLanguages`, `autoRotationCorrection`) are sent with every request; the `CamelIBMWatsonxAiOutputFileName` header names the output file. The operations that wait for the result (`AndFetch`) can remove the uploaded document (`removeUploadedFile`) and the output file (`removeOutputFile`) from Cloud Object Storage once the result is read (the SDK removes them asynchronously, so they can still be listed for a moment), and wait at most `processingTimeout`, which defaults to the `timeout` of the endpoint. \* `textClassificationUploadFile` - Upload file to COS without starting classification \* `textClassificationDeleteFile` - Delete file from COS \* `textClassificationDeleteRequest` - Delete classification job

> **Note**
> Document processing operations require Cloud Object Storage (COS) configuration with HMAC credentials. See [Cloud Object Storage Connection Setup](#cos-connection-setup) for details.

#### Time Series

-   `forecast` - Generate time series forecasts using foundation models
    

#### Model Discovery

-   `listModels` - List available foundation models
    
-   `listTasks` - List supported tasks
    

#### Deployment Operations

-   `deploymentGenerate` - Generate text using deployed models
    
-   `deploymentChat` - Chat using deployed models
    
-   `deploymentForecast` - Forecast using deployed time series models
    

#### Utility Tools (Experimental)

-   `runTool` - Run utility tools (GoogleSearch, Weather, WebCrawler, Wikipedia, etc.)
    
-   `listTools` - List available utility tools
    
-   `processToolCalls` - Execute tool calls from an assistant message and update the conversation
    

If you don’t specify an operation explicitly, you must set it via the `operation` parameter.

### Message body read as text

Many operations read the message body as text: the prompt of `textGeneration`, `textGenerationStreaming`, `tokenize`, `detect` and `deploymentGenerate`, the user message of the chat operations, the texts of `embedding` and `rerank`, and the file path, job id or file name of the extraction and classification operations that do not upload.

Such a body can be a `String`, a `byte[]`, a stream, a file, anything else Camel converts to its text, such as a `char[]` or a `ByteBuffer`, or a value whose text is its `toString()`: a `UUID`, a `URI`, a `URL`, a `java.time` value or a `Date`.

Any other body, such as a `Map` or a POJO, fails with an `IllegalArgumentException`, since Camel reads it only as its `toString()`, which is a dump of its fields rather than a prompt. The rule is the text itself: a body is rejected when the text Camel gives for it is no more than its `toString()`. Marshal such a body first, for example with `marshal().json()`, set the body to the text, or, when the `toString()` of the object is the text to send, say so with `convertBodyTo(String.class)` before the endpoint.

### Common Use Cases

  
| Use Case | Recommended Operation | Models |
| --- | --- | --- |
| Conversational AI, chatbots, Text summarization, Q&A, translation | `chat`, `chatStreaming` | ibm/granite-4-h-small, meta-llama/llama-3-3-70b-instruct |
| Semantic search, similarity matching | `embedding` | ibm/granite-embedding-278m-multilingual |
| RAG document retrieval ranking | `rerank` | intfloat/multilingual-e5-large |
| Token counting, context management | `tokenize` | Any text generation model |
| Content moderation, compliance | `detect` | N/A (uses built-in detectors) |
| Document text extraction | `textExtraction`, `textExtractionFetch` | N/A (uses document processing pipeline) |
| Document classification | `textClassification`, `textClassificationFetch` | N/A (uses document processing pipeline) |
| Time series forecasting | `forecast`, `deploymentForecast` | ibm/granite-ttm-512-96-r2, ibm/granite-ttm-1024-96-r2, ibm/granite-ttm-1536-96-r2 (check the availability in your region with `listModels`) |
| Model catalog exploration | `listModels`, `listTasks` | N/A |
| Deployed model inference | `deploymentGenerate`, `deploymentChat` | Deployed models |
| Web search, weather, web crawling | `runTool`, `listTools` | N/A (uses utility tools) |
| Chat with tool calling (agentic) | `chat`, `processToolCalls` | ibm/granite-4-h-small, meta-llama/llama-3-3-70b-instruct, mistralai/mistral-small-3-1-24b-instruct-2503 |

## Sub-Pages

For more details, see:

-   [Examples](others/ibm-watsonx-ai-examples.md) - Comprehensive examples for chat, embeddings, reranking, content detection, document processing, forecasting, and model operations
    

## Spring Boot and Camel Main Configuration

When using Spring Boot or Camel Main, you can configure the component in `application.properties`:

> **Note**
> This configuration approach works with both Spring Boot (`camel-ibm-watsonx-ai-starter`) and Camel Main runtimes.

```properties
# watsonx.ai configuration
camel.component.ibm-watsonx-ai.configuration.api-key=${IBM_WATSONX_API_KEY}
camel.component.ibm-watsonx-ai.configuration.base-url=${IBM_WATSONX_URL}
camel.component.ibm-watsonx-ai.configuration.project-id=${IBM_WATSONX_PROJECT_ID}
camel.component.ibm-watsonx-ai.configuration.model-id=ibm/granite-4-h-small
camel.component.ibm-watsonx-ai.configuration.temperature=0.7
camel.component.ibm-watsonx-ai.configuration.max-new-tokens=200
```

Then use the component in routes without repeating configuration:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:generate")
    .setBody(constant("Explain microservices architecture"))
    .to("ibm-watsonx-ai:gen?operation=textGeneration")
    .log("Generated: ${body}");
```

```xml
<route>
  <from uri="direct:generate"/>
  <setBody>
    <constant>Explain microservices architecture</constant>
  </setBody>
  <to uri="ibm-watsonx-ai:gen?operation=textGeneration"/>
  <log message="Generated: ${body}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:generate
      steps:
        - setBody:
            constant: "Explain microservices architecture"
        - to:
            uri: ibm-watsonx-ai:gen
            parameters:
              operation: textGeneration
        - log:
            message: "Generated: ${body}"
```

## watsonx.ai Authentication

IBM watsonx.ai uses IBM Cloud IAM (Identity and Access Management) for authentication. You need to provide your IBM Cloud API key.

You can create API keys in the IBM Cloud console:

1.  Go to [https://cloud.ibm.com/iam/apikeys](https://cloud.ibm.com/iam/apikeys)
    
2.  Click "Create an IBM Cloud API key"
    
3.  Copy the API key and use it in your Camel routes
    

For more information about authentication, see the [IBM Cloud IAM documentation](https://cloud.ibm.com/docs/watson?topic=watson-iam).

## Cloud Object Storage Connection Setup

Document processing operations (text extraction and classification) require a properly configured IBM Cloud Object Storage (COS) connection in your watsonx.ai project.

> **Important**
> The COS connection must include HMAC credentials (access\_key\_id and secret\_access\_key), not just IAM Service Credentials. Without HMAC credentials, you will encounter errors like "EmptyStaticCreds: static credentials are empty".

### Creating COS Credentials with HMAC

1.  Go to your IBM Cloud console
    
2.  Navigate to your Cloud Object Storage instance
    
3.  Go to **Service credentials** tab
    
4.  Click **New credential**
    
5.  **Important**: Expand "Advanced options" and enable **Include HMAC Credential**
    
6.  Create the credential
    
7.  The credential will include both IAM and HMAC keys:
    
    ```json
    {
      "apikey": "...",
      "cos_hmac_keys": {
        "access_key_id": "...",
        "secret_access_key": "..."
      },
      ...
    }
    ```
    

### Creating the COS Connection in watsonx.ai

1.  In your watsonx.ai project, go to **Manage** → **Connections**
    
2.  Click **New connection**
    
3.  Select **IBM Cloud Object Storage**
    
4.  Enter the HMAC credentials (access\_key\_id and secret\_access\_key)
    
5.  Save the connection and note the **Connection ID**
    

The Connection ID is what you use for the `documentConnectionId` and `resultConnectionId` parameters.

### Additional Resources

-   For more information about how to create the **IBM Cloud Object Storage connection**, see the [IBM watsonx.ai COS connection documentation](https://dataplatform.cloud.ibm.com/docs/content/wsj/manage-data/conn-cos.html?context=wx&locale=en).
    
-   To find the **bucket name** and COS endpoint for your region, see the [IBM Cloud Object Storage buckets documentation](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-endpoints).
    

## Dependencies

Maven users will need to add the following dependency to their `pom.xml`.

**pom.xml**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ibm-watsonx-ai</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

where `x.x.x` is the version number of Camel.

The component brings the JSON binding of the watsonx.ai SDK for Jackson 3 (`com.ibm.watsonx:watsonx-ai-jackson3`). The SDK accepts exactly one binding, so do not add `com.ibm.watsonx:watsonx-ai-jackson2` as well.