# Google Cloud Functions

**Since Camel 3.9**

**Only producer is supported**

The Google Functions component provides access to [Google Cloud Functions](https://cloud.google.com/functions/) via the [Google Cloud Functions Client for Java](https://github.com/googleapis/java-functions).

Maven users will need to add the following dependency to their pom.xml for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-functions</artifactId>
    <!-- use the same version as your Camel core version -->
    <version>x.x.x</version>
</dependency>
```

## Authentication Configuration

Google Functions component authentication is targeted for use with the GCP Service Accounts. For more information, please refer to [Google Cloud Authentication](https://github.com/googleapis/google-cloud-java#authentication).

When you have the **service account key**, you can provide authentication credentials to your application code. Google security credentials can be set through the component endpoint:

_Java-only: constructing the endpoint URI programmatically_

```java
String endpoint = "google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1";
```

Or by setting the environment variable `GOOGLE_APPLICATION_CREDENTIALS` :

export GOOGLE\_APPLICATION\_CREDENTIALS="/home/user/Downloads/my-key.json"

### Application Default Credentials and GKE

When `serviceAccountKey` is not configured, the component uses Google’s [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/application-default-credentials). ADC discovers credentials from the environment, local application default credentials, or the metadata server of the Google Cloud environment. An explicitly configured `serviceAccountKey` takes precedence over ADC.

On Google Kubernetes Engine (GKE), configure [Workload Identity Federation for GKE](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity) for the cluster and the node pool where the Camel pod runs. Configure the pod to use a Kubernetes ServiceAccount with the IAM permissions required for the Cloud Functions operations it performs, either through direct IAM access or by linking it to an IAM service account as described in the GKE documentation.

The Google authentication library obtains credentials through the GKE metadata server. No service account key file or Camel-specific Workload Identity option is required. Leave `serviceAccountKey` unset and do not set `GOOGLE_APPLICATION_CREDENTIALS` to a credential file when using the pod’s workload identity, since ADC checks that environment variable before the metadata server.

For example, this route lists functions using the pod’s identity. Unlike the examples further down, it leaves `serviceAccountKey` out; there is nothing else to configure:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:listFunctions")
    .to("google-functions://myCamelFunction?project=myProject&location=us-central1&operation=listFunctions");
```

```xml
<route>
  <from uri="direct:listFunctions"/>
  <to uri="google-functions://myCamelFunction?project=myProject&amp;location=us-central1&amp;operation=listFunctions"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:listFunctions
      steps:
        - to:
            uri: google-functions://myCamelFunction
            parameters:
              project: myProject
              location: us-central1
              operation: listFunctions
```

> **Note**
> Configuring [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation) for an external identity provider (an explicit WIF credential configuration file for AWS, Azure or GitHub Actions), or service account impersonation, is not exposed as an endpoint option by the Google components.

## URI Format

google-functions://functionName\[?options\]

You can append query options to the URI in the following format, `?options=value&option2=value&…​`

For example, to call the function `myCamelFunction` from the project `myProject` and location `us-central1`, use the following snippet:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-functions://myCamelFunction?project=myProject&location=us-central1&operation=callFunction&serviceAccountKey=file:/home/user/Downloads/my-key.json");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-functions://myCamelFunction?project=myProject&amp;location=us-central1&amp;operation=callFunction&amp;serviceAccountKey=file:/home/user/Downloads/my-key.json"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-functions://myCamelFunction
            parameters:
              project: myProject
              location: us-central1
              operation: callFunction
              serviceAccountKey: file:/home/user/Downloads/my-key.json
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

The Google Cloud Functions component supports the following options which are listed below.

   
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

## Endpoint Options

The Google Cloud Functions endpoint is configured using URI syntax:

google-functions:functionName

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

## Usage

### Google Functions Producer operations

Google Functions component provides the following operation on the producer side:

-   listFunctions
    
-   getFunction
    
-   callFunction
    
-   generateDownloadUrl
    
-   generateUploadUrl
    
-   createFunction
    
-   updateFunction
    
-   deleteFunction
    

If you don’t specify an operation by default, the producer will use the `callFunction` operation.

### Advanced component configuration

If you need to have more control over the `client` instance configuration, you can create your own instance and refer to it in your Camel google-functions component configuration:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-functions://myCamelFunction?client=#myClient");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-functions://myCamelFunction?client=#myClient"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-functions://myCamelFunction
            parameters:
              client: "#myClient"
```

### Google Functions Producer Operation examples

-   `ListFunctions`: This operation invokes the Google Functions client and gets the list of cloud Functions
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1&operation=listFunctions")
    .log("body:${body}");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&amp;project=myProject&amp;location=us-central1&amp;operation=listFunctions"/>
  <log message="body:${body}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: google-functions://myCamelFunction
            parameters:
              serviceAccountKey: file:/home/user/Downloads/my-key.json
              project: myProject
              location: us-central1
              operation: listFunctions
        - log:
            message: "body:${body}"
```

This operation will get the list of cloud functions for the project `myProject` and location `us-central1`.

-   `GetFunction`: this operation gets the Cloud Functions object
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1&operation=getFunction")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&amp;project=myProject&amp;location=us-central1&amp;operation=getFunction"/>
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
            uri: google-functions://myCamelFunction
            parameters:
              serviceAccountKey: file:/home/user/Downloads/my-key.json
              project: myProject
              location: us-central1
              operation: getFunction
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

This operation will get the `CloudFunction` object for the project `myProject`, location `us-central1` and functionName `myCamelFunction`.

-   `CallFunction`: this operation calls the function using an HTTP request
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .setBody(constant("just a message"))
    .to("google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1&operation=callFunction")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <constant>just a message</constant>
  </setBody>
  <to uri="google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&amp;project=myProject&amp;location=us-central1&amp;operation=callFunction"/>
  <log message="body:${body}"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            constant: just a message
        - to:
            uri: google-functions://myCamelFunction
            parameters:
              serviceAccountKey: file:/home/user/Downloads/my-key.json
              project: myProject
              location: us-central1
              operation: callFunction
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

The message body is the data to call the function with. A `String` is sent as it is, and bytes, a stream, a file, XML (a DOM `Node` or a `javax.xml.transform.Source`), a `ByteBuffer`, an enum or a character are converted to text. A `Map`, a `List` or another Java object is marshalled to JSON with a plain Jackson `ObjectMapper`, without extra modules: a POJO with `java.time` fields fails, so marshal the body to JSON yourself (for example with the Jackson data format) when you need custom JSON. A message without a body fails with an `InvalidPayloadException`, as the Cloud Functions API requires the data.

This operation will return the result of the function as a `String`, with the whole `CallFunctionResponse` in the `CamelGoogleCloudFunctionsResponseObject` header. When the response has an error, because the function failed, the exchange fails with a `CamelExchangeException` whose message has the error; the `CallFunctionResponse` is still in the `CamelGoogleCloudFunctionsResponseObject` header, for an error handler to read.

-   `GenerateDownloadUrl`: this operation generates the signed URL for downloading deployed function source code.
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1&operation=generateDownloadUrl")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&amp;project=myProject&amp;location=us-central1&amp;operation=generateDownloadUrl"/>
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
            uri: google-functions://myCamelFunction
            parameters:
              serviceAccountKey: file:/home/user/Downloads/my-key.json
              project: myProject
              location: us-central1
              operation: generateDownloadUrl
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

-   `GenerateUploadUrl`: this operation generates a signed URL for uploading a function source code.
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1&operation=generateUploadUrl")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&amp;project=myProject&amp;location=us-central1&amp;operation=generateUploadUrl"/>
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
            uri: google-functions://myCamelFunction
            parameters:
              serviceAccountKey: file:/home/user/Downloads/my-key.json
              project: myProject
              location: us-central1
              operation: generateUploadUrl
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

-   `createFunction`: this operation creates a new function.
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .setHeader(GoogleCloudFunctionsConstants.ENTRY_POINT, constant("com.example.Example"))
    .setHeader(GoogleCloudFunctionsConstants.RUNTIME, constant("java11"))
    .setHeader(GoogleCloudFunctionsConstants.SOURCE_ARCHIVE_URL, constant("gs://myBucket/source.zip"))
    .to("google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1&operation=createFunction")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelGoogleCloudFunctionsEntryPoint">
    <constant>com.example.Example</constant>
  </setHeader>
  <setHeader name="CamelGoogleCloudFunctionsRuntime">
    <constant>java11</constant>
  </setHeader>
  <setHeader name="CamelGoogleCloudFunctionsSourceArchiveUrl">
    <constant>gs://myBucket/source.zip</constant>
  </setHeader>
  <to uri="google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&amp;project=myProject&amp;location=us-central1&amp;operation=createFunction"/>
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
            name: CamelGoogleCloudFunctionsEntryPoint
            constant: com.example.Example
        - setHeader:
            name: CamelGoogleCloudFunctionsRuntime
            constant: java11
        - setHeader:
            name: CamelGoogleCloudFunctionsSourceArchiveUrl
            constant: "gs://myBucket/source.zip"
        - to:
            uri: google-functions://myCamelFunction
            parameters:
              serviceAccountKey: file:/home/user/Downloads/my-key.json
              project: myProject
              location: us-central1
              operation: createFunction
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```

-   `updateFunction`: this operation updates existing function.
    

_Java-only: Google Cloud SDK UpdateFunctionRequest builder_

```java
from("direct:start")
    .process(exchange -> {
      UpdateFunctionRequest request = UpdateFunctionRequest.newBuilder()
        .setFunction(CloudFunction.newBuilder().build())
        .setUpdateMask(FieldMask.newBuilder().build()).build();
      exchange.getIn().setBody(request);
    })
    .to("google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1&operation=updateFunction&pojoRequest=true")
    .log("body:${body}")
    .to("mock:result");
```

-   `deleteFunction`: this operation Deletes a function with the given name from the specified project.
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&project=myProject&location=us-central1&operation=deleteFunction")
    .log("body:${body}")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="google-functions://myCamelFunction?serviceAccountKey=file:/home/user/Downloads/my-key.json&amp;project=myProject&amp;location=us-central1&amp;operation=deleteFunction"/>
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
            uri: google-functions://myCamelFunction
            parameters:
              serviceAccountKey: file:/home/user/Downloads/my-key.json
              project: myProject
              location: us-central1
              operation: deleteFunction
        - log:
            message: "body:${body}"
        - to:
            uri: mock:result
```