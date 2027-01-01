# ZooKeeper Master

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The **zookeeper-master:** endpoint provides a way to ensure only a single consumer in a cluster consumes from a given endpoint; with automatic fails over if that JVM dies.

This can be beneficial if you need to consume from some legacy back end that either doesn’t support concurrent consumption or due to commercial or stability reasons, you can only have a single connection at any point in time.

-   **Category**: Clustering, Management, Big Data
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/zookeeper-master.md), [Quarkus](../../camel-quarkus/next/reference/extensions/zookeeper-master.md) (JVM only)
-   **Secrets**: [`zooKeeperPassword`](#_component_option_zooKeeperPassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run zookeeper` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-zookeeper-master</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-zookeeper-master-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-zookeeper-master</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-zookeeper-master` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Using the master endpoint

Prefix any camel endpoint with **zookeeper-master:someName:** where _someName_ is a logical name and is used to acquire the master lock. e.g.

**Java**

```java
from("zookeeper-master:cheese:jms:foo")
    .to("activemq:wine");
```

**XML**

```xml
<route>
  <from uri="zookeeper-master:cheese:jms:foo"/>
  <to uri="activemq:wine"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: zookeeper-master:cheese:jms:foo
      steps:
        - to:
            uri: activemq:wine
```

The above simulates the \[Exclusive Consumers\]([http://activemq.apache.org/exclusive-consumer.html](http://activemq.apache.org/exclusive-consumer.md)) type feature in ActiveMQ; but on any third party JMS provider that maybe doesn’t support exclusive consumers.

## URI format

```
zookeeper-master:name:endpoint[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (8) | [Message Body](#_generated_body)

Where endpoint is any Camel endpoint, you want to run in master/slave mode.

## Examples

You can protect a clustered Camel application to only consume files from one active node.

**Java**

```java
from("zookeeper-master:myGroup:file:target/inbox?delete=true")
    .log(name + " - Received file: ${file:name}")
    .delay(delay)
    .log(name + " - Done file:     ${file:name}")
    .to("file:target/outbox");
```

**XML**

```xml
<route>
  <from uri="zookeeper-master:myGroup:file:target/inbox?delete=true"/>
  <log message="${file:name}"/>
  <to uri="file:target/outbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: zookeeper-master:myGroup:file:target/inbox?delete=true
      steps:
        - log:
            message: "${file:name}"
        - to:
            uri: file:target/outbox
```

ZooKeeper will by default connect to `localhost:2181`, but you can configure this on the component level.

_Java-only: programmatic component configuration_

```java
MasterComponent master = new MasterComponent();
master.setZooKeeperUrl("myzookeeper:2181");
```

However, you can also configure the url of the ZooKeeper ensemble using environment variables.

```bash
export ZOOKEEPER_URL="myzookeeper:2181"
```

When no `zooKeeperPassword` is configured, the password can also be set with the `zookeeper.password` system property.

### Master RoutePolicy

You can also use a `RoutePolicy` to control routes in master/slave mode.

When doing so, you must configure the route policy with

-   url to zookeeper ensemble
    
-   name of the cluster group
    
-   **important** and set the route to not auto startup
    

A little example

_Java-only: programmatic RoutePolicy configuration_

```java
MasterRoutePolicy master = new MasterRoutePolicy();
master.setZooKeeperUrl("localhost:2181");
master.setGroupName("myGroup");

// its import to set the route to not auto startup
// as we let the route policy start/stop the routes when it becomes a master/slave, etc.
from("file:target/inbox?delete=true").noAutoStartup()
    // use the zookeeper master route policy in the clustered group
    // to run this route in master/slave mode
    .routePolicy(master)
    .log(name + " - Received file: ${file:name}")
    .delay(delay)
    .log(name + " - Done file:     ${file:name}")
    .to("file:target/outbox");
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The ZooKeeper Master endpoint is configured using URI syntax:

```
zookeeper-master:groupName:consumerEndpointUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **groupName** (consumer) | **Required** The name of the group. The nodes that use the same group name (and zkRoot) form one group, and only its master runs the consumer. It is the name of the znode of the group under zkRoot. |  | String |
| **consumerEndpointUri** (consumer) | **Required** The URI of the endpoint whose consumer only the master of the group runs, such as file:inbox. The other nodes stand by and take over when the ephemeral znode of the master is removed (the master stops, or its ZooKeeper session ends). The query parameters of the zookeeper-master URI are passed on to this endpoint. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.zookeeper-master.`

All 8 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **maximumConnectionTimeout** (consumer) | The connection timeout, in milliseconds, of the CuratorFramework client that the component creates: how long a ZooKeeper operation waits for the connection to the ensemble before it fails with a connection loss. The session timeout is not set and stays at the Curator default (60 seconds). Not used when the curator option or a curator bean is used. | 10000 | int |
| **zkRoot** (consumer) | The ZooKeeper path under which each group has its znode (zkRoot/groupName). Each node of the group creates an ephemeral sequential znode below it, and the node with the lowest sequence number is the master. Missing parent znodes are created. | /camel/zookeepermaster/clusters/master | String |
| **zooKeeperUrl** (consumer) | The connect string of the ZooKeeper ensemble: a comma-separated list of host:port pairs, such as zk1:2181,zk2:2181,zk3:2181. When not set, the ZOOKEEPER\_URL environment variable, then the ZK\_CLIENT\_SERVICE\_HOST and ZK\_CLIENT\_SERVICE\_PORT environment variables, then the zookeeper.url system property are used, and localhost:2181 at last. Not used when the curator option or a curator bean is used. | localhost:2181 | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **containerIdFactory** (advanced) | A custom factory of the container id: the id of this node in the group, which is stored in the znode of the node. The default factory uses the runtime.id system property, or a random UUID. The id must be unique among the nodes of a group: when several znodes of a group have the same container id, only the newest of them counts. |  | ContainerIdFactory |
| **curator** (advanced) | A started CuratorFramework client to connect to ZooKeeper with, instead of the client that the component creates from zooKeeperUrl, zooKeeperPassword and maximumConnectionTimeout. When not set, a CuratorFramework bean named curator in the registry is used, if there is one. The component does not close a client it did not create. |  | CuratorFramework |
| **zooKeeperPassword** (security) | The password that the client authenticates to ZooKeeper with, using the digest scheme and the user name fabric (auth info fabric:password). When not set, the zookeeper.password system property is used. The znodes the component creates get the open ACL of Curator (world:anyone), so the password does not protect them. Not used when the curator option or a curator bean is used. |  | String |

## Message Body

The message body at each side of the ZooKeeper Master component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | The body the consumer of the delegate endpoint (consumerEndpointUri) makes, such as the file of a file consumer: only the node that holds the leadership of the group runs it. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the ZooKeeper Master component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `ZooKeeperMasterWorld`
Fake: FakeZooKeeper: a ZooKeeper ensemble (sessions, ephemeral sequential znodes, one-time watches) with the other nodes of the group as sessions, behind a CuratorFramework shared as the curator bean

Tests: `ZooKeeperMasterDstTest`

 | 

**Covers:**

-   the master consumer (zookeeper-master endpoint) and the MasterRoutePolicy, on the real ZooKeeperGroup
    
-   connection losses shorter and longer than the session timeout (SUSPENDED, RECONNECTED, LOST)
    
-   other nodes that join, leave and die
    
-   a start of the consumer that fails and its retry; with the master consumer, a start that takes long
    
-   route stop and start, and a route of the policy removed and added again
    

**Faults:**

-   the connection to ZooKeeper is lost
    
-   the session expires
    
-   an operation answers slowly
    
-   the connection is lost before the answer of a write
    
-   the start of the consumer fails
    
-   the start of the consumer takes long
    

**Invariants:**

-   the client is used as ZooKeeper and Curator allow
    
-   this node runs its consumer only while it is the master
    
-   once the faults cleared, the master runs its consumer
    
-   a stopped consumer leaves no listener on the shared CuratorFramework
    
-   no znode of this node is left in the group after the final stop
    
-   the shared CuratorFramework and group factory are not closed
    
-   the world itself ran as planned
    





 | [CAMEL-25315](https://issues.apache.org/jira/browse/CAMEL-25315)

[CAMEL-26540](https://issues.apache.org/jira/browse/CAMEL-26540)

[CAMEL-26802](https://issues.apache.org/jira/browse/CAMEL-26802)

[CAMEL-26870](https://issues.apache.org/jira/browse/CAMEL-26870)

[CAMEL-26887](https://issues.apache.org/jira/browse/CAMEL-26887)

[CAMEL-27037](https://issues.apache.org/jira/browse/CAMEL-27037)

[CAMEL-27044](https://issues.apache.org/jira/browse/CAMEL-27044)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).