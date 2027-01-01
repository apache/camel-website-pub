# Fory

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Fory is a Data Format that uses the [Fory Library](https://fory.apache.org/)

> **Note**
> Apache Fory is not supporting architecture using Big Endian (s390x, for instance).

-   **Category**: Binary
-   **Use it as**: `fory` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 4.9
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/fory.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/fory.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-fory</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-fory-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-fory</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-fory` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (4) | [Message Body](#_generated_body)

## Fory Options

The Fory dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **unmarshalType** (common) |  | `String` | Class of the java type to use when unmarshalling. |
| **requireClassRegistration** (security) | `true` | `Boolean` | Whether to require register classes. |
| **threadSafe** (advanced) | `true` | `Boolean` | Whether to use the threadsafe Fory. |
| **allowAutoWiredFory** (advanced) | `true` | `Boolean` | Whether to auto-discover Fory from the registry. |

## Message Body

The message body at each side of the Fory data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `map`, `list` or `pojo` | An object of the unmarshalType class, or a List, a Map or another type Fory registers itself; another class only with requireClassRegistration false. A String or bytes are serialized as objects, not written as they are. |
| **Marshal output** | `stream`, as binary | The Fory binary data in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `bytes`, `stream` or `file`, as binary | Fory binary data, as marshal writes it. |
| **Unmarshal output** | `unknown` | The object marshal wrote, of the class in the data: unmarshalType only registers a class and does not convert the result. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

Fory only serializes registered classes by default (`requireClassRegistration`). The data format registers the `unmarshalType` class, so set it on marshal as well as on unmarshal:

```yaml
- route:
    from:
      uri: direct:marshal
      steps:
        - marshal:
            fory:
              unmarshalType: com.example.Order
        - to:
            uri: mock:marshal
- route:
    from:
      uri: direct:unmarshal
      steps:
        - unmarshal:
            fory:
              unmarshalType: com.example.Order
        - to:
            uri: mock:unmarshal
```