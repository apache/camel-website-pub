# Google Cloud Vision

**Since Camel 4.19**

**Only producer is supported**

The Google Cloud Vision component provides access to [Google Cloud Vision API](https://cloud.google.com/vision) via the [Google Cloud Vision Client for Java](https://github.com/googleapis/java-cloud-vision).

Maven users will need to add the following dependency to their pom.xml for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-vision</artifactId>
    <!-- use the same version as your Camel core version -->
    <version>x.x.x</version>
</dependency>
```

## Authentication Configuration

Google Cloud Vision component authentication is targeted for use with the GCP Service Accounts. For more information, please refer to [Google Cloud Authentication](https://github.com/googleapis/google-cloud-java#authentication).

When you have the **service account key**, you can provide authentication credentials to your application code. Google security credentials can be set through the component endpoint:

_Java-only: constructing the endpoint URI programmatically_

```java
String endpoint = "google-vision://labelDetection?serviceAccountKey=/home/user/Downloads/my-key.json";
```

Or by setting the environment variable `GOOGLE_APPLICATION_CREDENTIALS` :

export GOOGLE\_APPLICATION\_CREDENTIALS="/home/user/Downloads/my-key.json"

## URI Format

google-vision://operation\[?options\]

You can append query options to the URI in the following format, `?options=value&option2=value&…​`

For example, in order to perform label detection on an image, use the following snippet:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-vision://labelDetection?serviceAccountKey=/home/user/Downloads/my-key.json");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-vision://labelDetection?serviceAccountKey=/home/user/Downloads/my-key.json"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-vision://labelDetection
            parameters:
              serviceAccountKey: /home/user/Downloads/my-key.json
```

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

The Google Cloud Vision component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Google Cloud Vision endpoint is configured using URI syntax:

google-vision:operation

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (common) | 
**Required** The detection to run on the image, which selects the Feature.Type of the request: labelDetection, textDetection, documentTextDetection, faceDetection, landmarkDetection, logoDetection, safeSearchDetection, imagePropertiesDetection, webDetection, objectLocalization or cropHintsDetection. The name is case-sensitive, and an unknown name fails the start of the route. The CamelGoogleCloudVisionOperation header overrides it, and with pojoRequest=true it is ignored (and not checked).

Enum values:

-   labelDetection
    
-   textDetection
    
-   faceDetection
    
-   landmarkDetection
    
-   logoDetection
    
-   safeSearchDetection
    
-   imagePropertiesDetection
    
-   webDetection
    
-   objectLocalization
    
-   cropHintsDetection
    
-   documentTextDetection
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serviceAccountKey** (common) | The service account key file (JSON) used to create the ImageAnnotatorClient. It is loaded as a resource with the classpath:, file:, http: or https: prefix. A value without a prefix is looked up on the classpath first, then in the file system. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used when the client option is set. |  | String |
| **maxResults** (producer) | The maximum number of results of the Feature, such as the number of labels of labelDetection. When not set (or 0), the service uses its own default. It does not apply to textDetection, documentTextDetection and cropHintsDetection, and is not used with pojoRequest=true. |  | Integer |
| **pojoRequest** (producer) | Whether the message body is an AnnotateImageRequest of the Google Cloud SDK, which is sent as it is. The request then carries the image and its features, so the operation and maxResults options and the operation header are not used, and the body of the reply is the whole AnnotateImageResponse. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | **Autowired** The ImageAnnotatorClient to use for the calls. When not set, a single ImageAnnotatorClient in the registry is used, otherwise the endpoint creates one with the serviceAccountKey or the Application Default Credentials and closes it when it stops. A client that is set or autowired is not closed by the endpoint. |  | ImageAnnotatorClient |

## Message Headers

The Google Cloud Vision component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleCloudVisionOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-google-vision/latest/org/apache/camel/component/google/vision/GoogleCloudVisionConstants.html#OPERATION) | 
The operation to perform, which overrides the operation of the endpoint URI. Not used with pojoRequest=true.

Enum values:

-   labelDetection
    
-   textDetection
    
-   faceDetection
    
-   landmarkDetection
    
-   logoDetection
    
-   safeSearchDetection
    
-   imagePropertiesDetection
    
-   webDetection
    
-   objectLocalization
    
-   cropHintsDetection
    
-   documentTextDetection
    





 |  | GoogleCloudVisionOperations |
| **CamelGoogleCloudVisionResponseObject** (producer) Constant: [`RESPONSE_OBJECT`](https://javadoc.io/doc/org.apache.camel/camel-google-vision/latest/org/apache/camel/component/google/vision/GoogleCloudVisionConstants.html#RESPONSE_OBJECT) | The AnnotateImageResponse returned by the service, with all the annotations of the request. The message body holds only the annotations of the operation, unless pojoRequest=true. |  | AnnotateImageResponse |

## Message Body

The message body at each side of the Google Cloud Vision component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `bytes`, `stream` or `file` | 
The image to annotate, sent inline. A stream or a file is read into bytes and a String is sent as its bytes, a Map, a POJO or no body fails. With pojoRequest=true an AnnotateImageRequest of the Google Cloud SDK: another body fails.

-   With `pojoRequest=true`: `pojo` (`com.google.cloud.vision.v1.AnnotateImageRequest`)
    





 |
| **Producer output** | `list` or `pojo` | 

The annotations of the operation: a List of them for the detections that find several things, such as labelDetection, and one annotation of the Google Cloud SDK for the others, such as the SafeSearchAnnotation of safeSearchDetection. The whole AnnotateImageResponse is in the CamelGoogleCloudVisionResponseObject header, and is the body with pojoRequest=true.

-   With `operation=labelDetection`: `list` (`java.util.List<com.google.cloud.vision.v1.EntityAnnotation>`)
    
-   With `operation=textDetection`: `list` (`java.util.List<com.google.cloud.vision.v1.EntityAnnotation>`)
    
-   With `operation=faceDetection`: `list` (`java.util.List<com.google.cloud.vision.v1.FaceAnnotation>`)
    
-   With `operation=landmarkDetection`: `list` (`java.util.List<com.google.cloud.vision.v1.EntityAnnotation>`)
    
-   With `operation=logoDetection`: `list` (`java.util.List<com.google.cloud.vision.v1.EntityAnnotation>`)
    
-   With `operation=objectLocalization`: `list` (`java.util.List<com.google.cloud.vision.v1.LocalizedObjectAnnotation>`)
    
-   With `operation=safeSearchDetection`: `pojo` (`com.google.cloud.vision.v1.SafeSearchAnnotation`)
    
-   With `operation=imagePropertiesDetection`: `pojo` (`com.google.cloud.vision.v1.ImageProperties`)
    
-   With `operation=webDetection`: `pojo` (`com.google.cloud.vision.v1.WebDetection`)
    
-   With `operation=cropHintsDetection`: `pojo` (`com.google.cloud.vision.v1.CropHintsAnnotation`)
    
-   With `operation=documentTextDetection`: `pojo` (`com.google.cloud.vision.v1.TextAnnotation`)
    
-   With `pojoRequest=true`: `pojo` (`com.google.cloud.vision.v1.AnnotateImageResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Message body

The message body should contain the image data as a `byte[]`.

When `pojoRequest=true`, the body should be a `com.google.cloud.vision.v1.AnnotateImageRequest` instance instead.

### Google Cloud Vision Producer operations

Google Cloud Vision component provides the following operation on the producer side:

-   labelDetection
    
-   textDetection
    
-   documentTextDetection
    
-   faceDetection
    
-   landmarkDetection
    
-   logoDetection
    
-   safeSearchDetection
    
-   imagePropertiesDetection
    
-   webDetection
    
-   objectLocalization
    
-   cropHintsDetection
    

The operation is specified as part of the endpoint URI (e.g., `google-vision://labelDetection`). You can override the operation at runtime by setting the `CamelGoogleCloudVisionOperation` message header.

### Advanced component configuration

If you need to have more control over the `ImageAnnotatorClient` instance configuration, you can create your own instance and refer to it in your Camel google-vision component configuration:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-vision://labelDetection?client=#myVisionClient");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-vision://labelDetection?client=#myVisionClient"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-vision://labelDetection
            parameters:
              client: "#myVisionClient"
```

### Google Cloud Vision Producer Operation examples

-   `labelDetection`: this operation detects labels in an image. The message body should contain the image data as a `byte[]`.
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-vision://labelDetection?serviceAccountKey=/home/user/Downloads/my-key.json&maxResults=10")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-vision://labelDetection?serviceAccountKey=/home/user/Downloads/my-key.json&amp;maxResults=10"/>
  <log message="body:${body}"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-vision://labelDetection
            parameters:
              serviceAccountKey: /home/user/Downloads/my-key.json
              maxResults: 10
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

This operation will return a `List<EntityAnnotation>` with the detected labels.

-   `textDetection`: this operation extracts text from an image (OCR)
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-vision://textDetection?serviceAccountKey=/home/user/Downloads/my-key.json")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-vision://textDetection?serviceAccountKey=/home/user/Downloads/my-key.json"/>
  <log message="body:${body}"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-vision://textDetection
            parameters:
              serviceAccountKey: /home/user/Downloads/my-key.json
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

This operation will return a `List<EntityAnnotation>` with the detected text.

-   `faceDetection`: this operation detects faces in an image
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-vision://faceDetection?serviceAccountKey=/home/user/Downloads/my-key.json")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-vision://faceDetection?serviceAccountKey=/home/user/Downloads/my-key.json"/>
  <log message="body:${body}"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-vision://faceDetection
            parameters:
              serviceAccountKey: /home/user/Downloads/my-key.json
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

This operation will return a `List<FaceAnnotation>` with the detected faces.

-   `safeSearchDetection`: this operation detects explicit content
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-vision://safeSearchDetection?serviceAccountKey=/home/user/Downloads/my-key.json")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-vision://safeSearchDetection?serviceAccountKey=/home/user/Downloads/my-key.json"/>
  <log message="body:${body}"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-vision://safeSearchDetection
            parameters:
              serviceAccountKey: /home/user/Downloads/my-key.json
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

This operation will return a `SafeSearchAnnotation` with likelihood ratings for adult, spoof, medical, violence and racy content.

-   `objectLocalization`: this operation detects and localizes objects
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-vision://objectLocalization?serviceAccountKey=/home/user/Downloads/my-key.json")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-vision://objectLocalization?serviceAccountKey=/home/user/Downloads/my-key.json"/>
  <log message="body:${body}"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-vision://objectLocalization
            parameters:
              serviceAccountKey: /home/user/Downloads/my-key.json
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

This operation will return a `List<LocalizedObjectAnnotation>` with detected objects and their bounding polygons.

-   `webDetection`: this operation finds web references and visually similar images
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-vision://webDetection?serviceAccountKey=/home/user/Downloads/my-key.json")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-vision://webDetection?serviceAccountKey=/home/user/Downloads/my-key.json"/>
  <log message="body:${body}"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-vision://webDetection
            parameters:
              serviceAccountKey: /home/user/Downloads/my-key.json
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

This operation will return a `WebDetection` with matching pages, images and best guess labels.

-   Using POJO request for full control:
    

_Java-only: Google Cloud Vision SDK AnnotateImageRequest builder_

```java
from("direct:start")
    .process(exchange -> {
        Image image = Image.newBuilder()
            .setContent(ByteString.copyFrom(imageData))
            .build();
        Feature feature = Feature.newBuilder()
            .setType(Feature.Type.LABEL_DETECTION)
            .setMaxResults(5)
            .build();
        AnnotateImageRequest request = AnnotateImageRequest.newBuilder()
            .addFeatures(feature)
            .setImage(image)
            .build();
        exchange.getIn().setBody(request);
    })
    .to("google-vision://labelDetection?serviceAccountKey=/home/user/Downloads/my-key.json&pojoRequest=true")
    .log("body:${body}")
    .to("mock:result");
```

When using `pojoRequest=true`, the body should be an `AnnotateImageRequest` and the full `AnnotateImageResponse` is returned.

-   Overriding the operation at runtime via header:
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .setHeader(GoogleCloudVisionConstants.OPERATION, constant(GoogleCloudVisionOperations.logoDetection))
    .to("google-vision://labelDetection?serviceAccountKey=/home/user/Downloads/my-key.json")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelGoogleCloudVisionOperation">
    <constant>logoDetection</constant>
  </setHeader>
  <to uri="google-vision://labelDetection?serviceAccountKey=/home/user/Downloads/my-key.json"/>
  <log message="body:${body}"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelGoogleCloudVisionOperation
            constant: logoDetection
        - to:
            uri: google-vision://labelDetection
            parameters:
              serviceAccountKey: /home/user/Downloads/my-key.json
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```