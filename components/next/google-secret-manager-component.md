# Google Secret Manager

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Keep passwords out of your application. Your routes read them from Google Secret Manager by their name. You can also create, read and delete secrets from a route.

-   **Category**: Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.16
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-secret-manager.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-secret-manager.md) (JVM and native)
-   **Run it locally**: `camel infra run google secret-manager` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-secret-manager</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-secret-manager-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-google-secret-manager</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-secret-manager` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

## Example

This route reads from a server, and the password is a secret in Google with the name `sftp-password`:

**Java**

```java
from("sftp:shop@sftp.example.com/orders?password=RAW({{gcp:sftp-password}})")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="sftp:shop@sftp.example.com/orders?password=RAW({{gcp:sftp-password}})"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: sftp:shop@sftp.example.com/orders
      parameters:
        password: "RAW({{gcp:sftp-password}})"
      steps:
        - to:
            uri: file:inbox
```

Say which project has the secrets, in `application.properties`:

```properties
camel.vault.gcp.projectId = my-project
camel.vault.gcp.useDefaultInstance = true
```

You can use `{{gcp:...}}` in every place where you can use a property: in the address of an endpoint, in an expression, and in `application.properties` itself. See [Vaults](../../manual/vaults.md) for other places that can keep your secrets.

## Login

With `useDefaultInstance = true`, Camel takes the login of the place where it runs, such as the service account of a pod on GKE. On your own machine, this is your user, after `gcloud auth application-default login`.

Elsewhere, use the key file of a service account:

```properties
camel.vault.gcp.projectId = my-project
camel.vault.gcp.serviceAccountKey = file:/etc/camel/google-key.json
```

Or set environment variables, which win over the properties: `CAMEL_VAULT_GCP_PROJECT_ID`, and `CAMEL_VAULT_GCP_USE_DEFAULT_INSTANCE` or `CAMEL_VAULT_GCP_SERVICE_ACCOUNT_KEY`.

The service account needs the role _Secret Manager Secret Accessor_ (`roles/secretmanager.secretAccessor`).

These settings are only for the placeholders. A route with the endpoint `google-secret-manager:` logs in like the other Google components. See [Login](google-summary.md#_login) on the Google page.

## What You Can Write

 
| Placeholder | What you get |
| --- | --- |
| `{{gcp:db}}` | The newest version of the secret `db` |
| `{{gcp:db@2}}` | The version 2 of it |
| `{{gcp:db:sa}}` | The secret, or `sa` when there is no such secret |
| `{{gcp:db#username}}` | One field, when the secret is JSON such as `{"username": "admin", "port": "5432"}` |
| `{{gcp:db#username:sa@2}}` | All together: the field, the default and the version |

A field must be a text. For a number, write `"5432"` and not `5432`. Otherwise, Camel does not find it.

## Reload When a Secret Changes

Camel can restart its routes when somebody changes a secret. Google sends a message about each change to a Pub/Sub topic, and Camel reads it from there:

```properties
camel.vault.gcp.projectId = my-project
camel.vault.gcp.useDefaultInstance = true
camel.vault.gcp.refreshEnabled = true
camel.vault.gcp.subscriptionName = camel-secrets
camel.main.contextReloadEnabled = true
```

The change comes at once. The option `refreshPeriod` only says how often Camel checks that it is still connected (every 30 seconds).

Camel reloads when one of the secrets in your placeholders has changed. For others, name them in `camel.vault.gcp.secrets`, with a comma in between, such as `db,mail*`. A name also matches a longer one: `db` matches `old-db`.

To set this up in Google Cloud, create the topic and the subscription, and let the Secret Manager write to the topic:

```bash
PROJECT=my-project

gcloud services enable secretmanager.googleapis.com pubsub.googleapis.com --project $PROJECT
gcloud pubsub topics create secret-changes --project $PROJECT
gcloud pubsub subscriptions create camel-secrets --topic secret-changes --project $PROJECT

# the output has the service account of the Secret Manager
gcloud beta services identity create --service secretmanager.googleapis.com --project $PROJECT
gcloud pubsub topics add-iam-policy-binding secret-changes --project $PROJECT \
  --member "serviceAccount:<the service account from above>" --role roles/pubsub.publisher
```

Then create your secrets with this topic. For one that is there already, use `gcloud secrets update db --add-topics=...`:

```bash
gcloud secrets create db --topics projects/$PROJECT/topics/secret-changes --project $PROJECT
echo -n "secret" | gcloud secrets versions add db --data-file=- --project $PROJECT
```

The service account of your application needs two roles: _Secret Manager Secret Accessor_ for the secrets, and _Pub/Sub Subscriber_ (`roles/pubsub.subscriber`) for the subscription. Do not give it the role _Owner_.

> **Note**
> Each running application needs a subscription of its own. When two of them share one, only one gets the message.

## Secrets for Spring Boot Itself

The placeholders are from Camel, so Spring Boot does not know them. To use a secret in a setting of Spring Boot too, such as the password of a database, let Camel read the secrets before Spring Boot starts:

```properties
camel.component.google-secret-manager.early-resolve-properties = true
camel.vault.gcp.projectId = my-project
camel.vault.gcp.useDefaultInstance = true

spring.datasource.password = {{gcp:db#password}}
```

The placeholder must be the whole value: `jdbc:{{gcp:url}}` does not work here. When Camel cannot read a secret, the application does not start.

## Secrets From a Route

With the endpoint `google-secret-manager:`, a route can work with the secrets itself. This one creates a secret from the body:

**Java**

```java
from("direct:newSecret")
    .setHeader("CamelGoogleSecretManagerSecretId", constant("api-key"))
    .to("google-secret-manager:my-project?operation=createSecret")
    .log("${body.name}");
```

**XML**

```xml
<route>
  <from uri="direct:newSecret"/>
  <setHeader name="CamelGoogleSecretManagerSecretId">
    <constant>api-key</constant>
  </setHeader>
  <to uri="google-secret-manager:my-project?operation=createSecret"/>
  <log message="${body.name}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:newSecret
      steps:
        - setHeader:
            name: CamelGoogleSecretManagerSecretId
            expression:
              constant:
                expression: api-key
        - to:
            uri: google-secret-manager:my-project
            parameters:
              operation: createSecret
        - log:
            message: "${body.name}"
```

  
| `operation` | What it does | The body after it |
| --- | --- | --- |
| `createSecret` | Creates a new secret with the body as its value. This is the default. It fails when the secret is there already | The new `SecretVersion` |
| `getSecretVersion` | Reads the newest version, or the one in the header `CamelGoogleSecretManagerVersionId` | The value, as text |
| `deleteSecret` | Deletes the secret with all versions | The same as before |
| `listSecrets` | Lists the secrets of the project, without their values | `ListSecretsPagedResponse` |

All but `listSecrets` need the name of the secret in the header `CamelGoogleSecretManagerSecretId`.

To **change** a secret, add a new version to it. This needs `pojoRequest=true`, where the body is a request of the Google library:

_Java-only: the request is an object of the Google library_

```java
from("direct:changeSecret")
    .process(e -> e.getMessage().setBody(
        AddSecretVersionRequest.newBuilder()
            .setParent("projects/my-project/secrets/api-key")
            .setPayload(SecretPayload.newBuilder().setData(
                ByteString.copyFromUtf8(e.getMessage().getBody(String.class))))
            .build()))
    .to("google-secret-manager:my-project?operation=createSecret&pojoRequest=true");
```

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like the one of Google. It needs Docker:

```bash
camel infra run google secret-manager --background
```

Make a client for it, in a file next to your route:

_Java-only: the client for the local server_

```java
import com.google.api.gax.core.NoCredentialsProvider;
import com.google.api.gax.grpc.InstantiatingGrpcChannelProvider;
import com.google.cloud.secretmanager.v1.SecretManagerServiceClient;
import com.google.cloud.secretmanager.v1.SecretManagerServiceSettings;
import io.grpc.ManagedChannelBuilder;
import org.apache.camel.BindToRegistry;

public class LocalGoogle {

    @BindToRegistry
    public SecretManagerServiceClient secrets() throws Exception {
        return SecretManagerServiceClient.create(
                SecretManagerServiceSettings.newBuilder()
                    .setCredentialsProvider(NoCredentialsProvider.create())
                    .setTransportChannelProvider(
                        InstantiatingGrpcChannelProvider.newBuilder()
                            .setEndpoint("localhost:4588")
                            .setChannelConfigurator(
                                ManagedChannelBuilder::usePlaintext)
                            .build())
                    .build());
    }
}
```

Then add `client=#secrets` to the endpoints, and run both files together: `camel run LocalGoogle.java orders.camel.yaml`.

This is only for the endpoint. The placeholders always use the real Google. On your machine, you can give them a default, or set the property in another file for the [profile](../../manual/camel-jbang-running.md) `dev`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Secret Manager endpoint is configured using URI syntax:

```
google-secret-manager:project
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **project** (common) | **Required** The ID or number of the Google Cloud project that holds the secrets. The producer builds the resource names, such as projects/{project}/secrets/{secret}, from it and the CamelGoogleSecretManagerSecretId header. Not used when pojoRequest=true, where the request object names the project. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serviceAccountKey** (common) | The service account key file (JSON) used to create the SecretManagerServiceClient. It is loaded as a resource with the classpath:, file:, http: or https: prefix, and a value without a prefix is looked up on the classpath and then in the file system. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used when the client option is set. |  | String |
| **operation** (producer) | 
The operation that the producer performs. createSecret creates a secret with automatic replication and adds the message body as its first version, getSecretVersion returns the value of a version of a secret as text, deleteSecret deletes a secret with all its versions, and listSecrets lists the secrets of the project. When not set, createSecret is used. The CamelGoogleSecretManagerOperation header overrides this option.

Enum values:

-   createSecret
    
-   getSecretVersion
    
-   deleteSecret
    
-   listSecrets
    





 |  | GoogleSecretManagerOperations |
| **pojoRequest** (producer) | Whether the message body is the request object of the Google Cloud SDK for the operation, which is sent as it is: for createSecret a CreateSecretRequest, which creates the secret without a version, or an AddSecretVersionRequest, which adds a version to a secret that exists; an AccessSecretVersionRequest for getSecretVersion, a DeleteSecretRequest for deleteSecret and a ListSecretsRequest for listSecrets. The project option and the CamelGoogleSecretManagerSecretId and CamelGoogleSecretManagerVersionId headers are then not used. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | **Autowired** The SecretManagerServiceClient to use for the calls. When not set, a single SecretManagerServiceClient in the registry is used, otherwise the endpoint creates one with the serviceAccountKey or the Application Default Credentials and closes it when it stops. A client that is set or autowired is not closed by the endpoint. |  | SecretManagerServiceClient |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-secret-manager.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Google Secret Manager component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleSecretManagerOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-google-secret-manager/latest/org/apache/camel/component/google/secret/manager/GoogleSecretManagerConstants.html#OPERATION) | 
The operation that the producer performs. It overrides the operation option.

Enum values:

-   createSecret
    
-   getSecretVersion
    
-   deleteSecret
    
-   listSecrets
    





 |  | GoogleSecretManagerOperations |
| **CamelGoogleSecretManagerSecretId** (producer) Constant: [`SECRET_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-secret-manager/latest/org/apache/camel/component/google/secret/manager/GoogleSecretManagerConstants.html#SECRET_ID) | The ID of the secret, such as my-secret, without the projects/{project}/secrets/ prefix. createSecret, getSecretVersion and deleteSecret need it, unless pojoRequest=true. An ID has at most 255 characters: letters, digits, hyphens and underscores. createSecret fails if a secret with this ID exists already. |  | String |
| **CamelGoogleSecretManagerVersionId** (producer) Constant: [`VERSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-secret-manager/latest/org/apache/camel/component/google/secret/manager/GoogleSecretManagerConstants.html#VERSION_ID) | The version of the secret that getSecretVersion reads: a version number, such as 1, or the latest alias, which is the most recently created version. Not used when pojoRequest=true. | latest | String |

## Message Body

The message body at each side of the Google Secret Manager component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The value of the secret for createSecret, the default operation, as text: bytes, a stream or a file are read as text, a Map or a POJO is stored as its toString(), so marshal it first, and no body fails before the secret is created. The other operations take the secret id from the CamelGoogleSecretManagerSecretId header. With pojoRequest=true the body is the request of the Google SDK for the operation: for createSecret a CreateSecretRequest, which creates the secret without a version, or an AddSecretVersionRequest, which adds a version to a secret that exists.

-   With `operation=getSecretVersion`: `any`
    
-   With `operation=deleteSecret`: `any`
    
-   With `operation=listSecrets`: `any`
    
-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | 

The SecretVersion of the Google SDK that createSecret added, or with pojoRequest=true and a CreateSecretRequest the Secret it created. The value of the secret as text for getSecretVersion: unmarshal a JSON secret to read its fields. A ListSecretsPagedResponse for listSecrets, whose iterateAll() gives the Secrets; deleteSecret leaves the body unchanged.

-   With `operation=getSecretVersion`: `text` (`java.lang.String`)
    
-   With `operation=deleteSecret`: `unchanged`
    
-   With `operation=listSecrets`: `pojo`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).