# FOP

**Since Camel 2.10**

**Only producer is supported**

The FOP component allows you to render a message into different output formats using [Apache FOP](https://xmlgraphics.apache.org/fop/index.html).

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-fop</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

fop://outputFormat?\[options\]

## Usage

### Output Formats

The primary output format is PDF, but other output [formats](https://xmlgraphics.apache.org/fop/2.12/output.html) are also supported:

  
| name | outputFormat | description |
| --- | --- | --- |
| PDF | application/pdf | Portable Document Format |
| PS | application/postscript | Adobe Postscript |
| PCL | application/x-pcl | Printer Control Language |
| PNG | image/png | PNG images |
| JPEG | image/jpeg | JPEG images |
| SVG | image/svg+xml | Scalable Vector Graphics |
| XML | application/X-fop-areatree | Area tree representation |
| MIF | application/mif | FrameMaker’s MIF |
| RTF | application/rtf | Rich Text Format |
| TXT | text/plain | Text |

The complete list of valid output formats can be found in the `MimeConstants.java` source file.

The endpoint URI takes either the name in lower case (`fop:pdf`) or the output format (`fop:application/pdf`).

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The FOP component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The FOP endpoint is configured using URI syntax:

fop:outputType

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **outputType** (producer) | 
**Required** The output format to render to. The endpoint URI takes the lower-case name, such as pdf or png, or the MIME type, such as application/pdf. The CamelFop.Output.Format header overrides it for a single message.

Enum values:

-   pdf
    
-   ps
    
-   pcl
    
-   png
    
-   jpeg
    
-   svg
    
-   xml
    
-   mif
    
-   rtf
    
-   txt
    





 |  | FopOutputType |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **fopFactory** (producer) | A custom org.apache.fop.apps.FopFactory to render with, for example one built in Java code with FopFactoryBuilder. It cannot be combined with userConfigURL. If neither is set, a FopFactory with the default FOP settings is created. |  | FopFactory |
| **userConfigURL** (producer) | The location of an Apache FOP configuration file (such as fop.xconf), for example to set the resolution, the default page size or the fonts. Use the classpath:, file: or http: prefix; without a prefix the file is loaded from the classpath. It cannot be combined with fopFactory. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The FOP component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFop.Render.** (producer) Constant: [`CAMEL_FOP_RENDER`](https://javadoc.io/doc/org.apache.camel/camel-fop/latest/org/apache/camel/component/fop/FopConstants.html#CAMEL_FOP_RENDER) | The prefix of the headers that set the metadata and rendering options of the document, one header per option, such as CamelFop.Render.author or CamelFop.Render.creationDate. The option name is matched case-insensitively and the value is converted to the type of the option; an unknown option is ignored with a WARN. |  | Object |
| **CamelFop.Encrypt.** (producer) Constant: [`CAMEL_FOP_ENCRYPT`](https://javadoc.io/doc/org.apache.camel/camel-fop/latest/org/apache/camel/component/fop/FopConstants.html#CAMEL_FOP_ENCRYPT) | The prefix of the headers that encrypt the PDF document, one header per PDF encryption parameter, such as CamelFop.Encrypt.userPassword or CamelFop.Encrypt.allowPrint. The parameter name is matched case-insensitively; an unknown parameter is ignored with a WARN. |  | Object |
| **CamelFop.RendererOptions.** (producer) Constant: [`CAMEL_FOP_RENDERER_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-fop/latest/org/apache/camel/component/fop/FopConstants.html#CAMEL_FOP_RENDERER_OPTIONS) | The prefix of the headers that are put, without the prefix, in the renderer options of the FOP user agent (FOUserAgent.getRendererOptions()), with their values as they are. |  | Object |
| **CamelFop.Output.Format** (producer) Constant: [`CAMEL_FOP_OUTPUT_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-fop/latest/org/apache/camel/component/fop/FopConstants.html#CAMEL_FOP_OUTPUT_FORMAT) | The output format of this message, which overrides the outputType of the endpoint. Either a name, such as pdf or png, or a MIME type that Apache FOP supports, such as application/pdf, which is passed to FOP as is. |  | String |

## Message Body

The message body at each side of the FOP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | The XSL-FO document to render, as text, bytes, a stream, a file, a DOM Document or a javax.xml.transform.Source. A Map or no body fails. |
| **Producer output** | `bytes` (`java.io.ByteArrayOutputStream`) | The rendered document as bytes, in a ByteArrayOutputStream: PDF, or the outputType, or the format of the CamelFop.Output.Format header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

### Configuration file

The location of a configuration file with the following [structure](https://xmlgraphics.apache.org/fop/2.12/configuration.html). The file is loaded from the classpath by default. You can use `file:`, or `classpath:` as prefix to load the resource from file or classpath. In previous releases, the file is always loaded from the file system.

### Message Operations

The `CamelFop.Render.*` headers set the metadata and rendering options of each document, and the `CamelFop.Encrypt.*` headers encrypt a PDF document. The option names are matched case-insensitively (`CamelFop.Render.Creator` sets the creator too). The values are used as given and converted to the type of the option, so a route that needs a property placeholder or a bean in such a value resolves it before the `fop` endpoint, for example with the [Simple](languages/simple-language.md) language. Other names are ignored, and a WARN is logged. Other FOP user agent settings are set in the [Configuration file](#_configuration_file) or on a custom `FopFactory`.

  
| name | default value | description |
| --- | --- | --- |
| `CamelFop.Output.Format` |  | Overrides the output format for that message |
| `CamelFop.Encrypt.userPassword` |  | PDF user password |
| `CamelFop.Encrypt.ownerPassword` |  | PDF owner password |
| `CamelFop.Encrypt.allowPrint` | `true` | Allows printing the PDF |
| `CamelFop.Encrypt.allowPrintHq` | `true` | Allows printing the PDF in high quality |
| `CamelFop.Encrypt.allowCopyContent` | `true` | Allows copying content of the PDF |
| `CamelFop.Encrypt.allowEditContent` | `true` | Allows editing content of the PDF |
| `CamelFop.Encrypt.allowEditAnnotations` | `true` | Allows editing annotation of the PDF |
| `CamelFop.Encrypt.allowFillInForms` | `true` | Allows filling in the forms of the PDF |
| `CamelFop.Encrypt.allowAccessContent` | `true` | Allows extracting content of the PDF for accessibility |
| `CamelFop.Encrypt.allowAssembleDocument` | `true` | Allows assembling the PDF (inserting, rotating and deleting pages) |
| `CamelFop.Encrypt.encryptMetadata` | `true` | Whether the metadata of the PDF is encrypted |
| `CamelFop.Encrypt.encryptionLengthInBits` | `128` | The length of the encryption key in bits |
| `CamelFop.Render.producer` | Apache FOP | Metadata element for the system/software that produces the document |
| `CamelFop.Render.creator` |  | Metadata element for the user that created the document |
| `CamelFop.Render.creationDate` |  | Creation Date, as a `java.util.Date` |
| `CamelFop.Render.author` |  | Author of the content of the document |
| `CamelFop.Render.title` |  | Title of the document |
| `CamelFop.Render.subject` |  | Subject of the document |
| `CamelFop.Render.keywords` |  | Set of keywords applicable to this document |
| `CamelFop.Render.targetResolution` |  | The target resolution in dpi (the FOP configuration sets the default) |
| `CamelFop.Render.accessibility` |  | Whether the accessibility features (tagged PDF) are enabled (the FOP configuration sets the default) |
| `CamelFop.Render.pdfUAEnabled` |  | Whether the document conforms to PDF/UA |
| `CamelFop.Render.keepEmptyTags` |  | Whether empty tags are kept in the structure tree of a tagged PDF (the FOP configuration sets the default) |
| `CamelFop.Render.locatorEnabled` | `true` | Whether the location of an FO element is kept for error messages |
| `CamelFop.Render.conserveMemoryPolicy` |  | Whether FOP writes pages to a temporary file to save memory |

### Example

Below is an example route that renders PDFs from XML data and XSLT template and saves the PDF files in the target folder:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:source/data/xml")
    .to("xslt:xslt/template.xsl")
    .to("fop:pdf")
    .to("file:target/data");
```

```xml
<route>
  <from uri="file:source/data/xml"/>
  <to uri="xslt:xslt/template.xsl"/>
  <to uri="fop:pdf"/>
  <to uri="file:target/data"/>
</route>
```

```yaml
- route:
    from:
      uri: file:source/data/xml
      steps:
        - to:
            uri: xslt:xslt/template.xsl
        - to:
            uri: fop:pdf
        - to:
            uri: file:target/data
```