# Attachments

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 3.0**

The Attachments component adds support for message attachments to Apache Camel, with the `AttachmentMessage` API. A few Camel component uses attachments such as mail and web-service components. The Attachments component is included automatically when using these components.

The Attachments support is on Camel `Message` level, for example to get the `jakarta.activation.DataHandler` instance of the attachment, you can do as shown below:

_Java-only: retrieving an attachment via Exchange API_

```java
AttachmentMessage attMsg = exchange.getIn(AttachmentMessage.class);
Attachment attachment = attMsg.getAttachmentObject("myAttachment");
DataHandler dh = attachment.getDataHandler();
```

And if you want to add an attachment, to a Camel `Message` you can do as shown:

_Java-only: adding an attachment via Exchange API_

```java
AttachmentMessage attMsg = exchange.getIn(AttachmentMessage.class);
attMsg.addAttachment("message1.xml", new DataHandler(new CamelFileDataSource(new File("myMessage1.xml"))));
```

## Tracing and debugging

The [Backlog Tracer](../../../manual/tracer.md#_keep_messages_for_a_tool) and the [Backlog Debugger](../../../manual/backlog-debugger.md) include the metadata of the attachments in the traced messages: the name, the content type, the file name and the headers of each attachment. The data of an attachment is never read or included, and its data source is never opened: an attachment from a URL (`jakarta.activation.URLDataSource`) has no content type (as only opening the URL tells it) and its file name is the last segment of the path of the URL, without its query. The Camel CLI shows them with `camel trace` and `camel debug`.

Set `camel.trace.includeAttachments` (or `camel.debug.includeAttachments`) to `false` to leave them out.