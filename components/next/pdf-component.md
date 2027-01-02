# PDF

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Make a PDF from text, get the text out of a PDF, put several PDF files into one, or add text at the end of one. This uses [Apache PDFBox](https://pdfbox.apache.org/).

-   **Category**: Document, Transformation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.16
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/pdf.md), [Quarkus](../../camel-quarkus/next/reference/extensions/pdf.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-pdf</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-pdf-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-pdf</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-pdf` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Example

This route makes a PDF from the text in the body, and saves it:

**Java**

```java
from("direct:letter")
    .setBody(simple("Dear ${header.name},\nyour order is on its way."))
    .to("pdf:create")
    .to("file:outbox?fileName=letter.pdf");
```

**XML**

```xml
<route>
  <from uri="direct:letter"/>
  <setBody>
    <simple>Dear ${header.name},
your order is on its way.</simple>
  </setBody>
  <to uri="pdf:create"/>
  <to uri="file:outbox?fileName=letter.pdf"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:letter
      steps:
        - setBody:
            expression:
              simple:
                expression: "Dear ${header.name},\nyour order is on its way."
        - to:
            uri: pdf:create
        - to:
            uri: file:outbox
            parameters:
              fileName: letter.pdf
```

The PDF has plain text only, in one font, on A4 pages. For a layout with tables and pictures, make HTML or XSL-FO with a template, and use the [FOP](fop-component.md) component.

## Lines and Pages

Choose what happens with the lines of your text:

  
| `textProcessingFactory` | Your line breaks | A line that is too long |
| --- | --- | --- |
| `lineTermination`, the default | Stay as they are | **Goes over the edge of the page**, and you do not see the rest |
| `autoFormatting` | Are lost, as all lines become one text | Continues on the next line |

So with the default, break the lines yourself. On an A4 page, there is room for about 90 letters in the default font.

`pageSize` takes `A0` to `A6`, `LETTER` and `LEGAL`. The margins (`marginTop`, `marginLeft` and so on) are in points, and 72 points are 1 inch.

## Letters and Fonts

The fonts that every PDF reader has, such as `HELVETICA` and `COURIER`, only know the letters of Western Europe. Another letter, such as Greek or Chinese, or an emoji, fails with an `IllegalArgumentException`. For these, use a font file that has them:

**Java**

```java
from("direct:greek")
    .to("pdf:create?fontFile=file:/fonts/NotoSans-Regular.ttf")
    .to("file:outbox?fileName=greek.pdf");
```

**XML**

```xml
<route>
  <from uri="direct:greek"/>
  <to uri="pdf:create?fontFile=file:/fonts/NotoSans-Regular.ttf"/>
  <to uri="file:outbox?fileName=greek.pdf"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:greek
      steps:
        - to:
            uri: pdf:create
            parameters:
              fontFile: file:/fonts/NotoSans-Regular.ttf
        - to:
            uri: file:outbox
            parameters:
              fileName: greek.pdf
```

It must be a TrueType font, which is normally a file with the ending `.ttf`. Most `.otf` files, and `.ttc` files, do not work, and the route does not start. The letters that you use become a part of the PDF.

## Get the Text

**Java**

```java
from("file:inbox?include=.*[.]pdf")
    .to("pdf:extractText")
    .log("${file:name}: ${body}");
```

**XML**

```xml
<route>
  <from uri="file:inbox?include=.*[.]pdf"/>
  <to uri="pdf:extractText"/>
  <log message="${file:name}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        include: .*[.]pdf
      steps:
        - to:
            uri: pdf:extractText
        - log:
            message: "${file:name}: ${body}"
```

-   A scanned PDF has only pictures, so you get no text. There is no error.
    
-   A PDF that needs a password to open fails.
    
-   In your own code, get the body as a `PDDocument`, and use all that PDFBox can do: `exchange.getMessage().getBody(PDDocument.class)`. Close it when you are done.
    

For other kinds of documents, see the [Tika](tika-component.md) component.

## Several Files into One

The files are in the header `CamelPdfFilesToMerge`. It is a `List` of at least two `File` or `Path` objects, in the order that you want. It is not the body. In XML and YAML, make it with Groovy:

**Java**

```java
from("direct:merge")
    .setHeader("CamelPdfFilesToMerge", constant(
        List.of(new File("outbox/letter.pdf"), new File("outbox/terms.pdf"))))
    .to("pdf:merge")
    .to("file:outbox?fileName=all.pdf");
```

**XML**

```xml
<route>
  <from uri="direct:merge"/>
  <setHeader name="CamelPdfFilesToMerge">
    <groovy>[new File('outbox/letter.pdf'), new File('outbox/terms.pdf')]</groovy>
  </setHeader>
  <to uri="pdf:merge"/>
  <to uri="file:outbox?fileName=all.pdf"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:merge
      steps:
        - setHeader:
            name: CamelPdfFilesToMerge
            expression:
              groovy:
                expression: "[new File('outbox/letter.pdf'), new File('outbox/terms.pdf')]"
        - to:
            uri: pdf:merge
        - to:
            uri: file:outbox
            parameters:
              fileName: all.pdf
```

## Add Text at the End

With `append`, the body is the new text, and the header `CamelPdfDocument` has the document. The text comes on a new page:

**Java**

```java
from("file:inbox?include=.*[.]pdf")
    .setHeader("CamelPdfDocument",
        simple("${bodyAs(org.apache.pdfbox.pdmodel.PDDocument)}"))
    .setBody(constant("Paid. Thank you."))
    .to("pdf:append")
    .to("file:outbox");
```

**XML**

```xml
<route>
  <from uri="file:inbox?include=.*[.]pdf"/>
  <setHeader name="CamelPdfDocument">
    <simple>${bodyAs(org.apache.pdfbox.pdmodel.PDDocument)}</simple>
  </setHeader>
  <setBody>
    <constant>Paid. Thank you.</constant>
  </setBody>
  <to uri="pdf:append"/>
  <to uri="file:outbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        include: .*[.]pdf
      steps:
        - setHeader:
            name: CamelPdfDocument
            expression:
              simple:
                expression: "${bodyAs(org.apache.pdfbox.pdmodel.PDDocument)}"
        - setBody:
            expression:
              constant:
                expression: Paid. Thank you.
        - to:
            uri: pdf:append
        - to:
            uri: file:outbox
```

## Protect the PDF with a Password

`create` and `append` can protect the new PDF. The header `CamelPdfProtectionPolicy` has the passwords, and what a reader may do:

_Java-only: a class that sets the passwords_

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.Exchange;
import org.apache.camel.PropertyInject;
import org.apache.pdfbox.pdmodel.encryption.AccessPermission;
import org.apache.pdfbox.pdmodel.encryption.StandardProtectionPolicy;

@BindToRegistry("protect")
public class Protect {

    @PropertyInject("pdf.ownerPassword")
    private String ownerPassword;

    @PropertyInject("pdf.userPassword")
    private String userPassword;

    public void policy(Exchange exchange) {
        AccessPermission permission = new AccessPermission();
        permission.setCanPrint(false);
        StandardProtectionPolicy policy = new StandardProtectionPolicy(
            ownerPassword, userPassword, permission);
        policy.setEncryptionKeyLength(256);
        exchange.getMessage().setHeader("CamelPdfProtectionPolicy", policy);
    }
}
```

Call it before the PDF is made:

**Java**

```java
from("direct:secret")
    .to("bean:protect")
    .to("pdf:create")
    .to("file:outbox?fileName=secret.pdf");
```

**XML**

```xml
<route>
  <from uri="direct:secret"/>
  <to uri="bean:protect"/>
  <to uri="pdf:create"/>
  <to uri="file:outbox?fileName=secret.pdf"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:secret
      steps:
        - to:
            uri: bean:protect
        - to:
            uri: pdf:create
        - to:
            uri: file:outbox
            parameters:
              fileName: secret.pdf
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The PDF endpoint is configured using URI syntax:

```
pdf:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation to perform: create writes the text of the message body to a new PDF document; append writes the text of the message body on new pages at the end of the PDF document of the CamelPdfDocument header; extractText extracts the text of the PDF document in the message body with the PDFBox PDFTextStripper; merge merges the PDF files of the CamelPdfFilesToMerge header into one document.

Enum values:

-   create
    
-   append
    
-   extractText
    
-   merge
    





 |  | PdfOperation |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **font** (producer) | 
The font to write the text with, for the create and append operations: one of the 14 standard Type 1 fonts of PDF (the PDFBox Standard14Fonts), which are not embedded in the document. The value is case-sensitive. All of them except SYMBOL and ZAPF\_DINGBATS use WinAnsiEncoding (Windows-1252), which has the Western European Latin characters only, not for example Polish, Cyrillic, Greek or Chinese characters; SYMBOL has Greek letters and mathematical symbols but no Latin letters, and ZAPF\_DINGBATS has dingbats. A character that the font does not have fails the operation: to write it, use the fontFile option, which replaces this option when it is set.

Enum values:

-   COURIER
    
-   COURIER\_BOLD
    
-   COURIER\_OBLIQUE
    
-   COURIER\_BOLD\_OBLIQUE
    
-   HELVETICA
    
-   HELVETICA\_BOLD
    
-   HELVETICA\_OBLIQUE
    
-   HELVETICA\_BOLD\_OBLIQUE
    
-   TIMES\_ROMAN
    
-   TIMES\_BOLD
    
-   TIMES\_ITALIC
    
-   TIMES\_BOLD\_ITALIC
    
-   SYMBOL
    
-   ZAPF\_DINGBATS
    





 | HELVETICA | String |
| **fontFile** (producer) | A TrueType font file to write the text with, for the create and append operations, instead of the standard font of the font option. Use it to write characters that the standard fonts do not have, such as Cyrillic, Greek or Chinese. The value is a resource URI, which can be prefixed with classpath: (the default), file:, http: or https:. The file is loaded once, when the endpoint is created, which fails when the file is missing or is not a font that PDFBox can load as a PDType0Font, such as an OpenType font with CFF outlines (most .otf files) or a font collection (.ttc). Only the characters that are written are embedded in the PDF document (a font subset). |  | String |
| **fontSize** (producer) | The font size, in PDF points (1/72 inch), of the text that the create and append operations write. The space between lines is twice the height of the bounding box of the font at this size. | 14 | float |
| **marginBottom** (producer) | The bottom margin of each page, in PDF points (1/72 inch), for the create and append operations: the text continues on a new page when the baseline of the next line would be closer than this distance to the bottom edge of the page. | 20 | int |
| **marginLeft** (producer) | The left margin of each page, in PDF points (1/72 inch), for the create and append operations: the lines start at this distance from the left edge of the page. | 20 | int |
| **marginRight** (producer) | The right margin of each page, in PDF points (1/72 inch), for the create and append operations. Only textProcessingFactory=autoFormatting uses it, to wrap the lines within the page width minus the left and right margins (at least 20 points must remain, or the operation fails); with lineTermination a long line runs past the right margin. | 40 | int |
| **marginTop** (producer) | The top margin of each page, in PDF points (1/72 inch), for the create and append operations: the baseline of the first line of a page is at this distance below the top edge of the page. | 20 | int |
| **pageSize** (producer) | 

The size of the pages that the create and append operations add, in portrait orientation: a PDFBox PDRectangle of LETTER (8.5 x 11 inch), LEGAL (8.5 x 14 inch) or the ISO sizes A0 to A6. The value is case-insensitive, and the older names with the PAGE\_SIZE\_ prefix, such as PAGE\_SIZE\_A4, are also accepted. An unknown value fails when the endpoint is created.

Enum values:

-   LETTER
    
-   LEGAL
    
-   A0
    
-   A1
    
-   A2
    
-   A3
    
-   A4
    
-   A5
    
-   A6
    





 | A4 | String |
| **textProcessingFactory** (producer) | 

How the create and append operations lay out the text of the message body. lineTermination writes each line of the text (ending at \\r\\n, \\r or \\n) as one line of the page, without wrapping, so a line that is longer than the page runs past its right edge; a tab is written as four spaces and other control characters are left out. autoFormatting splits the text into words at whitespace (so the line breaks of the text are not kept), and fills each line with as many words as fit between the left and right margins; a word that is longer than a line is broken across lines. Both start a new page when the bottom margin is reached.

Enum values:

-   autoFormatting
    
-   lineTermination
    





 | lineTermination | TextProcessingFactory |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.pdf.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The PDF component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelPdfProtectionPolicy** (producer) Constant: [`PROTECTION_POLICY_HEADER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pdf/latest/org/apache/camel/component/pdf/PdfHeaderConstants.html#PROTECTION_POLICY_HEADER_NAME) | The PDFBox ProtectionPolicy to encrypt the PDF document of the create and append operations with, such as a StandardProtectionPolicy (owner password, user password and AccessPermission) or a PublicKeyProtectionPolicy (encryption for the certificates of the recipients). Not used by the extractText and merge operations. |  | ProtectionPolicy |
| **CamelPdfDocument** (producer) Constant: [`PDF_DOCUMENT_HEADER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pdf/latest/org/apache/camel/component/pdf/PdfHeaderConstants.html#PDF_DOCUMENT_HEADER_NAME) | The PDF document that the append operation writes the text of the message body to, on new pages at the end. Required for append, and not used by the other operations. A PDFBox PDDocument, or a byte\[\], InputStream, File, Path or ByteArrayOutputStream with the PDF, which the type converter of this component loads without a password. The operation closes the document after it saves the result. When the document is encrypted, the result is not encrypted, unless the CamelPdfProtectionPolicy header is set. |  | PDDocument |
| **CamelPdfDecryptionMaterial** (producer) Constant: [`DECRYPTION_MATERIAL_HEADER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pdf/latest/org/apache/camel/component/pdf/PdfHeaderConstants.html#DECRYPTION_MATERIAL_HEADER_NAME) | **Deprecated** Not used: a PDFBox DecryptionMaterial (such as a StandardDecryptionMaterial with the password) that was meant to decrypt the PDF document. The component never reads this header. Deprecation note: No longer read by the component since Camel 2.21: PDFBox decrypts a document when it loads it, with the password given to Loader.loadPDF(bytes, password) in PDFBox 3. The byte\[\] converter loads without a password. Decrypt in a Processor before the PDF endpoint instead. |  | DecryptionMaterial |
| **CamelPdfFilesToMerge** (producer) Constant: [`FILES_TO_MERGE_HEADER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pdf/latest/org/apache/camel/component/pdf/PdfHeaderConstants.html#FILES_TO_MERGE_HEADER_NAME) | The PDF files that the merge operation merges into one document, in the order of the list: a java.util.List of at least two elements, each a java.io.File or a java.nio.file.Path. Required for merge, and not used by the other operations. |  | List |

## Message Body

The message body at each side of the PDF component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The text to write for create and append, which takes the document from the CamelPdfDocument header; a Map or a POJO is written as its toString: marshal it first. extractText reads a PDF from bytes, such as the ByteArrayOutputStream of create, a stream, a file or a PDDocument, not from text; another body, or none, fails. merge takes the files from the CamelPdfFilesToMerge header.

-   With `operation=extractText`: `bytes`, `stream`, `file` or `pojo`
    
-   With `operation=merge`: `any`
    





 |
| **Producer output** | `bytes` (`java.io.ByteArrayOutputStream`) | 

The PDF of create, append and merge as bytes, in a ByteArrayOutputStream, which extractText reads as it is. The text of the document for extractText.

-   With `operation=extractText`: `text` (`java.lang.String`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).