# Syslog

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Syslog dataformat is used for working with [RFC3164](http://www.ietf.org/rfc/rfc3164.txt) and RFC5424 messages.

This component supports the following:

-   UDP consumption of syslog messages
    
-   Agnostic data format using either plain String objects or SyslogMessage model objects.
    
-   Type Converter from/to SyslogMessage and String
    
-   Integration with the [camel-mina](../mina-component.md) component.
    
-   Integration with the [camel-netty](../netty-component.md) component.
    
-   Encoder and decoder for the [Netty component](../netty-component.md).
    
-   Support for RFC5424 also.
    

-   **Category**: Monitoring
-   **Use it as**: `syslog` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.6
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/syslog.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/syslog.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-syslog</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-syslog-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-syslog</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-syslog` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Message Body](#_generated_body)

## RFC3164 Syslog protocol

Syslog uses the user datagram protocol (UDP) as its underlying transport layer mechanism. The UDP port that has been assigned to syslog is 514.

To expose a Syslog listener service, we reuse the existing [Mina Component](../mina-component.md) or [Netty Component](../netty-component.md) where we just use the `SyslogDataFormat` to marshal and unmarshal messages.

## Options

The Syslog dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |

## Message Body

The message body at each side of the Syslog data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text` or `pojo` | A SyslogMessage, or the text of a syslog message, which is parsed first. A missing facility, severity, hostname or timestamp gets a default. |
| **Marshal output** | `stream`, as text | The syslog message in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as text | An RFC 3164 or RFC 5424 message, decoded with the charset of the exchange. |
| **Unmarshal output** | `pojo` (`org.apache.camel.component.syslog.SyslogMessage`) | A SyslogMessage, an Rfc5424SyslogMessage for an RFC 5424 message. The facility, severity, hostname and timestamp are headers as well. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## RFC5424 Syslog protocol

To expose a Syslog listener service, we reuse the existing [Mina Component](../mina-component.md) or [Netty Component](../netty-component.md) where we just use the `SyslogDataFormat` to marshal and unmarshal messages

### Exposing a Syslog listener

The endpoint listens for UDP messages on port 10514. The default codec of Netty is disabled, so that the message is delivered as an `InputStream`:

**Java**

```java
from("netty:udp://localhost:10514?sync=false&allowDefaultCodec=false")
    .unmarshal(new SyslogDataFormat())
    .to("mock:stop1");
```

**XML**

```xml
<route>
  <from uri="netty:udp://localhost:10514?sync=false&amp;allowDefaultCodec=false"/>
  <unmarshal><syslog/></unmarshal>
  <to uri="mock:stop1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: netty:udp://localhost:10514
      parameters:
        sync: false
        allowDefaultCodec: false
      steps:
        - unmarshal:
            syslog: {}
        - to:
            uri: mock:stop1
```

The same route using [Mina Component](../mina-component.md)

**Java**

```java
from("mina:udp://localhost:10514")
    .unmarshal(new SyslogDataFormat())
    .to("mock:stop1");
```

**XML**

```xml
<route>
  <from uri="mina:udp://localhost:10514"/>
  <unmarshal><syslog/></unmarshal>
  <to uri="mock:stop1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina:udp://localhost:10514
      steps:
        - unmarshal:
            syslog: {}
        - to:
            uri: mock:stop1
```

### Sending syslog messages to a remote destination

**Java**

```java
from("direct:syslogMessages")
    .marshal(new SyslogDataFormat())
    .to("mina:udp://remotehost:10514");
```

**XML**

```xml
<route>
  <from uri="direct:syslogMessages"/>
  <marshal><syslog/></marshal>
  <to uri="mina:udp://remotehost:10514"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:syslogMessages
      steps:
        - marshal:
            syslog: {}
        - to:
            uri: mina:udp://remotehost:10514
```