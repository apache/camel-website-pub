# KServe

**Since Camel 4.10**

**Only producer is supported**

The KServe component provides the ability to access various AI model servers using the [KServe Open Inference Protocol V2](https://kserve.github.io/website/latest/modelserving/data_plane/v2_protocol/). This allows Camel to remotely perform inference with AI models on various model servers that support the KServe V2 protocol.

> **Note**
> Currently, this component only supports [GRPC API](https://kserve.github.io/website/latest/reference/swagger-ui/#grpc).

To use the KServe component, Maven users will need to add the following dependency to their `pom.xml`:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-kserve</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

kserve:api\[?options\]

Where `api` represents one of the [KServe Open Inference Protocol GRPC API](https://kserve.github.io/website/latest/reference/swagger-ui/#grpc).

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

The KServe component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The shared configuration of the endpoints: the target, credentials, model name and model version. Each endpoint gets a copy of it. |  | KServeConfiguration |
| **modelName** (common) | The name of the model that the infer, model/ready and model/metadata apis call. The CamelKServeModelName header overrides it, and a model name set in the protobuf request of the body overrides both. The server apis do not use it. |  | String |
| **modelVersion** (common) | The version of the model that the infer, model/ready and model/metadata apis call. When no version is given, the server chooses one by its own version policy. The CamelKServeModelVersion header overrides it, and a model version set in the protobuf request of the body overrides both. |  | String |
| **target** (common) | The gRPC target of the model server that the channel connects to: host:port, which gRPC resolves with DNS, or a gRPC name resolver URI such as dns:///host:port. | localhost:8001 | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **rpcDeadline** (advanced) | The deadline in milliseconds for each gRPC call. Zero leaves the deadline unset. | 0 | long |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **credentials** (security) | The gRPC ChannelCredentials of the channel to the model server, such as a TlsChannelCredentials for TLS or a CompositeChannelCredentials that adds CallCredentials with a token. When not set, the channel uses InsecureChannelCredentials: plaintext, without TLS. |  | ChannelCredentials |

## Endpoint Options

The KServe endpoint is configured using URI syntax:

kserve:api

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **api** (producer) | 
**Required** The Open Inference Protocol v2 gRPC API of the GRPCInferenceService to call: infer (ModelInfer, run inference with a model), model/ready (ModelReady, whether a model is ready for inference), model/metadata (ModelMetadata, the versions, platform, inputs and outputs of a model), server/ready (ServerReady), server/live (ServerLive) or server/metadata (ServerMetadata, the name, version and extensions of the server).

Enum values:

-   infer
    
-   model/ready
    
-   model/metadata
    
-   server/ready
    
-   server/live
    
-   server/metadata
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **modelName** (common) | The name of the model that the infer, model/ready and model/metadata apis call. The CamelKServeModelName header overrides it, and a model name set in the protobuf request of the body overrides both. The server apis do not use it. |  | String |
| **modelVersion** (common) | The version of the model that the infer, model/ready and model/metadata apis call. When no version is given, the server chooses one by its own version policy. The CamelKServeModelVersion header overrides it, and a model version set in the protobuf request of the body overrides both. |  | String |
| **target** (common) | The gRPC target of the model server that the channel connects to: host:port, which gRPC resolves with DNS, or a gRPC name resolver URI such as dns:///host:port. | localhost:8001 | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **rpcDeadline** (advanced) | The deadline in milliseconds for each gRPC call. Zero leaves the deadline unset. | 0 | long |
| **credentials** (security) | The gRPC ChannelCredentials of the channel to the model server, such as a TlsChannelCredentials for TLS or a CompositeChannelCredentials that adds CallCredentials with a token. When not set, the channel uses InsecureChannelCredentials: plaintext, without TLS. |  | ChannelCredentials |

## Message Headers

The KServe component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKServeModelName** (producer) Constant: [`MODEL_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kserve/latest/org/apache/camel/component/kserve/KServeConstants.html#MODEL_NAME) | The name of the model that the infer, model/ready and model/metadata apis call. It overrides the modelName option; a model name set in the protobuf request of the body overrides it. |  | String |
| **CamelKServeModelVersion** (producer) Constant: [`MODEL_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-kserve/latest/org/apache/camel/component/kserve/KServeConstants.html#MODEL_VERSION) | The version of the model that the infer, model/ready and model/metadata apis call. It overrides the modelVersion option; a model version set in the protobuf request of the body overrides it. |  | String |

## Message Body

The message body at each side of the KServe component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` | 
infer takes the protobuf ModelInferRequest with the input tensors, or its Builder. Another body that is not empty, such as text, JSON, bytes or a Map, is not parsed and fails the exchange with an InvalidPayloadException that names the request of the api: build the protobuf request before the endpoint. No body, a blank String or an empty byte array builds the request from the options and headers only, which is all model/ready and model/metadata need; they read a ModelReadyRequest or ModelMetadataRequest when the body is one. The server apis do not use the body. The model comes from the CamelKServeModelName header, or else the modelName option.

-   With `api=model/ready`: `null` or `pojo`
    
-   With `api=model/metadata`: `null` or `pojo`
    
-   With `api=server/ready`: `any`
    
-   With `api=server/live`: `any`
    
-   With `api=server/metadata`: `any`
    





 |
| **Producer output** | `pojo` | 

The protobuf response of the api, such as a ModelInferResponse whose outputs are often in its raw output contents as bytes, or a ModelReadyResponse with the ready flag.

-   With `api=infer`: `pojo` (`inference.GrpcPredictV2$ModelInferResponse`)
    
-   With `api=model/ready`: `pojo` (`inference.GrpcPredictV2$ModelReadyResponse`)
    
-   With `api=model/metadata`: `pojo` (`inference.GrpcPredictV2$ModelMetadataResponse`)
    
-   With `api=server/ready`: `pojo` (`inference.GrpcPredictV2$ServerReadyResponse`)
    
-   With `api=server/live`: `pojo` (`inference.GrpcPredictV2$ServerLiveResponse`)
    
-   With `api=server/metadata`: `pojo` (`inference.GrpcPredictV2$ServerMetadataResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

Set `rpcDeadline` in milliseconds to limit how long each gRPC call may run. For example, `rpcDeadline=5000` sets a five-second deadline starting with each call. The default, `0`, leaves the deadline unset. If a call exceeds its deadline, the exchange fails with the gRPC status `DEADLINE_EXCEEDED`.

The component supports the following APIs.

kserve:<api>\[?options\]

    
| API | Description | Options | Input (Message Body) | Result (Message Body) |
| --- | --- | --- | --- | --- |
| `infer` | Performs inference using the specified model. | `modelName`  
`modelVersion` | `ModelInferRequest` \[[1](#_footnotedef_1 "View footnote.")\] | `ModelInferResponse` \[[2](#_footnotedef_2 "View footnote.")\] |
| `model/ready` | Indicates if a specific model is ready for inferencing. | `modelName`  
`modelVersion` | `ModelReadyRequest` \[[3](#_footnotedef_3 "View footnote.")\]  
(optional) | `ModelReadyResponse` \[[4](#_footnotedef_4 "View footnote.")\] |
| `model/metadata` | Provides information about a model. | `modelName`  
`modelVersion` | `ModelMetadataRequest` \[[5](#_footnotedef_5 "View footnote.")\]  
(optional) | `ModelMetadataResponse` \[[6](#_footnotedef_6 "View footnote.")\] |
| `server/ready` | Indicates if the server is ready for inferencing. |  |  | `ServerReadyResponse` \[[7](#_footnotedef_7 "View footnote.")\] |
| `server/live` | Indicates if the inference server is able to receive and respond to metadata and inference requests. |  |  | `ServerLiveResponse` \[[8](#_footnotedef_8 "View footnote.")\] |
| `server/metadata` | Provides information about the server. |  |  | `ServerMetadataResponse` \[[9](#_footnotedef_9 "View footnote.")\] |

The input body of `infer`, `model/ready` and `model/metadata` is the protobuf request of the API or its `Builder`. The component does not parse any other body that is not empty, such as text, JSON, bytes or a `Map`: the exchange fails with an `InvalidPayloadException` that names the request type of the API, so build the protobuf request before the endpoint. Without a body, or with an empty one (a blank `String` or an empty `byte[]`), the request is built from the options and headers only, which is all that `model/ready` and `model/metadata` need. The `server/ready`, `server/live` and `server/metadata` APIs do not use the body.

## Examples

### Infer (ModelInfer) API

Perform inference

```java
from("direct:infer")
    .setBody(constant(createRequest()))
    .to("kserve:infer?modelName=simple&modelVersion=1")
    .process(this::postprocess)
    .log("Result: ${body}");

// Helper methods

ModelInferRequest createRequest() {
    // How to create a request differs depending on the input types of the model.
    var ints0 = IntStream.range(1, 17).boxed().collect(Collectors.toList());
    var content0 = InferTensorContents.newBuilder().addAllIntContents(ints0);
    var input0 = ModelInferRequest.InferInputTensor.newBuilder()
            .setName("INPUT0").setDatatype("INT32").addShape(1).addShape(16)
            .setContents(content0);
    var ints1 = IntStream.range(0, 16).boxed().collect(Collectors.toList());
    var content1 = InferTensorContents.newBuilder().addAllIntContents(ints1);
    var input1 = ModelInferRequest.InferInputTensor.newBuilder()
            .setName("INPUT1").setDatatype("INT32").addShape(1).addShape(16)
            .setContents(content1);
    return ModelInferRequest.newBuilder()
            .addInputs(0, input0).addInputs(1, input1)
            .build();
}

void postprocess(Exchange exchange) {
    // How to post-process the response differs depending on the output types
    // of the model.
    var response = exchange.getMessage().getBody(ModelInferResponse.class);
    var content = response.getRawOutputContents(0);
    var buffer = content.asReadOnlyByteBuffer().order(ByteOrder.LITTLE_ENDIAN).asIntBuffer();
    var ints = new ArrayList<Integer>(buffer.remaining());
    while (buffer.hasRemaining()) {
        ints.add(buffer.get());
    }
    exchange.getMessage().setBody(ints);
}
```

Specify the model name and version with headers

```java
from("direct:infer-with-headers")
    .setBody(constant(createRequest()))
    .setHeader("CamelKServeModelName", constant("simple"))
    .setHeader("CamelKServeModelVersion", constant("1"))
    .to("kserve:infer")
    .process(this::postprocess)
    .log("Result: ${body}");

// ... Same as the previous example
```

### ModelReady API

Check if a model is ready

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:model-ready")
    .to("kserve:model/ready?modelName=simple&modelVersion=1")
    .log("Status: ${body.ready}");
```

```xml
<route>
  <from uri="direct:model-ready"/>
  <to uri="kserve:model/ready?modelName=simple&amp;modelVersion=1"/>
  <log message="Status: ${body.ready}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:model-ready
      steps:
        - to:
            uri: kserve:model/ready
            parameters:
              modelName: simple
              modelVersion: 1
        - log:
            message: "Status: ${body.ready}"
```

Specify the model name and version with headers

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:model-ready-with-headers")
    .setHeader("CamelKServeModelName", constant("simple"))
    .setHeader("CamelKServeModelVersion", constant("1"))
    .to("kserve:model/ready")
    .log("Status: ${body.ready}");
```

```xml
<route>
  <from uri="direct:model-ready-with-headers"/>
  <setHeader name="CamelKServeModelName">
    <constant>simple</constant>
  </setHeader>
  <setHeader name="CamelKServeModelVersion">
    <constant>1</constant>
  </setHeader>
  <to uri="kserve:model/ready"/>
  <log message="Status: ${body.ready}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:model-ready-with-headers
      steps:
        - setHeader:
            name: CamelKServeModelName
            expression:
              constant:
                expression: simple
        - setHeader:
            name: CamelKServeModelVersion
            expression:
              constant:
                expression: "1"
        - to:
            uri: kserve:model/ready
        - log:
            message: "Status: ${body.ready}"
```

### ModelMetadata API

Fetch model metadata

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:model-metadata")
    .to("kserve:model/metadata?modelName=simple&modelVersion=1")
    .log("Metadata: ${body}");
```

```xml
<route>
  <from uri="direct:model-metadata"/>
  <to uri="kserve:model/metadata?modelName=simple&amp;modelVersion=1"/>
  <log message="Metadata: ${body}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:model-metadata
      steps:
        - to:
            uri: kserve:model/metadata
            parameters:
              modelName: simple
              modelVersion: 1
        - log:
            message: "Metadata: ${body}"
```

Specify the model name and version with headers

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:model-metadata-with-headers")
    .setHeader("CamelKServeModelName", constant("simple"))
    .setHeader("CamelKServeModelVersion", constant("1"))
    .to("kserve:model/metadata")
    .log("Metadata: ${body}");
```

```xml
<route>
  <from uri="direct:model-metadata-with-headers"/>
  <setHeader name="CamelKServeModelName">
    <constant>simple</constant>
  </setHeader>
  <setHeader name="CamelKServeModelVersion">
    <constant>1</constant>
  </setHeader>
  <to uri="kserve:model/metadata"/>
  <log message="Metadata: ${body}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:model-metadata-with-headers
      steps:
        - setHeader:
            name: CamelKServeModelName
            expression:
              constant:
                expression: simple
        - setHeader:
            name: CamelKServeModelVersion
            expression:
              constant:
                expression: "1"
        - to:
            uri: kserve:model/metadata
        - log:
            message: "Metadata: ${body}"
```

### ServerReady API

Check if the server is ready

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:server-ready")
    .to("kserve:server/ready")
    .log("Status: ${body.ready}");
```

```xml
<route>
  <from uri="direct:server-ready"/>
  <to uri="kserve:server/ready"/>
  <log message="Status: ${body.ready}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:server-ready
      steps:
        - to:
            uri: kserve:server/ready
        - log:
            message: "Status: ${body.ready}"
```

### ServerLive API

Check if the server is live

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:server-live")
    .to("kserve:server/live")
    .log("Status: ${body.live}");
```

```xml
<route>
  <from uri="direct:server-live"/>
  <to uri="kserve:server/live"/>
  <log message="Status: ${body.live}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:server-live
      steps:
        - to:
            uri: kserve:server/live
        - log:
            message: "Status: ${body.live}"
```

### ServerMetadata API

Fetch server metadata

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:server-metadata")
    .to("kserve:server/metadata")
    .log("Metadata: ${body}");
```

```xml
<route>
  <from uri="direct:server-metadata"/>
  <to uri="kserve:server/metadata"/>
  <log message="Metadata: ${body}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:server-metadata
      steps:
        - to:
            uri: kserve:server/metadata
        - log:
            message: "Metadata: ${body}"
```

* * *

[1](#_footnoteref_1). `inference.GrpcPredictV2.ModelInferRequest`

[2](#_footnoteref_2). `inference.GrpcPredictV2.ModelInferResponse`

[3](#_footnoteref_3). `inference.GrpcPredictV2.ModelReadyRequest`

[4](#_footnoteref_4). `inference.GrpcPredictV2.ModelReadyResponse`

[5](#_footnoteref_5). `inference.GrpcPredictV2.ModelMetadataRequest`

[6](#_footnoteref_6). `inference.GrpcPredictV2.ModelMetadataResponse`

[7](#_footnoteref_7). `inference.GrpcPredictV2.ServerReadyResponse`

[8](#_footnoteref_8). `inference.GrpcPredictV2.ServerLiveResponse`

[9](#_footnoteref_9). `inference.GrpcPredictV2.ServerMetadataResponse`