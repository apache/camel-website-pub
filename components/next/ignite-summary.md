# Ignite

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Apache Ignite](https://ignite.apache.org/docs/ignite2/latest/) is a memory that several copies of an application share: caches, queues, sets, counters and messages. It runs inside your application, so you need no server.

![apache ignite](_images/apache-ignite.png)

## Ignite components

See the following for usage of each component:

[Ignite Cache](ignite-cache-component.md)

Perform cache operations on an Ignite cache or consume changes from a continuous query.

[Ignite Compute](ignite-compute-component.md)

Run compute operations on an Ignite cluster.

[Ignite Events](ignite-events-component.md)

Receive the events that the local Ignite node records, such as cache, task and discovery events.

[Ignite ID Generator](ignite-idgen-component.md)

Generate unique IDs from an Ignite atomic sequence that the nodes of the cluster share.

[Ignite Messaging](ignite-messaging-component.md)

Send and receive messages from an Ignite topic.

[Ignite Queues](ignite-queue-component.md)

Add, take and inspect the elements of a distributed Ignite queue.

[Ignite Sets](ignite-set-component.md)

Add, remove and inspect the elements of a distributed Ignite set.

## Start Ignite

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ignite</artifactId>
    <version>${camel.version}</version> <!-- use the same version as your Camel core version -->
</dependency>
```

When you use one Ignite component, one line in `application.properties` starts a node for it:

```properties
camel.component.ignite-cache.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

Ignite works with the inner parts of Java, and Java must allow it. Otherwise, you see `java.nio.DirectByteBuffer.address field is unavailable`. This starts a route with the Camel CLI:

```bash
export JAVA_TOOL_OPTIONS="--add-opens=java.base/java.nio=ALL-UNNAMED \
  --add-opens=java.base/sun.nio.ch=ALL-UNNAMED \
  --add-opens=java.base/java.util=ALL-UNNAMED \
  --add-opens=java.base/java.lang=ALL-UNNAMED \
  --add-opens=java.base/java.lang.invoke=ALL-UNNAMED"
camel run orders.camel.yaml application.properties
```

Some features of Ignite need more of them, see its [list](https://ignite.apache.org/docs/ignite2/latest/quick-start/java).

## One Node for Several Components

Each component starts a node of its own. With two of them, you see `Default Ignite instance has already been started`. So start the node yourself, and give it to each component that you use. Do this also for one component alone, when your route begins with `ignite-messaging` or `ignite-events`:

_Java-only: one node for two components_

```java
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.component.ignite.cache.IgniteCacheComponent;
import org.apache.camel.component.ignite.messaging.IgniteMessagingComponent;
import org.apache.ignite.Ignite;
import org.apache.ignite.Ignition;
import org.apache.ignite.configuration.IgniteConfiguration;

public class IgniteSetup extends RouteBuilder {

    @Override
    public void configure() {
        IgniteConfiguration config = new IgniteConfiguration();
        config.setIgniteInstanceName("shop");

        Ignite ignite = Ignition.start(config);
        getContext().addComponent("ignite-cache",
                IgniteCacheComponent.fromIgnite(ignite));
        getContext().addComponent("ignite-messaging",
                IgniteMessagingComponent.fromIgnite(ignite));
    }
}
```

There is a class for each component: `IgniteCacheComponent`, `IgniteMessagingComponent`, `IgniteEventsComponent`, `IgniteComputeComponent`, `IgniteQueueComponent`, `IgniteSetComponent` and `IgniteIdGenComponent`. Your routes can be in another file, and in XML or YAML. With the Camel CLI, add `--dep=camel:ignite`, as this class uses Ignite.

## Several Copies of Your Application

Each copy is a node, and together they are a cluster. Tell each node where the others can be, in the code that starts it:

_Java-only: the addresses of all nodes_

```java
TcpDiscoveryVmIpFinder addresses = new TcpDiscoveryVmIpFinder();
addresses.setAddresses(List.of("10.0.0.11:47500..47509", "10.0.0.12:47500..47509"));
config.setDiscoverySpi(new TcpDiscoverySpi().setIpFinder(addresses));
```

When a node has joined, Ignite writes `Topology snapshot` with `servers=2` to the log.

-   Without this, Ignite looks for other nodes with multicast. Many networks and firewalls block it, and then each copy works alone, without an error. Where it works, a different application in the same network can join too
    
-   For Kubernetes and the clouds, Ignite has other ways to find the nodes, see [Clustering](https://ignite.apache.org/docs/ignite2/latest/clustering/clustering)
    
-   The data is in memory only, and each entry is on one node. When this node stops, its entries are lost. Set `backups` for a cache to keep a copy on another node, or let Ignite store its data on disk
    
-   With `setClientMode(true)`, your application has no data, and uses the nodes of others
    

## The exact rules

The rest of the page is for looking up.

## Ways to Give a Node to a Component

 
| Option | What it is |
| --- | --- |
| `ignite` | A node that runs already. The component neither starts nor stops it. It wins over the others |
| `configurationResource` | A Spring XML file of Ignite: a path, a URL or an `InputStream`. The component starts a node with it, and stops it. It also needs the JAR `org.apache.ignite:ignite-spring` |
| `igniteConfiguration` | An `IgniteConfiguration`. The component starts a node with it, and stops it |

In Java, each component class has a method for each of them: `fromIgnite`, `fromConfiguration`, `fromInputStream`, `fromUrl` and `fromLocation`.

## General options

All endpoints share the following options:

     
| Option | Type | Default value | Description | propagateIncomingBodyIfNoReturnValue | boolean |
| --- | --- | --- | --- | --- | --- |
| true | If the underlying Ignite operation returns void (no return type), this flag says whether the message keeps its body. When `false`, the body is empty. | treatCollectionsAsCacheObjects | boolean | false | Some Ignite operations can deal with multiple elements at once, if passed a Collection. Enabling this option will treat Collections as a single object, invoking the operation variant for cardinality 1. |