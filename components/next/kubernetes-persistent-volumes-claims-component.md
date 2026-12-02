# Kubernetes Persistent Volume Claim

**Since Camel 2.17**

**Only producer is supported**

The Kubernetes Persistent Volume Claim component is one of [Kubernetes Components](kubernetes-summary.md) which provides a producer to execute Kubernetes Persistent Volume Claims (PVC) operations.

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

The Kubernetes Persistent Volume Claim component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (producer) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Kubernetes Persistent Volume Claim endpoint is configured using URI syntax:

kubernetes-persistent-volumes-claims:masterUrl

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

## Message Headers

The Kubernetes Persistent Volume Claim component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesNamespaceName** (producer) Constant: [`KUBERNETES_NAMESPACE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_NAMESPACE_NAME) | The namespace of the resource, which takes precedence over the namespace option of the endpoint. For kubernetes-namespaces, it is instead the name of the namespace to get, create, update or delete, where it is required. When no namespace is set, the list operations cover all namespaces (openshift-deploymentconfigs: the namespace of the Kubernetes client), getConfigMap, getDeployment and getDeploymentConfig use the namespace of the Kubernetes client, and the other operations fail; kubernetes-custom-resources requires a namespace for every operation. |  | String |
| **CamelKubernetesPersistentVolumesClaimsLabels** (producer) Constant: [`KUBERNETES_PERSISTENT_VOLUMES_CLAIMS_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_PERSISTENT_VOLUMES_CLAIMS_LABELS) | The labels, as a map of label keys to values: listPersistentVolumesClaimsByLabels (where they are required) lists only the PersistentVolumeClaims that have all of them, and createPersistentVolumeClaim and updatePersistentVolumeClaim set them as the labels of the PersistentVolumeClaim. |  | Map |
| **CamelKubernetesPersistentVolumeClaimName** (producer) Constant: [`KUBERNETES_PERSISTENT_VOLUME_CLAIM_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_PERSISTENT_VOLUME_CLAIM_NAME) | The name of the PersistentVolumeClaim for getPersistentVolumeClaim, createPersistentVolumeClaim, updatePersistentVolumeClaim and deletePersistentVolumeClaim, where it is required. |  | String |
| **CamelKubernetesPersistentVolumeClaimSpec** (producer) Constant: [`KUBERNETES_PERSISTENT_VOLUME_CLAIM_SPEC`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_PERSISTENT_VOLUME_CLAIM_SPEC) | The PersistentVolumeClaimSpec of the PersistentVolumeClaim to create or update; required for createPersistentVolumeClaim and updatePersistentVolumeClaim. |  | PersistentVolumeClaimSpec |

## Message Body

The message body at each side of the Kubernetes Persistent Volume Claim component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used: the operation (the operation option, or else the CamelKubernetesOperation header) takes its input from headers: the namespace in CamelKubernetesNamespaceName, the name in CamelKubernetesPersistentVolumeClaimName, the labels in CamelKubernetesPersistentVolumesClaimsLabels and the PersistentVolumeClaimSpec in CamelKubernetesPersistentVolumeClaimSpec. |
| **Producer output** | `list`, `pojo`, `null` or `value` | 
A List of PersistentVolumeClaim for listPersistentVolumesClaims and listPersistentVolumesClaimsByLabels; the PersistentVolumeClaim for getPersistentVolumeClaim (null when not found), createPersistentVolumeClaim and updatePersistentVolumeClaim; a Boolean for deletePersistentVolumeClaim, false when not found.

-   With `operation=listPersistentVolumesClaims`: `list` (`java.util.List<io.fabric8.kubernetes.api.model.PersistentVolumeClaim>`)
    
-   With `operation=listPersistentVolumesClaimsByLabels`: `list` (`java.util.List<io.fabric8.kubernetes.api.model.PersistentVolumeClaim>`)
    
-   With `operation=getPersistentVolumeClaim`: `pojo` or `null` (`io.fabric8.kubernetes.api.model.PersistentVolumeClaim`)
    
-   With `operation=createPersistentVolumeClaim`: `pojo` (`io.fabric8.kubernetes.api.model.PersistentVolumeClaim`)
    
-   With `operation=updatePersistentVolumeClaim`: `pojo` (`io.fabric8.kubernetes.api.model.PersistentVolumeClaim`)
    
-   With `operation=deletePersistentVolumeClaim`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Supported producer operation

-   `listPersistentVolumesClaims`
    
-   `listPersistentVolumesClaimsByLabels`
    
-   `getPersistentVolumeClaim`
    
-   `createPersistentVolumeClaim`
    
-   `updatePersistentVolumeClaim`
    
-   `deletePersistentVolumeClaim`
    

## Example

### Kubernetes Persistent Volume Claims Producer Examples

-   `listPersistentVolumesClaims`: this operation lists the PVCs on a kubernetes cluster
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:list")
    .to("kubernetes-persistent-volumes-claims:///?kubernetesClient=#kubernetesClient&operation=listPersistentVolumesClaims")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:list"/>
  <to uri="kubernetes-persistent-volumes-claims:///?kubernetesClient=#kubernetesClient&amp;operation=listPersistentVolumesClaims"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:list
      steps:
        - to:
            uri: kubernetes-persistent-volumes-claims:///
            parameters:
              kubernetesClient: "#kubernetesClient"
              operation: listPersistentVolumesClaims
        - to:
            uri: mock:result
```

This operation returns a list of PVC from your cluster

-   `listPersistentVolumesClaimsByLabels`: this operation lists the PVCs by labels on a kubernetes cluster
    

_Java-only: sets a Map header for label selection_

```java
from("direct:listByLabels")
    .process(exchange -> {
        exchange.getIn().setHeader("CamelKubernetesPersistentVolumesClaimsLabels",
            Map.of("key1", "value1", "key2", "value2"));
    })
    .to("kubernetes-persistent-volumes-claims:///?kubernetesClient=#kubernetesClient&operation=listPersistentVolumesClaimsByLabels")
    .to("mock:result");
```

This operation returns a list of PVCs from your cluster using a label selector (with key1 and key2, with value value1 and value2)