# Kubernetes

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 2.17**

The Kubernetes components integrate your application with Kubernetes standalone or on top of Openshift.

## Kubernetes components

See the following for usage of each component:

[Kubernetes ConfigMap](kubernetes-config-maps-component.md)

Perform operations on Kubernetes ConfigMaps and get notified on ConfigMap changes.

[Kubernetes Cronjob](kubernetes-cronjob-component.md)

Perform operations on Kubernetes CronJobs.

[Kubernetes Custom Resources](kubernetes-custom-resources-component.md)

Perform operations on Kubernetes Custom Resources and get notified on Custom Resource changes.

[Kubernetes Deployments](kubernetes-deployments-component.md)

Perform operations on Kubernetes Deployments and get notified on Deployment changes.

[Kubernetes Event](kubernetes-events-component.md)

Perform operations on Kubernetes Events and get notified on Event changes.

[Kubernetes HPA](kubernetes-hpa-component.md)

Perform operations on Kubernetes Horizontal Pod Autoscalers (HPA) and get notified on HPA changes.

[Kubernetes Job](kubernetes-job-component.md)

Perform operations on Kubernetes Jobs.

[Kubernetes Namespaces](kubernetes-namespaces-component.md)

Perform operations on Kubernetes Namespaces and get notified on Namespace changes.

[Kubernetes Nodes](kubernetes-nodes-component.md)

Perform operations on Kubernetes Nodes and get notified on Node changes.

[Kubernetes Persistent Volume](kubernetes-persistent-volumes-component.md)

Perform operations on Kubernetes Persistent Volumes.

[Kubernetes Persistent Volume Claim](kubernetes-persistent-volumes-claims-component.md)

Perform operations on Kubernetes Persistent Volume Claims.

[Kubernetes Pods](kubernetes-pods-component.md)

Perform operations on Kubernetes Pods and get notified on Pod changes.

[Kubernetes Replication Controller](kubernetes-replication-controllers-component.md)

Perform operations on Kubernetes Replication Controllers and get notified on Replication Controller changes.

[Kubernetes Resources Quota](kubernetes-resources-quota-component.md)

Perform operations on Kubernetes Resource Quotas.

[Kubernetes Secrets](kubernetes-secrets-component.md)

Perform operations on Kubernetes Secrets.

[Kubernetes Service Account](kubernetes-service-accounts-component.md)

Perform operations on Kubernetes Service Accounts.

[Kubernetes Services](kubernetes-services-component.md)

Perform operations on Kubernetes Services and get notified on Service changes.

[OpenShift Build Config](openshift-build-configs-component.md)

Perform operations on OpenShift Build Configs.

[OpenShift Builds](openshift-builds-component.md)

Perform operations on OpenShift Builds.

[OpenShift Deployment Configs](openshift-deploymentconfigs-component.md)

Perform operations on OpenShift Deployment Configs and get notified on Deployment Config changes.

## Installation

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-kubernetes</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## Connecting to the cluster

Use `local` as the host:

**Java**

```java
from("timer:pods?period=60000")
    .to("kubernetes-pods:local?operation=listPods&namespace=shop")
    .log("${body.size} pods");
```

**XML**

```xml
<route>
  <from uri="timer:pods?period=60000"/>
  <to uri="kubernetes-pods:local?operation=listPods&amp;namespace=shop"/>
  <log message="${body.size} pods"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:pods
      parameters:
        period: 60000
      steps:
        - to:
            uri: kubernetes-pods:local
            parameters:
              operation: listPods
              namespace: shop
        - log:
            message: "${body.size} pods"
```

Camel then finds the cluster and the login by itself, so the same route works in both places:

 
| The application runs | Camel uses |
| --- | --- |
| on your machine | The kubeconfig file, as `kubectl` and `oc` do: the file in `KUBECONFIG`, or `~/.kube/config` |
| in a pod | The service account of the pod. It needs a [role](#_permissions). |

This works for all components on this page, also for OpenShift.

### Permissions

In a pod, the service account may do nothing at first. Give it a role with the operations that the route uses. This one is for a route that lists pods, or that has a `kubernetes-pods` consumer:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: shop
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader
  namespace: shop
subjects:
  - kind: ServiceAccount
    name: default
    namespace: shop
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

Without the `namespace` option, a route lists or watches the resources of **all** namespaces. This needs a `ClusterRole` and a `ClusterRoleBinding`. So do nodes, namespaces and persistent volumes, which are not in a namespace.

### Another cluster

Put the URL of the API server in place of `local`, and give the token of a service account and the certificate of the cluster:

**Java**

```java
from("timer:pods?period=60000")
    .to("kubernetes-pods:{{cluster.url}}?operation=listPods&namespace=shop"
        + "&oauthToken=RAW({{cluster.token}})&caCertData=RAW({{cluster.ca}})")
    .log("${body.size} pods");
```

**XML**

```xml
<route>
  <from uri="timer:pods?period=60000"/>
  <to uri="kubernetes-pods:{{cluster.url}}?operation=listPods&amp;namespace=shop&amp;oauthToken=RAW({{cluster.token}})&amp;caCertData=RAW({{cluster.ca}})"/>
  <log message="${body.size} pods"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:pods
      parameters:
        period: 60000
      steps:
        - to:
            uri: kubernetes-pods:{{cluster.url}}
            parameters:
              operation: listPods
              namespace: shop
              oauthToken: "{{cluster.token}}"
              caCertData: "{{cluster.ca}}"
        - log:
            message: "${body.size} pods"
```

```bash
# the URL, and the certificate in Base64 as caCertData expects it
kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.server}'
kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}'

# a token for the service account, valid for one hour by default
kubectl create token default --namespace shop
```

A token expires, and Camel does not renew the one in `oauthToken`. For an application that runs for longer, run it in the cluster, or use a kubeconfig file.

Instead of the token, a client certificate can be used, with `clientCertData` and `clientKeyData`. The options with `File` in place of `Data` take the path of a PEM file. Do not use `trustCerts=true` outside of a test: the token can then be sent to anybody.

### Your own client

For other settings, such as a proxy or a request timeout, create the client yourself. When there is exactly one `KubernetesClient` in the registry, all these components use it, with no option in the route:

_Java-only: a client bean_

```java
@BindToRegistry
public KubernetesClient kubernetesClient() {
    Config config = new ConfigBuilder(Config.autoConfigure(null))
        .withRequestTimeout(5000)
        .build();
    return new KubernetesClientBuilder().withConfig(config).build();
}
```

The options of the endpoint for the login are then not used. With more than one client, name it in the route: `kubernetesClient=#myClient`.

### When it does not work

 
| Error | Cause |
| --- | --- |
| `pods is forbidden: User "system:serviceaccount:shop:default" cannot list resource "pods" …​ in the namespace "shop"` | The service account has no role, see [Permissions](#_permissions). |
| The same with `at the cluster scope` | The route has no `namespace` option, so it asks for all namespaces. |
| `Failed to watch for Consumer[…​] Received 403 on websocket` | The same for a consumer: the verb `watch` is missing. Camel goes on trying, so it works as soon as the role is there. |
| `PKIX path building failed` | The certificate of the cluster is missing: `caCertData` or `caCertFile`. |
| `java.io.IOException: kubernetes.default.svc` | `local`, but there is no kubeconfig file, and the application is not in a pod. |

## Usage

### Producer examples

Here we show some examples of producer using camel-kubernetes.

### Create a pod

**Java**

```java
from("direct:createPod")
    .to("kubernetes-pods:local?operation=createPod");
```

**XML**

```xml
<route>
  <from uri="direct:createPod"/>
  <to uri="kubernetes-pods:local?operation=createPod"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createPod
      steps:
        - to:
            uri: kubernetes-pods:local
            parameters:
              operation: createPod
```

By using the `CamelKubernetesPodSpec` header, you can specify your PodSpec and pass it to this operation.

### Delete a pod

**Java**

```java
from("direct:deletePod")
    .to("kubernetes-pods:local?operation=deletePod");
```

**XML**

```xml
<route>
  <from uri="direct:deletePod"/>
  <to uri="kubernetes-pods:local?operation=deletePod"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deletePod
      steps:
        - to:
            uri: kubernetes-pods:local
            parameters:
              operation: deletePod
```

By using the `CamelKubernetesPodName` header, you can specify your Pod name and pass it to this operation.

## Using Kubernetes ConfigMaps and Secrets

The `camel-kubernetes` component also provides [Property Placeholder](../../manual/using-propertyplaceholder.md) functions that load the property values from Kubernetes _ConfigMaps_ or _Secrets_.

For more information, see [Property Placeholder](../../manual/using-propertyplaceholder.md).