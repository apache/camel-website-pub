# JSonApi

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The JSonApi dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **dataFormatTypes** (common) |  | `String` | The classes to take into account for the marshalling. Multiple classes can be separated by comma. |
| **mainFormatType** (common) |  | `String` | The class to take into account while unmarshalling. |

## Message Body

The message body at each side of the JSonApi data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `pojo` or `list` | One resource object of a class dataFormatTypes names, annotated with @Type and @Id of JSONAPI-Converter, or a Collection or an array of them, written as a collection document whose data is an array. A Map fails. |
| **Marshal output** | `stream`, as json | The JSON:API document in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as json | 
 |
| **Unmarshal output** | `pojo`, `list` or `null` | The primary data as an object of the class mainFormatType names, or no body when the data is null. A collection document, whose data is an array, gives a List of them.

With `mainFormatType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

-   **Category**: JSON
-   **Use it as**: `jsonApi` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/jsonapi.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/jsonapi.md) (JVM only)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jsonapi</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jsonapi-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jsonapi</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-jsonapi` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (2) | [Message Body](#_generated_body)

## Usage

The `dataFormatTypes` are the resource classes, separated by commas. They are annotated with `@Type` and `@Id` of the JSONAPI-Converter library. On unmarshal, `mainFormatType` is the class of the primary data of the document:

```yaml
- route:
    from:
      uri: direct:marshal
      steps:
        - marshal:
            jsonApi:
              dataFormatTypes: com.example.Book,com.example.Author
        - to:
            uri: mock:marshal
- route:
    from:
      uri: direct:unmarshal
      steps:
        - unmarshal:
            jsonApi:
              dataFormatTypes: com.example.Book,com.example.Author
              mainFormatType: com.example.Book
        - to:
            uri: mock:unmarshal
```

### Collection documents

A JSON:API document whose primary data is an array, such as the answer to `GET /books`, is a collection document.

-   On unmarshal, a document whose `data` is an array gives a `java.util.List` of `mainFormatType` objects (an empty list for `"data": []`). A document whose `data` is one resource object gives that object, as before.
    
-   On marshal, a `java.util.Collection` or an array of resource objects is written as a collection document, whose `data` is an array. Any other body is written as one resource object.