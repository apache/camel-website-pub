# JSON Jackson 2

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Jackson is a Data Format that uses the [Jackson Library](https://github.com/FasterXML/jackson-core)

**Java**

```java
from("activemq:My.Queue")
    .marshal().json(JsonLibrary.Jackson)
    .to("mqseries:Another.Queue");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <marshal><json library="Jackson"/></marshal>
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
              library: Jackson
        - to:
            uri: mqseries:Another.Queue
```

-   **Category**: JSON
-   **Use it as**: `json` in `marshal` and `unmarshal`, with the `library` `Jackson`
-   **Status**: Stable, since Camel 2.0
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/jackson.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/jackson.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jackson</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jackson-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jackson</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-jackson` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (22) | [Message Body](#_generated_body)

## Jackson Options

The JSON Jackson 2 dataformat supports the following options which are listed below.

   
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
| **enableFeatures** (advanced) |  | `String` | Set of features to enable on the Jackson ObjectMapper. Multiple features can be separated by comma. When using Jackson 3, a feature can be qualified with its enum class name (e.g. SerializationFeature.WRAP\_ROOT\_VALUE) to tell apart features with the same name. The features are names of Jackson enums such as SerializationFeature, DeserializationFeature or MapperFeature. |
| **disableFeatures** (advanced) |  | `String` | Set of features to disable on the Jackson ObjectMapper. Multiple features can be separated by comma. When using Jackson 3, a feature can be qualified with its enum class name (e.g. SerializationFeature.WRAP\_ROOT\_VALUE) to tell apart features with the same name. The features are names of Jackson enums such as SerializationFeature, DeserializationFeature or MapperFeature. |
| **allowUnmarshallType** (common) | `false` | `Boolean` | If enabled then Jackson, Gson or JSON-B is allowed to attempt to use the CamelJacksonUnmarshalType, CamelGsonUnmarshalType or CamelJsonbUnmarshallType header during the unmarshalling. This should only be enabled when desired to be used. |
| **timezone** (advanced) |  | `String` | If set then Jackson will use the Timezone when marshalling/unmarshalling. Has no effect on the other JSON libraries, such as Gson and Fastjson. |
| **schemaResolver** (advanced) |  | `Object` | Optional schema resolver used to lookup schemas for the data in transit. |
| **autoDiscoverSchemaResolver** (advanced) | `true` | `Boolean` | When not disabled, the SchemaResolver will be looked up into the registry. |
| **namingStrategy** (common) |  | `String` | If set then Jackson will use the defined Property Naming Strategy. Possible values are: LOWER\_CAMEL\_CASE, LOWER\_DOT\_CASE, LOWER\_CASE, KEBAB\_CASE, SNAKE\_CASE and UPPER\_CAMEL\_CASE. |
| **contentTypeHeader** (common) | `true` | `Boolean` | Whether the data format should set the Content-Type header with the type from the data format. For example application/xml for data formats marshalling to XML, or application/json for data formats marshalling to JSON. |
| **maxStringLength** (advanced) |  | `Integer` | Sets the maximum string length (in chars or bytes, depending on input context). The default is 20,000,000. |

## Message Body

The message body at each side of the JSON Jackson 2 data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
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

### Unmarshalling to a POJO

Without an unmarshal type, the data format unmarshals a JSON object to a `LinkedHashMap`, and a JSON array to an `ArrayList` of maps. Set `unmarshalType` to unmarshal to a class of your own:

**Java**

```java
from("file:inbox")
    .unmarshal().json(MyOrder.class)
    .to("bean:orderService");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <unmarshal><json unmarshalType="com.foo.MyOrder"/></unmarshal>
  <to uri="bean:orderService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - unmarshal:
            json:
              unmarshalType: com.foo.MyOrder
        - to:
            uri: bean:orderService
```

### Unmarshalling a JSON array to a List

With `unmarshalType` alone, the JSON must be an object: Jackson cannot read a JSON array into a single `MyOrder`. To unmarshal a JSON array to a `List` of your class, set `useList=true` together with `unmarshalType`:

**Java**

```java
from("file:inbox")
    .unmarshal(new JsonDataFormat(JsonLibrary.Jackson).useList(true).unmarshalType(MyOrder.class))
    .to("bean:orderService");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <unmarshal><json useList="true" unmarshalType="com.foo.MyOrder"/></unmarshal>
  <to uri="bean:orderService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - unmarshal:
            json:
              useList: true
              unmarshalType: com.foo.MyOrder
        - to:
            uri: bean:orderService
```

In Java, you can unmarshal the JSON array to an array of your class instead:

_Java-only: unmarshal a JSON array to an array of POJOs_

```java
from("file:inbox")
    .unmarshal().json(MyOrder[].class)
    .to("bean:orderService");
```

### Unmarshal type from a header

With `allowUnmarshallType=true`, the `CamelJacksonUnmarshalType` header picks the class to unmarshal to. The header holds the fully qualified class name, and it takes precedence over `unmarshalType`. Without the header, the data format uses `unmarshalType`. The option is off by default, and then the header is ignored.

A sender that can set this header picks the class that Camel creates. Enable the option only when the route itself, or another trusted source, sets the header. See the [security model](../../../manual/security-model.md).

**Java**

```java
from("direct:orders")
    .setHeader("CamelJacksonUnmarshalType", constant("com.foo.MyOrder"))
    .unmarshal(new JsonDataFormat(JsonLibrary.Jackson).allowUnmarshallType(true))
    .to("bean:orderService");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <setHeader name="CamelJacksonUnmarshalType">
    <constant>com.foo.MyOrder</constant>
  </setHeader>
  <unmarshal><json allowUnmarshallType="true"/></unmarshal>
  <to uri="bean:orderService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: CamelJacksonUnmarshalType
            expression:
              constant:
                expression: com.foo.MyOrder
        - unmarshal:
            json:
              allowUnmarshallType: true
        - to:
            uri: bean:orderService
```

For JMS, `allowJmsType=true` uses the `JMSType` header the same way, when `CamelJacksonUnmarshalType` is not set.

### Custom modules

Use `moduleClassNames` to register Jackson modules by their class name. Separate several class names with a comma. Camel creates each module with its default constructor. To configure a module first, create it as a bean in the registry, and refer to it with `moduleRefs`.

#### Java date and time types

Jackson 2 does not handle `java.time` types such as `LocalDate` and `Instant` out of the box. Marshalling such a field fails with `Java 8 date/time type java.time.LocalDate not supported by default`. Add the `com.fasterxml.jackson.datatype:jackson-datatype-jsr310` dependency, and register its `JavaTimeModule`.

This module writes dates as numbers and arrays by default, such as `[2026,12,20]`. Disable the `WRITE_DATES_AS_TIMESTAMPS` feature to write ISO-8601 text, such as `"2026-12-20"`:

**Java**

```java
from("direct:orders")
    .marshal(new JsonDataFormat(JsonLibrary.Jackson)
        .moduleClassNames("com.fasterxml.jackson.datatype.jsr310.JavaTimeModule")
        .disableFeatures("WRITE_DATES_AS_TIMESTAMPS"))
    .to("file:outbox");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <marshal>
    <json moduleClassNames="com.fasterxml.jackson.datatype.jsr310.JavaTimeModule"
          disableFeatures="WRITE_DATES_AS_TIMESTAMPS"/>
  </marshal>
  <to uri="file:outbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - marshal:
            json:
              moduleClassNames: com.fasterxml.jackson.datatype.jsr310.JavaTimeModule
              disableFeatures: WRITE_DATES_AS_TIMESTAMPS
        - to:
            uri: file:outbox
```

### Enabling or disabling features

Use `enableFeatures` and `disableFeatures` to turn Jackson features on or off. The values are names of the enums `SerializationFeature`, `DeserializationFeature` and `MapperFeature` from the `com.fasterxml.jackson.databind` package. Separate several features with a comma.

For example, Jackson 2 fails on a JSON field that the POJO does not have. To ignore such fields, disable `FAIL_ON_UNKNOWN_PROPERTIES`:

**Java**

```java
from("file:inbox")
    .unmarshal(new JsonDataFormat(JsonLibrary.Jackson)
        .unmarshalType(MyOrder.class)
        .disableFeatures("FAIL_ON_UNKNOWN_PROPERTIES"))
    .to("bean:orderService");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <unmarshal>
    <json unmarshalType="com.foo.MyOrder" disableFeatures="FAIL_ON_UNKNOWN_PROPERTIES"/>
  </unmarshal>
  <to uri="bean:orderService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - unmarshal:
            json:
              unmarshalType: com.foo.MyOrder
              disableFeatures: FAIL_ON_UNKNOWN_PROPERTIES
        - to:
            uri: bean:orderService
```

### 2 and 4 bytes characters

Jackson by default outputs 4-byte characters (in languages such as Japanese) as surrogate pair, escaped. This is compliant with Json specification. This can however frustrate users, because it garbles regular output, such as names and texts with Unicode escapes. To avoid this, users commonly use 4-bytes would need to turn on `combineUnicodeSurrogates=true` in the Camel dataformat.

### A body that is already JSON

A body that already is the JSON text is written as it is, not serialized as a Java object: a file from a consumer such as file or ftp, an `InputStream`, a `byte[]`, and a `String` whose text is a JSON object or array (it starts with `{` and ends with `}`, or `[` and `]`). So `marshal: json` after reading a JSON file, or after building the JSON with a template or a Simple expression, sends that JSON unchanged. Any other `String` is written as a JSON string, and POJOs, maps and lists are marshalled as usual. The Jackson, Gson, Jsonb and Fastjson JSON data formats do the same.

### Using custom ObjectMapper

You can configure `JacksonDataFormat` to use a custom `ObjectMapper` in case you need more control of the mapping configuration.

Refer to your `ObjectMapper` with the `objectMapper` option, such as `objectMapper=#myMapper`.

By default, the data format does not look up an `ObjectMapper` in the registry. To look one up, set `autoDiscoverObjectMapper=true` (and leave `useDefaultObjectMapper` at its default, `true`). The data format then uses the `ObjectMapper` only when there is exactly one `com.fasterxml.jackson.databind.ObjectMapper` in the registry, and otherwise creates its own. Subclasses such as `XmlMapper` count too: for example, Spring Boot can provide an `ObjectMapper` bean, and an `XmlMapper` bean next to it makes two, so neither is used. Camel logs the `ObjectMapper` it found at `DEBUG` level.

Camel uses an `ObjectMapper` from the registry as it is: the options of the data format that configure the mapper, such as `include`, `prettyPrint`, `enableFeatures`, `disableFeatures`, `moduleClassNames`, `timezone` and `namingStrategy`, are not applied to it.

### Using Jackson for automatic type conversion

The `camel-jackson` module allows integrating Jackson as a [Type Converter](../../../manual/type-converter.md).

This gives a set of out-of-the-box converters to/from the Jackson type `JSonNode`, such as converting from `JSonNode` to `String` or vice versa.

The type converter does not use the options of the data format. Its `JsonNode` converters, and the POJO conversion below, use the `ObjectMapper` in the registry when there is exactly one (subclasses such as `XmlMapper` count too), without `autoDiscoverObjectMapper`. Otherwise, the type converter creates its own `ObjectMapper`.

#### Enabling more type converters and support for POJOs

To enable POJO conversion support for `camel-jackson` then this must be enabled, which is done by setting the following options on the `CamelContext` global options, as shown:

_Java-only: enabling Jackson POJO type conversion on the CamelContext_

```java
// Enable Jackson JSON type converter for more types.
camelContext.getGlobalOptions().put("CamelJacksonEnableTypeConverter", "true");
// Allow Jackson JSON to convert to pojo types also
// (by default, Jackson only converts to String and other simple types)
getContext().getGlobalOptions().put("CamelJacksonTypeConverterToPojo", "true");
```

With Camel Main, set the same options in `application.properties`:

```properties
camel.main.globalOptions[CamelJacksonEnableTypeConverter] = true
camel.main.globalOptions[CamelJacksonTypeConverterToPojo] = true
```

The `camel-jackson` type converter integrates with [JAXB](jaxb-dataformat.md) which means you can annotate POJO class with `JAXB` annotations that Jackson can use. You can also use Jackson’s own annotations in your POJO classes.