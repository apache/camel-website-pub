# Thrift

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel provides a Data Format to serialize between Java and the [Apache Thrift](https://thrift.apache.org/). Apache Thrift is language-neutral and platform-neutral, so messages produced by your Camel routes may be consumed by other language implementations.

> **Note**
> Check the [Apache Thrift Implementation](https://github.com/apache/thrift) for additional details.

-   **Category**: Binary
-   **Use it as**: `thrift` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.20
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/thrift.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/thrift.md) (JVM only)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-thrift</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-thrift-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-thrift</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-thrift` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (3) | [Message Body](#_generated_body)

## Thrift Options

The Thrift dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **instanceClass** (common) |  | `String` | Name of class to use when unmarshalling. |
| **contentTypeFormat** (common) | `binary` | `Enum` | 
The content type format in which thrift message will be serialized/deserialized. The format can be native binary, json, or simple json.

Enum values:

-   binary
    
-   json
    
-   sjson
    





 |
| **contentTypeHeader** (common) | `true` | `Boolean` | Whether the data format should set the Content-Type header with the type from the data format. For example application/xml for data formats marshalling to XML, or application/json for data formats marshalling to JSON. |

## Message Body

The message body at each side of the Thrift data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `pojo` (`org.apache.thrift.TBase`) | An object of a class the Thrift compiler generated, as unmarshal gives. The body is not converted: other bodies fail. |
| **Marshal output** | `stream` | The Thrift binary data, or JSON with contentTypeFormat json or sjson, in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `bytes`, `stream` or `file` | Thrift binary data, or with contentTypeFormat json the Thrift JSON protocol (field ids and types) as marshal writes it. sjson is for marshal only.
-   With `contentTypeFormat=binary`: `bytes`, `stream` or `file`
    
-   With `contentTypeFormat=json`: `text`, `bytes`, `stream` or `file`
    

Not known when `contentTypeFormat` is set.

 |
| **Unmarshal output** | `pojo` (`org.apache.thrift.TBase`) | An object of the class instanceClass names: unmarshal fails without it.

With `instanceClass` set: an object of the class it names, or null.

-   With `contentTypeFormat=binary`: `pojo` (`org.apache.thrift.TBase`), or an object of the class `instanceClass` names when it is set
    
-   With `contentTypeFormat=json`: `pojo` (`org.apache.thrift.TBase`), or an object of the class `instanceClass` names when it is set
    

Not known when `contentTypeFormat` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Content type format

It’s possible to parse JSON message to convert it to the Thrift format and serialize it back using native util converter. To use this option, set contentTypeFormat value to 'json' or call thrift with second parameter. Unmarshal needs the default instance (`instanceClass`) in the binary and json formats; marshal writes the given Thrift object in any of them. The simple JSON format is write-only (marshal) and produces a simple output format suitable for parsing by scripting languages. The sample code shows below:

**Java**

```java
from("direct:marshal")
    .unmarshal()
    .thrift("org.apache.camel.dataformat.thrift.generated.Work", "json")
    .to("mock:reverse");
```

**XML**

```xml
<route>
  <from uri="direct:marshal"/>
  <unmarshal>
    <thrift instanceClass="org.apache.camel.dataformat.thrift.generated.Work" contentTypeFormat="json"/>
  </unmarshal>
  <to uri="mock:reverse"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:marshal
      steps:
        - unmarshal:
            thrift:
              instanceClass: org.apache.camel.dataformat.thrift.generated.Work
              contentTypeFormat: json
        - to:
            uri: mock:reverse
```

## Thrift overview

This quick overview of how to use Thrift. For more details, see the [complete tutorial](https://thrift.apache.org/tutorial/)

## Defining the thrift format

The first step is to define the format for the body of your exchange. This is defined in a .thrift file as so:

**tutorial.thrift**

```text
namespace java org.apache.camel.dataformat.thrift.generated

enum Operation {
  ADD = 1,
  SUBTRACT = 2,
  MULTIPLY = 3,
  DIVIDE = 4
}

struct Work {
  1: i32 num1 = 0,
  2: i32 num2,
  3: Operation op,
  4: optional string comment,
}
```

## Generating Java classes

The Apache Thrift provides a compiler which will generate the Java classes for the format we defined in our .thrift file.

You can also run the compiler for any additional supported languages you require manually.

`thrift -r --gen java -out ../java/ ./tutorial-dataformat.thrift`

This will generate separate Java class for each type defined in .thrift file, i.e., struct or enum. The generated classes implement org.apache.thrift.TBase which is required by the serialization mechanism. For this reason, it is important that only these classes are used in the body of your exchanges. Camel will throw an exception on route creation if you attempt to tell the Data Format to use a class that does not implement org.apache.thrift.TBase.

## Examples

You can use create the ThriftDataFormat instance and pass it to Camel DataFormat marshal and unmarshal API like this.

_Java-only: programmatic ThriftDataFormat instance_

```java
ThriftDataFormat format = new ThriftDataFormat(new Work());

from("direct:in").marshal(format);
from("direct:back").unmarshal(format).to("mock:reverse");
```

Or use the DSL thrift() passing the unmarshal default instance or default instance class name like this.

_Java-only: DSL thrift() with class name and instance parameters_

```java
// You don't need to specify the default instance for the thrift marshaling
from("direct:marshal").marshal().thrift();
from("direct:unmarshalA").unmarshal()
    .thrift("org.apache.camel.dataformat.thrift.generated.Work")
    .to("mock:reverse");

from("direct:unmarshalB").unmarshal().thrift(new Work()).to("mock:reverse");
```

The following example shows how to use Thrift to unmarshal:

**Java**

```java
from("direct:start")
    .unmarshal().thrift("org.apache.camel.dataformat.thrift.generated.Work")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <unmarshal>
    <thrift instanceClass="org.apache.camel.dataformat.thrift.generated.Work"/>
  </unmarshal>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - unmarshal:
            thrift:
              instanceClass: org.apache.camel.dataformat.thrift.generated.Work
        - to:
            uri: mock:result
```