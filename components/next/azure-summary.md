# Azure

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel has components for 11 services of [Microsoft Azure](https://azure.microsoft.com/). Nearly all of them can log in the same way, which is explained here.

## Which One

 
| You want to | Component |
| --- | --- |
| **Messages and events** |
| Work through messages one by one, with topics, sessions and a dead letter queue | [Service Bus](azure-servicebus-component.md) |
| Work through messages with a simple and cheap queue | [Storage Queue](azure-storage-queue-component.md) |
| Read and write a stream of events | [Event Hubs](azure-eventhubs-component.md) |
| Tell other systems that something has happened | [Event Grid](azure-eventgrid-component.md) |
| Send data of a device | [IoT Hub](azure-iothub-component.md) |
| **Files and data** |
| Read and write files in a container | [Storage Blob](azure-storage-blob-component.md) |
| Read and write files in folders, for analysis | [Storage Data Lake](azure-storage-datalake-component.md) |
| Read and write files on a file share | [Files](azure-files-component.md) |
| Read and write items of a Cosmos DB container | [Cosmos DB](azure-cosmosdb-component.md) |
| **Security and functions** |
| Keep passwords out of your routes | [Key Vault](azure-key-vault-component.md) |
| Call a function, or manage function apps | [Functions](azure-functions-component.md) |

For some services, you use a component that is not only for Azure:

-   Event Hubs also understands Kafka. Use [Kafka](kafka-component.md) when you have Kafka clients already.
    
-   Use [SQL](sql-component.md) for Azure SQL and the databases for PostgreSQL and MySQL.
    
-   Use [LangChain4j Agent](langchain4j-agent-component.md) with `provider=azure-openai` for Azure OpenAI.
    

## Login

All components except IoT Hub have the option `credentialType`, and the default is **not** the same everywhere. So set it. In most cases, this is the right way:

```properties
camel.component.azure-storage-queue.credential-type = AZURE_IDENTITY
```

It works the same as the Azure command line, so there is no secret in your application:

 
| Where it runs | What to do |
| --- | --- |
| On your machine | Run `az login` once |
| On App Service, Container Apps, Functions or a virtual machine | Turn on the managed identity. When you have made the identity yourself (_user-assigned_), set its client ID in the environment variable `AZURE_CLIENT_ID` |
| On AKS | Use [Workload Identity](https://learn.microsoft.com/azure/aks/workload-identity-overview), which gives an identity to the Kubernetes service account of the pod |
| Somewhere else | Make an app registration in Microsoft Entra ID, and set the environment variables `AZURE_TENANT_ID`, `AZURE_CLIENT_ID` and `AZURE_CLIENT_SECRET` |

When there is more than one, Azure takes the first that it finds, in [this order](https://learn.microsoft.com/azure/developer/java/sdk/authentication/credential-chains). The environment variables are the first.

### Roles and Defaults

The identity needs a role that is about the **data**. _Owner_ and _Contributor_ are only for managing the service, and the calls then fail with the status 403. A new role can take some minutes until it works.

  
| Component | Role | Login when you do not set `credentialType` |
| --- | --- | --- |
| Storage Blob | _Storage Blob Data Contributor_ | `AZURE_IDENTITY`, or the key or SAS token when you set one |
| Storage Queue | _Storage Queue Data Contributor_ | Access key |
| Storage Data Lake | _Storage Blob Data Contributor_ | Client secret |
| Files | _Storage File Data Privileged Contributor_ | Access key |
| Service Bus | _Azure Service Bus Data Sender_ or _Receiver_ | Connection string |
| Event Hubs | _Azure Event Hubs Data Sender_ or _Receiver_ | Connection string |
| Event Grid | _EventGrid Data Sender_ | Access key |
| Cosmos DB | _Cosmos DB Built-in Data Contributor_. You assign it with `az cosmosdb sql role assignment create`, and not in the portal | Access key |
| Key Vault | _Key Vault Secrets User_ to read, _Key Vault Secrets Officer_ to write | Client secret |
| Functions | _Website Contributor_ to manage function apps. To call a function, you use its key | `AZURE_IDENTITY` |
| IoT Hub | It has no such login. Use the connection string of the device | Connection string |

### Login With a Secret

With an access key, a connection string or a client secret, everybody who knows it can log in. Keep it in a [vault](../../manual/vaults.md) or in an environment variable, and set it in `application.properties`:

```properties
camel.component.azure-storage-queue.access-key = {{env:AZURE_STORAGE_KEY}}
```

These secrets often have a plus sign in them. When you write one into an endpoint, put it in `RAW()`, such as `accessKey=RAW({{azure.key}})`. Otherwise, the plus sign becomes a space, and the login fails.

## Your Own Client

For settings that Camel does not have, such as a proxy, or how often to try again, make the client yourself. When there is exactly one in the registry, Camel uses it, and none of the login options. Only for Service Bus, you must [name the client in the endpoint](azure-servicebus-component.md#_custom_client_instance):

_Java-only: the client is an object of the Azure library_

```java
import com.azure.identity.DefaultAzureCredentialBuilder;
import com.azure.storage.blob.BlobServiceClient;
import com.azure.storage.blob.BlobServiceClientBuilder;
import com.azure.storage.common.policy.RequestRetryOptions;
import com.azure.storage.common.policy.RetryPolicyType;
import org.apache.camel.BindToRegistry;

public class MyAzure {

    @BindToRegistry
    public BlobServiceClient blobs() {
        return new BlobServiceClientBuilder()
            .endpoint("https://myaccount.blob.core.windows.net")
            .credential(new DefaultAzureCredentialBuilder().build())
            .retryOptions(new RequestRetryOptions(
                RetryPolicyType.EXPONENTIAL, 6, 30, null, null, null))
            .buildClient();
    }
}
```

## Try It Without an Account

The Camel CLI starts servers on your machine that behave like Azure. It needs Docker:

```bash
camel infra run azure storage-blob --background
```

You can start `cosmos-db`, `event-grid`, `event-hubs`, `functions`, `key-vault`, `service-bus`, `storage-blob`, `storage-datalake` and `storage-queue`. The pages of [Storage Blob](azure-storage-blob-component.md#_try_it_without_an_account) and [Storage Queue](azure-storage-queue-component.md#_try_it_without_an_account) show how your route connects to them. `camel infra stop azure` stops all servers that you have started.

> **Note**
> All of them except `storage-blob` use the port 4577. To run two at the same time, give the second one another port, such as `--port=4600`.