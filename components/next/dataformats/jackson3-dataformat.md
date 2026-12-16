# JSON Jackson 3

**Since Camel 4.19**

Jackson 3 is a Data Format that uses the [Jackson 3 Library](https://github.com/FasterXML/jackson)

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:My.Queue")
    .marshal().json(JsonLibrary.Jackson)
    .to("mqseries:Another.Queue");
```

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <marshal><json library="Jackson"/></marshal>
  <to uri="mqseries:Another.Queue"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - marshal:
            json:
              library: Jackson
        - to:
            uri: mqseries:Another.Queue
```

## Jackson 3 Options

The JSON Jackson 3 dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **objectMapper** (common) |  | `String` | Lookup and use the existing ObjectMapper with the given id when using Jackson. |
| **useDefaultObjectMapper** (common) | `true` | `Boolean` | Whether to lookup and use default Jackson ObjectMapper from the registry. The registry is only searched when autoDiscoverObjectMapper is true as well. |
| **autoDiscoverObjectMapper** (common) | `false` | `Boolean` | If set to true (and useDefaultObjectMapper is true) then Camel will look for a Jackson ObjectMapper in the registry, and use it when there is exactly one. The options of this data format that configure the mapper, such as include, prettyPrint, enableFeatures and disableFeatures, are not applied to that ObjectMapper. |
| **prettyPrint** (common) | `false` | `Boolean` | To enable pretty printing output nicely formatted. Is by default false. |
| **combineUnicodeSurrogates** (common) | `false` | `Boolean` | Force generator that outputs JSON content to combine surrogate pairs (if any) into 4-byte characters. This should be preferred when using 4-byte characters such as Japanese. |
| **unmarshalType** (common) |  | `String` | Class name of the java type to use when unmarshalling. |
| **jsonView** (advanced) |  | `String` | When marshalling a POJO to JSON you might want to exclude certain fields from the JSON output. With Jackson you can use JSON views to accomplish this. This option is to refer to the class which has @JsonView annotations. |
| **include** (advanced) |  | `String` | If you want to marshal a POJO to JSON, and the POJO has some fields with null values. And you want to skip these null values, you can set this option to NON\_NULL. |
| **allowJmsType** (advanced) | `false` | `Boolean` | Used for JMS users to allow the JMSType header from the JMS spec to specify a FQN classname to use to unmarshal to. |
| **collectionType** (advanced) |  | `String` | Refers to a custom collection type to lookup in the registry to use. This option should rarely be used, but allows using different collection types than java.util.Collection based as default. |
| **useList** (common) | `false` | `Boolean` | To unmarshal to a List of Map or a List of Pojo. |
| **moduleClassNames** (advanced) |  | `String` | To use custom Jackson modules specified as a String with FQN class names. Multiple classes can be separated by comma. |
| **moduleRefs** (advanced) |  | `String` | To use custom Jackson modules referred from the Camel registry. Multiple modules can be separated by comma. |
| **enableFeatures** (advanced) |  | `String` | Set of features to enable on the Jackson ObjectMapper. Multiple features can be separated by comma. A feature can be qualified with its enum class name (e.g. SerializationFeature.WRAP\_ROOT\_VALUE) to tell apart features with the same name. The features are names of Jackson enums such as SerializationFeature, DeserializationFeature or MapperFeature. |
| **disableFeatures** (advanced) |  | `String` | Set of features to disable on the Jackson ObjectMapper. Multiple features can be separated by comma. A feature can be qualified with its enum class name (e.g. SerializationFeature.WRAP\_ROOT\_VALUE) to tell apart features with the same name. The features are names of Jackson enums such as SerializationFeature, DeserializationFeature or MapperFeature. |
| **allowUnmarshallType** (common) | `false` | `Boolean` | If enabled then Jackson, Gson or JSON-B is allowed to attempt to use the CamelJacksonUnmarshalType, CamelGsonUnmarshalType or CamelJsonbUnmarshallType header during the unmarshalling. This should only be enabled when desired to be used. |
| **timezone** (advanced) |  | `String` | If set then Jackson will use the Timezone when marshalling/unmarshalling. Has no effect on the other JSON libraries, such as Gson and Fastjson. |
| **schemaResolver** (advanced) |  | `Object` | Optional schema resolver used to lookup schemas for the data in transit. |
| **autoDiscoverSchemaResolver** (advanced) | `true` | `Boolean` | When not disabled, the SchemaResolver will be looked up into the registry. |
| **namingStrategy** (common) |  | `String` | If set then Jackson will use the defined Property Naming Strategy. Possible values are: LOWER\_CAMEL\_CASE, LOWER\_DOT\_CASE, LOWER\_CASE, KEBAB\_CASE, SNAKE\_CASE and UPPER\_CAMEL\_CASE. |
| **contentTypeHeader** (common) | `true` | `Boolean` | Whether the data format should set the Content-Type header with the type from the data format. For example application/xml for data formats marshalling to XML, or application/json for data formats marshalling to JSON. |
| **maxStringLength** (advanced) |  | `Integer` | Sets the maximum string length (in chars or bytes, depending on input context). The default is 20,000,000. |

## Message Body

The message body at each side of the JSON Jackson 3 data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `any` | A Map, a List or a POJO to write as JSON. Text, bytes or a stream that is JSON already is written as it is. |
| **Marshal output** | `stream`, as json | The JSON in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as json | 
 |
| **Unmarshal output** | `map` or `list` | A Map (LinkedHashMap) for a JSON object, a List (ArrayList) for an array.

With `unmarshalType` set: an object of the class it names, or null.

-   With `useList=true`: `list`
    

Not known when `collectionType` or `useList` or `allowUnmarshallType` or `allowJmsType` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

### Using Jackson with the json() DSL

Jackson can also be used via the generic `json()` DSL method by specifying `JsonLibrary.Jackson`:

_Java-only: using the json() DSL method with JsonLibrary.Jackson_

```java
from("activemq:My.Queue")
  .marshal().json(JsonLibrary.Jackson)
  .to("mqseries:Another.Queue");
```

The `json()` method also supports additional parameters:

_Java-only: json() DSL with pretty print and unmarshal type_

```java
// Pretty print
from("activemq:My.Queue")
  .marshal().json(JsonLibrary.Jackson, true)
  .to("mqseries:Another.Queue");

// Specify unmarshal type
from("activemq:My.Queue")
  .unmarshal().json(JsonLibrary.Jackson, MyPojo.class)
  .to("mqseries:Another.Queue");
```

### 2 and 4 bytes characters

Jackson 3 by default outputs 4-byte characters (in languages such as Japanese) as surrogate pair, escaped. This is compliant with Json specification. This can however frustrate users, because it garbles regular output, such as names and texts with Unicode escapes. To avoid this, users commonly use 4-bytes would need to turn on `combineUnicodeSurrogates=true` in the Camel dataformat.

### A body that is already JSON

A body that already is the JSON text is written as it is, not serialized as a Java object: a file from a consumer such as file or ftp, an `InputStream`, a `byte[]`, and a `String` whose text is a JSON object or array (it starts with `{` and ends with `}`, or `[` and `]`). So `marshal: json` after reading a JSON file, or after building the JSON with a template or a Simple expression, sends that JSON unchanged. Any other `String` is written as a JSON string, and POJOs, maps and lists are marshalled as usual. The Jackson, Gson, Jsonb and Fastjson JSON data formats do the same.

### Using custom ObjectMapper

You can configure `JacksonDataFormat` to use a custom `ObjectMapper` in case you need more control of the mapping configuration.

Refer to your `ObjectMapper` with the `objectMapper` option, such as `objectMapper=#myMapper`.

By default, the data format does not look up an `ObjectMapper` in the registry. To look one up, set `autoDiscoverObjectMapper=true` (and leave `useDefaultObjectMapper` at its default, `true`). The data format then uses the `ObjectMapper` only when there is exactly one `tools.jackson.databind.ObjectMapper` in the registry, and otherwise creates its own. Every subclass counts, such as `JsonMapper` and `XmlMapper`: for example, Spring Boot can provide a `JsonMapper` bean, and an `XmlMapper` bean next to it makes two, so neither is used. A Jackson 2 `ObjectMapper` in the registry is not used. Camel logs the `ObjectMapper` it found at `DEBUG` level.

Camel uses an `ObjectMapper` from the registry as it is: the options of the data format that configure the mapper, such as `include`, `prettyPrint`, `enableFeatures`, `disableFeatures`, `moduleClassNames`, `timezone` and `namingStrategy`, are not applied to it.

### Using Jackson 3 for automatic type conversion

The `camel-jackson3` module allows integrating Jackson 3 as a [Type Converter](../../../manual/type-converter.md).

This gives a set of out-of-the-box converters to/from the Jackson type `JsonNode`, such as converting from `JsonNode` to `String` or vice versa.

The type converter does not use the options of the data format. Its `JsonNode` converters, and the POJO conversion below, use the `tools.jackson.databind.ObjectMapper` in the registry when there is exactly one (every subclass counts, such as `JsonMapper` and `XmlMapper`), without `autoDiscoverObjectMapper`. Otherwise, the type converter creates its own `ObjectMapper`.

#### Enabling more type converters and support for POJOs

To enable POJO conversion support for `camel-jackson3` then this must be enabled, which is done by setting the following options on the `CamelContext` global options, as shown:

_Java-only: enabling Jackson 3 POJO type converter via CamelContext options_

```java
// Enable Jackson 3 JSON type converter for more types.
camelContext.getGlobalOptions().put("CamelJacksonEnableTypeConverter", "true");
// Allow Jackson 3 JSON to convert to pojo types also
// (by default, Jackson only converts to String and other simple types)
getContext().getGlobalOptions().put("CamelJacksonTypeConverterToPojo", "true");
```

The `camel-jackson3` type converter integrates with [JAXB](jaxb-dataformat.md) which means you can annotate POJO class with `JAXB` annotations that Jackson can use. You can also use Jackson’s own annotations in your POJO classes.

## Dependencies

To use Jackson 3 in your Camel routes, you need to add the dependency on **camel-jackson3**, which implements this data format.

If you use Maven, you could add the following to your `pom.xml`, substituting the version number for the latest & greatest release:

```xml
<dependency>
  <groupId>org.apache.camel</groupId>
  <artifactId>camel-jackson3</artifactId>
  <version>x.x.x</version>
  <!-- use the same version as your Camel core version -->
</dependency>
```