# Tika

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Find out what kind of file you have, or get the text out of a document, such as a PDF or a Word file. This uses [Apache Tika](https://tika.apache.org/).

-   **Category**: Document, Transformation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/tika.md), [Quarkus](../../camel-quarkus/next/reference/extensions/tika.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-tika</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-tika-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-tika</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-tika` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

## Example

This route takes the text out of each document in the folder `inbox`:

**Java**

```java
from("file:inbox")
    .to("tika:parse?tikaParseOutputFormat=text")
    .log("${file:name}: ${body}");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <to uri="tika:parse?tikaParseOutputFormat=text"/>
  <log message="${file:name}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - to:
            uri: tika:parse
            parameters:
              tikaParseOutputFormat: text
        - log:
            message: "${file:name}: ${body}"
```

For a PDF or an Office file, you need one more dependency. See [Add a Parser](#_add_a_parser).

## Add a Parser

The component itself only reads HTML and text. For other files, add the module of Tika that knows them, with the same version as `tika-core`:

 
| Files | Dependency |
| --- | --- |
| PDF | `org.apache.tika:tika-parser-pdf-module` |
| Word, Excel, PowerPoint, Outlook | `org.apache.tika:tika-parser-microsoft-module` |
| OpenDocument | `org.apache.tika:tika-parser-miscoffice-module` |
| E-mail | `org.apache.tika:tika-parser-mail-module` |
| ZIP and other archives | `org.apache.tika:tika-parser-pkg-module` |

With the Camel CLI, it is an option:

```bash
camel run documents.camel.yaml --dep=mvn:org.apache.tika:tika-parser-pdf-module:4.3.0
```

> **Caution**
> Without the module, **the body is empty, and there is no error**. Check for an empty text when your route gets files from others.

## What You Get

The body is the content of the document:

 
| Format | The body |
| --- | --- |
| `xml` | XHTML, with the metadata in the `head`. This is the default |
| `html` | HTML |
| `text` | Only the text |

Set it with `tikaParseOutputFormat`. The body is a `ByteArrayOutputStream`, and Camel converts it to a `String` when you need one. It is in the encoding of `tikaParseOutputEncoding`, which is UTF-8 by default.

What Tika knows about the document comes as headers, such as `dc:title`, `dc:creator` or `xmpTPg:NPages`. Which ones you get depends on the document. Read such a header with `${header[dc:title]}`.

> **Caution**
> The header `Content-Type` is replaced with the type of the document. When your route answers an HTTP request, or calls a service after this, set it again. And as the names come from the document, remove the headers that you do not need, with [Remove Headers](eips/removeHeaders-eip.md).

## Find Out the Type

With `detect`, Tika looks at the content, and not at the name of the file. The body is then the type, such as `application/pdf`, and no longer the document. So keep the document in a variable:

**Java**

```java
from("file:inbox")
    .setVariable("document", body())
    .to("tika:detect")
    .setVariable("type", body())
    .setBody(variable("document"))
    .choice()
        .when(simple("${variable.type} == 'application/pdf'"))
            .to("direct:pdf")
        .when(simple("${variable.type} startsWith 'image/'"))
            .to("direct:image")
        .otherwise()
            .log("Not supported: ${file:name} is ${variable.type}")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <setVariable name="document">
    <simple>${body}</simple>
  </setVariable>
  <to uri="tika:detect"/>
  <setVariable name="type">
    <simple>${body}</simple>
  </setVariable>
  <setBody>
    <variable>document</variable>
  </setBody>
  <choice>
    <when>
      <simple>${variable.type} == 'application/pdf'</simple>
      <to uri="direct:pdf"/>
    </when>
    <when>
      <simple>${variable.type} startsWith 'image/'</simple>
      <to uri="direct:image"/>
    </when>
    <otherwise>
      <log message="Not supported: ${file:name} is ${variable.type}"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - setVariable:
            name: document
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: tika:detect
        - setVariable:
            name: type
            expression:
              simple:
                expression: "${body}"
        - setBody:
            expression:
              variable:
                expression: document
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${variable.type} == 'application/pdf'"
                steps:
                  - to:
                      uri: direct:pdf
              - expression:
                  simple:
                    expression: "${variable.type} startsWith 'image/'"
                steps:
                  - to:
                      uri: direct:image
            otherwise:
              steps:
                - log:
                    message: "Not supported: ${file:name} is ${variable.type}"
```

Some types are only found with the module from the table above. Without `tika-parser-microsoft-module`, a Word file is `application/x-tika-ooxml`, as all new Office files are. A CSV file is `text/plain`, as it is not possible to see the difference from the content.

## Settings of Tika

-   `tikaConfigFile` is the path of a JSON file with settings for Tika, such as which parsers to use.
    
-   `tikaLoader` is a bean of the type `org.apache.tika.config.loader.TikaLoader`, when you need to do it in Java.
    

Without them, all endpoints share the default settings. Tika needs a moment to load them at the start.

The body can be a file, a stream, a `byte[]` or a `String`. Something else, or no body, fails with an `InvalidPayloadException`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Tika endpoint is configured using URI syntax:

```
tika:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation: detect to detect the media type (MIME type) of the document with the Tika detectors, or parse to parse the document with the Tika AutoDetectParser into its content and metadata.

Enum values:

-   parse
    
-   detect
    





 |  | TikaOperation |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **tikaParseOutputEncoding** (producer) | The name of the character encoding (charset) that the parse operation writes its output in, such as UTF-8. Defaults to the default charset of the JVM (UTF-8 since Java 18). The xml output also declares this encoding in its XML declaration. The parse operation sets it as the charset of the exchange, so converting the output to text decodes it with this encoding. It is not the charset of the document that is parsed: Tika detects that. An encoding the JVM does not support fails the parse. |  | String |
| **tikaParseOutputFormat** (producer) | 
The format of the content that the parse operation outputs. xml writes the XHTML document of the Tika parser as XML: the metadata as meta elements in the head and the content in the body. html writes the same document as HTML. text writes only the plain text of the body, with Tika’s BodyContentHandler. The detect operation ignores this option.

Enum values:

-   xml
    
-   html
    
-   text
    





 | xml | TikaParseOutputFormat |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **tikaConfigFile** (advanced) | The file system path of a Tika JSON configuration file (such as tika-config.json), which configures the parsers, the detectors, the AutoDetectParser and the parse context. When not set, Tika uses all the parsers and detectors found on the classpath. Ignored when tikaLoader is set. |  | String |
| **tikaLoader** (advanced) | A custom Tika loader (org.apache.tika.config.loader.TikaLoader) that provides the detectors, the AutoDetectParser and the parse context. When set, tikaConfigFile is ignored. |  | TikaLoader |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.tika.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Tika component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The document: text, bytes, a stream or a file. A Map, a List, a POJO or no body fails, and parse fails on an empty document. |
| **Producer output** | `bytes` (`java.io.ByteArrayOutputStream`) | 
parse gives the content as bytes, in a ByteArrayOutputStream: XHTML, or HTML or plain text with tikaParseOutputFormat, in tikaParseOutputEncoding, and the metadata of the document in headers; camel-tika parses HTML and text, other types need their Tika parser module. detect gives the media type as text, such as text/html.

-   With `operation=detect`: `text` (`java.lang.String`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).