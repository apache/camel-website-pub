# Protobuf Jackson 2

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Jackson Protobuf is a Data Format which uses the [Jackson library](https://github.com/FasterXML/jackson/) with the [Protobuf extension](https://github.com/FasterXML/jackson-dataformats-binary) to unmarshal a Protobuf payload into Java objects or to marshal Java objects into a Protobuf payload.

> **Tip**
> If you are familiar with Jackson, this Protobuf data format behaves in the same way as its JSON counterpart, and thus can be used with classes annotated for JSON serialization/deserialization.

**Java**

```java
from("kafka:topic")
    .unmarshal().protobuf(ProtobufLibrary.Jackson, JsonNode.class)
    .to("log:info");
```

**XML**

```xml
<route>
  <from uri="kafka:topic"/>
  <unmarshal><protobuf library="Jackson" unmarshalType="com.fasterxml.jackson.databind.JsonNode"/></unmarshal>
  <to uri="log:info"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:topic
      steps:
        - unmarshal:
            protobuf:
              library: Jackson
              unmarshalType: com.fasterxml.jackson.databind.JsonNode
        - to:
            uri: log:info
```

-   **Category**: Binary
-   **Use it as**: `protobuf` in `marshal` and `unmarshal`, with the `library` `Jackson`
-   **Status**: Stable, since Camel 3.10
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/jackson-protobuf.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/jackson-protobuf.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jackson-protobuf</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jackson-protobuf-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jackson-protobuf</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-jackson-protobuf` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (18) | [Message Body](#_generated_body)

## Protobuf Jackson Options

The Protobuf Jackson 2 dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **objectMapper** (advanced) |  | `String` | Lookup and use the existing ObjectMapper with the given id when using Jackson. |
| **useDefaultObjectMapper** (common) | `true` | `Boolean` | Whether to lookup and use default Jackson ObjectMapper from the registry. The registry is only searched when autoDiscoverObjectMapper is true as well. |
| **autoDiscoverObjectMapper** (common) | `false` | `Boolean` | If set to true (and useDefaultObjectMapper is true) then Camel will look for a Jackson ProtobufMapper in the registry, and use it when there is exactly one. The options of this data format that configure the mapper, such as include, enableFeatures and disableFeatures, are not applied to that ProtobufMapper. |
| **unmarshalType** (common) |  | `String` | Class name of the java type to use when unmarshalling. |
| **jsonView** (common) |  | `String` | When marshalling a POJO to JSON you might want to exclude certain fields from the JSON output. With Jackson you can use JSON views to accomplish this. This option is to refer to the class which has @JsonView annotations. |
| **include** (common) |  | `String` | If you want to marshal a pojo to JSON, and the pojo has some fields with null values. And you want to skip these null values, you can set this option to NON\_NULL. |
| **allowJmsType** (advanced) | `false` | `Boolean` | Used for JMS users to allow the JMSType header from the JMS spec to specify a FQN classname to use to unmarshal to. |
| **collectionType** (advanced) |  | `String` | Refers to a custom collection type to lookup in the registry to use. This option should rarely be used, but allows using different collection types than java.util.Collection based as default. |
| **useList** (common) | `false` | `Boolean` | To unmarshal to a List of Map or a List of Pojo. |
| **moduleClassNames** (advanced) |  | `String` | To use custom Jackson modules specified as a String with FQN class names. Multiple classes can be separated by comma. |
| **moduleRefs** (advanced) |  | `String` | To use custom Jackson modules referred from the Camel registry. Multiple modules can be separated by comma. |
| **enableFeatures** (common) |  | `String` | Set of features to enable on the Jackson ObjectMapper. Multiple features can be separated by comma. |
| **disableFeatures** (common) |  | `String` | Set of features to disable on the Jackson ObjectMapper. Multiple features can be separated by comma. |
| **allowUnmarshallType** (common) | `false` | `Boolean` | If enabled then Jackson is allowed to attempt to use the CamelJacksonUnmarshalType header during the unmarshalling. |
| **timezone** (advanced) |  | `String` | If set then Jackson will use the Timezone when marshalling/unmarshalling. |
| **schemaResolver** (advanced) |  | `String` | Optional schema resolver used to lookup schemas for the data in transit. |
| **autoDiscoverSchemaResolver** (advanced) | `true` | `Boolean` | When not disabled, the SchemaResolver will be looked up into the registry. |
| **contentTypeHeader** (common) | `true` | `Boolean` | Whether the data format should set the Content-Type header with the type from the data format. For example application/xml for data formats marshalling to XML, or application/json for data formats marshalling to JSON. |

## Message Body

The message body at each side of the Protobuf Jackson 2 data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `map` or `pojo` | A POJO, a Map or a JsonNode to write as the message of the protobuf schema of the schemaResolver. Text, bytes or a stream are not written as they are: marshal fails for them. |
| **Marshal output** | `stream`, as binary | The protobuf binary data in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `bytes`, `stream` or `file`, as binary | Protobuf binary data of the schema of the schemaResolver. A String fails. |
| **Unmarshal output** | `map` | A Map (LinkedHashMap) of the fields of the message; with unmarshalType an object of that class, such as JsonNode.
With `unmarshalType` set: an object of the class it names, or null.

Not known when `collectionType` or `useList` or `allowUnmarshallType` or `allowJmsType` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

### Configuring the `SchemaResolver`

Since Protobuf serialization is schema-based, this data format requires that you provide a SchemaResolver object that is able to look up the schema for each exchange that is going to be marshalled/unmarshalled.

You can add a single SchemaResolver to the registry, and it will be looked up automatically. Or you can explicitly specify the reference to a custom SchemaResolver.

### Using custom ProtobufMapper

You can configure `JacksonProtobufDataFormat` to use a custom `ProtobufMapper` in case you need more control of the mapping configuration.

Refer to your `ProtobufMapper` with the `objectMapper` option, such as `objectMapper=#myMapper`.

By default, Camel does not look up a `ProtobufMapper` in the registry. To look one up, set `autoDiscoverObjectMapper=true` (and leave `useDefaultObjectMapper` at its default, `true`). Camel then uses the `ProtobufMapper` only when there is exactly one in the registry, and otherwise creates its own. The options of the data format that configure the mapper, such as `include`, `enableFeatures`, `disableFeatures` and `timezone`, are not applied to a `ProtobufMapper` from the registry.