# Printer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Printer component provides a way to direct payloads on a route to a printer. The payload has to be a formatted piece of payload in order for the component to appropriately print it. The goal is to be able to direct specific payloads as jobs to a line printer in a camel flow.

The functionality allows for the payload to be printed on a default printer, named local, remote or wireless linked printer using the javax printing API under the covers.

-   **Category**: Document
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/printer.md), [Quarkus](../../camel-quarkus/next/reference/extensions/printer.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-printer</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-printer-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-printer</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-printer` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

Since the URI scheme for a printer has not been standardized (the nearest thing to a standard being the IETF print standard), and therefore not uniformly applied by vendors, we have chosen **"lpr"** as the scheme.

```
lpr://localhost/default[?options]
lpr://remotehost:port/path/to/printer[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Usage

### Sending Messages to a Printer

#### Printer Producer

Sending data to the printer is very straightforward and involves creating a producer endpoint that can be sent message exchanges on in route.

The document is printed in the doc flavor of the `flavor` and `mimeType` options. When the print service does not support that doc flavor, the exchange fails with a `javax.print.PrintException` that names the doc flavor and the print service, and no print job is created. This also applies with `sendToPrinter=false`.

## Examples

Usage samples.

### Printing text-based payloads

Printing text-based payloads on a Default printer using letter stationary and one-sided mode

**Java**

```java
from("file://inputdir/?delete=true")
    .to("lpr://localhost/default?copies=2&flavor=DocFlavor.INPUT_STREAM&mimeType=AUTOSENSE&mediaSize=NA_LETTER&sides=one-sided");
```

**XML**

```xml
<route>
  <from uri="file://inputdir/?delete=true"/>
  <to uri="lpr://localhost/default?copies=2&amp;flavor=DocFlavor.INPUT_STREAM&amp;mimeType=AUTOSENSE&amp;mediaSize=NA_LETTER&amp;sides=one-sided"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file://inputdir/
      parameters:
        delete: true
      steps:
        - to:
            uri: lpr://localhost/default
            parameters:
              copies: 2
              flavor: DocFlavor.INPUT_STREAM
              mimeType: AUTOSENSE
              mediaSize: NA_LETTER
              sides: one-sided
```

### Printing GIF-based payloads

Printing GIF-based payloads on a remote printer using A4 stationary and one-sided mode

**Java**

```java
from("file://inputdir/?delete=true")
    .to("lpr://remotehost/sales/salesprinter?copies=2&sides=one-sided&mimeType=GIF&mediaSize=ISO_A4&flavor=DocFlavor.INPUT_STREAM");
```

**XML**

```xml
<route>
  <from uri="file://inputdir/?delete=true"/>
  <to uri="lpr://remotehost/sales/salesprinter?copies=2&amp;sides=one-sided&amp;mimeType=GIF&amp;mediaSize=ISO_A4&amp;flavor=DocFlavor.INPUT_STREAM"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file://inputdir/
      parameters:
        delete: true
      steps:
        - to:
            uri: lpr://remotehost/sales/salesprinter
            parameters:
              copies: 2
              sides: one-sided
              mimeType: GIF
              mediaSize: ISO_A4
              flavor: DocFlavor.INPUT_STREAM
```

### Printing JPEG-based payloads

Printing JPEG-based payloads on a remote printer using Japanese Postcard stationary and one-sided mode

**Java**

```java
from("file://inputdir/?delete=true")
    .to("lpr://remotehost/sales/salesprinter?copies=2&sides=one-sided&mimeType=JPEG&mediaSize=JAPANESE_POSTCARD&flavor=DocFlavor.INPUT_STREAM");
```

**XML**

```xml
<route>
  <from uri="file://inputdir/?delete=true"/>
  <to uri="lpr://remotehost/sales/salesprinter?copies=2&amp;sides=one-sided&amp;mimeType=JPEG&amp;mediaSize=JAPANESE_POSTCARD&amp;flavor=DocFlavor.INPUT_STREAM"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file://inputdir/
      parameters:
        delete: true
      steps:
        - to:
            uri: lpr://remotehost/sales/salesprinter
            parameters:
              copies: 2
              sides: one-sided
              mimeType: JPEG
              mediaSize: JAPANESE_POSTCARD
              flavor: DocFlavor.INPUT_STREAM
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Printer endpoint is configured using URI syntax:

```
lpr:hostname:port/printername
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **hostname** (producer) | **Required** The host name of the printer. With localhost, the producer looks up a printer of this machine by printername alone, or uses the default printer of this machine when printername is default. With another host, it looks up the printer by hostname/printername. |  | String |
| **port** (producer) | The port of the printer. The producer does not use it, as it looks up the printer by name. It is only part of the service location of the endpoint. |  | int |
| **printername** (producer) | The name of the printer, for example default or sales/salesprinter, as the print services of this machine (javax.print.PrintServiceLookup) know it, so a remote printer must be installed on this machine. A print service matches when its name ends with the looked-up name or the other way round, ignoring case and treating / and \\ alike. The producer fails to start when no print service matches. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **copies** (producer) | The number of copies to print, sent as the Copies attribute of the print request. The producer fails to start when the value is less than 1. | 1 | int |
| **docFlavor** (producer) | The doc flavor as a javax.print.DocFlavor, for example a reference to a bean. When set, it replaces the doc flavor that the flavor and mimeType options select. |  | DocFlavor |
| **flavor** (producer) | The representation class of the doc flavor, as the name of a nested class of javax.print.DocFlavor: DocFlavor.BYTE\_ARRAY, DocFlavor.INPUT\_STREAM or DocFlavor.URL, and for the mimeType TEXT\_HTML or TEXT\_PLAIN DocFlavor.CHAR\_ARRAY, DocFlavor.READER or DocFlavor.STRING. If not set, DocFlavor.BYTE\_ARRAY is used. Together with mimeType it selects the doc flavor, and an unknown value or a combination that names no doc flavor fails the creation of the endpoint. | DocFlavor.BYTE\_ARRAY | String |
| **mediaSize** (producer) | The paper size, as the name that javax.print.attribute.standard.MediaSizeName gives it, for example na-letter, na-legal, iso-a4 or japanese-postcard. Case is ignored and \_ may be used for -, so ISO\_A4 works too. An unknown size fails the creation of the endpoint. | na-letter | String |
| **mediaTray** (producer) | The name of the input tray to take the paper from, as javax.print.attribute.standard.MediaTray gives it with spaces replaced by \_, for example top, middle, bottom or manual. The name must match, with the same case, a tray that the printer reports, or the producer fails to start. |  | String |
| **mimeType** (producer) | The format of the document, as the name of a doc flavor constant of javax.print.DocFlavor, for example AUTOSENSE, PDF, POSTSCRIPT, PCL, GIF, JPEG, TEXT\_PLAIN\_UTF\_8 or TEXT\_HTML. If not set, AUTOSENSE is used, which lets the print service detect the format. With sendToPrinter set to false, it also selects the extension of the written file. | AUTOSENSE | String |
| **orientation** (producer) | 
The orientation of the printed pages, as a value of javax.print.attribute.standard.OrientationRequested.

Enum values:

-   portrait
    
-   landscape
    
-   reverse-portrait
    
-   reverse-landscape
    





 | portrait | String |
| **printerPrefix** (producer) | A text that the producer puts before hostname/printername to form the name of the printer to look up. It is not used when the host is localhost. |  | String |
| **sendToPrinter** (producer) | Whether to send the print job to the printer. If false, the producer writes the document to a file named PrintOutput\_ followed by a random UUID in the target directory of the working directory, with the extension gif, jpeg, pdf or txt that matches mimeType. The producer still looks up the printer when it starts, and the printer must support the doc flavor. | true | boolean |
| **sides** (producer) | 

Whether to print on one side or on both sides of the paper, as a value of javax.print.attribute.standard.Sides. The value duplex is the same as two-sided-long-edge, and tumble the same as two-sided-short-edge.

Enum values:

-   one-sided
    
-   duplex
    
-   tumble
    
-   two-sided-short-edge
    
-   two-sided-long-edge
    





 | one-sided | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.lpr.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Printer component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **PrinterJobName** (producer) Constant: [`JOB_NAME`](https://javadoc.io/doc/org.apache.camel/camel-printer/latest/org/apache/camel/component/printer/PrinterEndpoint.html#JOB_NAME) | The name of the print job, sent to the print service as the JobName attribute. If not set, the job is named Camel: lpr. |  | String |

## Message Body

The message body at each side of the Printer component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The document to print, read as a stream: text, bytes, a stream or a file, in the format of the mimeType and flavor options. A Map, a POJO, a number or no body fails with an InvalidPayloadException. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).