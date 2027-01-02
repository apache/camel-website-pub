# Kubernetes with Spring Boot and Quarkus

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A Camel application needs nothing special on Kubernetes, and no operator. This page is for a Spring Boot or Quarkus project that you already have. It gives a complete Deployment, and explains the lines where a Camel application goes wrong most often.

> **Tip**
> Do you only have route files? The [Camel CLI](camel-jbang-kubernetes.md) builds the image, writes the manifests and deploys them.

![How a rollout replaces a pod. The new pod starts, and gets requests when its ready address answers 200. Then the old pod is told to stop. It goes on for 5 seconds, because requests still arrive. Then the web server finishes its requests for up to 20 seconds, and Camel finishes its messages for up to 30 seconds. After 60 seconds, Kubernetes kills what is left.](_images/kubernetes-rollout.svg)

## Add the health checks

Kubernetes must be able to ask if the application is alive and ready. Add this dependency:

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-observability-services-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-observability-services</artifactId>
</dependency>
```

It opens port `9876` with the health checks and the metrics, apart from the port of the application:

 
| Address | Tells |
| --- | --- |
| `/observe/health/live` | The application is not stuck. If this fails, Kubernetes restarts the pod. |
| `/observe/health/ready` | The application can work, and all routes are up. If this fails, the pod gets no requests. |
| `/observe/metrics` | Metrics for Prometheus |
> **Warning**
> On Spring Boot, there are also `/observe/health/liveness` and `/observe/health/readiness`. Do not use them for the probes. They only know Spring Boot: with a route that is down, `readiness` still answers `200`.

## Build the image

For Spring Boot, a small `Dockerfile` is enough:

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/orders-1.0.jar app.jar
USER 1000
ENTRYPOINT ["java", "-jar", "app.jar"]
```

A Quarkus project has its Dockerfiles in `src/main/docker`. `Dockerfile.jvm` is the usual one.

If you start Java from a script, write `exec java ...`. Without `exec`, the stop signal does not reach Java. Camel then never stops in an orderly way, and Kubernetes kills it.

## Deploy it

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
spec:
  replicas: 2
  selector:
    matchLabels:
      app: orders
  template:
    metadata:
      labels:
        app: orders
    spec:
      terminationGracePeriodSeconds: 60 (1)
      containers:
        - name: orders
          image: registry.example.com/orders:1.0
          ports:
            - name: http
              containerPort: 8080
            - name: management
              containerPort: 9876
          env:
            - name: JAVA_TOOL_OPTIONS (2)
              value: "-XX:MaxRAMPercentage=70"
            - name: CAMEL_MAIN_SHUTDOWN_TIMEOUT (1)
              value: "30"
            - name: SPRING_LIFECYCLE_TIMEOUT_PER_SHUTDOWN_PHASE (1)
              value: "20s"
            - name: DB_PASSWORD (3)
              valueFrom:
                secretKeyRef:
                  name: orders-db
                  key: password
          resources:
            requests:
              cpu: 500m
              memory: 512Mi
            limits:
              memory: 512Mi
          startupProbe: (4)
            httpGet:
              path: /observe/health/live
              port: management
            periodSeconds: 2
            failureThreshold: 60
          livenessProbe:
            httpGet:
              path: /observe/health/live
              port: management
          readinessProbe:
            httpGet:
              path: /observe/health/ready
              port: management
            periodSeconds: 5
          lifecycle:
            preStop: (5)
              sleep:
                seconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: orders
spec:
  selector:
    app: orders
  ports:
    - name: http
      port: 80
      targetPort: http
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>How long the application may take to stop. See <a href="#_stop_without_losing_work">Stop without losing work</a>. For Quarkus, use <code>QUARKUS_SHUTDOWN_TIMEOUT</code> in place of the Spring setting.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Java takes only a quarter of the memory of the container for its heap: 128 MB of 512 MB. This gives it 70%. The images of Quarkus already set 80%.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>Use it in <code>application.properties</code> as <code>${DB_PASSWORD}</code>.</td></tr><tr><td><i class="conum" data-value="4"></i><b>4</b></td><td><code>live</code> fails until Camel has started. The startup probe gives it two minutes, and the liveness probe waits for that. Without it, Kubernetes restarts an application that starts slowly, again and again.</td></tr><tr><td><i class="conum" data-value="5"></i><b>5</b></td><td>See <a href="#_stop_without_losing_work">Stop without losing work</a>. <code>sleep</code> needs Kubernetes 1.30. Before that, use <code>exec</code> with the command <code>sleep 5</code>.</td></tr></tbody></table>

An environment variable can set the options of Camel, as here `camel.main.shutdownTimeout`. So the same image runs in test and in production.

### When a new version is broken

Say a route of the new version does not come up. Its pod does not become ready, gets no requests, and the rollout stops there. The old pods go on:

```text
NAME                      READY   STATUS    RESTARTS   AGE
orders-7f5f9ccf84-nvl9n   0/1     Running   0          30s
orders-869dbb64c-55m2f    1/1     Running   0          33s
orders-869dbb64c-rwk8m    1/1     Running   0          37s
```

Ask the new pod what is wrong, and go back:

```bash
kubectl logs orders-7f5f9ccf84-nvl9n
kubectl rollout undo deployment/orders
```

By default, Camel does not start at all when a route fails to start. With the [supervising route controller](route-controller.md), it starts the other routes and tries that one again.

## Stop without losing work

Each rollout stops pods, and so does each node that is replaced. Three things must fit together:

**Requests still arrive for a moment.** Kubernetes stops a pod and takes it out of the Service at the same time. For a moment, others still send requests to it. The `preStop` line keeps the application working for 5 more seconds. In a test with Spring Boot and constant requests, 5 to 9 of them failed at each rollout without that line, and none with it.

**Two waits follow each other.** First the web server finishes the requests it has, and then Camel finishes its messages. The defaults are too long for Kubernetes, which kills the pod after 30 seconds:

  
| Setting | Default | Above |
| --- | --- | --- |
| `preStop` | none | 5 s |
| Web server: `spring.lifecycle.timeout-per-shutdown-phase` or `quarkus.shutdown.timeout` | Spring Boot 30 s, Quarkus none | 20 s |
| Camel: `camel.main.shutdownTimeout` | 45 s | 30 s |
| **Kubernetes: `terminationGracePeriodSeconds`** | **30 s** | **60 s**, more than the others together |
> **Important**
> Quarkus does not wait for requests by default: it closes their connections. Set `quarkus.shutdown.timeout`.

**Some work takes longer than any wait.** What happens to it depends on the source: a queue with a transacted route delivers the message again, a timer does not. See [Graceful Shutdown](graceful-shutdown.md).

## Several pods

Two pods are two applications with the same routes. What that means depends on how a route starts:

  
| Route starts with | With several pods | Take care |
| --- | --- | --- |
| HTTP | The Service shares the requests. | Keep no state in memory. |
| JMS queue | The broker shares the messages. | The order between messages is lost. |
| Kafka | The pods share the partitions. | More consumers than partitions do nothing. `consumersCount` counts for each pod. |
| Timer, scheduler, cron | It runs in **each** pod. | Use a leader, see below. |
| File | Each pod has its own disk, which is empty after a restart. | With a shared volume, use a leader, or a [read lock](../components/4.22.x/file-component.md) that works between machines. |
| FTP, database polling | Each pod takes the same files or rows. | Use a leader, or let only one get each row. |

### Run a route in one pod only

Put `master:` in front of the endpoint. The pods elect a leader, and only the leader runs the route:

**Java DSL**

```java
from("master:cleanup:timer:cleanup?period=60000")
    .to("sql:delete from sessions where expires < now()");
```

**XML DSL**

```xml
<route>
    <from uri="master:cleanup:timer:cleanup?period=60000"/>
    <to uri="sql:delete from sessions where expires &lt; now()"/>
</route>
```

**YAML DSL**

```yaml
- route:
    from:
      uri: master
      parameters:
        namespace: cleanup
        delegateUri: "timer:cleanup?period=60000"
      steps:
        - to:
            uri: sql
            parameters:
              query: delete from sessions where expires < now()
```

The label in the configuration is the one on the pods:

**Spring Boot**

```properties
camel.cluster.kubernetes.enabled = true
camel.cluster.kubernetes.clusterLabels.app = orders
```

**Quarkus**

```properties
quarkus.camel.cluster.kubernetes.labels.app = orders
```

The dependencies are `camel-master-starter` and `camel-kubernetes-cluster-service-starter` on Spring Boot, and `camel-quarkus-master` and `camel-quarkus-kubernetes-cluster-service` on Quarkus.

The pods need permission for this. Add the [Role and the ServiceAccount](clustering.md#_permissions_on_kubernetes), and set `serviceAccountName` in the Deployment. **Without it, the pods look healthy and no pod does the work.** The only sign is a warning in the log:

```text
Unable to retrieve the current lease resource leaders for group cleanup from Kubernetes
```

See who is the leader:

```bash
kubectl get leases
```

When the leader stops, another pod takes over in a few seconds. If the node of the leader dies, it can take some seconds more.

## When something is wrong

 
| You see | Look at |
| --- | --- |
| The pod restarts again and again while it starts | The startup probe gives too little time. `kubectl describe pod` says `Startup probe failed`. |
| The pod never gets ready | `kubectl logs`. Or ask it: `kubectl port-forward <pod> 9876`, and open `[http://localhost:9876/observe/health/ready](http://localhost:9876/observe/health/ready)`. |
| `OOMKilled` | The memory limit is too small, or `MaxRAMPercentage` leaves too little for threads and buffers. |
| Exit code `137`, without `OOMKilled` | Killed because it took too long to stop. Compare the waits with `terminationGracePeriodSeconds`, and check that Java gets the signal. A normal stop is `143` or `0`. |
| Some requests fail at each rollout | The `preStop` line is missing. |

## More

-   [Going to Production](production.md), for what to decide on any platform
    
-   [Delivery Guarantees](delivery-guarantees.md), for what happens to a message when a pod is killed
    
-   [Health Checks](health-check.md) and [Observability](observability.md)
    
-   [Secrets from Kubernetes and from vaults](security.md#_configuration_security_using_vaults)
    
-   [Security Policy Enforcement](security-policy.md), with the production profile
    
-   [Clustering](clustering.md)