# Google Cloud Vision

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Ask Google what is in a picture: things, text, faces, logos or places.

-   **Category**: Cloud, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-vision.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-vision</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-vision-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-vision` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

This route finds the text in each picture of a folder, and logs it:

**Java**

```java
from("file:pictures")
    .to("google-vision:textDetection")
    .log("${header.CamelFileName}: ${body[0].description}");
```

**XML**

```xml
<route>
  <from uri="file:pictures"/>
  <to uri="google-vision:textDetection"/>
  <log message="${header.CamelFileName}: ${body[0].description}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:pictures
      steps:
        - to:
            uri: google-vision:textDetection
        - log:
            message: "${header.CamelFileName}: ${body[0].description}"
```

The body is the picture: a file, bytes or a stream. The name after `google-vision:` is what you ask.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/etc/camel/google-key.json
```

Or set the option `serviceAccountKey=file:/etc/camel/google-key.json` on each endpoint. See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

## What You Can Ask

  
| Operation | What it finds | The body after it |
| --- | --- | --- |
| `labelDetection` | What is in the picture, such as `Dog` or `Snow` | List of `EntityAnnotation` |
| `textDetection` | Text. The first one in the list is the whole text, and the others are its words | List of `EntityAnnotation` |
| `documentTextDetection` | Text on a page with a lot of it, with blocks and paragraphs | `TextAnnotation` |
| `faceDetection` | Faces, and whether they look happy or sad. It does not say who it is | List of `FaceAnnotation` |
| `landmarkDetection` | Known places, with their position | List of `EntityAnnotation` |
| `logoDetection` | Logos of products | List of `EntityAnnotation` |
| `objectLocalization` | Things, and where they are in the picture | List of `LocalizedObjectAnnotation` |
| `safeSearchDetection` | Whether the picture may not be good for everybody | `SafeSearchAnnotation` |
| `imagePropertiesDetection` | The main colors | `ImageProperties` |
| `webDetection` | Web pages with the same or a similar picture | `WebDetection` |
| `cropHintsDetection` | Where to cut the picture | `CropHintsAnnotation` |

-   **To get more or fewer results**, set `maxResults`.
    
-   **To choose the operation in the route**, set the header `CamelGoogleCloudVisionOperation`. It wins over the one in the address.
    
-   **The whole answer of Google** is in the header `CamelGoogleCloudVisionResponseObject`.
    

## More Than One Question at Once

With `pojoRequest=true`, the body is the request of the Google library. Then the body after it is the whole answer, an `AnnotateImageResponse`:

_Java-only: the request is an object of the Google library_

```java
from("file:pictures")
    .process(e -> e.getMessage().setBody(
        AnnotateImageRequest.newBuilder()
            .setImage(Image.newBuilder().setContent(
                ByteString.copyFrom(e.getMessage().getBody(byte[].class))))
            .addFeatures(Feature.newBuilder().setType(Type.LABEL_DETECTION))
            .addFeatures(Feature.newBuilder().setType(Type.TEXT_DETECTION))
            .build()))
    .to("google-vision:labelDetection?pojoRequest=true")
    .log("${body.labelAnnotationsList}");
```

For other settings of the connection, make an `ImageAnnotatorClient` bean, and use it with `client=#myClient`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Cloud Vision endpoint is configured using URI syntax:

```
google-vision:operation
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-vision.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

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