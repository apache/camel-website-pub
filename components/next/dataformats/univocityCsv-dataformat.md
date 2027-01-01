# uniVocity CSV

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This [Data Format](../../../manual/data-format.md) uses [uniVocity-parsers](https://www.univocity.com/pages/univocity_parsers_tutorial.html) to read and write CSV (Comma Separated Values), where the values are separated by a symbol, usually a comma.

The same library also has a data format for [fixed-width](univocityFixed-dataformat.md) and for [TSV](univocityTsv-dataformat.md).

-   **Category**: CSV
-   **Use it as**: `univocityCsv` in `marshal` and `unmarshal`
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

Jump to: [Options](#_dataformat_options) (17) | [Message Body](#_generated_body)

## Write (Marshal)

The body is a map for one line, or a list of maps for many lines. Another body fails. The headers say which values of the map are written, and in which order:

**Java**

```java
UniVocityHeader name = new UniVocityHeader();
name.setName("name");
UniVocityHeader qty = new UniVocityHeader();
qty.setName("qty");

UniVocityCsvDataFormat csv = new UniVocityCsvDataFormat();
csv.setHeaders(List.of(name, qty));

from("direct:input")
    .marshal(csv)
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:input"/>
    <marshal>
        <univocityCsv>
            <univocityHeader>name</univocityHeader>
            <univocityHeader>qty</univocityHeader>
        </univocityCsv>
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
            univocityCsv:
              univocityHeader:
                - name: name
                - name: qty
        - to:
            uri: mock:result
```

Two maps with a name and a quantity give this text. The data format does not write a line with the names of the columns:

```text
apple,5
"pear, green",12
```

> **Important**
> Without headers, the columns are the keys of the maps of the message, in the order in which they first came, so the column order follows each message: a message whose map has the same keys in another order writes its columns in that order, and the values silently swap places for a reader that expects a fixed order. A key that a later row of a list adds is a column of its own row and of the rows after it in that list (the rows before it are shorter), but the columns of one message do not stay for the following messages. Set the headers when all messages must have the same columns in the same order, in particular when the messages are appended to the same file.

## Read (Unmarshal)

This route reads a file whose first line has the names of the columns. Each row becomes a map:

**Java**

```java
from("direct:input")
    .unmarshal(dataFormat().univocityCsv().headerExtractionEnabled(true).asMap(true).end())
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:input"/>
    <unmarshal>
        <univocityCsv headerExtractionEnabled="true" asMap="true"/>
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
            univocityCsv:
              headerExtractionEnabled: true
              asMap: true
        - to:
            uri: mock:result
```

The options change what you get. All values are strings:

 
| Options | Result |
| --- | --- |
| none | `[[name, qty], [apple, 5]]`: a list for each row, also for the line with the names |
| `headerExtractionEnabled=true` | `[[apple, 5]]` |
| `headerExtractionEnabled=true` and `asMap=true` | `[{name=apple, qty=5}]` |

For a file without a line with names, set the headers as above to get maps.

### Large files

By default, all rows are read into a list in memory. With `lazyLoad`, the body is an iterator that reads the rows one by one. Use it with a streaming [Split](../eips/split-eip.md):

**Java**

```java
from("direct:input")
    .unmarshal(dataFormat().univocityCsv().headerExtractionEnabled(true).asMap(true).lazyLoad(true).end())
    .split(body()).streaming()
        .log("${body}")
    .end();
```

**XML**

```xml
<route>
    <from uri="direct:input"/>
    <unmarshal>
        <univocityCsv headerExtractionEnabled="true" asMap="true" lazyLoad="true"/>
    </unmarshal>
    <split streaming="true">
        <simple>${body}</simple>
        <log message="${body}"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:input
      steps:
        - unmarshal:
            univocityCsv:
              headerExtractionEnabled: true
              asMap: true
              lazyLoad: true
        - split:
            expression:
              simple:
                expression: "${body}"
            streaming: true
            steps:
              - log:
                  message: "${body}"
```

The iterator keeps the input stream open until the last row is read. When you stop earlier, call its `close` method.

## Options

The uniVocity CSV dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **delimiter** (common) | `,` | `String` | The delimiter of values. |
| **quoteAllFields** (common) | `false` | `Boolean` | Whether or not all values must be quoted when writing them. |
| **quote** (advanced) | `"` | `String` | The quote symbol. |
| **quoteEscape** (advanced) | `"` | `String` | The quote escape symbol. |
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

The message body at each side of the uniVocity CSV data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `map` or `list` | One row as a Map, or the rows as a List (or an Iterator) of Maps. Rows that are Lists, as unmarshal gives without asMap, are not accepted. |
| **Marshal output** | `stream`, as csv | The CSV in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as csv | 
 |
| **Unmarshal output** | `list` | 

A List of the rows, each a List of its values (the first line too, unless headerExtractionEnabled); with asMap, a Map of the header names and the values.

-   With `lazyLoad=true`: `iterator`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).