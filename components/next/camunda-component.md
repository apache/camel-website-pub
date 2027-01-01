# Camunda

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The **Camunda** component provides the ability to interact with [Camunda 8](https://camunda.com/) process orchestration clusters using the [Camunda Java Client](https://docs.camunda.io/docs/apis-tools/java-client/).

This component replaces the deprecated camel-zeebe component, which used the older Zeebe Java Client.

> **Note**
> **Prerequisites**
>
> You must have access to a Camunda 8 cluster. This can be:
>
> -   A Camunda SaaS cluster at [Camunda SaaS](https://camunda.io/)
>     
> -   A self-managed Camunda 8 instance (e.g. via Docker Compose or Kubernetes)

-   **Category**: Workflow, SaaS
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Preview, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/camunda.md)
-   **Secrets**: [`clientSecret`](#_component_option_clientSecret), [`clientId`](#_component_option_clientId)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-camunda</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-camunda-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-camunda` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
camunda://[endpoint]?[options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (11) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Connection Modes

### Camunda SaaS (Cloud)

Set the `clusterId`, `clientId`, `clientSecret`, and `region` component options.

_Java-only: programmatic component configuration_

```java
CamundaComponent camunda = context.getComponent("camunda", CamundaComponent.class);
camunda.setClusterId("your-cluster-id");
camunda.setClientId("your-client-id");
camunda.setClientSecret("your-client-secret");
camunda.setRegion("bru-2");
```

### Self-Managed

Set the `grpcAddress` and `restAddress` component options. For authenticated self-managed clusters, also set `clientId`, `clientSecret`, and `oAuthAPI`.

_Java-only: programmatic component configuration_

```java
CamundaComponent camunda = context.getComponent("camunda", CamundaComponent.class);
camunda.setGrpcAddress("http://localhost:26500");
camunda.setRestAddress("http://localhost:8080");
```

## Usage

### Producer Endpoints

 
| Endpoint | Description |
| --- | --- |
| `startProcess` | Creates and starts an instance of the specified process. |
| `cancelProcess` | Cancels a running process instance. |
| `publishMessage` | Publishes a message. |
| `completeJob` | Completes a job for a service task. |
| `failJob` | Fails a job. |
| `updateJobRetries` | Updates the number of retries for a job. |
| `throwError` | Throws an error to indicate that a business error has occurred. |
| `deployResource` | Deploys a process resource. Currently supports process definitions. |

The endpoints accept either Java request objects as shown in the examples below or JSON. The JSON property names are the camel case names of the request and response objects, as in Camunda itself, e.g., `processId`, `processInstanceKey` and `jobKey`.

A JSON body can be a `String`, or any body that converts to a `String`, such as a `byte[]` or an `InputStream` (as an HTTP consumer gives).

When an operation fails, the exchange fails with a `CamelExchangeException` that has the error message of Camunda. The response stays in the message body, with `success` set to `false` and the error message in `errorMessage`.

**Examples**

-   startProcess
    

**Java**

```java
from("direct:start")
    .process(exchange -> {
        ProcessRequest request = new ProcessRequest();
        request.setProcessId("processId");
        request.setVariables(new HashMap<String,Object> ());
        exchange.getIn().setBody(request);
    })
    .to("camunda://startProcess")
    .process(exchange -> {
        ProcessResponse body = exchange.getIn().getBody(ProcessResponse.class);
        if (body != null) {
            boolean success = body.isSuccess();
            long processInstanceKey = body.getProcessInstanceKey();
        }
    });
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start-process
      steps:
        - marshal:
            json: {}
        - setBody:
            expression:
              simple:
                expression: '{"processId":"processId","variables":${body}}'
        - to:
            uri: camunda://startProcess
```

**XML**

```xml
<route>
  <from uri="direct:start-process"/>
  <marshal>
    <json/>
  </marshal>
  <setBody>
    <simple>{"processId":"processId","variables":${body}}</simple>
  </setBody>
  <to uri="camunda://startProcess"/>
</route>
```

**JSON Request Example**

```json
{
    "processId" : "Process_0e3ldfm",
    "variables" : { "v1": "a", "v2": 10 }
}
```

**JSON Response Example**

```json
{
    "success": true,
    "processId": "Process_0e3ldfm",
    "processInstanceKey": 2251799813688297,
    "processVersion": 4,
    "processKey": 2251799813685906
}
```

-   cancelProcess
    

**Java**

```java
from("direct:cancel")
    .process(exchange -> {
        ProcessRequest request = new ProcessRequest();
        request.setProcessInstanceKey(123);
        exchange.getIn().setBody(request);
    })
    .to("camunda://cancelProcess");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:cancel
      steps:
        - setBody:
            expression:
              simple:
                expression: '{"processInstanceKey": 123}'
        - to:
            uri: camunda://cancelProcess
```

**XML**

```xml
<route>
  <from uri="direct:cancel"/>
  <setBody>
    <simple>{"processInstanceKey": 123}</simple>
  </setBody>
  <to uri="camunda://cancelProcess"/>
</route>
```

-   publishMessage
    

**Java**

```java
from("direct:message")
    .process(exchange -> {
        MessageRequest request = new MessageRequest();
        request.setCorrelationKey("messageKey");
        request.setTimeToLive(100);
        request.setVariables(new HashMap<String,Object>());
        request.setName("MessageName");
        exchange.getIn().setBody(request);
    })
    .to("camunda://publishMessage");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:message
      steps:
        - setBody:
            expression:
              simple:
                expression: '{"name":"MessageName","correlationKey":"messageKey","timeToLive":100,"variables":{}}'
        - to:
            uri: camunda://publishMessage
```

**XML**

```xml
<route>
  <from uri="direct:message"/>
  <setBody>
    <simple>{"name":"MessageName","correlationKey":"messageKey","timeToLive":100,"variables":{}}</simple>
  </setBody>
  <to uri="camunda://publishMessage"/>
</route>
```

-   deployResource
    

**Java**

```java
from("direct:deploy")
    .process(exchange -> {
        exchange.getIn().setHeader("CamelCamundaResourceName", "process.bpmn");
        exchange.getIn().setBody(content.getBytes());
    })
    .to("camunda://deployResource");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deploy
      steps:
        - setHeader:
            name: CamelCamundaResourceName
            expression:
              simple:
                expression: "process.bpmn"
        - to:
            uri: camunda://deployResource
```

**XML**

```xml
<route>
  <from uri="direct:deploy"/>
  <setHeader name="CamelCamundaResourceName">
    <simple>process.bpmn</simple>
  </setHeader>
  <to uri="camunda://deployResource"/>
</route>
```

### Consumer Endpoints

 
| Endpoint | Description |
| --- | --- |
| worker | Registers a job worker for a job type and provides messages for available jobs. |

camel-camunda creates a route exchange per job type with a job in the body. The `CamelCamundaJobKey` header is set automatically for each job.

With `formatJSON=true` the job is JSON with the property names of `JobWorkerMessage`, in camel case (e.g. `bpmnProcessId`), and its variables are in `variablesAsMap`.

The JSON of a worker can be sent to the `completeJob`, `failJob`, `updateJobRetries` and `throwError` operations as is: they read the job key from its `key` property, as well as from `jobKey`. When the body has no job key, they use the `CamelCamundaJobKey` header.

#### Auto-Complete / Auto-Fail

The worker consumer follows the standard job worker pattern:

-   If the route completes successfully, the job is **automatically completed**. If the exchange body is a `Map`, those entries are passed as output variables.
    
-   If the route throws an exception, the job is **automatically failed** with the exception message. The retry count is decremented by one.
    
-   If the route explicitly calls `completeJob`, `failJob`, or `throwError`, the auto-complete is **skipped** (the consumer detects this via the `CamundaJobHandled` exchange property). When such a call fails, the exchange fails, and the job is not auto-failed.
    

**Basic Example** — process a job (auto-completed on success):

**Java**

```java
from("camunda://worker?jobType=myJobType&timeout=20")
    .process(exchange -> {
        JobWorkerMessage body = exchange.getIn().getBody(JobWorkerMessage.class);
        if (body != null) {
            long key = body.getKey();
            String type = body.getType();
            Map<String,String> customHeaders = body.getCustomHeaders();
            long processInstanceKey = body.getProcessInstanceKey();
            String bpmnProcessId = body.getBpmnProcessId();
            Map<String,Object> variables = body.getVariables();
        }
    });
```

**YAML**

```yaml
- route:
    from:
      uri: camunda://worker
      parameters:
        jobType: myJobType
        timeout: 20
      steps:
        - log:
            message: "Received job ${header.CamelCamundaJobKey}"
```

**XML**

```xml
<route>
  <from uri="camunda://worker?jobType=myJobType&amp;timeout=20"/>
  <log message="Received job ${header.CamelCamundaJobKey}"/>
</route>
```

**Returning output variables** — set the body to a `Map` to pass variables back:

**Java**

```java
from("camunda://worker?jobType=myJobType&timeout=20")
    .setBody(simple("${map('approved',true)}"))
    .to("camunda://completeJob");
```

**XML**

```xml
<route>
  <from uri="camunda://worker?jobType=myJobType&amp;timeout=20"/>
  <setBody>
    <simple>${map('approved',true)}</simple>
  </setBody>
  <to uri="camunda://completeJob"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: camunda://worker
      parameters:
        jobType: myJobType
        timeout: 20
      steps:
        - setBody:
            expression:
              simple:
                expression: "${map('approved',true)}"
        - to:
            uri: camunda://completeJob
```

With the `CamelCamundaJobKey` header (the consumer sets it on every exchange), the job is completed by the key of the header, and the output variables are taken from a `Map` body. A body of another type, such as the `InputStream` of the response of an HTTP call, gives no variables. Unmarshal a JSON body to a `Map` first, for example with the JSON data format (`unmarshal().json()`). A `String` body is read as the JSON of a `JobRequest` (with `jobKey` and `variables` properties), so a JSON `String` of another shape gives no variables either.

#### Advanced Worker Flow Examples

For advanced scenarios, you can explicitly call `completeJob`, `failJob`, or `throwError` in the route. When you do, the consumer skips auto-complete/auto-fail.

When the body is still the job of the worker (a `JobWorkerMessage`, or its JSON with `formatJSON=true`), or a `Map` of variables, the `CamelCamundaErrorCode`, `CamelCamundaErrorMessage` and `CamelCamundaRetries` headers are used. `failJob` of the job of the worker sends one retry less than the job has, as the auto-fail does, unless `CamelCamundaRetries` is set; with retries `0` Camunda creates an incident.

-   **Throw a business error** — signals a BPMN error with an error code and message:
    

**Java**

```java
from("camunda://worker?jobType=myJobType&timeout=20")
    .setHeader("CamelCamundaErrorCode", constant("INVALID_DATA"))
    .setHeader("CamelCamundaErrorMessage", constant("Data validation failed"))
    .to("camunda://throwError");
```

**YAML**

```yaml
- route:
    from:
      uri: camunda://worker
      parameters:
        jobType: myJobType
        timeout: 20
      steps:
        - setHeader:
            name: CamelCamundaErrorCode
            expression:
              constant:
                expression: INVALID_DATA
        - setHeader:
            name: CamelCamundaErrorMessage
            expression:
              constant:
                expression: "Data validation failed"
        - to:
            uri: camunda://throwError
```

**XML**

```xml
<route>
  <from uri="camunda://worker?jobType=myJobType&amp;timeout=20"/>
  <setHeader name="CamelCamundaErrorCode">
    <constant>INVALID_DATA</constant>
  </setHeader>
  <setHeader name="CamelCamundaErrorMessage">
    <constant>Data validation failed</constant>
  </setHeader>
  <to uri="camunda://throwError"/>
</route>
```

## Migrating from camel-zeebe

The `camel-camunda` component is the successor of `camel-zeebe`. Key differences:

-   Uses the new `io.camunda:camunda-client-java` library instead of `io.camunda:zeebe-client-java`
    
-   URI scheme changes from `zeebe:` to `camunda:`
    
-   Component options use `grpcAddress`/`restAddress` instead of `gatewayHost`/`gatewayPort`
    
-   Supports Camunda SaaS via `clusterId`, `region`, `clientId`, `clientSecret`
    
-   Consumer `jobKey` parameter is renamed to `jobType` (for clarity)
    
-   Request/response model classes are in `org.apache.camel.component.camunda.model` instead of `org.apache.camel.component.zeebe.model`
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Camunda endpoint is configured using URI syntax:

```
camunda:operationName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operationName** (common) | 
**Required** The operation to perform. worker is the operation of the consumer, a job worker; the others are operations of the producer.

Enum values:

-   startProcess
    
-   cancelProcess
    
-   publishMessage
    
-   completeJob
    
-   failJob
    
-   updateJobRetries
    
-   worker
    
-   throwError
    
-   deployResource
    





 |  | OperationName |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **formatJSON** (common) | Whether the body is JSON text instead of a Java object: the response of a producer operation, or the activated job (JobWorkerMessage) of the worker consumer. | false | boolean |
| **jobType** (consumer) | The job type that the job worker activates jobs of: the type of the task definition of a service task in the BPMN process. Required for the worker operation. |  | String |
| **timeout** (consumer) | The job timeout of the job worker, in seconds: how long an activated job is assigned to this worker only. When the route has not completed or failed the job in this time, the job can be activated again, by this or another worker. Must be greater than 0. | 10 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.camunda.`

All 11 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **grpcAddress** (common) | The gRPC address of the Camunda gateway of a self-managed cluster, such as [http://localhost:26500](http://localhost:26500) (https:// for TLS). Ignored when clusterId is set. By default the Camunda client sends its commands over the REST API (restAddress) instead. With oAuthAPI, this address is also the audience of the token request, unless oAuthAudience is set. | [http://localhost:26500](http://localhost:26500) | String |
| **restAddress** (common) | The REST API address of a self-managed cluster, such as [http://localhost:8080](http://localhost:8080) (https:// for TLS). Ignored when clusterId is set. By default the Camunda client sends its commands, and the job activation of the worker, over the REST API. | [http://localhost:8080](http://localhost:8080) | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientId** (security) | The OAuth client ID. With clusterId, the client ID of the Camunda SaaS API client. Without clusterId, it is used only together with oAuthAPI; otherwise the client connects without credentials. |  | String |
| **clientSecret** (security) | The OAuth client secret of clientId. |  | String |
| **clusterId** (security) | The cluster ID of a Camunda 8 SaaS cluster. When set, the component connects to Camunda SaaS in the given region with clientId and clientSecret, and ignores grpcAddress, restAddress and oAuthAPI. |  | String |
| **oAuthAPI** (security) | The URL of the token endpoint of the OAuth authorization server of a self-managed cluster, such as the token URL of the Keycloak realm. The client gets access tokens from it with the client credentials grant of clientId and clientSecret. Only used when clientId is also set and clusterId is not set. |  | String |
| **oAuthAudience** (security) | The audience of the token request to oAuthAPI, such as the client id of the Camunda API in the identity provider. By default the grpcAddress. Only used together with oAuthAPI. |  | String |
| **region** (security) | The region of the Camunda 8 SaaS cluster, such as bru-2. Only used with clusterId. | bru-2 | String |

## Message Headers

The Camunda component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelCamundaJobKey** (common) Constant: [`JOB_KEY`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#JOB_KEY) | (consumer) Job key of the worker job that was activated. (producer) Job key of the job to act on, when the body does not carry one. With this header, the variables are taken from a Map body: unmarshal a JSON body to a Map first. |  | long |
| **CamelCamundaResourceName** (producer) Constant: [`RESOURCE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#RESOURCE_NAME) | deployResource: the name of the resource to deploy, such as order.bpmn, when the body is the content of the resource (text, bytes or a stream); its extension, such as .bpmn or .dmn, tells Camunda the type of the resource. After the deployment of a BPMN process, the resource name of the deployed process. |  | String |
| **CamelCamundaIsSuccess** (producer) Constant: [`IS_SUCCESS`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#IS_SUCCESS) | deployResource: whether the deployment succeeded. When it failed, the exchange fails too. |  | boolean |
| **CamelCamundaErrorMessage** (producer) Constant: [`ERROR_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#ERROR_MESSAGE) | failJob and throwError: the error message to send, read only when the body is not a JobRequest (the body is a Map of variables, empty, or the job of the job worker). deployResource: the error message when the deployment failed. |  | String |
| **CamelCamundaErrorCode** (producer) Constant: [`ERROR_CODE`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#ERROR_CODE) | throwError: the error code of the BPMN error to throw, which an error catch event with the same code catches. Read only when the body is not a JobRequest (the body is a Map of variables, empty, or the job of the job worker). |  | String |
| **CamelCamundaRetries** (producer) Constant: [`RETRIES`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#RETRIES) | failJob and updateJobRetries: the number of retries the job has left, read only when the body is not a JobRequest (the body is a Map of variables, empty, or the job of the job worker). With retries 0, failJob creates an incident. Without this header, failJob of the job of the job worker sends one retry less than the job has, as the consumer does when the route fails; otherwise 0 is sent. |  | int |
| **CamelCamundaBPMNProcessId** (producer) Constant: [`BPMN_PROCESS_ID`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#BPMN_PROCESS_ID) | deployResource: the BPMN process id of the deployed process (the first one, when the deployment has several). |  | String |
| **CamelCamundaVersion** (producer) Constant: [`VERSION`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#VERSION) | deployResource: the version of the deployed process definition. |  | int |
| **CamelCamundaProcessDefinitionKey** (producer) Constant: [`PROCESS_DEFINITION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-camunda/latest/org/apache/camel/component/camunda/CamundaConstants.html#PROCESS_DEFINITION_KEY) | deployResource: the key of the deployed process definition. |  | long |

## Message Body

The message body at each side of the Camunda component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.apache.camel.component.camunda.model.JobWorkerMessage`) | 
The job of the worker: a JobWorkerMessage with its key, type, custom headers and variables (formatJSON: the same as JSON text). The CamelCamundaJobKey header has the key of the job.

-   With `formatJSON=true`: `text` (`java.lang.String`)
    





 |
| **Consumer reply** | `any` | When the route ends the job is completed: a Map body gives its entries as the output variables, another body completes it without variables. A route that fails fails the job. |
| **Producer input** | `pojo`, `text`, `map`, `bytes`, `stream` or `null` | The request of the operation: a request object of org.apache.camel.component.camunda.model, or the same as JSON text with camelCase names, such as processId and jobKey. The job operations also take the JobWorkerMessage or its JSON, or with the CamelCamundaJobKey header a Map of the variables or no body; deployResource takes text, bytes or a stream of the resource with the CamelCamundaResourceName header. The JSON can also be bytes or a stream, such as the body of an HTTP consumer. |
| **Producer output** | `pojo` | 

The response of the operation: a ProcessResponse, MessageResponse, JobResponse or DeploymentResponse (formatJSON: the same as JSON text). When the call failed, the exchange fails with a CamelExchangeException, and the response with success false and the error stays in the body.

-   With `formatJSON=true`: `text` (`java.lang.String`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).