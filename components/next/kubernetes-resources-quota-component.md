# Kubernetes Resources Quota

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Limit what a namespace can use, such as CPUs, memory and the number of pods, and see how much of it is used.

It is one of the [Kubernetes components](kubernetes-summary.md). See [Connecting to the cluster](kubernetes-summary.md#_connecting_to_the_cluster) for the login, and for the role that a pod needs.

-   **Category**: Container, Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/kubernetes.md), [Quarkus](../../camel-quarkus/next/reference/extensions/kubernetes.md) (JVM and native)
-   **Secrets**: [`oauthToken`](#_endpoint_query_option_oauthToken), [`password`](#_endpoint_query_option_password), [`clientKeyAlgo`](#_endpoint_query_option_clientKeyAlgo), [`clientKeyData`](#_endpoint_query_option_clientKeyData) and [7 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-kubernetes</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-kubernetes-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-kubernetes</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-kubernetes` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Write down every hour how much each namespace uses:

**Java**

```java
from("timer:quota?period=3600000")
    .to("kubernetes-resources-quota:local?operation=listResourcesQuota")
    .split(simple("${body}"))
        .log("${body.metadata.namespace}: ${body.status.used[pods]} of"
            + " ${body.status.hard[pods]} pods")
    .end();
```

**XML**

```xml
<route>
  <from uri="timer:quota?period=3600000"/>
  <to uri="kubernetes-resources-quota:local?operation=listResourcesQuota"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.metadata.namespace}: ${body.status.used[pods]} of ${body.status.hard[pods]} pods"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:quota
      parameters:
        period: 3600000
      steps:
        - to:
            uri: kubernetes-resources-quota:local
            parameters:
              operation: listResourcesQuota
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.metadata.namespace}: ${body.status.used[pods]} of ${body.status.hard[pods]} pods"
```

## Set a Limit

```yaml
# quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: limits
spec:
  hard:
    pods: "20"
    requests.cpu: "4"
    requests.memory: 8Gi
```

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesResourcesQuotaName", constant("limits"))
    .setHeader("CamelKubernetesResourceQuotaSpec").groovy("""
        import io.fabric8.kubernetes.api.model.ResourceQuota
        import io.fabric8.kubernetes.client.utils.Serialization
        Serialization.unmarshal(new File('quota.yaml').text, ResourceQuota).spec""")
    .to("kubernetes-resources-quota:local?operation=createResourceQuota"
        + "&namespace=team-blue")
    .log("Created ${body.metadata.name} in ${body.metadata.namespace}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesResourcesQuotaName">
    <constant>limits</constant>
  </setHeader>
  <setHeader name="CamelKubernetesResourceQuotaSpec">
    <groovy>
      import io.fabric8.kubernetes.api.model.ResourceQuota
      import io.fabric8.kubernetes.client.utils.Serialization
      Serialization.unmarshal(new File('quota.yaml').text, ResourceQuota).spec
    </groovy>
  </setHeader>
  <to uri="kubernetes-resources-quota:local?operation=createResourceQuota&amp;
           namespace=team-blue"/>
  <log message="Created ${body.metadata.name} in ${body.metadata.namespace}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelKubernetesResourcesQuotaName
            expression:
              constant:
                expression: limits
        - setHeader:
            name: CamelKubernetesResourceQuotaSpec
            expression:
              groovy:
                expression: |-
                  import io.fabric8.kubernetes.api.model.ResourceQuota
                  import io.fabric8.kubernetes.client.utils.Serialization
                  Serialization.unmarshal(new File('quota.yaml').text, ResourceQuota).spec
        - to:
            uri: kubernetes-resources-quota:local
            parameters:
              operation: createResourceQuota
              namespace: team-blue
        - log:
            message: "Created ${body.metadata.name} in ${body.metadata.namespace}"
```

Groovy reads the file, so add the dependency `camel-groovy`. In Java, you can also use the builders of the Kubernetes client, such as `new ResourceQuotaSpecBuilder()`.

With a limit for CPU or memory, Kubernetes refuses pods that do not say how much they need.

## The exact rules

The rest of the page is for looking up.

## All Operations

The option `operation` says what the producer (`to`) does:

   
| Operation | Must be there | Can be there | Message body after it |
| --- | --- | --- | --- |
| `listResourcesQuota` | – | namespace | A `List` of `ResourceQuota` |
| `listResourcesQuotaByLabels` | `CamelKubernetesResourcesQuotaLabels` | namespace | A `List` of `ResourceQuota` |
| `getResourceQuota` | `CamelKubernetesResourcesQuotaName` namespace | – | The `ResourceQuota`, or `null` when there is none |
| `createResourceQuota` | `CamelKubernetesResourcesQuotaName` `CamelKubernetesResourceQuotaSpec` namespace | `CamelKubernetesResourcesQuotaLabels` | The new `ResourceQuota` |
| `updateResourceQuota` | `CamelKubernetesResourcesQuotaName` `CamelKubernetesResourceQuotaSpec` namespace | `CamelKubernetesResourcesQuotaLabels` | The changed `ResourceQuota` |
| `deleteResourceQuota` | `CamelKubernetesResourcesQuotaName` namespace | – | `true`, or `false` when there is none |

-   **namespace** is the option `namespace`, or the header `CamelKubernetesNamespaceName`. The header wins when both are there. Without one, the `list` operations give you the objects of all namespaces
    
-   `update` replaces what is there. Labels and annotations that you do not send are removed, and it fails when there is no object with this name
    
-   In the [role](kubernetes-summary.md#_permissions) of the pod, `apiGroups` is `[""]` and `resources` is `["resourcequotas"]`
    
-   The header `CamelKubernetesOperation` chooses the operation when the option `operation` is not set
    

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (5) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kubernetes Resources Quota endpoint is configured using URI syntax:

```
kubernetes-resources-quota:masterUrl
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **masterUrl** (producer) | **Required** The URL of the Kubernetes API server, such as [https://kubernetes.default.svc](https://kubernetes.default.svc). Use local or client to create the Kubernetes client from the auto-detected configuration (kubeconfig file, in-cluster service account, system properties and environment variables) without applying the options that configure the client (credentials, certificates, trustCerts, apiVersion, connectionTimeout). With a URL, the client also starts from the auto-detected configuration, and these options override it. Not used when the kubernetesClient option is set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiVersion** (producer) | The default API version of the Kubernetes client (the client default is v1). The client uses it only for a resource type that does not give its own version, and the resource types of these components all give theirs. |  | String |
| **dnsDomain** (producer) | Not used. It was the DNS domain for the ServiceCall EIP, which was removed in Camel 4.19. |  | String |
| **kubernetesClient** (producer) | An existing Kubernetes client to use. The options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout) are then not used, and Camel does not close the client when the endpoint stops. |  | KubernetesClient |
| **namespace** (producer) | The namespace of the resources. For the producer, the CamelKubernetesNamespaceName header takes precedence. When neither is set, the list operations and the consumer cover all namespaces, and the operations on a single resource fail; openshift-deploymentconfigs then uses the namespace of the Kubernetes client, and kubernetes-custom-resources fails. Not used by kubernetes-namespaces, kubernetes-nodes and kubernetes-persistent-volumes, whose resources are cluster-scoped. When Camel creates the client from a URL, it is also the default namespace of the client. |  | String |
| **operation** (producer) | The producer operation to perform, such as listPods or createConfigMap; the page of each component lists its operations. When it is not set, the CamelKubernetesOperation header gives the operation; the option takes precedence over the header. |  | String |
| **portName** (producer) | Not used. It was the port name for the ServiceCall EIP, which was removed in Camel 4.19. |  | String |
| **portProtocol** (producer) | Not used. It was the port protocol for the ServiceCall EIP, which was removed in Camel 4.19. | tcp | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **connectionTimeout** (advanced) | The timeout in milliseconds to establish a connection to the API server. When it is not set, the Kubernetes client default of 10000 applies; 0 or less leaves the timeout to the HTTP client implementation. |  | Integer |
| **caCertData** (security) | The certificate of the certificate authority (CA) to trust for the API server, as Base64-encoded PEM data. Takes precedence over caCertFile. |  | String |
| **caCertFile** (security) | The path of a PEM file with the certificate of the certificate authority (CA) to trust for the API server. caCertData takes precedence over it. |  | String |
| **clientCertData** (security) | The client certificate for TLS client authentication, as Base64-encoded PEM data. Takes precedence over clientCertFile, and is used only together with clientKeyData or clientKeyFile. |  | String |
| **clientCertFile** (security) | The path of a PEM file with the client certificate for TLS client authentication. Used only together with clientKeyData or clientKeyFile; clientCertData takes precedence over it. |  | String |
| **clientKeyAlgo** (security) | The algorithm of the client private key: RSA (the default of the Kubernetes client) or EC. |  | String |
| **clientKeyData** (security) | The private key for TLS client authentication, as Base64-encoded unencrypted PEM data. Takes precedence over clientKeyFile. |  | String |
| **clientKeyFile** (security) | The path of a file with the private key for TLS client authentication, as unencrypted PEM. clientKeyData takes precedence over it. |  | String |
| **clientKeyPassphrase** (security) | The password with which the Kubernetes client protects the client private key in the key store that it builds in memory (the client default is changeit). It does not decrypt the key, which must be unencrypted. |  | String |
| **oauthToken** (security) | The bearer token to authenticate to the API server, such as a service account token or an OAuth access token. When it is set, username and password are not used. |  | String |
| **password** (security) | The password for HTTP basic authentication to the API server. Used only together with username, and not when oauthToken is set. |  | String |
| **trustCerts** (security) | Whether to trust any certificate of the API server without checking it. This is insecure: set caCertData or caCertFile instead. Setting it to false does not override true from the auto-detected configuration. |  | Boolean |
| **username** (security) | The username for HTTP basic authentication to the API server. Used only together with password, and not when oauthToken is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kubernetes-resources-quota.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (producer) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Kubernetes Resources Quota component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesNamespaceName** (producer) Constant: [`KUBERNETES_NAMESPACE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_NAMESPACE_NAME) | The namespace of the resource, which takes precedence over the namespace option of the endpoint. For kubernetes-namespaces, it is instead the name of the namespace to get, create, update or delete, where it is required. When no namespace is set, the list operations cover all namespaces (openshift-deploymentconfigs: the namespace of the Kubernetes client), getConfigMap, getDeployment and getDeploymentConfig use the namespace of the Kubernetes client, and the other operations fail; kubernetes-custom-resources requires a namespace for every operation. |  | String |
| **CamelKubernetesResourcesQuotaLabels** (producer) Constant: [`KUBERNETES_RESOURCES_QUOTA_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_RESOURCES_QUOTA_LABELS) | The labels, as a map of label keys to values: listResourcesQuotaByLabels (where they are required) lists only the ResourceQuotas that have all of them, and createResourceQuota and updateResourceQuota set them as the labels of the ResourceQuota. |  | Map |
| **CamelKubernetesResourcesQuotaName** (producer) Constant: [`KUBERNETES_RESOURCES_QUOTA_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_RESOURCES_QUOTA_NAME) | The name of the ResourceQuota for getResourceQuota, createResourceQuota, updateResourceQuota and deleteResourceQuota, where it is required. |  | String |
| **CamelKubernetesResourceQuotaSpec** (producer) Constant: [`KUBERNETES_RESOURCE_QUOTA_SPEC`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_RESOURCE_QUOTA_SPEC) | The ResourceQuotaSpec of the ResourceQuota to create or update; required for createResourceQuota and updateResourceQuota. |  | ResourceQuotaSpec |

## Message Body

The message body at each side of the Kubernetes Resources Quota component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used: the operation (the operation option, or else the CamelKubernetesOperation header) takes its input from headers: the namespace in CamelKubernetesNamespaceName, the name in CamelKubernetesResourcesQuotaName, the labels in CamelKubernetesResourcesQuotaLabels and the ResourceQuotaSpec in CamelKubernetesResourceQuotaSpec. |
| **Producer output** | `list`, `pojo`, `null` or `value` | 
A List of ResourceQuota for listResourcesQuota and listResourcesQuotaByLabels; the ResourceQuota for getResourceQuota (null when not found), createResourceQuota and updateResourceQuota; a Boolean for deleteResourceQuota, false when not found.

-   With `operation=listResourcesQuota`: `list` (`java.util.List<io.fabric8.kubernetes.api.model.ResourceQuota>`)
    
-   With `operation=listResourcesQuotaByLabels`: `list` (`java.util.List<io.fabric8.kubernetes.api.model.ResourceQuota>`)
    
-   With `operation=getResourceQuota`: `pojo` or `null` (`io.fabric8.kubernetes.api.model.ResourceQuota`)
    
-   With `operation=createResourceQuota`: `pojo` (`io.fabric8.kubernetes.api.model.ResourceQuota`)
    
-   With `operation=updateResourceQuota`: `pojo` (`io.fabric8.kubernetes.api.model.ResourceQuota`)
    
-   With `operation=deleteResourceQuota`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).