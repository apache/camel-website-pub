# Azure Key Vault

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Keep passwords and other secrets in Azure Key Vault, and use them in your application.

-   **Category**: Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-key-vault.md), [Quarkus](../../camel-quarkus/next/reference/extensions/azure-key-vault.md) (JVM and native)
-   **Secrets**: [`clientSecret`](#_endpoint_query_option_clientSecret), [`clientId`](#_endpoint_query_option_clientId)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run azure key-vault` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-key-vault</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-key-vault-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-azure-key-vault</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-key-vault` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

## Use a Secret

Most applications only need to read a secret. For this, write a placeholder with `azure:` and the name of the secret, and no route has to do anything:

```properties
camel.vault.azure.azureIdentityEnabled = true
camel.vault.azure.vaultName = shop-secrets

db.user = {{azure:orders-db#username}}
db.password = {{azure:orders-db#password}}
```

The secret `orders-db` is JSON here, and the name of the field is after the `#`. Without the `#`, you get the whole secret. A placeholder works in your routes too.

To keep an old version, put its ID at the end, such as `{{azure:orders-db#password@bf9b4f4b8e6343fda73c3e2d3748b451}}`.

Your user or the identity needs the role _Key Vault Secrets User_. This login, with `camel.vault.azure`, is only for the placeholders. The routes below need the one of the component.

[Secrets and Vaults](../../manual/vaults.md) has the rest: a login with a client secret, default values, and what happens when Azure does not answer.

With Spring Boot, set `camel.component.azure-key-vault.early-resolve-properties=true` to use secrets also for the settings of Spring Boot itself, such as `spring.datasource.password`.

## When a Secret Changes

Camel reads a secret once, when it starts. To get the new value when somebody changes it, let Key Vault tell Camel. Its events go to Event Hubs, and Camel reads them from there:

```properties
camel.vault.azure.refreshEnabled = true
camel.vault.azure.refreshPeriod = 60000
camel.vault.azure.eventhubConnectionString = {{env:EVENTHUB_CONNECTION}}
camel.vault.azure.blobAccountName = myaccount
camel.vault.azure.blobContainerName = checkpoints
camel.vault.azure.blobAccessKey = {{env:BLOB_ACCESS_KEY}}
```

When one of your secrets has a new version, Camel starts the routes again with the new value, after one minute at most. In the blob container, it writes down which events it has seen.

> **Caution**
> Azure Identity does not work for Event Hubs and Blob Storage here. You need the connection string and the access key.

See [When a reload fails](../../manual/vaults.md#_when_a_reload_fails), too.

### Set Up the Events

These commands create what you need, in the resource group `shop`, for the vault `shop-secrets`:

```bash
# where Camel writes down which events it has seen
az storage account create --resource-group shop --name myaccount
az storage container create --account-name myaccount --name checkpoints

# where the events go
az eventhubs namespace create --resource-group shop --name shop-events
az eventhubs eventhub create --resource-group shop \
  --namespace-name shop-events --name secrets
az eventhubs eventhub authorization-rule create --resource-group shop \
  --namespace-name shop-events --eventhub-name secrets \
  --name camel --rights Listen

# send an event when a secret gets a new version
az eventgrid event-subscription create --name secrets-to-camel \
  --source-resource-id $(az keyvault show --name shop-secrets --query id -o tsv) \
  --included-event-types Microsoft.KeyVault.SecretNewVersionCreated \
  --endpoint-type eventhub \
  --endpoint $(az eventhubs eventhub show --resource-group shop \
      --namespace-name shop-events --name secrets --query id -o tsv)
```

And these two print the values for your settings:

```bash
az eventhubs eventhub authorization-rule keys list --resource-group shop \
  --namespace-name shop-events --eventhub-name secrets --name camel \
  --query primaryConnectionString -o tsv
az storage account keys list --account-name myaccount --query "[0].value" -o tsv
```

## Work with Secrets in a Route

This route reads a secret, when the name is only known while the route runs:

**Java**

```java
from("direct:readSecret")
    .setHeader("CamelAzureKeyVaultSecretName", simple("${header.shop}-db"))
    .to("azure-key-vault:shop-secrets?operation=getSecret")
    .unmarshal().json()
    .log("The user is ${body[username]}");
```

**XML**

```xml
<route>
  <from uri="direct:readSecret"/>
  <setHeader name="CamelAzureKeyVaultSecretName">
    <simple>${header.shop}-db</simple>
  </setHeader>
  <to uri="azure-key-vault:shop-secrets?operation=getSecret"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="The user is ${body[username]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:readSecret
      steps:
        - setHeader:
            name: CamelAzureKeyVaultSecretName
            expression:
              simple:
                expression: "${header.shop}-db"
        - to:
            uri: azure-key-vault:shop-secrets
            parameters:
              operation: getSecret
        - unmarshal:
            json: {}
        - log:
            message: "The user is ${body[username]}"
```

After the colon, you have the name of the vault. The body is the secret, as a text.

> **Caution**
> The secret is now in your message. Do not log the body, and do not send it on.

This one stores a secret. The body is its value, and a `Map` or an object is stored as JSON:

**Java**

```java
from("direct:createSecret")
    .setHeader("CamelAzureKeyVaultSecretName", constant("hamburg-db"))
    .setBody(constant("{\"username\": \"shop\", \"password\": \"changeit\"}"))
    .to("azure-key-vault:shop-secrets?operation=createSecret");
```

**XML**

```xml
<route>
  <from uri="direct:createSecret"/>
  <setHeader name="CamelAzureKeyVaultSecretName">
    <constant>hamburg-db</constant>
  </setHeader>
  <setBody>
    <constant>{"username": "shop", "password": "changeit"}</constant>
  </setBody>
  <to uri="azure-key-vault:shop-secrets?operation=createSecret"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createSecret
      steps:
        - setHeader:
            name: CamelAzureKeyVaultSecretName
            expression:
              constant:
                expression: hamburg-db
        - setBody:
            expression:
              constant:
                expression: '{"username": "shop", "password": "changeit"}'
        - to:
            uri: azure-key-vault:shop-secrets
            parameters:
              operation: createSecret
```

When there is a secret with this name already, it gets a new version. The names can have only letters, digits and hyphens.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAzureKeyVaultProducerOperation`. All of them except `updateSecretProperties` need the name of the secret, in the header `CamelAzureKeyVaultSecretName`.

  
| Operation | What it does | Body afterwards |
| --- | --- | --- |
| `createSecret` | Stores the body as a secret, or as a new version. This is the default | `KeyVaultSecret` |
| `getSecret` | Reads the newest version | The value, as a text |
| `updateSecretProperties` | Changes the tags, or the dates from and until when the secret is valid. They are in the header `CamelAzureKeyVaultSecretProperties`, as the `SecretProperties` of the Azure library | `SecretProperties` |
| `deleteSecret` | Deletes the secret, and waits until this is done | `DeletedSecret` |
| `purgeDeletedSecret` | Removes a deleted secret for good | Nothing new |

Azure keeps a deleted secret for some time, 90 days by default. Until then, you can bring it back in the portal, but you cannot create another one with this name.

## Login

Tell Camel to log in the same way as the Azure command line:

```properties
camel.component.azure-key-vault.credential-type = AZURE_IDENTITY
```

This works on your own machine after `az login`, and in Azure with the managed identity of the place where it runs. Your user or the identity needs the role _Key Vault Secrets User_ to read, and _Key Vault Secrets Officer_ to change secrets. The role _Owner_ is not enough.

Without this line, Camel wants the `clientId`, `clientSecret` and `tenantId` of an application.

> **Note**
> Some older vaults do not work with roles, but with _access policies_. There, give your user or the identity the permission with `az keyvault set-policy`.

See [Login](azure-summary.md#_login) on the Azure page for the details.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like Azure. It needs Docker:

```bash
camel infra run azure key-vault
```

The server has no HTTPS, and the Azure library wants it. So you need a client that leaves it out:

_Java-only: the client is an object of the Azure library_

```java
import java.time.OffsetDateTime;

import com.azure.core.credential.AccessToken;
import com.azure.core.http.HttpPipelineCallContext;
import com.azure.core.http.policy.HttpPipelineSyncPolicy;
import com.azure.security.keyvault.secrets.SecretClient;
import com.azure.security.keyvault.secrets.SecretClientBuilder;
import org.apache.camel.BindToRegistry;
import reactor.core.publisher.Mono;

public class LocalVault {

    @BindToRegistry
    public SecretClient vault() {
        return new SecretClientBuilder()
            .vaultUrl("https://localhost:4577/devstoreaccount1-keyvault")
            .credential(request -> Mono.just(
                new AccessToken("local", OffsetDateTime.now().plusDays(1))))
            .disableChallengeResourceVerification()
            .addPolicy(new PlainHttp())
            .buildClient();
    }

    static class PlainHttp extends HttpPipelineSyncPolicy {
        @Override
        protected void beforeSendingRequest(HttpPipelineCallContext context) {
            String url = context.getHttpRequest().getUrl().toString();
            context.getHttpRequest().setUrl(url.replace("https:", "http:"));
        }
    }
}
```

Run it together with your route: `camel run LocalVault.java secrets.camel.yaml`. Any name of a vault works then.

This is only for the routes that work with secrets. A placeholder such as `{{azure:orders-db}}` always asks Azure. To try your application without Azure, write the value into `application-dev.properties` instead.

## Your Own Client

When there is exactly one `SecretClient` in the registry, Camel uses it, and none of the options for the login. See [Your Own Client](azure-summary.md#_your_own_client) on the Azure page.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure Key Vault endpoint is configured using URI syntax:

```
azure-key-vault:vaultName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **vaultName** (producer) | **Required** The name of the key vault. The endpoint builds the vault URL from it with the vault.azure.net domain of the Azure public cloud. Not used to connect when the secretClient option is set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **credentialType** (common) | 
How the endpoint authenticates when it creates the SecretClient. CLIENT\_SECRET uses the clientId, clientSecret and tenantId options. AZURE\_IDENTITY uses the DefaultAzureCredential of the Azure Identity library, which tries environment variables, workload identity, managed identity and developer tools such as the Azure CLI. Not used when the secretClient option is set.

Enum values:

-   CLIENT\_SECRET
    
-   AZURE\_IDENTITY
    





 | CLIENT\_SECRET | CredentialType |
| **operation** (producer) | 

The operation that the producer performs. The CamelAzureKeyVaultProducerOperation header replaces this option. Every operation except updateSecretProperties takes the name of the secret from the CamelAzureKeyVaultSecretName header.

Enum values:

-   createSecret
    
-   getSecret
    
-   updateSecretProperties
    
-   deleteSecret
    
-   purgeDeletedSecret
    





 | createSecret | KeyVaultOperation |
| **secretClient** (producer) | **Autowired** To use a custom com.azure.security.keyvault.secrets.SecretClient. When this option is set, the client decides the vault and the credentials, and the vaultName, credentialType, clientId, clientSecret and tenantId options are not used to connect. |  | SecretClient |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **clientId** (security) | The client ID (application ID) of the Microsoft Entra application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |
| **clientSecret** (security) | The client secret of the Microsoft Entra application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |
| **tenantId** (security) | The ID of the Microsoft Entra tenant (directory) of the application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-key-vault.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that each endpoint of the component starts from, as a copy. The options of the endpoint replace its values. |  | KeyVaultConfiguration |
| **credentialType** (common) | 
How the endpoint authenticates when it creates the SecretClient. CLIENT\_SECRET uses the clientId, clientSecret and tenantId options. AZURE\_IDENTITY uses the DefaultAzureCredential of the Azure Identity library, which tries environment variables, workload identity, managed identity and developer tools such as the Azure CLI. Not used when the secretClient option is set.

Enum values:

-   CLIENT\_SECRET
    
-   AZURE\_IDENTITY
    





 | CLIENT\_SECRET | CredentialType |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 

The operation that the producer performs. The CamelAzureKeyVaultProducerOperation header replaces this option. Every operation except updateSecretProperties takes the name of the secret from the CamelAzureKeyVaultSecretName header.

Enum values:

-   createSecret
    
-   getSecret
    
-   updateSecretProperties
    
-   deleteSecret
    
-   purgeDeletedSecret
    





 | createSecret | KeyVaultOperation |
| **secretClient** (producer) | **Autowired** To use a custom com.azure.security.keyvault.secrets.SecretClient. When this option is set, the client decides the vault and the credentials, and the vaultName, credentialType, clientId, clientSecret and tenantId options are not used to connect. |  | SecretClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientId** (security) | The client ID (application ID) of the Microsoft Entra application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |
| **clientSecret** (security) | The client secret of the Microsoft Entra application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |
| **tenantId** (security) | The ID of the Microsoft Entra tenant (directory) of the application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |

## Message Headers

The Azure Key Vault component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureKeyVaultProducerOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-azure-key-vault/latest/org/apache/camel/component/azure/key/vault/KeyVaultConstants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   createSecret
    
-   getSecret
    
-   updateSecretProperties
    
-   deleteSecret
    
-   purgeDeletedSecret
    





 |  | KeyVaultOperation |
| **CamelAzureKeyVaultSecretName** (producer) Constant: [`SECRET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-key-vault/latest/org/apache/camel/component/azure/key/vault/KeyVaultConstants.html#SECRET_NAME) | The name of the secret, required by every operation except updateSecretProperties. createSecret adds a new version when the secret already exists, and getSecret returns the value of the latest version. |  | String |
| **CamelAzureKeyVaultSecretProperties** (producer) Constant: [`SECRET_PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-azure-key-vault/latest/org/apache/camel/component/azure/key/vault/KeyVaultConstants.html#SECRET_PROPERTIES) | The SecretProperties for updateSecretProperties, which requires this header. Its name and its version select the secret. Only the attributes that are set in it, such as enabled, expiresOn, notBefore, contentType and tags, are changed, and the value of the secret is not. |  | SecretProperties |

## Message Body

The message body at each side of the Azure Key Vault component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo` | 
The value of the secret for createSecret, the default: text, bytes, a stream or a file is read as text, and a Map, a List or a POJO is stored as JSON, of which the azure properties function can read a field. No body fails. The name of the secret is in the CamelAzureKeyVaultSecretName header, and updateSecretProperties takes the SecretProperties from the CamelAzureKeyVaultSecretProperties header: the other operations do not use the body.

-   With `operation=getSecret`: `any`
    
-   With `operation=updateSecretProperties`: `any`
    
-   With `operation=deleteSecret`: `any`
    
-   With `operation=purgeDeletedSecret`: `any`
    





 |
| **Producer output** | `pojo` (`com.azure.security.keyvault.secrets.models.KeyVaultSecret`) | 

The KeyVaultSecret of the SDK for createSecret, the default; the value of the secret as text for getSecret; the SecretProperties for updateSecretProperties; the DeletedSecret for deleteSecret, which waits until the secret is deleted, with the recovery id and the dates of the deletion and of the scheduled purge.

-   With `operation=getSecret`: `text` (`java.lang.String`)
    
-   With `operation=updateSecretProperties`: `pojo` (`com.azure.security.keyvault.secrets.models.SecretProperties`)
    
-   With `operation=deleteSecret`: `pojo` (`com.azure.security.keyvault.secrets.models.DeletedSecret`)
    
-   With `operation=purgeDeletedSecret`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).