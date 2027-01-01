# MIME Multipart

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This data format that can convert a Camel message with attachments into a Camel message that has a MIME-Multipart message as message body (and no attachments).

The use case for this is to enable the user to send attachments over endpoints that do not directly support attachments, either as special protocol implementation (e.g. send a MIME-multipart over an HTTP endpoint) or as a kind of tunneling solution (e.g. because camel-jms does not support attachments but by marshalling the message with attachments into a MIME-Multipart, sending that to a JMS queue, receiving the message from the JMS queue and unmarshalling it again (into a message body with attachments).

The marshal option of the mimeMultipart data format will convert a message with attachments into a MIME-Multipart message. If the parameter `multipartWithoutAttachment` is set to true, it will also marshal messages without attachments into a multipart message with a single part, if the parameter is set to false it will leave the message alone.

MIME headers of the multipart as "MIME-Version" and "Content-Type" are set as camel headers to the message. If the parameter "headersInline" is set to true, it will also create a MIME multipart message in any case.  
Furthermore, the MIME headers of the multipart are written as part of the message body, not as camel headers.

The unmarshal option of the mimeMultipart data format will convert a MIME-Multipart message into a camel message with attachments and leave other messages alone. MIME-Headers of the MIME-Multipart message have to be set as Camel headers. The unmarshalling will only take place if the "Content-Type" header is set to a "multipart" type. If the option "headersInline" is set to true, the body is always parsed as a MIME message. As a consequence, if the message body is a stream and stream caching is not enabled, a message body that is actually not a MIME message with MIME headers in the message body will be replaced by an empty message.

> **Note**
> To read an HTML form upload (`multipart/form-data`) that a servlet consumer receives, use the `attachmentMultipartBinding` option of the [Servlet](../servlet-component.md) component instead. This data format makes the first part the message body, whatever form field it is. It keys the other parts by file name or Content-ID, not by form field name. Since Camel 4.10, the [Platform HTTP](../platform-http-component.md#_file_attachments_handling) component also reads file uploads without this data format.

-   **Category**: Mail, Encoding
-   **Use it as**: `mimeMultipart` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/mail.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/mail.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-mail</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-mail-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mail</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-mail` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (5) | [Message Body](#_generated_body)

## Options

The MIME Multipart dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **multipartSubType** (common) | `mixed` | `String` | Specify the subtype of the MIME Multipart. |
| **multipartWithoutAttachment** (common) | `false` | `Boolean` | Whether a message without attachment is also marshaled into a MIME Multipart (with only one body part). |
| **headersInline** (common) | `false` | `Boolean` | Whether the MIME-Multipart headers are part of the message body (true) or are set as Camel headers (false). |
| **includeHeaders** (common) |  | `String` | A regex that defines which Camel headers are also included as MIME headers into the MIME multipart. This only works if headersInline is set to true. |
| **binaryContent** (common) | `false` | `Boolean` | Whether the content of binary parts in the MIME multipart is binary (true) or Base-64 encoded (false). |

## Message Body

The message body at each side of the MIME Multipart data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream` or `file` | The body of the first part, of the content type in the Content-Type header (application/octet-stream when not set); the attachments of the message are the other parts. |
| **Marshal output** | `stream` | The MIME multipart in the stream cache, or a byte array when stream caching is off, with its MIME headers as Camel headers unless headersInline is true. Without attachments the body is written as it is, unless multipartWithoutAttachment or headersInline is true. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file` | A MIME multipart, with its Content-Type (multipart/\*) and MIME-Version as Camel headers, as marshal leaves them; with headersInline, the MIME headers are at the start of the body. |
| **Unmarshal output** | `stream` or `unchanged` | The first part, decoded, as a stream, with the other parts as attachments and its Content-Type as a header. A body that is not a multipart stays as it was: without headersInline, one without a multipart Content-Type header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Message Headers (marshal)

  
| Name | Type | Description |
| --- | --- | --- |
| Message-Id | String | The marshal operation will set this parameter to the generated MIME message id if the "headersInline" parameter is set to false. |
| MIME-Version | String | The marshal operation will set this parameter to the applied MIME version (1.0) if the "headersInline" parameter is set to false. |
| Content-Type | String | The content of this header will be used as a content type for the message body part. If no content type is set, "application/octet-stream" is assumed. After the marshal operation, the content type is set to "multipart/" with the "multipartSubType" ("multipart/mixed" by default), or empty if the "headersInline" parameter is set to true. |
| Content-Encoding | String | If the incoming content type is "text/\*" the content encoding will be set to the encoding parameter of the Content-Type MIME header of the body part. Furthermore, the given charset is applied for text to binary conversions. |

## Message Headers (unmarshal)

  
| Name | Type | Description |
| --- | --- | --- |
| Content-Type | String | If this header is not set to `multipart/*` the unmarshal operation will not do anything. In other cases, the multipart will be parsed into a camel message with attachments and the header is set to the Content-Type header of the body part, except if this is application/octet-stream. In the latter case, the header is removed. |
| Content-Encoding | String | If the content-type of the body part contains an encoding parameter, this header will be set to the value of this encoding parameter (converted from MIME encoding descriptor to Java encoding descriptor) |
| MIME-Version | String | The unmarshal operation will read this header and use it for parsing the MIME multipart. The header is removed afterward |

## Examples

**Java**

```java
from(...).marshal().mimeMultipart()
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            mimeMultipart: {}
        - to:
            uri: mock:result
```

With a message where no Content-Type header is set, will create a Message with the following message Camel headers:

**Camel Message Headers**

```
Content-Type=multipart/mixed; \n boundary="----=_Part_0_14180567.1447658227051"
Message-Id=<...>
MIME-Version=1.0
```

```
The message body will be:
```

**Camel Message Body**

```
------=_Part_0_14180567.1447658227051
Content-Type: application/octet-stream
Content-Transfer-Encoding: base64
Qm9keSB0ZXh0
------=_Part_0_14180567.1447658227051
Content-Type: application/binary
Content-Transfer-Encoding: base64
Content-Disposition: attachment; filename="Attachment File Name"
AAECAwQFBgc=
------=_Part_0_14180567.1447658227051--
```

A message with the header Content-Type set to "text/plain" sent to the route

**Java**

```java
from("...").marshal().mimeMultipart("related", true, true, "(included|x-.*)", true);
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            mimeMultipart:
              multipartSubType: related
              multipartWithoutAttachment: true
              headersInline: true
              includeHeaders: "(included|x-.*)"
              binaryContent: true
        - to:
            uri: mock:result
```

will create a message without any specific MIME headers set as Camel headers (the Content-Type header is removed from the Camel message) and the following message body that includes also all headers of the original message starting with "x-" and the header with name "included":

**Camel Message Body**

```
Message-ID: <...>
MIME-Version: 1.0
Content-Type: multipart/related;
    boundary="----=_Part_0_1134128170.1447659361365"
x-bar: also there
included: must be included
x-foo: any value

------=_Part_0_1134128170.1447659361365
Content-Type: text/plain
Content-Transfer-Encoding: 8bit

Body text
------=_Part_0_1134128170.1447659361365
Content-Type: application/binary
Content-Transfer-Encoding: binary
Content-Disposition: attachment; filename="Attachment File Name"

[binary content]
------=_Part_0_1134128170.1447659361365
```

### Unmarshalling

The message to unmarshal must have the `Content-Type` header set to a `multipart/*` type, as marshal sets it. Without it, unmarshal leaves the message alone. With `headersInline` set to true, the MIME headers are read from the body instead.

Unmarshal turns the parts into a message with attachments:

-   The first part becomes the message body, as an `InputStream`. Its content type is set in the `Content-Type` header, unless it is `application/octet-stream`.
    
-   The other parts become attachments. The key of an attachment is the file name of its part, without any path. A part without a file name is keyed by its `Content-ID`, without the `<>`. A part with neither gets a generated key, such as `5d0b6e42-0c1c-4f2a-9b55-6f2a0c1e7d10@camel.apache.org`.
    

The [attachment functions](../languages/simple-functions.md#_attachment_functions) of the Simple language read the attachments, for example `${attachmentsKeys}` for the keys and `${attachmentContentAsText(report.txt)}` for the text of one attachment:

**Java**

```java
from("direct:start")
    .unmarshal().mimeMultipart()
    .log("Attachments: ${attachmentsKeys}")
    .log("Report: ${attachmentContentAsText(report.txt)}");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - unmarshal:
            mimeMultipart: {}
        - log:
            message: "Attachments: ${attachmentsKeys}"
        - log:
            message: "Report: ${attachmentContentAsText(report.txt)}"
```

To process each attachment as a message of its own, split the message with `SplitAttachmentsExpression`, as shown in [How to split a mail message with attachments](../mail-component.md#_how_to_split_a_mail_message_with_attachments).