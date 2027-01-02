# Clustering

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You run three instances of your application, and a timer in it now fires three times. Let the instances elect a **leader**, and only the leader runs the route. When the leader goes away, another instance takes over.

![How another node takes over. When the leader stops, it gives the leadership up, and another node works after 1 to 3 seconds. When the leader crashes, the others only notice after some time without a sign of it, 3 to 124 seconds, and nobody works until then.](_images/cluster-takeover.svg)

## Do you need a leader?

Often not. Many systems share the work between the instances:

 
| The route starts from | With several instances |
| --- | --- |
| Kafka, with the same `groupId` | Each partition goes to one instance. No leader needed. |
| A JMS, AMQP or similar queue | Each message goes to one instance. No leader needed. |
| HTTP | The load balancer sends each request to one instance. No leader needed. |
| A timer, scheduler or cron | Fires in every instance. Use a leader, or [Quartz](../components/4.22.x/quartz-component.md) with a database. |
| Files, FTP or SFTP | Every instance sees the same files. Use a leader, or a [read lock](../components/4.22.x/file-component.md) that works between machines. |
| A query on a database | Every instance gets the same rows. Use a leader, or lock the rows in the query. |
| A system that allows only one connection | Use a leader. |

## Run a route on one node only

1.  Choose a [cluster service](#_which_cluster_service), and set it up in `application.properties`, the same with Camel Main and Spring Boot:
    
    **File**
    
    ```properties
    camel.cluster.file.enabled = true
    camel.cluster.file.root = /mnt/shared/orders-cluster
    ```
    
    **Kubernetes**
    
    ```properties
    camel.cluster.kubernetes.enabled = true
    camel.cluster.kubernetes.clusterLabels.app = orders
    ```
    
    **ZooKeeper**
    
    ```properties
    camel.cluster.zookeeper.enabled = true
    camel.cluster.zookeeper.nodes = zk1:2181,zk2:2181,zk3:2181
    camel.cluster.zookeeper.basePath = /orders
    ```
    
    **Consul**
    
    ```properties
    camel.cluster.consul.enabled = true
    camel.cluster.consul.url = http://consul:8500
    ```
    
    **Infinispan**
    
    ```properties
    camel.cluster.infinispan.enabled = true
    camel.cluster.infinispan.hosts = infinispan:11222
    camel.cluster.infinispan.username = orders
    camel.cluster.infinispan.password = {{env:INFINISPAN_PASSWORD}}
    camel.cluster.infinispan.secure = true
    ```
    
    **JGroups Raft**
    
    ```properties
    camel.cluster.jgroups-raft.enabled = true
    camel.cluster.jgroups-raft.id = {{env:HOSTNAME}}
    camel.cluster.jgroups-raft.jgroupsConfig = raft-orders.xml
    ```
    
2.  Put `master:` and a name in front of the endpoint:
    
    **Java**
    
    ```java
    from("master:cleanup:timer:cleanup?period=60000")
        .log("Only the leader does this");
    ```
    
    **XML**
    
    ```xml
    <route>
      <from uri="master:cleanup:timer:cleanup?period=60000"/>
      <log message="Only the leader does this"/>
    </route>
    ```
    
    **YAML**
    
    ```yaml
    - route:
        from:
          uri: master
          parameters:
            namespace: cleanup
            delegateUri: "timer:cleanup?period=60000"
          steps:
            - log:
                message: "Only the leader does this"
    ```
    
    The name, `cleanup` here, is the **namespace**. Each namespace has its own leader. Give two routes different names, and they can run on different instances.
    
3.  Add the dependencies: `camel-master`, and the one of the cluster service from the table below. The Camel CLI does this for you.
    

Start the application two times. Only one of them logs the message. Stop that one, and the other takes over.

## Which cluster service

Use the one whose server you have already. On Kubernetes, nothing else is needed.

   
| Service | Needs | Takeover after a stop | Takeover after a crash |
| --- | --- | --- | --- |
| [File](#_filelockclusterservice) | A directory that all machines share | 3 s | 53 s: `acquireLockInterval` times `heartbeatTimeoutMultiplier`, 10 s × 5 |
| [Kubernetes](#_kubernetesclusterservice) | A [role](#_permissions_on_kubernetes) for the pods | 3 s | 21 s when the process crashes, 64 s when the node dies: Kubernetes must notice it first, then 15 s, `leaseDurationMillis` |
| [ZooKeeper](#_zookeeperclusterservice) | ZooKeeper | 1 s | 40 s: the session time-out. Camel asks for 60 s, and the server allows up to 40 s by default. |
| [Consul](#_consulclusterservice) | Consul | 1 s | 124 s: up to two times `sessionTtl`, and `sessionLockDelay` |
| [Infinispan](#_infinispanclusterservice) | Infinispan with a cache that has the name of the namespace | 1 s | 20 s, up to about 30 s: `lifespan` |
| [JGroups Raft](#_jgroupsraftclusterservice) | No server, but at least three instances, of which more than half must be alive | 1 s | 3 s |

The times are measured with the default settings, and vary with the moment of the crash. A shorter time means a faster takeover, but also a change of the leader when it only was slow for a moment.

The dependencies:

  
| Service | Camel Main | Spring Boot |
| --- | --- | --- |
| File | `camel-file` | `camel-file-cluster-service-starter` |
| Kubernetes | `camel-kubernetes` | `camel-kubernetes-cluster-service-starter` |
| ZooKeeper | `camel-zookeeper` | `camel-zookeeper-cluster-service-starter` |
| Consul | `camel-consul` | `camel-consul-cluster-service-starter` |
| Infinispan | `camel-infinispan` | `camel-infinispan-cluster-service-starter` |
| JGroups Raft | `camel-jgroups-raft` | `camel-jgroups-raft-cluster-service-starter` |

On Spring Boot, use exactly these. The starter of the component, such as `camel-file-starter`, does not set up the cluster service. From Camel 4.25, `camel export --runtime=spring-boot` adds them for you. On Quarkus, the extension for Kubernetes is `camel-quarkus-kubernetes-cluster-service`, see [Camel on Kubernetes](kubernetes.md#_run_a_route_in_one_pod_only).

> **Note**
> Before Camel 4.25, Camel Main cannot start the service of JGroups Raft with `camel.cluster.jgroups-raft`. Add it in Java instead.

> **Warning**
> The id of a member
>
> With ZooKeeper, Infinispan and JGroups Raft, each member has an `id`. Never use the same `id` two times in a cluster. With Infinispan, both members are then the leader at the same time, and both do the work.
>
> -   **ZooKeeper and Infinispan**: do not set the `id`. From Camel 4.25, Camel then uses a random one, and logs it when the application starts. To recognize the leader by its name, use a value that is different on each machine, such as `camel.cluster.infinispan.id = {{env:HOSTNAME}}`.
>     
> -   **JGroups Raft**: the `id` is required, and must be one of the members in the Raft configuration.

There is no cluster service that uses a database (JDBC). `camel-infinispan-embedded` has one that you set up in Java, `org.apache.camel.component.infinispan.embedded.cluster.InfinispanEmbeddedClusterService`.

## Do not do the work twice

At most one leader is the rule, but not a guarantee. An instance can freeze for a while, for example because of a long garbage collection or a paused virtual machine. The others elect a new leader. When the old one wakes up, it does not know that yet.

In a test with ZooKeeper, the leader was frozen for 70 seconds. The other instance took over after 30 seconds. When the old leader woke up, it did its work **once more**, before it noticed.

So make the work safe to be done twice, for example with the [Idempotent Consumer](../components/4.22.x/eips/idempotentConsumer-eip.md) and a repository that all instances share, or with a lock in the database. See [Delivery Guarantees](delivery-guarantees.md).

With the file service, a frozen leader keeps the lock. The work is not done twice, but nobody takes over either.

## Whole routes, or all routes

 
| Use | When |
| --- | --- |
| The `master` endpoint | One route, and it can be seen in the route itself. The route is started everywhere, but only the leader consumes. If the consumer cannot start, the [Master component](../components/4.22.x/master-component.md) tries again 10 times by default, `backOffMaxAttempts`. |
| `ClusteredRoutePolicy` | Any route, without a change of its endpoint. The route is stopped on all others, which `camel get route` shows. |
| `ClusteredRouteController` | All routes of a Spring Boot application, with exceptions |

### A policy on the route

Make the policy with a property, and add `camel-cluster` as dependency:

```properties
camel.beans.leader = #class:org.apache.camel.impl.cluster.ClusteredRoutePolicy#forNamespace('cleanup')
```

On Spring Boot, make it a `@Bean` with `ClusteredRoutePolicy.forNamespace("cleanup")`. Then use it:

**Java**

```java
from("timer:cleanup?period=60000")
    .routePolicyRef("leader")
    .log("Only the leader does this");
```

**XML**

```xml
<route routePolicyRef="leader">
  <from uri="timer:cleanup?period=60000"/>
  <log message="Only the leader does this"/>
</route>
```

**YAML**

```yaml
- route:
    routePolicyRef: leader
    from:
      uri: timer
      parameters:
        timerName: cleanup
        period: 60000
      steps:
        - log:
            message: "Only the leader does this"
```

If the route cannot start on the leader, for example because a server is away, the policy tries again every 5 seconds, as long as the instance is the leader. Set another delay with `setRetryDelay(Duration)`.

The [health checks](health-check.md) of an instance that waits are `UP`, so Kubernetes does not restart it.

For all routes, add a factory in Java:

_Java-only: all routes run on the leader only_

```java
context.addRoutePolicyFactory(ClusteredRoutePolicyFactory.forNamespace("my-ns"));
```

### All routes on Spring Boot

The routes stay as they are. Turn the controller on, and name the routes that run on every instance:

```properties
# enable the route controller
camel.clustered.controller.enabled = true

# define the default namespace for routes
camel.clustered.controller.namespace = my-ns

# exclude the route with id 'heartbeat' from the clustered ones
camel.clustered.controller.routes[heartbeat].clustered = false
```

## Know who is the leader

To do something when the leadership changes, add a listener:

_Java-only: a listener for the leadership_

```java
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.cluster.CamelClusterEventListener;
import org.apache.camel.cluster.CamelClusterService;
import org.apache.camel.support.cluster.ClusterServiceHelper;

public class LeaderListener extends RouteBuilder {

    @Override
    public void configure() throws Exception {
        CamelClusterService service = ClusterServiceHelper.mandatoryLookupService(getContext());
        service.getView("cleanup").addEventListener((CamelClusterEventListener.Leadership) (view, leader) -> {
            if (view.getLocalMember().isLeader()) {
                log.info("I am the leader now");
            } else {
                log.info("I am not the leader");
            }
        });
    }
}
```

Without an event, ask `service.isLeader("cleanup")`. For members that come and go, there is `CamelClusterEventListener.Membership`.

The view of a namespace takes part in the election as long as something uses it, such as a `master` endpoint or a policy.

## Settings of each cluster service

The names in these tables come after `camel.cluster.<type>.`, such as `camel.cluster.file.root`. The page of [Camel Main](../components/4.22.x/others/main.md) lists all of them. In Java, set them on the class:

_Java-only: a cluster service in Java_

```java
FileLockClusterService service = new FileLockClusterService();
service.setRoot("/mnt/shared/orders-cluster");
context.addService(service);
```

### FileLockClusterService

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| acquireLockDelay | The time to wait before starting to try to acquire the cluster lock. Note that if FileLockClusterService determines no cluster members are running or cannot reliably determine the cluster state, the initial delay is computed from the acquireLockInterval | 1 | long |
| acquireLockDelayUnit | The time unit for acquireLockDelay | SECONDS | TimeUnit |
| acquireLockInterval | The time to wait between attempts to try to acquire the cluster lock evaluated using wall-clock time. All cluster members must use the same value so leadership checks and leader liveness detection remain consistent | 10 | long |
| acquireLockIntervalUnit | The time unit for acquireLockInterval | SECONDS | TimeUnit |
| clusterDataTaskMaxAttempts | Sets how many times a cluster data task will run, counting both the first execution and subsequent retries in case of failure or timeout. This can be useful when the cluster data root is on network based file storage, where I/O operations may occasionally block for long or unpredictable periods | 5 | int |
| clusterDataTaskTimeout | Sets the timeout for a cluster data task (reading or writing cluster data). Timeouts are useful when the cluster data root is on network storage, where I/O operations may occasionally block for long or unpredictable periods | 10 | long |
| clusterDataTaskTimeoutUnit | The time unit for the clusterDataTaskTimeoutUnit | SECONDS | TimeUnit |
| heartbeatTimeoutMultiplier | Multiplier applied to the cluster leader acquireLockInterval to determine how long followers should wait before considering the leader "stale". For example, if the leader updates its heartbeat every 2 seconds and the heartbeatTimeoutMultiplier is 3, followers will tolerate up to code 2s \* 3 = 6s of silence before declaring the leader unavailable | 5 | int |
| root | The directory that all the cluster members share, where they keep the lock file and the cluster data (required) |  | String |
> **Important**
> The `root` must be the same directory for all members, on storage that all the machines share. With a local directory, such as the temporary directory, each machine has a leader of its own, and the work is done more than once.
>
> As with most clustering implementations, it is important that the clocks on all machines in the file lock cluster are kept in sync.

#### Storing the cluster root directory on NFS

When storing the FileLockClusterService cluster root directory (see the root configuration option) on NFS, all cluster members must use NFS client mount options that allow failover to work reliably.

The following NFS client mount options can help with this. You may need to adjust these options depending on your needs.

-   `soft` - Disables continuous retransmission attempts by the client when the NFS server does not respond to a request.
    
-   `timeo=10` - The time, in deciseconds, the NFS client waits for a response from the NFS server, before it sends another request. The default is 600 (60 seconds).
    
-   `retrans=1` - Specifies the number of times the NFS client attempts to retransmit a failed request to the NFS server. The default is 3. The client waits a `timeo` timeout period between each `retrans` attempt.
    
-   `lookupcache=none` — Specifies how the kernel manages its cache of directory entries for the mount point. `none` forces the client to revalidate all cache entries before they are used. This enables the cluster leader to immediately detect any change made to its lock file, and it prevents the lock checking mechanism from returning incorrect validity information.
    
-   `sync` — Any system call that writes data to files on the mount point causes the data to be flushed to the NFS server before the system call returns control to user space. This option provides greater data cache coherence.
    

For more information about NFS mount options, see [https://man7.org/linux/man-pages/man5/nfs.5.html](https://man7.org/linux/man-pages/man5/nfs.5.html).

### KubernetesClusterService

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| leaseResourceType | Kubernetes resource type used to hold the leases | LeaseResourceType.Lease | LeaseResourceType |
| kubernetesResourcesNamespace | Kubernetes namespace of the pods and of the leases. When it is not set, the namespace of the Kubernetes client. |  | String |
| kubernetesResourceName | Prefix of the names of the Lease resources (`leaders-<namespace>`), or the name of the ConfigMap | leaders | String |
| groupName | Not used. The lock group is the namespace of the cluster view, such as the namespace of a `master` endpoint. |  | String |
| podName | Name of the current pod (defaults to host name) |  | String |
| clusterLabels | Labels used to identify the members of the cluster | empty map | Map |
| jitterFactor | A jitter factor to apply in order to prevent all pods to call Kubernetes APIs in the same instant | 1.2 | double |
| leaseDurationMillis | The default duration of the lease for the leader | 15000 | long |
| renewDeadlineMillis | The deadline after which the leader must stop its services because it may have lost the leadership | 10000 | long |
| retryPeriodMillis | The time between two subsequent attempts to check and acquire the leadership. It is randomized using the jitter factor | 2000 | long |

#### Leadership handover on Kubernetes

The leader is the pod named in the lease resource. The members of the cluster are the pods that match `clusterLabels` and are running and ready.

`clusterLabels` is a label selector on the pods, and all its pairs must match. Set the labels in the pod template of the Deployment, not only on the Deployment itself. Without `clusterLabels`, every pod of the namespace is a member. A pod whose own labels do not match, or whose `podName` is not its name, is not a member and never becomes the leader: it logs `The list of cluster members ... does not contain the current Pod`.

-   The leader renews the lease every `retryPeriodMillis` (randomized with `jitterFactor`). When it cannot renew the lease, the pod stops being the leader `renewDeadlineMillis` after its last successful renewal, and its clustered routes stop.
    
-   Another pod takes the lease only when the pod named in it is no longer a member (the pod is gone, not running or not ready), or when the leader gave the lease up. A lease that is not renewed does not make another pod the leader.
    
-   A pod that takes the lease from a pod that is no longer a member waits `leaseDurationMillis` before it acts as the leader, so the old leader has time to stop. A pod that takes a lease that was given up acts as the leader at once.
    
-   A leader gives the lease up when its cluster service stops, after it has stopped acting as the leader.
    

The service checks the options at startup: `leaseDurationMillis` must be greater than `renewDeadlineMillis`, which must be greater than `jitterFactor` times `retryPeriodMillis`. With these margins, the old leader stops before the new one starts.

Leadership rests on these timings, not on fencing. A long JVM pause, such as a garbage collection, or a route that takes long to stop can let two pods do the work of the leader for a short time. Make the work of a clustered route idempotent (for example with the Idempotent Consumer EIP), or protect it with a lock of its own, such as a database lock.

#### Permissions on Kubernetes

The pods need permission to list the pods of the namespace, and to read and write the lease:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: my-app-leader-election
rules:
  - apiGroups: ["coordination.k8s.io"]
    resources: ["leases"]
    verbs: ["get", "create", "update"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-leader-election
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: my-app-leader-election
subjects:
  - kind: ServiceAccount
    name: my-app
```

The Deployment uses the service account, and has the labels of `clusterLabels` on its pods:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app # the same as clusterLabels
    spec:
      serviceAccountName: my-app
      containers:
        - name: my-app
          image: my-registry/my-app:1.0
```

Without the permission no pod becomes the leader, and the log has the warning `Unable to retrieve the current lease resource`. With `leaseResourceType=ConfigMap` the role needs the same verbs on `configmaps`, in the API group `""`, instead of `leases`.

### ZooKeeperClusterService

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| id | The id of this member, different for each member, see [The id of a member](#_the_id_of_a_member). | A random id | String |
| nodes | The ZooKeeper servers to connect to, as host:port separated by commas, for example zk1:2181,zk2:2181,zk3:2181. |  | List |
| namespace | The Curator namespace, a path (without a leading slash) that Curator puts in front of all the paths it uses, basePath included. |  | String |
| reconnectBaseSleepTime | The base sleep time in milliseconds of the exponential backoff between two retries: the n-th retry waits this time multiplied by a random number from 1 to 2^n - 1. Not used when retryPolicy is set. | 1000 | long |
| reconnectBaseSleepTimeUnit | ReconnectBaseSleepTime TimeUnit | MILLISECONDS | TimeUnit |
| reconnectMaxSleepTime | The maximum sleep time between two retries. Not used when retryPolicy is set. | Integer.MAX\_VALUE | long |
| reconnectMaxSleepTimeUnit | ReconnectMaxSleepTime TimeUnit | MILLISECONDS | TimeUnit |
| reconnectMaxRetries | The maximum number of times that Curator retries a ZooKeeper operation that failed on a connection problem, with exponential backoff. At most 29. Not used when retryPolicy is set. | 3 | int |
| sessionTimeout | The ZooKeeper session timeout in milliseconds that Curator requests; the server bounds it between its minimum and maximum session timeouts. When the session expires, ZooKeeper deletes the election node of this member, so another member can become the leader. | 60000 | long |
| sessionTimeoutUnit | The session timeout TimeUnit | MILLISECONDS | TimeUnit |
| connectionTimeout | The connection timeout in milliseconds | 15000 | long |
| connectionTimeoutUnit | The connection timeout TimeUnit | TimeUnit.MILLISECONDS | TimeUnit |
| authInfoList | List of AuthInfo objects with scheme and auth |  | List |
| maxCloseWait | The time in milliseconds that closing the Curator client waits for its background threads to end. | 1000 | long |
| maxCloseWaitUnit | MaxCloseWait TimeUnit | MILLISECONDS | TimeUnit |
| retryPolicy | A custom Curator RetryPolicy to retry the failed ZooKeeper operations with. When not set, an ExponentialBackoffRetry built from reconnectBaseSleepTime, reconnectMaxRetries and reconnectMaxSleepTime. |  | RetryPolicy |
| basePath | The ZooKeeper path under which each cluster namespace has its leader election node, named basePath/namespace. |  | String |

### ConsulClusterService

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| url | The URL of Consul, such as `[http://consul:8500](http://consul:8500)`. |  | String |
| sessionTtl | The time to live in seconds of the Consul session of this member. When the session is not renewed within it, Consul invalidates the session and releases the lock it holds, so another member can take the leadership. Consul accepts 10 to 86400 seconds. | 60 | int |
| sessionLockDelay | The lock delay in seconds of the Consul session: after Consul invalidates the session, no session can acquire the lock it held for this time. Consul accepts 0 to 60 seconds. | 5 | int |
| sessionRefreshInterval | The time in seconds to wait before watching again after a failed query. The session is renewed before each watch attempt, so keep it well below sessionTtl. | 5 | int |
| rootPath | The key prefix in the Consul key/value store under which each cluster namespace has its lock key, named rootPath/namespace. | /camel | String |

### InfinispanClusterService

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| id | The id of this member, different for each member, see [The id of a member](#_the_id_of_a_member). | A random id | String |
| hosts | The Infinispan servers, as host:port separated by semicolons. |  | String |
| lifespan | The lifespan of the leader key and of the membership entry of this member in the cache; they are refreshed every half lifespan, so a leader that stops refreshing loses the leadership when its key expires. In the unit of lifespanTimeUnit, and at least 2. | 30 | long |
| lifespanTimeUnit | The time unit of lifespan. | SECONDS | TimeUnit |

### JGroupsRaftClusterService

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| jgroupsConfig | The path to the JGroups Raft configuration | raft.xml | String |
| jgroupsClusterName | The name of the JGroups cluster that the channel joins; all the cluster members must use the same name. | jgroupsraft-master | String |
| raftHandle | An existing RaftHandle (the JGroups channel and state machine of this member) to use instead of creating one from jgroupsConfig and id. The cluster service connects its channel while cluster views use it, and disconnects the channel, without closing it, when the last view stops. |  | org.jgroups.raft.RaftHandle |
| id | Unique Raft id of this member |  | String |