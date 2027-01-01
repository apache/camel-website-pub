# Avro

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This component provides a dataformat for avro, which allows serialization and deserialization of messages using Apache Avro’s binary dataformat. Since Camel 3.2 rpc functionality was moved into separate `camel-avro-rpc` component.

> **Tip**
> There is also `camel-jackson-avro` which is a more powerful Camel dataformat for using Avro.

You can easily generate classes from a schema, using maven, ant etc. More details can be found at the [Apache Avro documentation](http://avro.apache.org/docs/current/).

-   **Category**: Binary
-   **Use it as**: `avro` in `marshal` and `unmarshal`, with the `library` `ApacheAvro`
-   **Status**: Stable, since Camel 2.14
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/avro.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/avro.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-avro</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-avro-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-avro</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-avro` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (2) | [Message Body](#_generated_body)

## Avro Dataformat Options

The Avro dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **instanceClassName** (common) |  | `String` | Class name to use for marshal and unmarshalling. |
| **serializablePackages** (security) |  | `String` | Comma-separated list of additional packages that contain trusted Avro model classes. Avro 1.12+ validates classes resolved from schemas; Camel automatically trusts packages derived from the configured schema or instance class. |

## Message Body

The message body at each side of the Avro data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `pojo` | An Avro record: an object of a class the Avro compiler generated, or a GenericRecord of the schema of instanceClassName. Without instanceClassName the schema comes from the class of the body, so a GenericRecord fails. A Map is not converted. |
| **Marshal output** | `stream`, as binary | The record in Avro binary encoding, without the schema (not an Avro container file), in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `bytes`, `stream` or `file`, as binary | One record in Avro binary encoding, as marshal writes it: unmarshal fails without instanceClassName (or a schema set in Java). |
| **Unmarshal output** | `pojo` | An object of the class instanceClassName names; a GenericRecord when a schema set in Java has no class on the classpath.
With `instanceClassName` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Trusted packages apply to the whole JVM

Avro validates the classes it loads for a schema, and only loads classes from trusted packages. Camel adds the package of the `instanceClassName` option, the namespaces of the schema, and the packages of the `serializablePackages` option to these trusted packages.

Avro has one class validator for the whole JVM. So a package trusted by one data format is trusted for all Avro class resolution in the JVM: for every Avro data format, every [Avro RPC](../../4.22.x/avro-component.md) endpoint and every Camel context in the same JVM. A trusted package stays trusted until the JVM is restarted; stopping the route does not remove it. Only add packages that hold your own Avro model classes.

## Examples

### Avro Data Format usage

Using the avro data format is as easy as specifying that the class that you want to marshal or unmarshal in your route.

_Java-only: programmatic AvroDataFormat with schema_

```java
AvroDataFormat format = new AvroDataFormat(Value.SCHEMA$);

from("direct:in").marshal(format).to("direct:marshal");
from("direct:back").unmarshal(format).to("direct:unmarshal");
```

Where Value is an Avro Maven Plugin Generated class.

The same route can be expressed in XML or YAML:

**Java**

```java
from("direct:in")
    .marshal().avro(AvroLibrary.ApacheAvro, "org.apache.camel.dataformat.avro.Message")
    .to("log:out");
```

**XML**

```xml
<route>
    <from uri="direct:in"/>
    <marshal>
        <avro instanceClassName="org.apache.camel.dataformat.avro.Message" library="ApacheAvro"/>
    </marshal>
    <to uri="log:out"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - marshal:
            avro:
              instanceClassName: org.apache.camel.dataformat.avro.Message
              library: ApacheAvro
        - to:
            uri: log:out
```

> **Important**
> Set the library to `ApacheAvro` to use this data format. The default library is `Jackson`, which needs `camel-jackson-avro` or `camel-jackson3-avro` instead. Only the Java builder `dataFormat().avro()` has `ApacheAvro` as its default.

You can also define the data format once, and refer to it by its id from the routes:

_XML-only: a data format to use in several routes_

```xml
<camel>
  <dataFormats>
      <avro id="avro" instanceClassName="org.apache.camel.dataformat.avro.Message" library="ApacheAvro"/>
  </dataFormats>

  <route>
    <from uri="direct:in"/>
    <marshal><custom ref="avro"/></marshal>
    <to uri="log:out"/>
  </route>
</camel>
```

In the same manner, you can unmarshal using the avro data format.