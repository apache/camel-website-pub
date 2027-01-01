# Google Cloud Functions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Call a function in Google Cloud from your route, and list, create and delete functions.

-   **Category**: Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.9
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-functions.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-functions.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-functions</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-functions-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-google-functions</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-functions` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (5) | [Message Body](#_generated_body)

## Example

This route calls the function `sayHello` with some data, and logs its answer:

**Java**

```java
from("direct:hello")
    .setBody(constant("{\"name\": \"Ann\"}"))
    .to("google-functions:sayHello?project=my-project"
        + "&location=europe-west1")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:hello"/>
  <setBody>
    <constant>{"name": "Ann"}</constant>
  </setBody>
  <to uri="google-functions:sayHello?project=my-project&amp;location=europe-west1"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:hello
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"name": "Ann"}'
        - to:
            uri: google-functions:sayHello
            parameters:
              project: my-project
              location: europe-west1
        - log:
            message: "${body}"
```

> **Important**
> Google made this call for **tests**, and allows only a few of them. For real work, call the address (URL) of the function with the [HTTP](http-component.md) component. Or let the function read from [Pub/Sub](google-pubsub-component.md), and send a message there.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```properties
camel.component.google-functions.service-account-key = file:/etc/camel/google-key.json
```

See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

## What You Send and Get

-   **The body** is the data for the function. Camel sends text, bytes and files as text. It turns a `Map`, a list or a Java object into JSON. A Java object with dates from `java.time` fails, so make the JSON yourself with the [Jackson](dataformats/jackson3-dataformat.md) data format. Without a body, the call fails.
    
-   **The answer** is the body after the call, as text.
    
-   **When the function fails**, your route fails too, with a `CamelExchangeException`. The error of the function is in its message.
    
-   **The whole answer of Google** is in the header `CamelGoogleCloudFunctionsResponseObject`, in both cases.
    

## Other Operations

Without the option `operation`, Camel calls the function. This route creates one:

**Java**

```java
from("direct:create")
    .setHeader("CamelGoogleCloudFunctionsEntryPoint", constant("com.example.Hello"))
    .setHeader("CamelGoogleCloudFunctionsRuntime", constant("java21"))
    .setHeader("CamelGoogleCloudFunctionsSourceArchiveUrl", constant("gs://my-bucket/hello.zip"))
    .to("google-functions:sayHello?project=my-project"
        + "&location=europe-west1&operation=createFunction")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:create"/>
  <setHeader name="CamelGoogleCloudFunctionsEntryPoint">
    <constant>com.example.Hello</constant>
  </setHeader>
  <setHeader name="CamelGoogleCloudFunctionsRuntime">
    <constant>java21</constant>
  </setHeader>
  <setHeader name="CamelGoogleCloudFunctionsSourceArchiveUrl">
    <constant>gs://my-bucket/hello.zip</constant>
  </setHeader>
  <to uri="google-functions:sayHello?project=my-project&amp;location=europe-west1&amp;operation=createFunction"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:create
      steps:
        - setHeader:
            name: CamelGoogleCloudFunctionsEntryPoint
            expression:
              constant:
                expression: com.example.Hello
        - setHeader:
            name: CamelGoogleCloudFunctionsRuntime
            expression:
              constant:
                expression: java21
        - setHeader:
            name: CamelGoogleCloudFunctionsSourceArchiveUrl
            expression:
              constant:
                expression: "gs://my-bucket/hello.zip"
        - to:
            uri: google-functions:sayHello
            parameters:
              project: my-project
              location: europe-west1
              operation: createFunction
        - log:
            message: "${body}"
```

  
| `operation` | What it does | The body after it |
| --- | --- | --- |
| `callFunction` | Calls the function | Its answer, as text |
| `listFunctions` | Lists the functions in this location | A list of `CloudFunction` |
| `getFunction` | Reads the settings of the function | `CloudFunction` |
| `createFunction` | Creates the function, and waits until it is ready. It needs the three headers of the example | `CloudFunction` |
| `updateFunction` | Changes the function. This needs `pojoRequest=true`, and an `UpdateFunctionRequest` of the Google library as the body | `CloudFunction` |
| `deleteFunction` | Deletes the function | Nothing of use |
| `generateUploadUrl` | Gives you a link, to upload the code of a function | The link (URL) |
| `generateDownloadUrl` | Gives you a link to the code of this function | The link (URL) |

With `pojoRequest=true`, the body is the request of the Google library, for each of these operations. For other settings of the connection, make a `CloudFunctionsServiceClient` bean, and use it with `client=#myClient`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Cloud Functions endpoint is configured using URI syntax:

```
google-functions:functionName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **functionName** (common) | **Required** The name of the function, without the projects/{project}/locations/{location}/functions/ prefix. The producer builds the full name from it and the project and location options. Not used by listFunctions and generateUploadUrl, and not used when pojoRequest=true. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serviceAccountKey** (common) | The service account key file (JSON) used to create the CloudFunctionsServiceClient. It is loaded as a resource with the classpath:, file:, http: or https: prefix, and a value without a prefix is read from the classpath. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used when the client option is set. |  | String |
| **location** (producer) | The region of the functions, for example us-central1. Every operation needs it, unless pojoRequest=true, where the request object names the location. Without it, the endpoint fails to start. |  | String |
| **operation** (producer) | 
The operation that the producer performs with the Cloud Functions v1 API. When not set, callFunction is used, which Google allows only for limited traffic, such as tests. The CamelGoogleCloudFunctionsOperation header overrides this option. updateFunction works only with pojoRequest=true.

Enum values:

-   listFunctions
    
-   getFunction
    
-   callFunction
    
-   generateDownloadUrl
    
-   generateUploadUrl
    
-   createFunction
    
-   updateFunction
    
-   deleteFunction
    





 | callFunction | GoogleCloudFunctionsOperations |
| **pojoRequest** (producer) | Whether the message body is the request object of the Google Cloud SDK for the operation, which is sent as it is: a ListFunctionsRequest, a GetFunctionRequest or a CloudFunctionName for getFunction, a CallFunctionRequest, a GenerateDownloadUrlRequest, a GenerateUploadUrlRequest, a CreateFunctionRequest, an UpdateFunctionRequest or a DeleteFunctionRequest. The project, location and functionName options and the createFunction headers are then not used. | false | boolean |
| **project** (producer) | The ID of the Google Cloud project that holds the functions. Every operation needs it, unless pojoRequest=true, where the request object names the project. Without it, the endpoint fails to start. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | **Autowired** The CloudFunctionsServiceClient to use for the calls. When not set, a single CloudFunctionsServiceClient in the registry is used, otherwise the endpoint creates one with the serviceAccountKey or the Application Default Credentials and closes it when it stops. A client that is set or autowired is not closed by the endpoint. |  | CloudFunctionsServiceClient |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-functions.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The component configuration. |  | GoogleCloudFunctionsConfiguration |
| **serviceAccountKey** (common) | The service account key file (JSON) used to create the CloudFunctionsServiceClient. It is loaded as a resource with the classpath:, file:, http: or https: prefix, and a value without a prefix is read from the classpath. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used when the client option is set. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **location** (producer) | The region of the functions, for example us-central1. Every operation needs it, unless pojoRequest=true, where the request object names the location. Without it, the endpoint fails to start. |  | String |
| **operation** (producer) | 
The operation that the producer performs with the Cloud Functions v1 API. When not set, callFunction is used, which Google allows only for limited traffic, such as tests. The CamelGoogleCloudFunctionsOperation header overrides this option. updateFunction works only with pojoRequest=true.

Enum values:

-   listFunctions
    
-   getFunction
    
-   callFunction
    
-   generateDownloadUrl
    
-   generateUploadUrl
    
-   createFunction
    
-   updateFunction
    
-   deleteFunction
    





 | callFunction | GoogleCloudFunctionsOperations |
| **pojoRequest** (producer) | Whether the message body is the request object of the Google Cloud SDK for the operation, which is sent as it is: a ListFunctionsRequest, a GetFunctionRequest or a CloudFunctionName for getFunction, a CallFunctionRequest, a GenerateDownloadUrlRequest, a GenerateUploadUrlRequest, a CreateFunctionRequest, an UpdateFunctionRequest or a DeleteFunctionRequest. The project, location and functionName options and the createFunction headers are then not used. | false | boolean |
| **project** (producer) | The ID of the Google Cloud project that holds the functions. Every operation needs it, unless pojoRequest=true, where the request object names the project. Without it, the endpoint fails to start. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | **Autowired** The CloudFunctionsServiceClient to use for the calls. When not set, a single CloudFunctionsServiceClient in the registry is used, otherwise the endpoint creates one with the serviceAccountKey or the Application Default Credentials and closes it when it stops. A client that is set or autowired is not closed by the endpoint. |  | CloudFunctionsServiceClient |

## Message Headers

The Google Cloud Functions component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleCloudFunctionsOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-google-functions/latest/org/apache/camel/component/google/functions/GoogleCloudFunctionsConstants.html#OPERATION) | 
The operation to perform, which overrides the operation option.

Enum values:

-   listFunctions
    
-   getFunction
    
-   callFunction
    
-   generateDownloadUrl
    
-   generateUploadUrl
    
-   createFunction
    
-   updateFunction
    
-   deleteFunction
    





 |  | GoogleCloudFunctionsOperations |
| **CamelGoogleCloudFunctionsEntryPoint** (producer) Constant: [`ENTRY_POINT`](https://javadoc.io/doc/org.apache.camel/camel-google-functions/latest/org/apache/camel/component/google/functions/GoogleCloudFunctionsConstants.html#ENTRY_POINT) | The name of the function in the source code that runs when the new function is called, such as the exported function for Node.js or the fully qualified class name for Java. createFunction requires it, unless pojoRequest=true. |  | String |
| **CamelGoogleCloudFunctionsRuntime** (producer) Constant: [`RUNTIME`](https://javadoc.io/doc/org.apache.camel/camel-google-functions/latest/org/apache/camel/component/google/functions/GoogleCloudFunctionsConstants.html#RUNTIME) | The runtime ID of the new function, for example nodejs20, python312 or java17. createFunction requires it, unless pojoRequest=true. Google lists the supported runtime IDs in the Cloud Functions documentation. |  | String |
| **CamelGoogleCloudFunctionsSourceArchiveUrl** (producer) Constant: [`SOURCE_ARCHIVE_URL`](https://javadoc.io/doc/org.apache.camel/camel-google-functions/latest/org/apache/camel/component/google/functions/GoogleCloudFunctionsConstants.html#SOURCE_ARCHIVE_URL) | The Cloud Storage URL, starting with gs://, of the ZIP archive that holds the source code of the new function. createFunction requires it, unless pojoRequest=true, and creates the function with an HTTPS trigger. |  | String |
| **CamelGoogleCloudFunctionsResponseObject** (producer) Constant: [`RESPONSE_OBJECT`](https://javadoc.io/doc/org.apache.camel/camel-google-functions/latest/org/apache/camel/component/google/functions/GoogleCloudFunctionsConstants.html#RESPONSE_OBJECT) | The full response of the service: the CallFunctionResponse for callFunction, the GenerateDownloadUrlResponse for generateDownloadUrl, or the GenerateUploadUrlResponse for generateUploadUrl. The message body holds only the result or the signed URL. |  | Object |

## Message Body

The message body at each side of the Google Cloud Functions component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `value`, `map`, `list` or `pojo` | The data to call the function with, for callFunction (the default): text is sent as it is; bytes, a stream, a file, XML (a DOM Node or a Source), an enum or a character are converted to text; and a Map, a List or another POJO is marshalled to JSON with a plain Jackson ObjectMapper, so marshal a POJO that needs custom JSON, such as one with java.time fields, yourself. No body fails, as the data is required. The other operations take their input from options and headers. With pojoRequest=true the request object of the operation, such as a CallFunctionRequest.
-   With `pojoRequest=true`: `pojo`
    

Not known when `operation` is set.

 |
| **Producer output** | `text` (`java.lang.String`) | 

The result of the function as text for callFunction, with the whole CallFunctionResponse in the CamelGoogleCloudFunctionsResponseObject header: a response with an error, of a function that failed, fails the exchange with a CamelExchangeException. By the operation: a List of CloudFunction for listFunctions, the CloudFunction for getFunction, createFunction and updateFunction, Empty for deleteFunction and the signed URL as text for the URL operations.

-   With `operation=listFunctions`: `list` (`java.util.List<com.google.cloud.functions.v1.CloudFunction>`)
    
-   With `operation=getFunction`: `pojo` (`com.google.cloud.functions.v1.CloudFunction`)
    
-   With `operation=createFunction`: `pojo` (`com.google.cloud.functions.v1.CloudFunction`)
    
-   With `operation=updateFunction`: `pojo` (`com.google.cloud.functions.v1.CloudFunction`)
    
-   With `operation=deleteFunction`: `pojo` (`com.google.protobuf.Empty`)
    
-   With `operation=generateDownloadUrl`: `text` (`java.lang.String`)
    
-   With `operation=generateUploadUrl`: `text` (`java.lang.String`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).