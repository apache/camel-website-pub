# IBM Secrets Manager

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The ibm-secrets-manager component that integrates [IBM Cloud Secrets Manager](https://www.ibm.com/products/secrets-manager).

-   **Category**: Cloud, Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.11
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ibm-secrets-manager.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ibm-secrets-manager.md) (JVM only)
-   **Secrets**: [`token`](#_endpoint_query_option_token)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ibm-secrets-manager</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ibm-secrets-manager-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ibm-secrets-manager</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ibm-secrets-manager` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
ibm-secrets-manager:label[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

## Functionalities

The component supports operations at the producer level. Specifically, it provides the following functionalities:

-   `createArbitrarySecret` - Creates a new arbitrary (string) secret
    
-   `createKVSecret` - Creates a new key-value secret
    
-   `getSecret` - Retrieves a secret by its ID
    
-   `deleteSecret` - Deletes a secret by its ID
    
-   `listSecrets` - Lists the secrets in the secrets manager instance: one page, of 200 secrets by default. The `CamelIbmSecretsManagerOffset` and `CamelIbmSecretsManagerLimit` headers select the page: add the limit to the offset for the next page, until the offset reaches the `getTotalCount()` of the response
    
-   `updateSecret` - Updates an existing secret (creates a new version)
    
-   `listSecretVersions` - Lists all versions of a specific secret
    

The payload of an arbitrary secret is the message body as text: bytes, a stream, a file, XML (a DOM node or a `Source`) or a `ByteBuffer` are read as text. A `Map`, a `List` or another object (POJO) is stored as JSON.

The data of a key-value secret is a `Map` of the keys and values (or a body that converts to a `Map`), or a JSON object, which can be text, bytes, a stream or a file.

`getSecret` gives the payload text of an arbitrary secret and the `Map` of a key-value secret. For the other secret types, such as `service_credentials`, `username_password`, `iam_credentials`, `imported_cert`, `public_cert` or `private_cert`, it gives the `Secret` of the IBM SDK, whose getters return the fields of the secret type, for example `getUsername()` and `getPassword()`. With the `CamelIbmSecretsManagerSecretVersion` header, `getSecret` gives that version of the secret (a version ID, or the alias `current` or `previous`) in the same way, with the `SecretVersion` of the IBM SDK for the other secret types.

`updateSecret` supports arbitrary and key-value secrets: it creates a new version with the payload of the `CamelIbmSecretsManagerSecretPayload` header or the message body for an arbitrary secret, and with the data of the `CamelIbmSecretsManagerSecretData` header or the message body for a key-value secret. It fails for the other secret types.

## Examples

### Producer Operations

#### Create an Arbitrary Secret

**Java**

```java
from("direct:createArbitrarySecret")
    .setHeader("CamelIbmSecretsManagerSecretName", constant("my-secret"))
    .setBody(constant("my-secret-value"))
    .to("ibm-secrets-manager://label?operation=createArbitrarySecret&token={{token}}&serviceUrl={{serviceUrl}}");
```

**XML**

```xml
<route>
  <from uri="direct:createArbitrarySecret"/>
  <setHeader name="CamelIbmSecretsManagerSecretName">
    <constant>my-secret</constant>
  </setHeader>
  <setBody>
    <constant>my-secret-value</constant>
  </setBody>
  <to uri="ibm-secrets-manager://label?operation=createArbitrarySecret&amp;token={{token}}&amp;serviceUrl={{serviceUrl}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createArbitrarySecret
      steps:
        - setHeader:
            name: CamelIbmSecretsManagerSecretName
            expression:
              constant:
                expression: my-secret
        - setBody:
            expression:
              constant:
                expression: my-secret-value
        - to:
            uri: ibm-secrets-manager://label
            parameters:
              operation: createArbitrarySecret
              token: "{{token}}"
              serviceUrl: "{{serviceUrl}}"
```

#### Create a Key-Value Secret

The keys and values can be given as a JSON object:

**Java**

```java
from("direct:createKVSecret")
    .setHeader("CamelIbmSecretsManagerSecretName", constant("database-creds"))
    .setBody(constant("{\"username\": \"admin\", \"password\": \"secret123\"}"))
    .to("ibm-secrets-manager://label?operation=createKVSecret&token={{token}}&serviceUrl={{serviceUrl}}");
```

**XML**

```xml
<route>
  <from uri="direct:createKVSecret"/>
  <setHeader name="CamelIbmSecretsManagerSecretName">
    <constant>database-creds</constant>
  </setHeader>
  <setBody>
    <constant>{"username": "admin", "password": "secret123"}</constant>
  </setBody>
  <to uri="ibm-secrets-manager://label?operation=createKVSecret&amp;token={{token}}&amp;serviceUrl={{serviceUrl}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createKVSecret
      steps:
        - setHeader:
            name: CamelIbmSecretsManagerSecretName
            expression:
              constant:
                expression: database-creds
        - setBody:
            expression:
              constant:
                expression: '{"username": "admin", "password": "secret123"}'
        - to:
            uri: ibm-secrets-manager://label
            parameters:
              operation: createKVSecret
              token: "{{token}}"
              serviceUrl: "{{serviceUrl}}"
```

or as a `Map`:

```java
from("direct:createKVSecret")
    .setHeader("CamelIbmSecretsManagerSecretName", constant("database-creds"))
    .process(exchange -> {
        Map<String, Object> data = new HashMap<>();
        data.put("username", "admin");
        data.put("password", "secret123");
        exchange.getMessage().setBody(data);
    })
    .to("ibm-secrets-manager://label?operation=createKVSecret&token={{token}}&serviceUrl={{serviceUrl}}");
```

#### Get a Secret

**Java**

```java
from("direct:getSecret")
    .setHeader("CamelIbmSecretsManagerSecretId", constant("secret-id-here"))
    .to("ibm-secrets-manager://label?operation=getSecret&token={{token}}&serviceUrl={{serviceUrl}}");
```

**XML**

```xml
<route>
  <from uri="direct:getSecret"/>
  <setHeader name="CamelIbmSecretsManagerSecretId">
    <constant>secret-id-here</constant>
  </setHeader>
  <to uri="ibm-secrets-manager://label?operation=getSecret&amp;token={{token}}&amp;serviceUrl={{serviceUrl}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getSecret
      steps:
        - setHeader:
            name: CamelIbmSecretsManagerSecretId
            expression:
              constant:
                expression: secret-id-here
        - to:
            uri: ibm-secrets-manager://label
            parameters:
              operation: getSecret
              token: "{{token}}"
              serviceUrl: "{{serviceUrl}}"
```

#### Update a Secret

**Java**

```java
from("direct:updateSecret")
    .setHeader("CamelIbmSecretsManagerSecretId", constant("secret-id-here"))
    .setBody(constant("new-secret-value"))
    .to("ibm-secrets-manager://label?operation=updateSecret&token={{token}}&serviceUrl={{serviceUrl}}");
```

**XML**

```xml
<route>
  <from uri="direct:updateSecret"/>
  <setHeader name="CamelIbmSecretsManagerSecretId">
    <constant>secret-id-here</constant>
  </setHeader>
  <setBody>
    <constant>new-secret-value</constant>
  </setBody>
  <to uri="ibm-secrets-manager://label?operation=updateSecret&amp;token={{token}}&amp;serviceUrl={{serviceUrl}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:updateSecret
      steps:
        - setHeader:
            name: CamelIbmSecretsManagerSecretId
            expression:
              constant:
                expression: secret-id-here
        - setBody:
            expression:
              constant:
                expression: new-secret-value
        - to:
            uri: ibm-secrets-manager://label
            parameters:
              operation: updateSecret
              token: "{{token}}"
              serviceUrl: "{{serviceUrl}}"
```

#### List All Secrets

**Java**

```java
from("direct:listSecrets")
    .to("ibm-secrets-manager://label?operation=listSecrets&token={{token}}&serviceUrl={{serviceUrl}}");
```

**XML**

```xml
<route>
  <from uri="direct:listSecrets"/>
  <to uri="ibm-secrets-manager://label?operation=listSecrets&amp;token={{token}}&amp;serviceUrl={{serviceUrl}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listSecrets
      steps:
        - to:
            uri: ibm-secrets-manager://label
            parameters:
              operation: listSecrets
              token: "{{token}}"
              serviceUrl: "{{serviceUrl}}"
```

#### List Secret Versions

**Java**

```java
from("direct:listSecretVersions")
    .setHeader("CamelIbmSecretsManagerSecretId", constant("secret-id-here"))
    .to("ibm-secrets-manager://label?operation=listSecretVersions&token={{token}}&serviceUrl={{serviceUrl}}");
```

**XML**

```xml
<route>
  <from uri="direct:listSecretVersions"/>
  <setHeader name="CamelIbmSecretsManagerSecretId">
    <constant>secret-id-here</constant>
  </setHeader>
  <to uri="ibm-secrets-manager://label?operation=listSecretVersions&amp;token={{token}}&amp;serviceUrl={{serviceUrl}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listSecretVersions
      steps:
        - setHeader:
            name: CamelIbmSecretsManagerSecretId
            expression:
              constant:
                expression: secret-id-here
        - to:
            uri: ibm-secrets-manager://label
            parameters:
              operation: listSecretVersions
              token: "{{token}}"
              serviceUrl: "{{serviceUrl}}"
```

#### Delete a Secret

**Java**

```java
from("direct:deleteSecret")
    .setHeader("CamelIbmSecretsManagerSecretId", constant("secret-id-here"))
    .to("ibm-secrets-manager://label?operation=deleteSecret&token={{token}}&serviceUrl={{serviceUrl}}");
```

**XML**

```xml
<route>
  <from uri="direct:deleteSecret"/>
  <setHeader name="CamelIbmSecretsManagerSecretId">
    <constant>secret-id-here</constant>
  </setHeader>
  <to uri="ibm-secrets-manager://label?operation=deleteSecret&amp;token={{token}}&amp;serviceUrl={{serviceUrl}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deleteSecret
      steps:
        - setHeader:
            name: CamelIbmSecretsManagerSecretId
            expression:
              constant:
                expression: secret-id-here
        - to:
            uri: ibm-secrets-manager://label
            parameters:
              operation: deleteSecret
              token: "{{token}}"
              serviceUrl: "{{serviceUrl}}"
```

### Using IBM Secrets Manager Vault Property Function

To use this function, you’ll need to provide credentials for IBM Secrets Manager vault as environment variables:

```bash
export CAMEL_VAULT_IBM_TOKEN=token
export CAMEL_VAULT_IBM_SERVICE_URL=serviceUrl
```

You can also configure the credentials in the `application.properties` file such as:

```properties
camel.vault.ibm.token = token
camel.vault.ibm.serviceUrl = serviceUrl
```

> **Note**
> if you’re running the application on a Kubernetes based cloud platform, you can initialize the environment variables from a Secret or Configmap to enhance security. You can also enhance security by [setting a Secret property placeholder](../../manual/using-propertyplaceholder.md#_resolving_property_placeholders_on_cloud) which will be initialized at application runtime only.

> **Note**
> `camel.vault.ibm` configuration only applies to the IBM Secrets Manager Vault properties function (E.g when resolving properties). When using the `operation` option to create, get, list secrets etc., you should provide the `token` and `serviceUrl` options.

At this point, you’ll be able to reference a property in the following way:

**Java**

```java
from("direct:start")
    .to("{{ibm:default:route}}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <to uri="{{ibm:default:route}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{ibm:default:route}}"
```

Where route will be the name of the secret stored in the IBM Secrets Manager Vault instance, in the 'default' secret group. The secret group can be omitted, such as `{{ibm:route}}`, and then the secret is looked up in the 'default' secret group.

You could specify a default value in case the secret is not present on IBM Secrets Manager Vault instance:

**Java**

```java
from("direct:start")
    .to("{{ibm:default:route:default}}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <to uri="{{ibm:default:route:default}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{ibm:default:route:default}}"
```

In this case, if the secret doesn’t exist in the 'default' secret group, the property will fall back to "default" as value.

Also, you are able to get a particular field of the secret, if you have, for example, a secret named database of this form:

```bash
{
  "username": "admin",
  "password": "password123",
  "engine": "postgres",
  "host": "127.0.0.1",
  "port": "3128",
  "dbname": "db"
}
```

You’re able to do get single secret value in your route, in the 'default' secret group, like for example:

**Java**

```java
from("direct:start")
    .log("Username is {{ibm:default:database#username}}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <log message="Username is {{ibm:default:database#username}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Username is {{ibm:default:database#username}}"
```

Or re-use the property as part of an endpoint.

You could specify a default value in case the particular field of secret is not present on IBM Secrets Manager Vault instance, in the 'secret' engine:

**Java**

```java
from("direct:start")
    .log("Username is {{ibm:default:database#username:admin}}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <log message="Username is {{ibm:default:database#username:admin}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Username is {{ibm:default:database#username:admin}}"
```

In this case, if the secret doesn’t exist or the secret exists (in the 'default' secret group) but the username field is not part of the secret, the property will fall back to "admin" as value.

There is also the syntax to get a particular version of the secret for both the approaches, with field/default value specified or only with secret:

**Java**

```java
from("direct:start")
    .to("{{ibm:default:route@2}}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <to uri="{{ibm:default:route@2}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{ibm:default:route@2}}"
```

This approach will return the RAW route secret with version '2', in the 'default' secret group.

**Java**

```java
from("direct:start")
    .to("{{ibm:default:route:default@2}}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <to uri="{{ibm:default:route:default@2}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{ibm:default:route:default@2}}"
```

This approach will return the route secret value with version '2' or default value in case the secret doesn’t exist or the version doesn’t exist (in the 'default' secret group).

**Java**

```java
from("direct:start")
    .log("Username is {{ibm:default:database#username:admin@2}}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <log message="Username is {{ibm:default:database#username:admin@2}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Username is {{ibm:default:database#username:admin@2}}"
```

This approach will return the username field of the database secret with version '2' or admin in case the secret doesn’t exist or the version doesn’t exist (in the 'default' secret group).

The only requirement is adding the camel-ibm-secrets-manager jar to your Camel application.

### Automatic Camel context reloading on Secret Refresh

Being able to reload Camel context on a Secret Refresh could be done by specifying the IBM Event Streams credentials combined with the IBM Secrets Manager one (the same used for IBM Secrets Manager Property Function).

With Environment variables:

```bash
export CAMEL_VAULT_IBM_TOKEN=token
export CAMEL_VAULT_IBM_SERVICE_URL=serviceUrl
export CAMEL_VAULT_IBM_EVENTSTREAM_BOOTSTRAP_SERVERS=bootstrapServers
export CAMEL_VAULT_IBM_EVENTSTREAM_TOPIC=topic
export CAMEL_VAULT_IBM_EVENTSTREAM_USERNAME=token
export CAMEL_VAULT_IBM_EVENTSTREAM_PASSWORD=password
export CAMEL_VAULT_IBM_EVENTSTREAM_CONSUMER_GROUP_ID=groupId
export CAMEL_VAULT_IBM_EVENTSTREAM_CONSUMER_POLL_TIMEOUT=3000
```

or as plain Camel main properties:

```properties
camel.vault.ibm.token = token
camel.vault.ibm.serviceUrl = serviceUrl
camel.vault.ibm.eventStreamBootstrapServers = bootstrapServers
camel.vault.ibm.eventStreamTopic = topic
camel.vault.ibm.eventStreamUsername = token
camel.vault.ibm.eventStreamPassword = password
camel.vault.ibm.eventStreamGroupId = groupId
camel.vault.ibm.eventStreamConsumerPollTimeout=3000
```

To enable the automatic refresh, you’ll need additional properties to set:

```properties
camel.vault.ibm.refreshEnabled=true
camel.vault.ibm.secrets=Secret
camel.main.context-reload-enabled = true
```

where `camel.vault.ibm.refreshEnabled` will enable the automatic context reload and `camel.vault.ibm.secrets` is a regex representing the secrets we want to track for updates.

where `camel.vault.ibm.eventStreamBootstrapServers` is the comma-separated list of Bootstrap Servers for IBM Event Stream, `camel.vault.ibm.eventStreamTopic`, `camel.vault.ibm.eventStreamUsername`, `camel.vault.ibm.eventStreamPassword`, `camel.vault.ibm.eventStreamGroupId` and `camel.vault.ibm.eventStreamConsumerPollTimeout` are the IBM Event Stream parameters for connecting and consuming events related to Secrets.

Note that `camel.vault.ibm.secrets` is not mandatory: if not specified the task responsible for checking updates events will take into accounts or the properties with an `ibm:` prefix.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The IBM Secrets Manager endpoint is configured using URI syntax:

```
ibm-secrets-manager:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A free-form name of the endpoint, which only identifies it in the endpoint URI. The producer does not use it: it is neither the name nor a label of a secret. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation to perform, createArbitrarySecret by default. createArbitrarySecret and createKVSecret create a secret with the name of the CamelIbmSecretsManagerSecretName header; getSecret, updateSecret (which creates a new version of an arbitrary or kv secret), deleteSecret and listSecretVersions act on the secret of the CamelIbmSecretsManagerSecretId header; listSecrets lists the secrets of the instance. The CamelIbmSecretsManagerProducerOperation header overrides it.

Enum values:

-   createArbitrarySecret
    
-   createKVSecret
    
-   getSecret
    
-   deleteSecret
    
-   listSecrets
    
-   updateSecret
    
-   listSecretVersions
    





 |  | IBMSecretsManagerOperation |
| **serviceUrl** (producer) | The URL of the IBM Cloud Secrets Manager instance, such as [https://{instance-id}.{region}.secrets-manager.appdomain.cloud](https://{instance-id}.{region}.secrets-manager.appdomain.cloud). Creating the endpoint fails without it. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **token** (security) | The IBM Cloud API key to authenticate with. The IamAuthenticator of the IBM Cloud SDK exchanges it for an IAM access token. Creating the endpoint fails without it. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ibm-secrets-manager.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The IBM Secrets Manager component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIbmSecretsManagerProducerOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-ibm-secrets-manager/latest/org/apache/camel/component/ibm/secrets/manager/IBMSecretsManagerConstants.html#OPERATION) | 
The operation to perform, which overrides the operation option for this message.

Enum values:

-   createArbitrarySecret
    
-   createKVSecret
    
-   getSecret
    
-   deleteSecret
    
-   listSecrets
    
-   updateSecret
    
-   listSecretVersions
    





 |  | IBMSecretsManagerOperation |
| **CamelIbmSecretsManagerSecretName** (producer) Constant: [`SECRET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-secrets-manager/latest/org/apache/camel/component/ibm/secrets/manager/IBMSecretsManagerConstants.html#SECRET_NAME) | The name of the secret to create, required by createArbitrarySecret and createKVSecret. The secret is created in the default secret group. |  | String |
| **CamelIbmSecretsManagerSecretVersion** (producer) Constant: [`SECRET_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-ibm-secrets-manager/latest/org/apache/camel/component/ibm/secrets/manager/IBMSecretsManagerConstants.html#SECRET_VERSION) | The ID of the version of the secret for getSecret, or the alias current or previous. When it is not set, getSecret returns the current version of the secret. |  | String |
| **CamelIbmSecretsManagerSecretId** (producer) Constant: [`SECRET_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-secrets-manager/latest/org/apache/camel/component/ibm/secrets/manager/IBMSecretsManagerConstants.html#SECRET_ID) | The ID of the secret, required by getSecret, updateSecret, deleteSecret and listSecretVersions. |  | String |
| **CamelIbmSecretsManagerSecretPayload** (producer) Constant: [`SECRET_PAYLOAD`](https://javadoc.io/doc/org.apache.camel/camel-ibm-secrets-manager/latest/org/apache/camel/component/ibm/secrets/manager/IBMSecretsManagerConstants.html#SECRET_PAYLOAD) | The new payload of an arbitrary secret for updateSecret. When it is not set, the message body is the payload. |  | String |
| **CamelIbmSecretsManagerSecretData** (producer) Constant: [`SECRET_DATA`](https://javadoc.io/doc/org.apache.camel/camel-ibm-secrets-manager/latest/org/apache/camel/component/ibm/secrets/manager/IBMSecretsManagerConstants.html#SECRET_DATA) | The new keys and values of a kv secret for updateSecret, as a Map. When it is not set, the keys and values are taken from the message body. |  | Map |
| **CamelIbmSecretsManagerOffset** (producer) Constant: [`OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-ibm-secrets-manager/latest/org/apache/camel/component/ibm/secrets/manager/IBMSecretsManagerConstants.html#OFFSET) | The number of secrets to skip for listSecrets, to read a page after the first. To read the next page, add the limit to the offset; the total\_count of the response (getTotalCount() of the SecretMetadataPaginatedCollection) tells when there are no more secrets. |  | Long |
| **CamelIbmSecretsManagerLimit** (producer) Constant: [`LIMIT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-secrets-manager/latest/org/apache/camel/component/ibm/secrets/manager/IBMSecretsManagerConstants.html#LIMIT) | The number of secrets in the page listSecrets returns. When it is not set, the IBM Cloud Secrets Manager API returns 200 secrets. Use it with the offset header to read the next pages. |  | Long |

## Message Body

The message body at each side of the IBM Secrets Manager component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo` | 
The payload of the secret for createArbitrarySecret, the default operation, as text: bytes, a stream, a file or XML are read as text, a Map, a List or a POJO is stored as JSON, and no body fails. createKVSecret needs the keys and values as a Map or as a JSON object, which can be text, bytes, a stream or a file. updateSecret takes the same bodies for an arbitrary and a kv secret, unless the CamelIbmSecretsManagerSecretPayload or CamelIbmSecretsManagerSecretData header is set, and fails for the other secret types. The other operations take the secret id from a header.

-   With `operation=createKVSecret`: `map`, `text`, `bytes`, `stream` or `file`
    
-   With `operation=updateSecret`: `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo`
    
-   With `operation=getSecret`: `any`
    
-   With `operation=deleteSecret`: `any`
    
-   With `operation=listSecrets`: `any`
    
-   With `operation=listSecretVersions`: `any`
    





 |
| **Producer output** | `text` (`java.lang.String`) | 

The id of the new secret for createArbitrarySecret and createKVSecret. getSecret gives the payload text of an arbitrary secret, the Map of a kv secret, and the Secret of the IBM SDK for the other secret types, such as service credentials, username and password, IAM credentials or certificates. updateSecret gives the SecretVersion of the IBM SDK, the list operations the collection of the IBM SDK, and deleteSecret leaves the body unchanged.

-   With `operation=getSecret`: `text`, `map` or `pojo`
    
-   With `operation=deleteSecret`: `unchanged`
    
-   With `operation=listSecrets`: `pojo` (`com.ibm.cloud.secrets_manager_sdk.secrets_manager.v2.model.SecretMetadataPaginatedCollection`)
    
-   With `operation=updateSecret`: `pojo`
    
-   With `operation=listSecretVersions`: `pojo` (`com.ibm.cloud.secrets_manager_sdk.secrets_manager.v2.model.SecretVersionMetadataCollection`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).