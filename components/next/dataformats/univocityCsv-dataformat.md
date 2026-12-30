# uniVocity CSV

**Since Camel 2.15**

This [Data Format](../../../manual/data-format.md) uses [uniVocity-parsers](https://www.univocity.com/pages/univocity_parsers_tutorial.html) for reading and writing three kinds of tabular data text files:

-   CSV (Comma Separated Values), where the values are separated by a symbol (usually a comma)
    
-   fixed-width, where the values have known sizes
    
-   TSV (Tabular Separated Values), where the fields are separated by a tabulation
    

Thus, there are three data formats based on uniVocity-parsers.

If you use Maven, you can add the following to your `pom.xml`, substituting the version number for the latest and greatest release.

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-univocity-parsers</artifactId>
    <version>x.x.x</version>
</dependency>
```

## Options

Most configuration options of the uniVocity-parsers are available in the data formats. If you want more information about a particular option, please refer to their [documentation page](https://www.univocity.com/pages/univocity_parsers_tutorial#settings).

The three data formats share common options and have dedicated ones, this section presents them all.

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

## Marshalling usages

The marshalling accepts either:

-   A list of maps (`List<Map<String, ?>>`), one for each line
    
-   A single map (`Map<String, ?>`), for a single line
    

Any other body will throw an exception.

### Usage example: marshalling a Map into CSV format

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:input")
    .marshal().univocityCsv()
    .to("mock:result");
```

```xml
<route>
    <from uri="direct:input"/>
    <marshal>
        <univocityCsv/>
    </marshal>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:input
      steps:
        - marshal:
            univocityCsv: {}
        - to:
            uri: mock:result
```

### Usage example: marshalling a Map into fixed-width format

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:input")
    .marshal().univocityFixed()
    .to("mock:result");
```

```xml
<route>
    <from uri="direct:input"/>
    <marshal>
        <univocityFixed padding="_">
            <univocityHeader length="5"/>
            <univocityHeader length="5"/>
            <univocityHeader length="5"/>
        </univocityFixed>
    </marshal>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:input
      steps:
        - marshal:
            univocityFixed:
              padding: "_"
        - to:
            uri: mock:result
```

### Usage example: marshalling a Map into TSV format

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:input")
    .marshal().univocityTsv()
    .to("mock:result");
```

```xml
<route>
    <from uri="direct:input"/>
    <marshal>
        <univocityTsv/>
    </marshal>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:input
      steps:
        - marshal:
            univocityTsv: {}
        - to:
            uri: mock:result
```

## Unmarshalling usages

The unmarshalling uses an `InputStream` in order to read the data.

Each row produces either:

-   a list with all the values in it (`asMap` option with `false`);
    
-   A map with all the values indexed by the headers (`asMap` option with `true`).
    

All the rows can either:

-   be collected at once into a list (`lazyLoad` option with `false`);
    
-   be read on the fly using an iterator (`lazyLoad` option with `true`).
    

> **Note**
> When using `lazyLoad=true`, the returned iterator holds a reference to the underlying input stream. The iterator implements `Closeable`, so you should ensure it is closed when no longer needed (for example, by fully consuming it or by explicitly calling `close()` in a processor). If the iterator is not closed, the input stream will not be released until garbage collection.

### Usage example: unmarshalling a CSV format into maps with automatic headers

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:input")
    .unmarshal().univocityCsv()
    .to("mock:result");
```

```xml
<route>
    <from uri="direct:input"/>
    <unmarshal>
        <univocityCsv headerExtractionEnabled="true" asMap="true"/>
    </unmarshal>
    <to uri="mock:result"/>
</route>
```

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

### Usage example: unmarshalling a fixed-width format into lists

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:input")
    .unmarshal().univocityFixed()
    .to("mock:result");
```

```xml
<route>
    <from uri="direct:input"/>
    <unmarshal>
        <univocityFixed>
            <univocityHeader length="5"/>
            <univocityHeader length="5"/>
            <univocityHeader length="5"/>
        </univocityFixed>
    </unmarshal>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:input
      steps:
        - unmarshal:
            univocityFixed: {}
        - to:
            uri: mock:result
```