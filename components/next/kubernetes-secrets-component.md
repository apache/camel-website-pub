# Kubernetes Secrets

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create, read and change secrets, such as passwords and certificates. Your own application can also [read its passwords](#_using_secrets_properties_function_with_kubernetes) from there, without this component in a route.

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

Pods can only use the secrets of their own namespace. Copy the login for the image registry to the namespace in the message body:

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesSecretName", constant("registry-login"))
    .setHeader("CamelKubernetesNamespaceName", constant("shop"))
    .setVariable("target", body())
    .to("kubernetes-secrets:local?operation=getSecret")
    .setHeader("CamelKubernetesSecret").groovy("""
        import io.fabric8.kubernetes.api.model.SecretBuilder
        new SecretBuilder(body)
            .withNewMetadata().withName(body.metadata.name).endMetadata()
            .build()""")
    .setHeader("CamelKubernetesNamespaceName", variable("target"))
    .to("kubernetes-secrets:local?operation=createSecret")
    .log("Copied to ${body.metadata.namespace}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesSecretName">
    <constant>registry-login</constant>
  </setHeader>
  <setHeader name="CamelKubernetesNamespaceName">
    <constant>shop</constant>
  </setHeader>
  <setVariable name="target">
    <simple>${body}</simple>
  </setVariable>
  <to uri="kubernetes-secrets:local?operation=getSecret"/>
  <setHeader name="CamelKubernetesSecret">
    <groovy>
      import io.fabric8.kubernetes.api.model.SecretBuilder
      new SecretBuilder(body)
          .withNewMetadata().withName(body.metadata.name).endMetadata()
          .build()
    </groovy>
  </setHeader>
  <setHeader name="CamelKubernetesNamespaceName">
    <variable>target</variable>
  </setHeader>
  <to uri="kubernetes-secrets:local?operation=createSecret"/>
  <log message="Copied to ${body.metadata.namespace}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelKubernetesSecretName
            expression:
              constant:
                expression: registry-login
        - setHeader:
            name: CamelKubernetesNamespaceName
            expression:
              constant:
                expression: shop
        - setVariable:
            name: target
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: kubernetes-secrets:local
            parameters:
              operation: getSecret
        - setHeader:
            name: CamelKubernetesSecret
            expression:
              groovy:
                expression: |-
                  import io.fabric8.kubernetes.api.model.SecretBuilder
                  new SecretBuilder(body)
                      .withNewMetadata().withName(body.metadata.name).endMetadata()
                      .build()
        - setHeader:
            name: CamelKubernetesNamespaceName
            expression:
              variable:
                expression: target
        - to:
            uri: kubernetes-secrets:local
            parameters:
              operation: createSecret
        - log:
            message: "Copied to ${body.metadata.namespace}"
```

-   `getSecret` gives the secret, and `createSecret` wants one in the header `CamelKubernetesSecret`
    
-   The copy gets new metadata with only the name, because the old one has the namespace and the ID of the first secret
    
-   Groovy makes the copy, so add the dependency `camel-groovy`
    

> **Caution**
> The message now has a secret in its body and its headers. Do not log them, and remove them before you send the message to another system.

## Create a Secret

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesSecret").groovy("""
        import io.fabric8.kubernetes.api.model.SecretBuilder
        new SecretBuilder()
            .withNewMetadata().withName('db-login').endMetadata()
            .addToStringData('username', 'shop')
            .addToStringData('password', body)
            .build()""")
    .to("kubernetes-secrets:local?operation=createSecret&namespace=shop")
    .removeHeaders("CamelKubernetesSecret")
    .setBody(simple("${body.metadata.name}"))
    .log("Created ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesSecret">
    <groovy>
      import io.fabric8.kubernetes.api.model.SecretBuilder
      new SecretBuilder()
          .withNewMetadata().withName('db-login').endMetadata()
          .addToStringData('username', 'shop')
          .addToStringData('password', body)
          .build()
    </groovy>
  </setHeader>
  <to uri="kubernetes-secrets:local?operation=createSecret&amp;
           namespace=shop"/>
  <removeHeaders pattern="CamelKubernetesSecret"/>
  <setBody>
    <simple>${body.metadata.name}</simple>
  </setBody>
  <log message="Created ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelKubernetesSecret
            expression:
              groovy:
                expression: |-
                  import io.fabric8.kubernetes.api.model.SecretBuilder
                  new SecretBuilder()
                      .withNewMetadata().withName('db-login').endMetadata()
                      .addToStringData('username', 'shop')
                      .addToStringData('password', body)
                      .build()
        - to:
            uri: kubernetes-secrets:local
            parameters:
              operation: createSecret
              namespace: shop
        - removeHeaders:
            pattern: "CamelKubernetesSecret"
        - setBody:
            expression:
              simple:
                expression: "${body.metadata.name}"
        - log:
            message: "Created ${body}"
```

With `addToStringData`, you give the password as it is. When you read a secret, its values are in `body.data`, in Base64. The function that reads them needs the dependency `camel-base64`:

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesSecretName", constant("db-login"))
    .to("kubernetes-secrets:local?operation=getSecret&namespace=shop")
    .setVariable("user", simple("${base64Decode(${body.data[username]})}"))
    .log("User: ${variable.user}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesSecretName">
    <constant>db-login</constant>
  </setHeader>
  <to uri="kubernetes-secrets:local?operation=getSecret&amp;namespace=shop"/>
  <setVariable name="user">
    <simple>${base64Decode(${body.data[username]})}</simple>
  </setVariable>
  <log message="User: ${variable.user}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelKubernetesSecretName
            expression:
              constant:
                expression: db-login
        - to:
            uri: kubernetes-secrets:local
            parameters:
              operation: getSecret
              namespace: shop
        - setVariable:
            name: user
            expression:
              simple:
                expression: "${base64Decode(${body.data[username]})}"
        - log:
            message: "User: ${variable.user}"
```

## The exact rules

The rest of the page is for looking up.

## All Operations

The option `operation` says what the producer (`to`) does:

   
| Operation | Must be there | Can be there | Message body after it |
| --- | --- | --- | --- |
| `listSecrets` | – | namespace | A `List` of `Secret` |
| `listSecretsByLabels` | `CamelKubernetesSecretsLabels` | namespace | A `List` of `Secret` |
| `getSecret` | `CamelKubernetesSecretName` namespace | – | The `Secret`, or `null` when there is none |
| `createSecret` | `CamelKubernetesSecret` namespace | `CamelKubernetesSecretsAnnotations` | The new `Secret` |
| `updateSecret` | `CamelKubernetesSecret` namespace | `CamelKubernetesSecretsAnnotations` | The changed `Secret` |
| `deleteSecret` | `CamelKubernetesSecretName` namespace | – | `true`, or `false` when there is none |

-   **namespace** is the option `namespace`, or the header `CamelKubernetesNamespaceName`. The header wins when both are there. Without one, the `list` operations give you the objects of all namespaces
    
-   `update` replaces what is there. Labels and annotations that you do not send are removed, and it fails when there is no object with this name
    
-   In the [role](kubernetes-summary.md#_permissions) of the pod, `apiGroups` is `[""]` and `resources` is `["secrets"]`
    
-   The header `CamelKubernetesOperation` chooses the operation when the option `operation` is not set
    

## Using secrets properties function with Kubernetes

The `camel-kubernetes` component include the following secrets related functions:

-   `secret` - A function to lookup the string property from Kubernetes Secrets.
    
-   `secret-binary` - A function to lookup the binary property from Kubernetes Secrets.
    

Camel reads Secrets from the Kubernetes API Server. And when RBAC is enabled on the cluster, the ServiceAccount that is used to run the application needs to have the proper permissions for such access.

Before the Kubernetes property placeholder functions can be used they need to be configured with either (or both)

-   path - A _mount path_ that must be mounted to the running pod, to load the configmaps or secrets from local disk.
    
-   kubernetes client - **Autowired** An `io.fabric8.kubernetes.client.KubernetesClient` instance to use for connecting to the Kubernetes API server.
    

Camel will first use _mount paths_ (if configured) to lookup, and then fallback to use the `KubernetesClient`.

A secret named `mydb` could contain username and passwords to connect to a database such as:

```properties
myhost = killroy
myport = 5555
myuser = scott
mypass = tiger
```

This can be used in Camel with for example the Postrgres Sink Kamelet:

**Java**

```java
from("direct:rome")
    .setBody(constant("{ \"username\":\"oscerd\", \"city\":\"Rome\"}"))
    .to("kamelet:postgresql-sink?serverName={{secret:mydb/myhost}}"
        + "&serverPort={{secret:mydb/myport}}"
        + "&username={{secret:mydb/myuser}}"
        + "&password={{secret:mydb/mypass}}"
        + "&databaseName=cities"
        + "&query=INSERT INTO accounts (username,city) VALUES (:#username,:#city)");
```

**XML**

```xml
<route>
  <from uri="direct:rome"/>
  <setBody>
    <constant>{ "username":"oscerd", "city":"Rome"}</constant>
  </setBody>
  <to uri="kamelet:postgresql-sink?serverName={{secret:mydb/myhost}}&amp;
           serverPort={{secret:mydb/myport}}&amp;
           username={{secret:mydb/myuser}}&amp;
           password={{secret:mydb/mypass}}&amp;
           databaseName=cities&amp;
           query=INSERT INTO accounts (username,city) VALUES (:#username,:#city)"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:rome
      steps:
        - setBody:
            expression:
              constant:
                expression: '{ "username":"oscerd", "city":"Rome"}'
        - to:
            uri: kamelet:postgresql-sink
            parameters:
              serverName: "{{secret:mydb/myhost}}"
              serverPort: "{{secret:mydb/myport}}"
              username: "{{secret:mydb/myuser}}"
              password: "{{secret:mydb/mypass}}"
              databaseName: cities
              query: "INSERT INTO accounts (username,city) VALUES (:#username,:#city)"
```

The postgres-sink Kamelet can also be configured in `application.properties` which reduces the configuration in the route above:

```properties
camel.kamelet.postgresql-sink.databaseName={{secret:mydb/myhost}}
camel.kamelet.postgresql-sink.serverPort={{secret:mydb/myport}}
camel.kamelet.postgresql-sink.username={{secret:mydb/myuser}}
camel.kamelet.postgresql-sink.password={{secret:mydb/mypass}}
```

Which reduces the route to:

**Java**

```java
from("direct:rome")
    .setBody(constant("{ \"username\":\"oscerd\", \"city\":\"Rome\"}"))
    .to("kamelet:postgresql-sink?databaseName=cities"
        + "&query=INSERT INTO accounts (username,city) VALUES (:#username,:#city)");
```

**XML**

```xml
<route>
  <from uri="direct:rome"/>
  <setBody>
    <constant>{ "username":"oscerd", "city":"Rome"}</constant>
  </setBody>
  <to uri="kamelet:postgresql-sink?databaseName=cities&amp;
           query=INSERT INTO accounts (username,city) VALUES (:#username,:#city)"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:rome
      steps:
        - setBody:
            expression:
              constant:
                expression: '{ "username":"oscerd", "city":"Rome"}'
        - to:
            uri: kamelet:postgresql-sink
            parameters:
              databaseName: cities
              query: "INSERT INTO accounts (username,city) VALUES (:#username,:#city)"
```

## Automatic Camel context reloading on Secret Refresh

Being able to reload Camel context on a Secret Refresh could be done by specifying the following properties:

```properties
camel.vault.kubernetes.refreshEnabled=true
camel.vault.kubernetes.secrets=Secret
camel.main.context-reload-enabled = true
```

where `camel.vault.kubernetes.refreshEnabled` will enable the automatic context reload and `camel.vault.kubernetes.secrets` is a regex representing or a comma separated lists of the secrets we want to track for updates.

Note that `camel.vault.kubernetes.secrets` is not mandatory: Camel also tracks each secret that a `secret:` or `secret-binary:` placeholder looked up through the Kubernetes API server (by its exact name, not as a pattern). A secret read from a mount path is not tracked: the kubelet updates the mounted files only some time after the secret is updated, so a reload at the update would read the old value.

Whenever a tracked secret is updated in the same namespace of the running application, the Camel context will be reloaded, refreshing the secret value.

Camel lists the Secrets of that namespace and then watches them (with a Kubernetes informer), so when RBAC is enabled the ServiceAccount needs the `list` and `watch` permissions on `secrets`. When the API server closes the watch (for example with 410 Gone because the watch is too old), Camel lists the Secrets again, so an update made in the meantime still reloads the context.

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kubernetes Secrets endpoint is configured using URI syntax:

```
kubernetes-secrets:masterUrl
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kubernetes-secrets.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (producer) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Kubernetes Secrets component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesNamespaceName** (producer) Constant: [`KUBERNETES_NAMESPACE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_NAMESPACE_NAME) | The namespace of the resource, which takes precedence over the namespace option of the endpoint. For kubernetes-namespaces, it is instead the name of the namespace to get, create, update or delete, where it is required. When no namespace is set, the list operations cover all namespaces (openshift-deploymentconfigs: the namespace of the Kubernetes client), getConfigMap, getDeployment and getDeploymentConfig use the namespace of the Kubernetes client, and the other operations fail; kubernetes-custom-resources requires a namespace for every operation. |  | String |
| **CamelKubernetesSecretsLabels** (producer) Constant: [`KUBERNETES_SECRETS_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_SECRETS_LABELS) | The labels, as a map of label keys to values: listSecretsByLabels (where they are required) lists only the Secrets that have all of them. createSecret and updateSecret do not use them: they take the labels of the Secret in the CamelKubernetesSecret header. |  | Map |
| **CamelKubernetesSecretName** (producer) Constant: [`KUBERNETES_SECRET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_SECRET_NAME) | The name of the Secret for getSecret and deleteSecret, where it is required. createSecret and updateSecret take the name of the Secret in the CamelKubernetesSecret header. |  | String |
| **CamelKubernetesSecret** (producer) Constant: [`KUBERNETES_SECRET`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_SECRET) | The Secret to create or update, with its name, labels and data; required for createSecret and updateSecret. |  | Secret |
| **CamelKubernetesSecretsAnnotations** (producer) Constant: [`KUBERNETES_SECRETS_ANNOTATIONS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_SECRETS_ANNOTATIONS) | The annotations, as a map of keys to values, for createSecret and updateSecret: when set, they replace the annotations of the Secret in the CamelKubernetesSecret header (on a copy, the Secret of the header is not changed). |  | Map |

## Message Body

The message body at each side of the Kubernetes Secrets component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used: the operation (the operation option, or else the CamelKubernetesOperation header) takes its input from headers: the namespace in CamelKubernetesNamespaceName, the name in CamelKubernetesSecretName, the labels in CamelKubernetesSecretsLabels and the Secret to create or update in CamelKubernetesSecret. |
| **Producer output** | `list`, `pojo`, `null` or `value` | 
A List of Secret for listSecrets and listSecretsByLabels; the Secret for getSecret (null when not found), createSecret and updateSecret; a Boolean for deleteSecret, false when not found.

-   With `operation=listSecrets`: `list` (`java.util.List<io.fabric8.kubernetes.api.model.Secret>`)
    
-   With `operation=listSecretsByLabels`: `list` (`java.util.List<io.fabric8.kubernetes.api.model.Secret>`)
    
-   With `operation=getSecret`: `pojo` or `null` (`io.fabric8.kubernetes.api.model.Secret`)
    
-   With `operation=createSecret`: `pojo` (`io.fabric8.kubernetes.api.model.Secret`)
    
-   With `operation=updateSecret`: `pojo` (`io.fabric8.kubernetes.api.model.Secret`)
    
-   With `operation=deleteSecret`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).