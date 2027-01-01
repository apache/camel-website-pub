# BeanIO

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The BeanIO Data Format uses [BeanIO](https://beanio.github.io/) to handle flat payloads (such as XML, CSV, delimited, or fixed length formats).

BeanIO is configured using a mapping XML file where you define the mapping from the flat format to Objects (POJOs). This mapping file is mandatory to use.

-   **Category**: CSV
-   **Use it as**: `beanio` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.10
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/beanio.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/beanio.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-beanio</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-beanio-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-beanio</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-beanio` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (8) | [Message Body](#_generated_body)

## Options

The BeanIO dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **mapping** (common) |  | `String` | **Required** The BeanIO mapping file. Is by default loaded from the classpath. You can prefix with file:, http:, or classpath: to denote from where to load the mapping file. |
| **streamName** (common) |  | `String` | **Required** The name of the stream to use. |
| **ignoreUnidentifiedRecords** (common) | `false` | `Boolean` | Whether to ignore unidentified records. |
| **ignoreUnexpectedRecords** (common) | `false` | `Boolean` | Whether to ignore unexpected records. |
| **ignoreInvalidRecords** (common) | `false` | `Boolean` | Whether to ignore invalid records. |
| **encoding** (advanced) |  | `String` | The charset to use. Is by default the JVM platform default charset. |
| **beanReaderErrorHandlerType** (advanced) |  | `String` | To use a custom org.apache.camel.dataformat.beanio.BeanIOErrorHandler as error handler while parsing. Configure the fully qualified class name of the error handler. The options ignoreUnidentifiedRecords, ignoreUnexpectedRecords and ignoreInvalidRecords may not be in use with a custom error handler. |
| **unmarshalSingleObject** (advanced) | `false` | `Boolean` | This option controls whether to unmarshal as a list of objects or as a single object only. |

## Message Body

The message body at each side of the BeanIO data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `pojo` or `list` | 
A bean of a record of the mapping file, or a List (or an Iterator) of them; a Map is one record only with unmarshalSingleObject.

-   With `unmarshalSingleObject=true`: `pojo`, `map` or `list`
    





 |
| **Marshal output** | `stream` | The records in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file` | 

 |
| **Unmarshal output** | `list` | 

A List with the bean of each record, of the class the mapping file names (a Map for a map record); with unmarshalSingleObject, the one bean.

-   With `unmarshalSingleObject=true`: `pojo` or `map`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

An example of a [mapping file is here](https://github.com/apache/camel/blob/main/components/camel-beanio/src/test/resources/org/apache/camel/dataformat/beanio/mappings.xml).

To use the `BeanIODataFormat` you need to configure the data format with the mapping file, as well the name of the stream.

This can be done as shown below. The streamName is `employeeFile`.

**Java**

```java
DataFormat format = new BeanIODataFormat(
        "org/apache/camel/dataformat/beanio/mappings.xml",
        "employeeFile");

// a route which uses the bean io data format to format the CSV data
// to java objects
from("direct:unmarshal")
        .unmarshal(format)
        // and then split the message body, so we get a message for each row
        .split(body())
        .to("mock:beanio-unmarshal");

// convert a list of java objects back to flat format
from("direct:marshal")
        .marshal(format)
        .to("mock:beanio-marshal");
```

**XML**

```xml
<routes>
  <route>
      <from uri="direct:unmarshal"/>
      <unmarshal>
          <beanio mapping="org/apache/camel/dataformat/beanio/mappings.xml" streamName="employeeFile"/>
      </unmarshal>
      <split>
          <simple>${body}</simple>
          <to uri="mock:beanio-unmarshal"/>
      </split>
  </route>
  <route>
      <from uri="direct:marshal"/>
      <marshal>
          <beanio mapping="org/apache/camel/dataformat/beanio/mappings.xml" streamName="employeeFile"/>
      </marshal>
      <to uri="mock:beanio-marshal"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:unmarshal
      steps:
        - unmarshal:
            beanio:
              mapping: org/apache/camel/dataformat/beanio/mappings.xml
              streamName: employeeFile
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: mock:beanio-unmarshal
- route:
    from:
      uri: direct:marshal
      steps:
        - marshal:
            beanio:
              mapping: org/apache/camel/dataformat/beanio/mappings.xml
              streamName: employeeFile
        - to:
            uri: mock:beanio-marshal
```

The first route is for transforming CSV data into a `List<Employee>` Java objects. Which we then split, so the mock endpoint receives a message for each row.

The second route is for the reverse operation, to transform a `List<Employee>` into a stream of CSV data.

The CSV data could, for example, be as below:

```text
Joe,Smith,Developer,75000,10012009
Jane,Doe,Architect,80000,01152008
Jon,Anderson,Manager,85000,03182007
```

## Configuring beanio

The beanio mapper can be configured in `beanio.properties` file which can be loaded in the root classpath (in `src/main/resources` in your source projects). See the [beanio documentation](https://beanio.github.io/docs/reference-guide#80-configuration) for what can be configured.

> **Note**
> This configuration is global for beanio