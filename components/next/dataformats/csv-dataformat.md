# CSV

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The CSV Data Format uses [Apache Commons CSV](http://commons.apache.org/proper/commons-csv/) to handle CSV payloads (Comma Separated Values) such as those exported/imported by Excel.

It reads and writes CSV text only. It does not read or write Excel workbooks (`.xls` or `.xlsx` files): the `EXCEL` value of the `format` option is the CSV dialect that Excel uses when it saves a sheet as CSV.

-   **Category**: CSV
-   **Use it as**: `csv` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 1.3
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/csv.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/csv.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-csv</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-csv-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-csv</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-csv` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (29) | [Message Body](#_generated_body)

## Options

The CSV dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **format** (common) | `DEFAULT` | `Enum` | 
The format to use.

Enum values:

-   DEFAULT
    
-   EXCEL
    
-   INFORMIX\_UNLOAD
    
-   INFORMIX\_UNLOAD\_CSV
    
-   MONGODB\_CSV
    
-   MONGODB\_TSV
    
-   MYSQL
    
-   ORACLE
    
-   POSTGRESQL\_CSV
    
-   POSTGRESQL\_TEXT
    
-   RFC4180
    





 |
| **commentMarkerDisabled** (advanced) | `false` | `Boolean` | Disables the comment marker of the reference format. |
| **commentMarker** (advanced) |  | `String` | Sets the comment marker of the reference format. |
| **delimiter** (common) |  | `String` | The delimiter to use. The default value is , (comma). |
| **escapeDisabled** (advanced) | `false` | `Boolean` | Whether to disable the escape character. |
| **escape** (advanced) |  | `String` | Sets the escape character to use. |
| **headerDisabled** (common) | `false` | `Boolean` | Whether to disable headers. |
| **header** (common) |  | `String` | To configure the CSV headers. Multiple headers can be separated by comma. |
| **headerFromMapKeys** (common) | `false` | `Boolean` | When marshalling a Map, or a List of Maps, and no header is configured, whether to write a header line with the keys of the first Map. The keys of the first Map are then the columns of all the rows, as with the header option: a key that only later rows have is not written. |
| **allowMissingColumnNames** (common) | `false` | `Boolean` | Whether to allow missing column names. |
| **ignoreEmptyLines** (common) | `false` | `Boolean` | Whether to ignore empty lines. |
| **ignoreSurroundingSpaces** (common) | `false` | `Boolean` | Whether to ignore surrounding spaces. |
| **nullStringDisabled** (advanced) | `false` | `Boolean` | Whether to disable null string handling. |
| **nullString** (advanced) |  | `String` | Sets the null string. |
| **quoteDisabled** (common) | `false` | `Boolean` | Whether to disable quoting. |
| **quote** (common) |  | `String` | The quote character to use. The default is double-quote character. |
| **recordSeparatorDisabled** (advanced) | `false` | `Boolean` | Whether to disable the record separator. |
| **recordSeparator** (common) |  | `String` | The record separator (aka new line) which by default is new line characters (CRLF). |
| **skipHeaderRecord** (common) | `false` | `Boolean` | Whether to skip the header record in the output. |
| **quoteMode** (common) |  | `Enum` | 

Sets the quote mode.

Enum values:

-   ALL
    
-   ALL\_NON\_NULL
    
-   MINIMAL
    
-   NON\_NUMERIC
    
-   NONE
    





 |
| **ignoreHeaderCase** (common) | `false` | `Boolean` | Whether to ignore case when accessing header names. |
| **trim** (common) | `false` | `Boolean` | Whether to trim leading and trailing blanks. |
| **trailingDelimiter** (common) | `false` | `Boolean` | Whether to add a trailing delimiter. |
| **marshallerFactoryRef** (advanced) |  | `String` | Sets the implementation of the CsvMarshallerFactory interface which is able to customize marshalling/unmarshalling behavior. |
| **lazyLoad** (advanced) | `false` | `Boolean` | Whether the unmarshalling should produce an iterator that reads the lines on the fly or if all the lines must be read at one. |
| **useMaps** (common) | `false` | `Boolean` | Whether the unmarshalling should produce maps (HashMap) for the lines values instead of lists. It requires to have header (either defined or collected). |
| **useOrderedMaps** (common) | `false` | `Boolean` | Whether the unmarshalling should produce ordered maps (LinkedHashMap) for the lines values instead of lists. It requires to have header (either defined or collected). |
| **recordConverterRef** (advanced) |  | `String` | Refers to a custom CsvRecordConverter to lookup from the registry to use. |
| **captureHeaderRecord** (advanced) | `false` | `Boolean` | Whether the unmarshalling should capture the header record and store it in the message header. |

## Message Body

The message body at each side of the CSV data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `map` or `list` | One row as a Map, or the rows as a List (or an Iterator) of Maps or Lists. |
| **Marshal output** | `stream`, as csv | The CSV in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as csv | 
 |
| **Unmarshal output** | `list` | A List of the rows, each a List of its values; with useMaps or useOrderedMaps, a Map of the header names and the values.

-   With `lazyLoad=true`: `iterator`
    

Not known when `recordConverterRef` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Message Headers

The following headers are supported by this component:

### Producer only

 
| Header | Description |
| --- | --- |
| `CamelCsvHeaderRecord` | The header record collected from the CSV when setCaptureHeaderRecord is true. |

## Examples

### Marshalling a Map to CSV

The component allows you to marshal a Java Map (or any other message type that can be converted in a Map) into a CSV payload.

Considering the following body:

_Java-only: Java collection API_

```java
Map<String, Object> body = new LinkedHashMap<>();
body.put("foo", "abc");
body.put("bar", 123);
```

and this route definition:

**Java**

```java
from("direct:start")
    .marshal().csv()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start" />
    <marshal>
        <csv />
    </marshal>
    <to uri="mock:result" />
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            csv: {}
        - to:
            uri: mock:result
```

then it will produce

```
abc,123
```

### Unmarshalling a CSV message into a Java List

Unmarshalling will transform a CSV message into a Java List with CSV file lines (containing another List with all the field values).

An example: we have a CSV file with names of persons, their IQ and their current activity.

```text
Jack Dalton, 115, mad at Averell
Joe Dalton, 105, calming Joe
William Dalton, 105, keeping Joe from killing Averell
Averell Dalton, 80, playing with Rantanplan
Lucky Luke, 120, capturing the Daltons
```

We can now use the CSV component to unmarshal this file:

**Java**

```java
from("file:src/test/resources/?fileName=daltons.csv&noop=true")
    .unmarshal().csv()
    .to("mock:daltons");
```

**XML**

```xml
<route>
    <from uri="file:src/test/resources/?fileName=daltons.csv&amp;noop=true"/>
    <unmarshal>
        <csv/>
    </unmarshal>
    <to uri="mock:daltons"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:src/test/resources/
      parameters:
        fileName: daltons.csv
        noop: true
      steps:
        - unmarshal:
            csv: {}
        - to:
            uri: mock:daltons
```

The resulting message will contain a `List<List<String>>` like…​

_Java-only: Java collection API_

```java
List<List<String>> data = (List<List<String>>) exchange.getIn().getBody();
for (List<String> line : data) {
    LOG.debug(String.format("%s has an IQ of %s and is currently %s", line.get(0), line.get(1), line.get(2)));
}
```

### Marshalling a List<Map> to CSV

If you have multiple rows of data you want to be marshalled into CSV format, you can store the message payload as a `List<Map<String, Object>>` object where the list contains a Map for each row.

When `header` is set (and `headerDisabled` is false), its names are the columns, in that order (the names are trimmed, so `id, name` gives the columns `id` and `name`). Otherwise, the columns are the keys of the first Map, followed by the keys of later Maps that the first one does not have, in the order they first appear (the rows written before such a key appears have fewer fields). A Map without one of these keys gets a null value in that column, and no header line is written.

So a body that mixes record types, such as a header row `{type=H, date=d}`, detail rows `{type=D, sku=s, qty=q}` and a trailer row `{type=T, count=n}`, is written as `H,d`, `D,,s,q` and `T,,,,n`. To write each row with only its own fields, in the order of its Map, convert the rows to Lists first, or set a custom `marshallerFactory` (`marshallerFactoryRef` in XML and YAML) whose `CsvMarshaller` returns the values of each Map from `getMapRecordValues`.

Every row is written with all the columns seen so far, so the output grows with the number of rows times the number of distinct keys. A body of rows that each have keys of their own (such as sparse or pivoted data) gives about N²/2 fields for N rows; for such data, convert the rows to Lists, or set `header` to only the columns you need.

#### Writing a header line from the keys of the first Map

**Since Camel 4.24**

Set `headerFromMapKeys` to write a header line with the keys of the first Map when no `header` is configured, such as when turning JSON rows into CSV:

**Java**

```java
CsvDataFormat csv = new CsvDataFormat();
csv.setHeaderFromMapKeys(true);

from("direct:start")
    .unmarshal().json()
    .marshal(csv)
    .to("file:out?fileName=rows.csv");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <unmarshal>
        <json/>
    </unmarshal>
    <marshal>
        <csv headerFromMapKeys="true"/>
    </marshal>
    <to uri="file:out?fileName=rows.csv"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - unmarshal:
            json: {}
        - marshal:
            csv:
              headerFromMapKeys: true
        - to:
            uri: file:out
            parameters:
              fileName: rows.csv
```

The JSON `[{"id": 1, "name": "Alice"}, {"id": 2, "name": "Bob"}]` is then written as:

```
id,name
1,Alice
2,Bob
```

The keys of the first Map are the columns of all the rows, as if they were given with `header`: a row without one of these keys gets an empty field, and a key that only later rows have is not written. A body whose first row is not a Map (such as a List of Lists) gets no header line, and `skipHeaderRecord` leaves the header line out.

#### Writing a header line with `header`, and appending to a file

When `header` is set, marshal writes its names as the first line, and then the rows. This is the same for Map rows and List rows, and Map values are written in the order of `header`. Set `skipHeaderRecord` to keep the columns of `header` without writing that line.

The header line is written on every marshal. So when each exchange is appended to one file with `fileExist=Append`, every exchange adds its own header line. To write the header line only once, marshal with `skipHeaderRecord` when the file already exists:

_Java-only: Java predicate_

```java
CsvDataFormat withHeader = new CsvDataFormat();
withHeader.setHeader(new String[] {"id", "name"});

CsvDataFormat withoutHeader = new CsvDataFormat();
withoutHeader.setHeader(new String[] {"id", "name"});
withoutHeader.setSkipHeaderRecord(true);

from("direct:orders")
    .choice()
        .when(exchange -> Files.exists(Path.of("out/orders.csv")))
            .marshal(withoutHeader)
        .otherwise()
            .marshal(withHeader)
    .end()
    .to("file:out?fileName=orders.csv&fileExist=Append");
```

Two exchanges, with the rows `{id=1, name=Alice}` and `{id=2, name=Bob}`, then give:

```
id,name
1,Alice
2,Bob
```

The check and the write are two steps, so use this when one exchange at a time writes to the file.

### File Poller of CSV, then unmarshaling

Given a bean which can handle the incoming data…​

**MyCsvHandler.java**

_Java-only: Java handler class_

```java
// Some comments here
public void doHandleCsvData(List<List<String>> csvData)
{
    // do magic here
}
```

1.  your route then looks as follows
    

**Java**

```java
from("file:///some/path/to/pickup/csvfiles?delete=true&delay=10000")
    .unmarshal().csv()
    .to("bean:myCsvHandler?method=doHandleCsvData");
```

**XML**

```xml
<route>
  <!-- poll every 10 seconds -->
  <from uri="file:///some/path/to/pickup/csvfiles?delete=true&amp;delay=10000"/>
  <unmarshal><csv/></unmarshal>
  <to uri="bean:myCsvHandler?method=doHandleCsvData"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:///some/path/to/pickup/csvfiles
      parameters:
        delete: true
        delay: 10000
      steps:
        - unmarshal:
            csv: {}
        - to:
            uri: bean:myCsvHandler
            parameters:
              method: doHandleCsvData
```

### Marshaling with a pipe as delimiter

Considering the following body:

_Java-only: Java collection API_

```java
Map<String, Object> body = new LinkedHashMap<>();
body.put("foo", "abc");
body.put("bar", 123);
```

And this Java route definition:

**Java**

```java
from("direct:start")
    .marshal(new CsvDataFormat().setDelimiter('|'))
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start" />
  <marshal>
    <csv delimiter="|" />
  </marshal>
  <to uri="mock:result" />
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            csv:
              delimiter: "|"
        - to:
            uri: mock:result
```

Then it will produce:

```
abc|123
```

### Collecting header record

You can instruct the CSV Data Format to collect the headers into a message header called CamelCsvHeaderRecord.

_Java-only: Java programmatic data format configuration_

```java
CsvDataFormat csv = new CsvDataFormat();
csv.setCaptureHeaderRecord(true);

from("direct:start")
  .unmarshal(csv)
  .log("${header[CamelCsvHeaderRecord]}");
```

### Skipping the header record while unmarshaling

To skip the header record, set the `skipHeaderRecord` option:

**Java**

```java
CsvDataFormat csv = new CsvDataFormat();
csv.setSkipHeaderRecord(true);

from("direct:start")
    .unmarshal(csv)
    .to("bean:myCsvHandler?method=doHandleCsv");
```

**XML**

```xml
<route>
  <from uri="direct:start" />
  <unmarshal>
    <csv skipHeaderRecord="true" />
  </unmarshal>
  <to uri="bean:myCsvHandler?method=doHandleCsv" />
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - unmarshal:
            csv:
              skipHeaderRecord: true
        - to:
            uri: bean:myCsvHandler
            parameters:
              method: doHandleCsv
```

### Unmarshaling with a pipe as delimiter

**Java**

```java
CsvDataFormat csv = new CsvDataFormat();
csv.setDelimiter('|');

from("direct:start")
  .unmarshal(csv)
  .to("bean:myCsvHandler?method=doHandleCsv");
```

**XML**

```xml
<route>
  <from uri="direct:start" />
  <unmarshal>
    <csv delimiter="|" />
  </unmarshal>
  <to uri="bean:myCsvHandler?method=doHandleCsv" />
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - unmarshal:
            csv:
              delimiter: "|"
        - to:
            uri: bean:myCsvHandler
            parameters:
              method: doHandleCsv
```

### Unmarshalling rows into Maps

Set `useMaps` to get each row as a `Map` of the column names to the values, instead of a `List`. Set `useOrderedMaps` instead to keep the columns in the order of the file. The column names come from the `header` option. Without `header`, they come from the first line of the CSV, which is then not returned as a row.

Considering the following CSV:

```text
id,item,qty
1,apple,3
2,pear,5
```

and this route definition:

**Java**

```java
CsvDataFormat csv = new CsvDataFormat();
csv.setUseOrderedMaps(true);

from("file:inbox")
    .unmarshal(csv)
    .split(body())
        .log("${body[item]}: ${body[qty]}")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <unmarshal>
    <csv useOrderedMaps="true"/>
  </unmarshal>
  <split>
    <simple>${body}</simple>
    <log message="${body[item]}: ${body[qty]}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - unmarshal:
            csv:
              useOrderedMaps: true
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[item]}: ${body[qty]}"
```

The body after unmarshal is a `List<Map<String, String>>` with the rows `{id=1, item=apple, qty=3}` and `{id=2, item=pear, qty=5}`.

### Changing rows and writing them back

To change the rows of a CSV file, unmarshal it into Maps, change the Maps, and marshal the `List` again. Set `headerFromMapKeys` on the data format that marshals, so the output starts with a header line made from the keys of the first Map:

_Java-only: Java Processor_

```java
CsvDataFormat read = new CsvDataFormat();
read.setUseOrderedMaps(true);

CsvDataFormat write = new CsvDataFormat();
write.setHeaderFromMapKeys(true);

from("file:inbox")
    .unmarshal(read)
    .process(exchange -> {
        List<Map<String, String>> rows = exchange.getMessage().getBody(List.class);
        for (Map<String, String> row : rows) {
            int qty = Integer.parseInt(row.get("qty"));
            row.put("qty", String.valueOf(qty * 2));
        }
    })
    .marshal(write)
    .to("file:outbox");
```

With the CSV of the previous example, the file written to `outbox` is:

```
id,item,qty
1,apple,6
2,pear,10
```

### Reading large files

By default, unmarshal reads all the rows into one `List`, so the whole file is in memory. Set `lazyLoad` to get an `Iterator` instead, which reads the next row from the file only when it is asked for it. Split the `Iterator` with `streaming`, otherwise the Split EIP reads all the rows before it sends the first one. The data format closes the file when the exchange is complete.

`lazyLoad` works together with `useMaps` and `useOrderedMaps`:

**Java**

```java
CsvDataFormat csv = new CsvDataFormat();
csv.setLazyLoad(true);
csv.setUseMaps(true);

from("file:inbox")
    .unmarshal(csv)
    .split(body()).streaming()
        .to("direct:row")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <unmarshal>
    <csv lazyLoad="true" useMaps="true"/>
  </unmarshal>
  <split streaming="true">
    <simple>${body}</simple>
    <to uri="direct:row"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - unmarshal:
            csv:
              lazyLoad: true
              useMaps: true
        - split:
            expression:
              simple:
                expression: "${body}"
            streaming: true
            steps:
              - to:
                  uri: direct:row
```

Each split message has one row as its body: a `Map` here, or a `List` of the values without `useMaps`.