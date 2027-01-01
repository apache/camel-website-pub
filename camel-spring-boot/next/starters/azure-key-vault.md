# Azure Key Vault

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create, get, update, delete and purge secrets in Azure Key Vault.

## What’s inside

-   [Azure Key Vault component](../../../components/next/azure-key-vault-component.md), URI syntax: `azure-key-vault:vaultName`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-key-vault-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 10 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.azure-key-vault.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.azure-key-vault.client-id | The client ID (application ID) of the Microsoft Entra application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |
| camel.component.azure-key-vault.client-secret | The client secret of the Microsoft Entra application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |
| camel.component.azure-key-vault.configuration | The configuration that each endpoint of the component starts from, as a copy. The options of the endpoint replace its values. The option is a org.apache.camel.component.azure.key.vault.KeyVaultConfiguration type. |  | KeyVaultConfiguration |
| camel.component.azure-key-vault.credential-type | How the endpoint authenticates when it creates the SecretClient. CLIENT\_SECRET uses the clientId, clientSecret and tenantId options. AZURE\_IDENTITY uses the DefaultAzureCredential of the Azure Identity library, which tries environment variables, workload identity, managed identity and developer tools such as the Azure CLI. Not used when the secretClient option is set. | client-secret | CredentialType |
| camel.component.azure-key-vault.enabled | Whether to enable auto configuration of the azure-key-vault component. This is enabled by default. |  | Boolean |
| camel.component.azure-key-vault.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.azure-key-vault.operation | The operation that the producer performs. The CamelAzureKeyVaultProducerOperation header replaces this option. Every operation except updateSecretProperties takes the name of the secret from the CamelAzureKeyVaultSecretName header. | createsecret | KeyVaultOperation |
| camel.component.azure-key-vault.secret-client | To use a custom com.azure.security.keyvault.secrets.SecretClient. When this option is set, the client decides the vault and the credentials, and the vaultName, credentialType, clientId, clientSecret and tenantId options are not used to connect. The option is a com.azure.security.keyvault.secrets.SecretClient type. |  | SecretClient |
| camel.component.azure-key-vault.tenant-id | The ID of the Microsoft Entra tenant (directory) of the application for the CLIENT\_SECRET credential type. Required for CLIENT\_SECRET, the default, unless the secretClient option is set. Not used for AZURE\_IDENTITY. |  | String |