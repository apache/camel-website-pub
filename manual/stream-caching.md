# Stream Caching

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A stream, such as the body of an HTTP response or a file, can only be read once. Stream caching keeps its content, so that each step of the route can read it from the start. It is on by default.

## Why Is My Message Empty?

When a body is empty although there was something in it, it was a stream that somebody has read before. These are the causes:

 
| Cause | What to do |
| --- | --- |
| Stream caching is off, for the route or for Camel. Then a predicate in a [Choice](../components/4.22.x/eips/choice-eip.md) is enough: it reads the body, and the next step gets nothing. | Turn it on again, or convert the body to a `String` or `byte[]` first, with [Convert Body To](../components/4.22.x/eips/convertBodyTo-eip.md) |
| Your processor or bean reads the body twice. Camel goes back to the start of the stream between two steps, but not within a step. | Read it once and keep it in a Java variable, or see [Reading the Body More Than Once in Your Own Code](#_reading_the_body_more_than_once_in_your_own_code) |
| The body is read after the exchange is done, for example with `ProducerTemplate`, and was cached on disk: the file is gone then. This gives a `NoSuchFileException`. | Ask for a `String` or a `byte[]`: `requestBody(uri, body, String.class)` |

## Turn It On or Off

Without stream caching, Camel does not have to keep the content. This helps a route that only moves big messages from one place to another, and never looks into them. Turn it off for one route:

**Java**

```java
from("file:inbox").streamCache(false)
    .to("ftp:server/outbox");
```

**XML**

```xml
<route streamCache="false">
    <from uri="file:inbox"/>
    <to uri="ftp:server/outbox"/>
</route>
```

**YAML**

```yaml
- route:
    streamCache: false
    from:
      uri: file:inbox
      steps:
        - to:
            uri: ftp:server/outbox
```

For all routes, use `camel.main.streamCachingEnabled = false` in `application.properties`, or `camelContext.setStreamCaching(false)` in Java. See also [Large payloads](large-payloads.md).

## Big Messages: Write Them to Disk

Camel keeps the streams in memory. To write the big ones to temporary files instead, set in `application.properties`:

```properties
camel.main.streamCachingSpoolEnabled = true
```

Streams above 128 KB then go to a file. Camel deletes it when the exchange is done. These settings change it:

```properties
# only streams above this size, in bytes
camel.main.streamCachingSpoolThreshold = 1048576

# where the files are
camel.main.streamCachingSpoolDirectory = /var/tmp/camel-streams

# encrypt the files
camel.main.streamCachingSpoolCipher = AES/CTR/NoPadding
```

### When Memory Is Short

You can also let it depend on how much of the memory is used, in percent. By default, both must be true: the message is big, _and_ the memory is short.

 
| Settings, after `camel.main.` | Written to disk |
| --- | --- |
| `streamCachingSpoolUsedHeapMemoryThreshold = 70` | Streams above 128 KB, when more than 70% of the memory is used |
| `streamCachingSpoolUsedHeapMemoryThreshold = 70` `streamCachingAnySpoolRules = true` | Streams above 128 KB, and all streams when more than 70% is used |
| `streamCachingSpoolUsedHeapMemoryThreshold = 70` `streamCachingSpoolThreshold = -1` | All streams when more than 70% is used, whatever their size |

The percentage is of the maximum heap. With `streamCachingSpoolUsedHeapMemoryLimit = Committed`, it is of what the JVM has reserved so far.

### The Folder

The default is `${java.io.tmpdir}/camel/camel-tmp-#uuid#`. A name can have these parts:

 
| Part | Is replaced with |
| --- | --- |
| `#uuid#` | A random UUID |
| `#camelId#` or `#name#` | The name of the CamelContext |
| `#counter#` | A number that counts up |
| `${env:key}` | An environment variable |
| `${key}` | A system property of the JVM |

Camel removes the folder when it stops. In a container, check that there is enough space in it. In Kubernetes, this is often an `emptyDir` volume.

## Reading the Body More Than Once in Your Own Code

Camel goes back to the start of the stream before and after each step of the route. When one processor or bean reads the body twice, the second read is empty. Read it once into a Java variable, or go back to the start yourself:

```java
public void process(Exchange exchange) {
    // goes back to the start, and reads the body
    String first = ExchangeHelper.getBodyAndResetStreamCache(exchange, String.class);
    String second = ExchangeHelper.getBodyAndResetStreamCache(exchange, String.class);

    // or only go back to the start
    MessageHelper.resetStreamCache(exchange.getMessage());
}
```

The same holds for the original message, `exchange.getUnitOfWork().getOriginalInMessage()`: when it was a stream, call `MessageHelper.resetStreamCache` on it first.

## Streams in the Log

The [Log](../components/4.22.x/log-component.md) component and the [Tracer](tracer.md) do not write the content of a stream, only its type:

```text
[Body is instance of java.io.InputStream]
```

To see the content, set in `application.properties`:

```properties
camel.main.globalOptions[CamelLogDebugStreams] = true
```

Or in Java: `context.getGlobalOptions().put(Exchange.LOG_DEBUG_BODY_STREAMS, "true")`.

## Options

In `application.properties`, each option starts with `camel.main.streamCaching`, for example `camel.main.streamCachingBufferSize`. In Java, they are on `camelContext.getStreamCachingStrategy()`. For classic Spring XML, see [Spring XML](spring-xml-extensions.md#_stream_caching).

  
| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns stream caching on or off |
| `allowClasses` |  | The only classes to cache, separated by comma. By default, Camel caches all streams, also readers. |
| `denyClasses` |  | Classes that are not cached, separated by comma |
| `bufferSize` | `16384` | The size of the buffer in memory, in bytes |
| `spoolEnabled` | `false` | Writes big streams to disk |
| `spoolThreshold` | `131072` | Bigger streams go to disk, in bytes. With `0` or `-1`, the size does not matter. |
| `spoolDirectory` | in the temporary folder | Where the files are |
| `spoolCipher` |  | Encrypts the files, for example with `AES/CTR/NoPadding` |
| `spoolUsedHeapMemoryThreshold` | `0` | From how much used memory on, in percent, 1 to 99 |
| `spoolUsedHeapMemoryLimit` | `Max` | `Max` or `Committed`: the percentage is of the maximum heap or of the reserved one |
| `anySpoolRules` | `false` | With `true`, one rule is enough. Otherwise, all must agree. |
| `removeSpoolDirectoryWhenStopping` | `true` | Removes the folder when Camel stops |
| `statisticsEnabled` | `false` | Counts the streams in memory and on disk, to see them in JMX |

## In Java Code

**Your own rule for what goes to disk**: implement `StreamCachingStrategy.SpoolRule`, with the method `boolean shouldSpoolCache(long length)`. Add it with `getStreamCachingStrategy().addSpoolRule(rule)`, or with the name of a bean or a class:

```properties
camel.main.streamCachingSpoolRules = #class:com.foo.MySpoolRule
```

**Cache at one point only**: in a route without stream caching, `StreamCachingProcessor` makes the body readable more than once from there on:

```java
from("direct:start").streamCache(false)
    .process(new StreamCachingProcessor())
    .to("log:cached");
```

### A Folder for Each Route

To choose the folder for each exchange, override `resolveSpoolDirectory`. Camel creates the folder when it is not there:

```java
DefaultStreamCachingStrategy strategy = new DefaultStreamCachingStrategy() {
    @Override
    public File resolveSpoolDirectory(Exchange exchange) {
        String routeId = exchange.getFromRouteId();
        if (routeId != null) {
            return new File(getSpoolDirectory(), routeId);
        }
        return getSpoolDirectory();
    }
};
context.setStreamCachingStrategy(strategy);
```