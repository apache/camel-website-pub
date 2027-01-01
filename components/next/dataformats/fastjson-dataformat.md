# JSON Fastjson

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Fastjson is a Data Format that uses the [Fastjson Library](https://github.com/alibaba/fastjson)

**Java**

```java
from("activemq:My.Queue")
    .marshal().json(JsonLibrary.Fastjson)
    .to("mqseries:Another.Queue");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <marshal><json library="Fastjson"/></marshal>
  <to uri="mqseries:Another.Queue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - marshal:
            json:
              library: Fastjson
        - to:
            uri: mqseries:Another.Queue
```

-   **Category**: JSON
-   **Use it as**: `json` in `marshal` and `unmarshal`, with the `library` `Fastjson`
-   **Status**: Stable, since Camel 2.20
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/fastjson.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/fastjson.md) (JVM only)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-fastjson</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-fastjson-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-fastjson</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-fastjson` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (3) | [Message Body](#_generated_body)

## Fastjson Options

The JSON Fastjson dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **prettyPrint** (common) | `false` | `Boolean` | To enable pretty printing output nicely formatted. Is by default false. |
| **unmarshalType** (common) |  | `String` | Class name of the java type to use when unmarshalling. |
| **contentTypeHeader** (common) | `true` | `Boolean` | Whether the data format should set the Content-Type header with the type from the data format. For example application/xml for data formats marshalling to XML, or application/json for data formats marshalling to JSON. |

## Message Body

The message body at each side of the JSON Fastjson data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `any` | A Map, a List or a POJO to write as JSON. Bytes, a stream, a file from a file consumer, or a String with a JSON object or array is written as it is; any other String becomes a JSON string. |
| **Marshal output** | `stream`, as json | The JSON in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as json | 
 |
| **Unmarshal output** | `map` or `list` | A Map (fastjson JSONObject) for a JSON object, a List (JSONArray) for an array.

With `unmarshalType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## A body that is already JSON

A body that already is the JSON text is written as it is, not serialized as a Java object: a file from a consumer such as file or ftp, an `InputStream`, a `byte[]`, and a `String` whose text is a JSON object or array (it starts with `{` and ends with `}`, or `[` and `]`). So `marshal: json` after reading a JSON file, or after building the JSON with a template or a Simple expression, sends that JSON unchanged. Any other `String` is written as a JSON string, and POJOs, maps and lists are marshalled as usual. The Jackson, Gson, Jsonb and Fastjson JSON data formats do the same.