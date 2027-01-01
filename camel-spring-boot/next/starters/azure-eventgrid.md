# Azure Event Grid

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send events to Azure Event Grid topics.

## What’s inside

-   [Azure Event Grid component](../../../components/next/azure-eventgrid-component.md), URI syntax: `azure-eventgrid:topicEndpoint`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-eventgrid-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 9 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.azure-eventgrid.access-key | The access key of the Event Grid topic, for credentialType ACCESS\_KEY. The azureKeyCredential option replaces it, and it is not used when the tokenCredential option is set. |  | String |
| camel.component.azure-eventgrid.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.azure-eventgrid.azure-key-credential | The access key of the Event Grid topic as a com.azure.core.credential.AzureKeyCredential, for credentialType ACCESS\_KEY. It replaces the accessKey option, and it is not used when the tokenCredential option is set. The option is a com.azure.core.credential.AzureKeyCredential type. |  | AzureKeyCredential |
| camel.component.azure-eventgrid.configuration | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. The option is a org.apache.camel.component.azure.eventgrid.EventGridConfiguration type. |  | EventGridConfiguration |
| camel.component.azure-eventgrid.credential-type | How the producer authenticates: ACCESS\_KEY with the azureKeyCredential or accessKey option, TOKEN\_CREDENTIAL with the tokenCredential option, or AZURE\_IDENTITY with a DefaultAzureCredential of the Azure Identity library (the tokenCredential option when it is set, otherwise a new one). With tokenCredential set and this option left at ACCESS\_KEY, Camel uses AZURE\_IDENTITY for a DefaultAzureCredential and TOKEN\_CREDENTIAL for any other credential. With only accessKey or azureKeyCredential set, Camel uses ACCESS\_KEY, unless this option is set to AZURE\_IDENTITY or TOKEN\_CREDENTIAL: then the access key is not used. | access-key | CredentialType |
| camel.component.azure-eventgrid.enabled | Whether to enable auto configuration of the azure-eventgrid component. This is enabled by default. |  | Boolean |
| camel.component.azure-eventgrid.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.azure-eventgrid.publisher-client | To use a custom com.azure.messaging.eventgrid.EventGridPublisherClient for CloudEvents. When it is set or autowired, the topicEndpoint and the credential options are not used. The option is a com.azure.messaging.eventgrid.EventGridPublisherClient<com.azure.core.models.CloudEvent> type. |  | CloudEvent> |
| camel.component.azure-eventgrid.token-credential | The com.azure.core.credential.TokenCredential that authenticates the producer with Microsoft Entra ID, such as a DefaultAzureCredential built with a managed identity client id or a tenant id; this instance is used as it is, also with credentialType AZURE\_IDENTITY. When it is set, the accessKey and azureKeyCredential options are not used. The option is a com.azure.core.credential.TokenCredential type. |  | TokenCredential |