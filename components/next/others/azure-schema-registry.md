# Azure Schema Registry

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This azure-schema-registry is deprecated and may be removed in a future release.

**Since Camel 4.2**

The camel-azure-schema-registry component contains `DefaultAzureCredentialWrapper`, a `TokenCredential` with a no-argument constructor that delegates to the `DefaultAzureCredential` of Azure Identity, so that the Azure Schema Registry serializers of Kafka can be given the credential as a bean created by class name.

This component is deprecated, and will be removed in a future release. The Kamelets that used it were removed from the Kamelet catalog. Create the credential as a bean with the builder of Azure Identity instead:

```yaml
- beans:
    - name: defaultAzureCredential
      type: com.azure.identity.DefaultAzureCredential
      builderClass: com.azure.identity.DefaultAzureCredentialBuilder
```

Add the `com.azure:azure-identity` dependency to the integration, and refer to the bean as `#bean:defaultAzureCredential` in the configuration of the serializer.