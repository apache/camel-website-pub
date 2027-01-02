# KServe

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Ask a model that runs on [KServe](https://kserve.github.io/website/), or on another server with the same protocol, such as NVIDIA Triton or MLServer. The protocol is the Open Inference Protocol (V2), and Camel uses it with gRPC.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.10
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/kserve.md)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-kserve</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-kserve-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-kserve` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

A model knows the prices of flats. The route sends the size and the number of rooms:

**Java**

```java
import inference.GrpcPredictV2.InferTensorContents;
import inference.GrpcPredictV2.ModelInferRequest;
import java.util.List;

from("timer:once?repeatCount=1")
    .setBody(constant(request(120, 3)))
    .to("kserve:infer?modelName=price")
    .log("Price: ${body.getOutputs(0).contents.fp32ContentsList}");

ModelInferRequest request(float size, float rooms) {
    return ModelInferRequest.newBuilder()
        .addInputs(ModelInferRequest.InferInputTensor.newBuilder()
            .setName("x").setDatatype("FP32").addShape(1).addShape(2)
            .setContents(InferTensorContents.newBuilder()
                .addAllFp32Contents(List.of(size, rooms))))
        .build();
}
```

**XML**

```xml
<route>
  <from uri="timer:once?repeatCount=1"/>
  <setBody>
    <groovy>
      import inference.GrpcPredictV2.*
      def numbers = InferTensorContents.newBuilder()
          .addAllFp32Contents([120.0f, 3.0f])
      def x = ModelInferRequest.InferInputTensor.newBuilder()
          .setName('x').setDatatype('FP32').addShape(1).addShape(2)
          .setContents(numbers)
      ModelInferRequest.newBuilder().addInputs(x).build()
    </groovy>
  </setBody>
  <to uri="kserve:infer?modelName=price"/>
  <log message="Price: ${body.getOutputs(0).contents.fp32ContentsList}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:once
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              groovy:
                expression: |-
                  import inference.GrpcPredictV2.*
                  def numbers = InferTensorContents.newBuilder()
                      .addAllFp32Contents([120.0f, 3.0f])
                  def x = ModelInferRequest.InferInputTensor.newBuilder()
                      .setName('x').setDatatype('FP32').addShape(1).addShape(2)
                      .setContents(numbers)
                  ModelInferRequest.newBuilder().addInputs(x).build()
        - to:
            uri: kserve:infer
            parameters:
              modelName: price
        - log:
            message: "Price: ${body.getOutputs(0).contents.fp32ContentsList}"
```

-   The body must be a `ModelInferRequest`. Camel does not make one from JSON or from a list, so build it in the route
    
-   The name, the kind of numbers (`FP32`) and the shape are those of the model. Here it is one row with two numbers. [The metadata](#_modelmetadata_api) tells them, when the server knows them
    
-   Some servers, such as Triton, give the numbers back as bytes, in `rawOutputContents`. Then `contents` is empty. See [Infer](#_infer_modelinfer_api) for how to read them
    
-   XML and YAML use [Groovy](languages/groovy-language.md) to build it, so add the dependency `camel-groovy`
    
-   With the Camel CLI, the Java example needs `--dep=camel:kserve`, because it uses classes of this component
    

## Connect

```properties
camel.component.kserve.target = models.example.com:8001
camel.component.kserve.rpc-deadline = 5000
```

-   `target` is the gRPC port of the server. The default is `localhost:8001`
    
-   `rpcDeadline` is the longest time for a call, in milliseconds. Without it, Camel waits without an end
    
-   Camel uses no encryption by default. For TLS, bind a `ChannelCredentials` in the registry and set `credentials`
    
-   The headers `CamelKServeModelName` and `CamelKServeModelVersion` choose the model for one message
    

## The exact rules

The rest of the page is for looking up.

## Operations

Set `rpcDeadline` in milliseconds to limit how long each gRPC call may run. For example, `rpcDeadline=5000` sets a five-second deadline starting with each call. The default, `0`, leaves the deadline unset. If a call exceeds its deadline, the exchange fails with the gRPC status `DEADLINE_EXCEEDED`.

The component supports the following APIs.

```
kserve:<api>[?options]
```

    
| API | Description | Options | Input (Message Body) | Result (Message Body) |
| --- | --- | --- | --- | --- |
| `infer` | Performs inference using the specified model. | `modelName` `modelVersion` | `ModelInferRequest` \[[1](#_footnotedef_1 "View footnote.")\] | `ModelInferResponse` \[[2](#_footnotedef_2 "View footnote.")\] |
| `model/ready` | Indicates if a specific model is ready for inferencing. | `modelName` `modelVersion` | `ModelReadyRequest` \[[3](#_footnotedef_3 "View footnote.")\] (optional) | `ModelReadyResponse` \[[4](#_footnotedef_4 "View footnote.")\] |
| `model/metadata` | Provides information about a model. | `modelName` `modelVersion` | `ModelMetadataRequest` \[[5](#_footnotedef_5 "View footnote.")\] (optional) | `ModelMetadataResponse` \[[6](#_footnotedef_6 "View footnote.")\] |
| `server/ready` | Indicates if the server is ready for inferencing. |  |  | `ServerReadyResponse` \[[7](#_footnotedef_7 "View footnote.")\] |
| `server/live` | Indicates if the inference server is able to receive and respond to metadata and inference requests. |  |  | `ServerLiveResponse` \[[8](#_footnotedef_8 "View footnote.")\] |
| `server/metadata` | Provides information about the server. |  |  | `ServerMetadataResponse` \[[9](#_footnotedef_9 "View footnote.")\] |

The input body of `infer`, `model/ready` and `model/metadata` is the protobuf request of the API or its `Builder`. The component does not parse any other body that is not empty, such as text, JSON, bytes or a `Map`: the exchange fails with an `InvalidPayloadException` that names the request type of the API, so build the protobuf request before the endpoint. Without a body, or with an empty one (a blank `String` or an empty `byte[]`), the request is built from the options and headers only, which is all that `model/ready` and `model/metadata` need. The `server/ready`, `server/live` and `server/metadata` APIs do not use the body.

## Examples for Each Operation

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

### ModelReady API

Check if a model is ready

**Java**

```java
from("direct:model-ready")
    .to("kserve:model/ready?modelName=simple&modelVersion=1")
    .log("Status: ${body.ready}");
```

**XML**

```xml
<route>
  <from uri="direct:model-ready"/>
  <to uri="kserve:model/ready?modelName=simple&amp;modelVersion=1"/>
  <log message="Status: ${body.ready}"/>
</route>
```

**YAML**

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

**Java**

```java
from("direct:model-ready-with-headers")
    .setHeader("CamelKServeModelName", constant("simple"))
    .setHeader("CamelKServeModelVersion", constant("1"))
    .to("kserve:model/ready")
    .log("Status: ${body.ready}");
```

**XML**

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

**YAML**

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

**Java**

```java
from("direct:model-metadata")
    .to("kserve:model/metadata?modelName=simple&modelVersion=1")
    .log("Metadata: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:model-metadata"/>
  <to uri="kserve:model/metadata?modelName=simple&amp;modelVersion=1"/>
  <log message="Metadata: ${body}"/>
</route>
```

**YAML**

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

### ServerReady API

Check if the server is ready

**Java**

```java
from("direct:server-ready")
    .to("kserve:server/ready")
    .log("Status: ${body.ready}");
```

**XML**

```xml
<route>
  <from uri="direct:server-ready"/>
  <to uri="kserve:server/ready"/>
  <log message="Status: ${body.ready}"/>
</route>
```

**YAML**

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

**Java**

```java
from("direct:server-live")
    .to("kserve:server/live")
    .log("Status: ${body.live}");
```

**XML**

```xml
<route>
  <from uri="direct:server-live"/>
  <to uri="kserve:server/live"/>
  <log message="Status: ${body.live}"/>
</route>
```

**YAML**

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

**Java**

```java
from("direct:server-metadata")
    .to("kserve:server/metadata")
    .log("Metadata: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:server-metadata"/>
  <to uri="kserve:server/metadata"/>
  <log message="Metadata: ${body}"/>
</route>
```

**YAML**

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

## URI format

```
kserve:api[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

Where `api` represents one of the [KServe Open Inference Protocol GRPC API](https://kserve.github.io/website/latest/reference/swagger-ui/#grpc).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The KServe endpoint is configured using URI syntax:

```
kserve:api
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kserve.`

All 10 component options

   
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