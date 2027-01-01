# Kubernetes

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since1.0.0 Native since1.0.0

Perform operations against Kubernetes API

## What’s inside

-   [Kubernetes ConfigMap component](../../../../components/next/kubernetes-config-maps-component.md), URI syntax: `kubernetes-config-maps:masterUrl`
    
-   [Kubernetes Cronjob component](../../../../components/next/kubernetes-cronjob-component.md), URI syntax: `kubernetes-cronjob:masterUrl`
    
-   [Kubernetes Custom Resources component](../../../../components/next/kubernetes-custom-resources-component.md), URI syntax: `kubernetes-custom-resources:masterUrl`
    
-   [Kubernetes Deployments component](../../../../components/next/kubernetes-deployments-component.md), URI syntax: `kubernetes-deployments:masterUrl`
    
-   [Kubernetes Event component](../../../../components/next/kubernetes-events-component.md), URI syntax: `kubernetes-events:masterUrl`
    
-   [Kubernetes HPA component](../../../../components/next/kubernetes-hpa-component.md), URI syntax: `kubernetes-hpa:masterUrl`
    
-   [Kubernetes Job component](../../../../components/next/kubernetes-job-component.md), URI syntax: `kubernetes-job:masterUrl`
    
-   [Kubernetes Namespaces component](../../../../components/next/kubernetes-namespaces-component.md), URI syntax: `kubernetes-namespaces:masterUrl`
    
-   [Kubernetes Nodes component](../../../../components/next/kubernetes-nodes-component.md), URI syntax: `kubernetes-nodes:masterUrl`
    
-   [Kubernetes Persistent Volume component](../../../../components/next/kubernetes-persistent-volumes-component.md), URI syntax: `kubernetes-persistent-volumes:masterUrl`
    
-   [Kubernetes Persistent Volume Claim component](../../../../components/next/kubernetes-persistent-volumes-claims-component.md), URI syntax: `kubernetes-persistent-volumes-claims:masterUrl`
    
-   [Kubernetes Pods component](../../../../components/next/kubernetes-pods-component.md), URI syntax: `kubernetes-pods:masterUrl`
    
-   [Kubernetes Replication Controller component](../../../../components/next/kubernetes-replication-controllers-component.md), URI syntax: `kubernetes-replication-controllers:masterUrl`
    
-   [Kubernetes Resources Quota component](../../../../components/next/kubernetes-resources-quota-component.md), URI syntax: `kubernetes-resources-quota:masterUrl`
    
-   [Kubernetes Secrets component](../../../../components/next/kubernetes-secrets-component.md), URI syntax: `kubernetes-secrets:masterUrl`
    
-   [Kubernetes Service Account component](../../../../components/next/kubernetes-service-accounts-component.md), URI syntax: `kubernetes-service-accounts:masterUrl`
    
-   [Kubernetes Services component](../../../../components/next/kubernetes-services-component.md), URI syntax: `kubernetes-services:masterUrl`
    
-   [OpenShift Build Config component](../../../../components/next/openshift-build-configs-component.md), URI syntax: `openshift-build-configs:masterUrl`
    
-   [OpenShift Builds component](../../../../components/next/openshift-builds-component.md), URI syntax: `openshift-builds:masterUrl`
    
-   [OpenShift Deployment Configs component](../../../../components/next/openshift-deploymentconfigs-component.md), URI syntax: `openshift-deploymentconfigs:masterUrl`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-kubernetes)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-kubernetes</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Additional Camel Quarkus configuration

### Automatic registration of a Kubernetes Client instance

The extension automatically registers a Kubernetes Client bean named `kubernetesClient`. You can reference the bean in your routes like this:

```java
from("direct:pods")
    .to("kubernetes-pods:///?kubernetesClient=#kubernetesClient&operation=listPods")
```

Or you can omit referring to the client bean entirely and the Kubernetes component will automatically use the Kubernetes client that was autowired.

```java
from("direct:pods")
    .to("kubernetes-pods:local?operation=listPods")
```

By default, the client is configured from the local kubeconfig file. You can customize the client configuration via properties within `application.properties`:

```properties
quarkus.kubernetes-client.master-url=https://my.k8s.host
quarkus.kubernetes-client.namespace=my-namespace
```

The full set of configuration options are documented in the [Quarkus Kubernetes Client guide](https://quarkus.io/guides/kubernetes-client#configuration-reference).

If you want to suppress this behavior, you can disable autowiring and all configuration will be driven from the documented component and endpoint options.

To disable autowiring at the component level, add the following configuration to `application.properties`.

```properties
camel.component.kubernetes-pods.autowired-enabled=false
```

To disable autowiring at the endpoint level.

```java
from("direct:pods")
    .to("kubernetes-pods:https://my.cluster.host?autowiredEnabled=false&operation=listPods")
```

### OpenShift specific components

When using any of the OpenShift specific components:

-   `openshift-build-configs`
    
-   `openshift-builds`
    
-   `openshift-deploymentconfigs`
    

You must add the following dependency to your application.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-openshift-client</artifactId>
</dependency>
```

### Having only a single consumer in a cluster consuming from a given endpoint

This functionality is provided by the `camel-quarkus-kubernetes-cluster-service` extension. Refer to the [extension documentation](kubernetes-cluster-service.md) for more information.