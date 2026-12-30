# Resume Strategies

A resume strategy remembers how far a route has read, so that after a restart the consumer goes on from there instead of starting again. The position is called the _offset_: a byte position in a file, a record in a Kafka partition, or the last row read from a database.

The work is divided in three:

-   The route has the [Resumable](resumable-eip.md) EIP, which points to a resume strategy.
    
-   The **resume strategy** stores the offsets, for example in a Kafka topic, and loads them when the route starts.
    
-   The **consumer** asks the strategy where to start. Only the components in the table below do this.
    

Each time an exchange completes, Camel takes the offset from the `CamelOffset` header of the message and gives it to the strategy. If the exchange fails, the offset is not stored, so the data is read again after a restart.

> **Tip**
> Look for a simpler solution first. A Kafka consumer with a `groupId` already goes on where it stopped, and to skip files that were already read, a persistent [idempotent repository](idempotentConsumer-eip.md) on the file endpoint is enough. A resume strategy is for the positions these cannot remember, such as the place inside a large or growing file.

## Which components support it

  
| Component | What is stored | What you do in the route |
| --- | --- | --- |
| [File](../../4.22.x/file-component.md) | The byte position in a file (a `Long`), or the files of a directory that were read (a `File`) | Set the `CamelOffset` header, as in the example below |
| [Kafka](../../4.22.x/kafka-component.md) | The offset of each partition | Set the `CamelOffset` header to `KafkaResumable.of(exchange)`, from the package `org.apache.camel.component.kafka.consumer.support.resume`. After a restart, the last record is read again. |
| [MongoDB](../../4.22.x/mongodb-component.md) | The resume token of the change stream | Nothing: the consumer sets the header. See [Change Streams Resume](../../4.22.x/mongodb-component.md#_change_streams_resume). |
| [AWS Kinesis](../../4.22.x/aws2-kinesis-component.md) | The sequence number of each shard | Add a `KinesisConsumerOffsetProcessor` to the route, which sets the header, and see [Custom Resume Action](../../4.22.x/aws2-kinesis-component.md#_custom_resume_action) |
| [Cassandra CQL](../../4.22.x/cql-component.md) | What you choose, such as the last key | Set the header, and register a `ResumeAction` bean named `CamelCqlResumeAction` |
| [Couchbase](../../4.22.x/couchbase-component.md) | What you choose, such as the last key | Set the header, and register a `ResumeAction` bean named `CamelCqlResumeQuery` |
| [CouchDB](../../4.22.x/couchdb-component.md) | What you choose, such as the last sequence | Set the header, and register a `ResumeAction` bean named `CamelCouchDbResumeAction` |

For the databases, only you know how an offset changes the query. Camel calls the `ResumeAction` for every stored offset when the consumer starts, with its key and value, and your code uses them to set where the query starts.

The [Master](../../4.22.x/master-component.md) component passes the strategy on to the consumer it wraps, so a route that moves to another node goes on with the offsets of the first one.

## Example: read only what was added to a file

This route reads a log file that keeps growing. Each poll reads only the lines added since the last one, also when Camel was stopped in between. The offsets are stored in a Kafka topic. The example needs `camel-kafka` and `camel-caffeine`; start a local Kafka with `camel infra run kafka`.

First, the resume strategy. The cache holds the offsets in memory while Camel runs:

_Java-only: a resume strategy that stores the offsets in Kafka_

```java
import org.apache.camel.CamelConfiguration;
import org.apache.camel.CamelContext;
import org.apache.camel.component.caffeine.resume.CaffeineCache;
import org.apache.camel.processor.resume.kafka.KafkaResumeStrategyConfigurationBuilder;
import org.apache.camel.processor.resume.kafka.SingleNodeKafkaResumeStrategy;

public class FileOffsets implements CamelConfiguration {

    @Override
    public void configure(CamelContext context) {
        var configuration = KafkaResumeStrategyConfigurationBuilder.newBuilder()
                .withBootstrapServers("localhost:9092")
                .withTopic("file-offsets")
                .withResumeCache(new CaffeineCache<>(1000))
                .build();
        context.getRegistry().bind("fileOffsets", new SingleNodeKafkaResumeStrategy(configuration));
    }
}
```

Then the processor. It reads the rest of the file, and sets the new offset, which is where it started plus the number of bytes it read:

_Java-only: a processor that sets the offset_

```java
import java.io.File;
import java.io.InputStream;

import org.apache.camel.BindToRegistry;
import org.apache.camel.Exchange;
import org.apache.camel.Message;
import org.apache.camel.Processor;
import org.apache.camel.resume.Resumable;
import org.apache.camel.support.resume.Resumables;

@BindToRegistry("readNewLines")
public class ReadNewLines implements Processor {

    @Override
    public void process(Exchange exchange) throws Exception {
        Message message = exchange.getMessage();
        File file = message.getBody(File.class);
        Resumable start = message.getHeader("CamelFileInitialOffset", Resumable.class);

        byte[] added;
        try (InputStream in = message.getBody(InputStream.class)) {
            added = in.readAllBytes();
        }
        long end = start.getLastOffset().getValue(Long.class) + added.length;

        message.setBody(new String(added));
        message.setHeader(Exchange.OFFSET, Resumables.of(file, end));
    }
}
```

The route uses both by name:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:{{log.dir}}?fileName=app.log&noop=true&idempotent=false&delay=5000")
    .resumable("fileOffsets")
    .process("readNewLines")
    .filter(simple("${body} != ''"))
        .log("New lines: ${body}")
    .end();
```

```xml
<route>
  <from uri="file:{{log.dir}}?fileName=app.log&amp;noop=true&amp;idempotent=false&amp;delay=5000"/>
  <resumable resumeStrategy="fileOffsets"/>
  <process ref="readNewLines"/>
  <filter>
    <simple>${body} != ''</simple>
    <log message="New lines: ${body}"/>
  </filter>
</route>
```

```yaml
- route:
    from:
      uri: file:{{log.dir}}
      parameters:
        fileName: app.log
        noop: true
        idempotent: false
        delay: 5000
      steps:
        - resumable:
            resumeStrategy: fileOffsets
        - process:
            ref: readNewLines
        - filter:
            expression:
              simple:
                expression: "${body} != ''"
            steps:
              - log:
                  message: "New lines: ${body}"
```

Start it with a file of two lines, stop it, add a third line and start it again. The second time, only the third line is read:

```text
New lines: line 1
line 2
```

```text
New lines: line 3
```

Things to know about this example:

-   `noop=true` leaves the file in place, and `idempotent=false` lets the consumer read the same file again.
    
-   The directory must be an **absolute path**. Camel stores the offset under the absolute path of the file, and does not find it again when the endpoint has a relative one: it then reads the whole file every time, without a warning.
    
-   Read the content as an `InputStream`, as the offset counts bytes. See [Known Limitations](#_known_limitations).
    
-   Every poll gives a message, also when nothing was added, so the filter drops the empty ones.
    
-   If the file becomes shorter than the stored offset, for example when the log is rotated, the exchange fails.
    

## The DSL method

There are two ways to give the route its strategy:

-   By name, with `resumeStrategy`, as in the example above. This works in all DSLs.
    
-   With a configuration, in Java only. Camel then creates the strategy for you:
    

_Java-only: a resume strategy from its configuration_

```java
from("file:/var/log/app?fileName=app.log&noop=true&idempotent=false")
    .resumable().configuration(KafkaResumeStrategyConfigurationBuilder.newBuilder()
        .withBootstrapServers("localhost:9092")
        .withTopic("file-offsets")
        .withResumeCache(new CaffeineCache<>(1000)))
    .process("readNewLines");
```

### Intermittent Mode

When an exchange completes without a `CamelOffset` header, it fails with a `NoOffsetException`, as a forgotten offset would otherwise go unnoticed. If the route sets the offset only now and then, such as after every 100 records, turn on the intermittent mode, so a missing offset is ignored:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:/var/log/app?fileName=app.log&noop=true&idempotent=false")
    .resumable().resumeStrategy("fileOffsets").intermittent(true)
    .process("readNewLines");
```

```xml
<route>
  <from uri="file:/var/log/app?fileName=app.log&amp;noop=true&amp;idempotent=false"/>
  <resumable resumeStrategy="fileOffsets" intermittent="true"/>
  <process ref="readNewLines"/>
</route>
```

```yaml
- route:
    from:
      uri: file:/var/log/app
      parameters:
        fileName: app.log
        noop: true
        idempotent: false
      steps:
        - resumable:
            resumeStrategy: fileOffsets
            intermittent: true
        - process:
            ref: readNewLines
```

## Builtin Resume Strategies

  
| Strategy | Module | Where the offsets are stored |
| --- | --- | --- |
| `SingleNodeKafkaResumeStrategy` | `camel-kafka` | In a Kafka topic. Use one topic per route, with one node writing to it at a time. |
| `MongoDbResumeStrategy` | `camel-mongodb` | In a `StateRepository` of your choice. Only for the change streams of MongoDB. |
| `WriteAheadResumeStrategy` | `camel-wal` | In a local log file first, and then in another strategy that it wraps, so no offset is lost when Camel crashes. See [Write Ahead Log](../others/wal.md). |
| `TransientResumeStrategy` | `camel-core` | Nowhere: it only holds an adapter, for tests. |

### Configuring the Strategies

The Kafka strategy is configured with the `KafkaResumeStrategyConfigurationBuilder`. The bootstrap servers, the topic and the resume cache are needed. These are optional:

-   `withMaxInitializationDuration`: how long to wait at most for the stored offsets to load when the route starts (default 10 seconds). The route then starts without the offsets that are not loaded yet.
    
-   `withProducerProperty` and `withConsumerProperty`: any Kafka client setting, such as those for authentication.
    

### Implementing New Builtin Resume Strategies

New builtin resume strategies can be created by implementing the `ResumeStrategy` interface. Check the code for `SingleNodeKafkaResumeStrategy` for implementation details.

## Local Cache Support

The strategy keeps the offsets it loaded in a resume cache. Use `org.apache.camel.component.caffeine.resume.CaffeineCache` from `camel-caffeine`, with the maximum number of entries, or implement `org.apache.camel.resume.cache.ResumeCache`. Make it large enough for all the keys, such as all the files of a directory.

## Known Limitations

When using the converters with the file component, beware of the differences in the behavior from `Reader` and `InputStream`:

For instance, the behavior of:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:{{input.dir}}?noop=true&fileName={{input.file}}")
    .resumable("testResumeStrategy")
    .convertBodyTo(Reader.class)
    .process(this::process);
```

```xml
<route>
    <from uri="file:{{input.dir}}?noop=true&amp;fileName={{input.file}}"/>
    <resumable resumeStrategy="testResumeStrategy"/>
    <convertBodyTo type="java.io.Reader"/>
    <process ref="myProcessor"/>
</route>
```

```yaml
- route:
    from:
      uri: "file:{{input.dir}}"
      parameters:
        noop: true
        fileName: "{{input.file}}"
      steps:
        - resumable:
            resumeStrategy: testResumeStrategy
        - convertBodyTo:
            type: java.io.Reader
        - process:
            ref: myProcessor
```

It is different from the behavior of:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:{{input.dir}}?noop=true&fileName={{input.file}}")
    .resumable("testResumeStrategy")
    .convertBodyTo(InputStream.class)
    .process(this::process);
```

```xml
<route>
    <from uri="file:{{input.dir}}?noop=true&amp;fileName={{input.file}}"/>
    <resumable resumeStrategy="testResumeStrategy"/>
    <convertBodyTo type="java.io.InputStream"/>
    <process ref="myProcessor"/>
</route>
```

```yaml
- route:
    from:
      uri: "file:{{input.dir}}"
      parameters:
        noop: true
        fileName: "{{input.file}}"
      steps:
        - resumable:
            resumeStrategy: testResumeStrategy
        - convertBodyTo:
            type: java.io.InputStream
        - process:
            ref: myProcessor
```

**Reason**: the `skip` method in the Reader will skip characters, whereas the same method on the InputStream will skip bytes.

## Pausable Consumers API

The Pausable consumers API is a subset of the resume API that provides pause and resume features for supported components. With this API, it is possible to implement logic that controls the behavior of the consumer based on conditions that are external to the component. For instance, it makes it possible to pause the consumer if an external system becomes unavailable.

Currently, support for pausable consumers is available for the following components:

-   [camel-kafka](../../4.22.x/kafka-component.md)
    

To use the API, it needs an instance of a Consumer listener along with a predicate that tests whether to continue.

-   `org.apache.camel.resume.ConsumerListener`: the consumer listener interface. Camel already comes with pre-built consumer listeners, but users in need of more complex behaviors can create their own listeners.
    
-   a predicate that returns true if data consumption should resume or false if consumption should be put on pause
    

Usage example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("kafka:topic")
    .pausable(new KafkaConsumerListener(), o -> canContinue())
    .process(exchange -> LOG.info("Received an exchange: {}", exchange.getMessage().getBody()))
    .to("direct:destination");
```

```xml
<route>
    <from uri="kafka:topic"/>
    <pausable consumerListener="kafkaConsumerListener" untilCheck="canContinue"/>
    <log message="Received an exchange: ${body}"/>
    <to uri="direct:destination"/>
</route>
```

```yaml
- route:
    from:
      uri: kafka:topic
      steps:
        - pausable:
            consumerListener: kafkaConsumerListener
            untilCheck: canContinue
        - log:
            message: "Received an exchange: ${body}"
        - to:
            uri: direct:destination
- beans:
    - name: kafkaConsumerListener
      type: org.apache.camel.component.kafka.consumer.errorhandler.KafkaConsumerListener
    - name: canContinue
      type: com.foo.CanContinuePredicate
```

You can also integrate the pausable API and the consumer listener with the circuit breaker EIP. For instance, it’s possible to configure the circuit breaker so that it can manipulate the state of the listener based on success or on error conditions on the circuit.

One example would be to create an event watcher that checks for a downstream system availability. It watches for error events and, when they happen, it triggers a scheduled check. On success, it shuts down the scheduled check.

An example implementation of this approach would be similar to this:

_Java-only: creating the circuit breaker and binding it to the registry_

```java
CircuitBreaker circuitBreaker = CircuitBreaker.ofDefaults("pausable");

circuitBreaker.getEventPublisher()
    .onSuccess(event -> {
        LOG.info("Downstream call succeeded");
        if (executorService != null) {
            executorService.shutdownNow();
            executorService = null;
        }
    })
    .onError(event -> {
        LOG.info(
                "Downstream call error. Starting a thread to simulate checking for the downstream availability");

        if (executorService == null) {
            executorService = Executors.newSingleThreadScheduledExecutor();
            // In a real world scenario, it could be pinging a remote system or
            // running a similar check to determine whether it's available.
            executorService.scheduleAtFixedRate(() -> someCheckMethod(), 1, 1, TimeUnit.SECONDS);
        }
    });

// Binds the configuration to the registry
getCamelContext().getRegistry().bind("pausableCircuit", circuitBreaker);
```

The route then uses the circuit breaker by its name in the registry, `pausableCircuit`:

-   Java
    
-   XML
    
-   YAML
    

```java
from("kafka:topic")
    .pausable(new KafkaConsumerListener(), o -> canContinue())
    .routeId("pausable-it")
    .process(exchange -> LOG.info("Got record from Kafka: {}", exchange.getMessage().getBody()))
    .circuitBreaker()
        .resilience4jConfiguration().circuitBreaker("pausableCircuit").end()
        .to("direct:downstream")
    .end();
```

```xml
<route id="pausable-it">
    <from uri="kafka:topic"/>
    <pausable consumerListener="kafkaConsumerListener" untilCheck="canContinue"/>
    <log message="Got record from Kafka: ${body}"/>
    <circuitBreaker>
        <resilience4jConfiguration circuitBreaker="pausableCircuit"/>
        <to uri="direct:downstream"/>
    </circuitBreaker>
</route>
```

```yaml
- route:
    id: pausable-it
    from:
      uri: kafka:topic
      steps:
        - pausable:
            consumerListener: kafkaConsumerListener
            untilCheck: canContinue
        - log:
            message: "Got record from Kafka: ${body}"
        - circuitBreaker:
            resilience4jConfiguration:
              circuitBreaker: pausableCircuit
            steps:
              - to:
                  uri: direct:downstream
```