# uniVocity Fixed Length

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This [Data Format](../../../manual/data-format.md) uses [uniVocity-parsers](https://www.univocity.com/pages/univocity_parsers_tutorial.html) to read and write files where each field has a fixed width.

The same library also has a data format for [CSV](univocityCsv-dataformat.md) and for [TSV](univocityTsv-dataformat.md).

-   **Category**: CSV
-   **Use it as**: `univocityFixed` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.15
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/univocity-parsers.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/univocity-parsers.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-univocity-parsers</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-univocity-parsers-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-univocity-parsers</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-univocity-parsers` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (16) | [Message Body](#_generated_body)

## The Fields

A file with fixed widths does not say where a field ends, so you always set the length of each field, in the order of the file. Without them, every message fails with `The fieldLengths must have been defined`.

The names of the fields are the keys of the maps, when you write a map or read into maps.

## Write (Marshal)

The body is a map for one line, or a list of maps for many lines. Another body fails.

**Java**

```java
UniVocityHeader name = new UniVocityHeader();
name.setName("name");
name.setLength("6");
UniVocityHeader qty = new UniVocityHeader();
qty.setName("qty");
qty.setLength("4");

UniVocityFixedDataFormat fixed = new UniVocityFixedDataFormat();
fixed.setHeaders(List.of(name, qty));

from("direct:input")
    .marshal(fixed)
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:input"/>
    <marshal>
        <univocityFixed>
            <univocityHeader length="6">name</univocityHeader>
            <univocityHeader length="4">qty</univocityHeader>
        </univocityFixed>
    </marshal>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:input
      steps:
        - marshal:
            univocityFixed:
              univocityHeader:
                - name: name
                  length: "6"
                - name: qty
                  length: "4"
        - to:
            uri: mock:result
```

A map with the name `apple` and the quantity `5` gives this line, with spaces up to the length of each field:

```text
apple 5
```

To fill the fields with another character, set `padding`, such as `padding="_"`.

## Read (Unmarshal)

Each line becomes a list of its values. All values are strings, without the padding:

**Java**

```java
UniVocityHeader name = new UniVocityHeader();
name.setName("name");
name.setLength("6");
UniVocityHeader qty = new UniVocityHeader();
qty.setName("qty");
qty.setLength("4");

UniVocityFixedDataFormat fixed = new UniVocityFixedDataFormat();
fixed.setHeaders(List.of(name, qty));

from("direct:input")
    .unmarshal(fixed)
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:input"/>
    <unmarshal>
        <univocityFixed>
            <univocityHeader length="6">name</univocityHeader>
            <univocityHeader length="4">qty</univocityHeader>
        </univocityFixed>
    </unmarshal>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:input
      steps:
        - unmarshal:
            univocityFixed:
              univocityHeader:
                - name: name
                  length: "6"
                - name: qty
                  length: "4"
        - to:
            uri: mock:result
```

The options change what you get:

 
| Option | Result |
| --- | --- |
| none | `[[apple, 5], [kiwi, 1]]` |
| `asMap=true` | `[{name=apple, qty=5}, {name=kiwi, qty=1}]` |
| `lazyLoad=true` | An iterator that reads the lines one by one, for large files. Use it with a streaming [Split](../eips/split-eip.md). It keeps the input stream open until the last line is read. When you stop earlier, call its `close` method. |

## Options

The uniVocity Fixed Length dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **padding** (common) |  | `String` | The padding character. The default value is a space. |
| **skipTrailingCharsUntilNewline** (common) | `false` | `Boolean` | Whether to skip trailing characters until a new line is found. |
| **recordEndsOnNewline** (common) | `false` | `Boolean` | Whether the record ends on a new line. |
| **nullValue** (advanced) |  | `String` | The string representation of a null value. |
| **skipEmptyLines** (common) | `true` | `Boolean` | Whether or not the empty lines must be ignored. |
| **ignoreTrailingWhitespaces** (common) | `true` | `Boolean` | Whether or not the trailing white spaces must be ignored. |
| **ignoreLeadingWhitespaces** (common) | `true` | `Boolean` | Whether or not the leading white spaces must be ignored. |
| **headersDisabled** (common) | `false` | `Boolean` | Whether or not the headers are disabled. When defined, this option explicitly sets the headers as null which indicates that there is no header. |
| **headerExtractionEnabled** (common) | `false` | `Boolean` | Whether or not the header must be read in the first line of the test document. |
| **numberOfRecordsToRead** (advanced) |  | `Integer` | The maximum number of record to read. |
| **emptyValue** (advanced) |  | `String` | The String representation of an empty value. |
| **lineSeparator** (advanced) |  | `String` | The line separator of the files. The default value is to use the JVM platform line separator. |
| **normalizedLineSeparator** (advanced) |  | `String` | The normalized line separator of the files. The default value is a new line character. |
| **comment** (advanced) | `#` | `String` | The comment symbol. |
| **lazyLoad** (common) | `false` | `Boolean` | Whether the unmarshalling should produce an iterator that reads the lines on the fly or if all the lines must be read at once. |
| **asMap** (common) | `false` | `Boolean` | Whether the unmarshalling should produce maps for the lines values instead of lists. It requires to have header (either defined or collected). |

## Message Body

The message body at each side of the uniVocity Fixed Length data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `map` or `list` | One row as a Map, or the rows as a List (or an Iterator) of Maps. Rows that are Lists, as unmarshal gives without asMap, are not accepted. |
| **Marshal output** | `stream`, as text | The fixed-width records in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as text | 
 |
| **Unmarshal output** | `list` | 

A List of the rows, each a List of its values (the first line too, unless headerExtractionEnabled); with asMap, a Map of the header names and the values.

-   With `lazyLoad=true`: `iterator`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).