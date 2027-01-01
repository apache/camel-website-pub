# Chunk

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Chunk component allows for processing a message using a [Chunk](https://github.com/tomj74/chunk-templates) template. This can be ideal when using Templating to generate responses for requests.

-   **Category**: Transformation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/chunk.md), [Quarkus](../../camel-quarkus/next/reference/extensions/chunk.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-chunk</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-chunk-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-chunk</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-chunk` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
chunk:templateName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (10) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

Where **templateName** is the name of the template to invoke. A name without a scheme, such as `mytemplate`, is a template file of the theme folder: Chunk loads the file `mytemplate.chtml` from the _themes_ folder of the working directory first, then from the _themes_ folder on the classpath. A name with a scheme, such as `classpath:`, `file:` or `http:`, is loaded as a resource.

Chunk component will look for a specific template in the _themes_ folder with the extension _.chtml_. If you need to specify a different folder or extension, you will need to use the `themeFolder`, `themeSubfolder` and `extension` options, see [Query Parameters](#_query_parameters).

## Usage

### Chunk Context

Camel will provide exchange information in the Chunk context (just a `Map`). The `Exchange` is transferred as: The `body`, `header`, `headers`, `variable`, `variables` and `exception` entries are always there; the others only when the endpoint has `allowContextMapAll=true`.

 
| key | value |
| --- | --- |
| `exchange` | The `Exchange` itself. |
| `exchange.properties` | The `Exchange` properties. |
| `variables` | The variables |
| `headers` | The headers of the In message. |
| `camelContext` | The Camel Context. |
| `request` | The In message. |
| `body` | The In message body. |
| `response` | The Out message (only for InOut message exchange pattern). |

### Dynamic templates

Camel provides two headers by which you can define a different resource location for a template or the template content itself. If any of these headers is set, and the endpoint has `allowTemplateFromHeader=true`, then Camel uses this over the endpoint configured resource. This allows you to provide a dynamic template at runtime.

## Examples

For example, you could use something like:

**Java**

```java
from("activemq:My.Queue")
    .to("chunk:template");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="chunk:template"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: chunk:template
```

To use a Chunk template to formulate a response for a message for InOut message exchanges (where there is a `JMSReplyTo` header).

If you want to use InOnly and consume the message and send it to another destination, you could use:

**Java**

```java
from("activemq:My.Queue")
    .to("chunk:template")
    .to("activemq:Another.Queue");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="chunk:template"/>
  <to uri="activemq:Another.Queue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: chunk:template
        - to:
            uri: activemq:Another.Queue
```

It’s possible to specify what template the component should use dynamically via a header, so for example:

**Java**

```java
from("direct:in")
    .setHeader("CamelChunkResourceUri").constant("template")
    .to("chunk:dummy?allowTemplateFromHeader=true");
```

**XML**

```xml
<route>
  <from uri="direct:in"/>
  <setHeader name="CamelChunkResourceUri">
    <constant>template</constant>
  </setHeader>
  <to uri="chunk:dummy?allowTemplateFromHeader=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - setHeader:
            name: CamelChunkResourceUri
            expression:
              constant:
                expression: template
        - to:
            uri: chunk:dummy
            parameters:
              allowTemplateFromHeader: true
```

An example of Chunk component options use:

**Java**

```java
from("direct:in")
    .to("chunk:file_example?themeFolder=template&themeSubfolder=subfolder&extension=chunk");
```

**XML**

```xml
<route>
  <from uri="direct:in"/>
  <to uri="chunk:file_example?themeFolder=template&amp;themeSubfolder=subfolder&amp;extension=chunk"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - to:
            uri: chunk:file_example
            parameters:
              themeFolder: template
              themeSubfolder: subfolder
              extension: chunk
```

In this example, the Chunk component will look for the file `file_example.chunk` in the folder `template/subfolder`.

### The Email Example

In this sample, we want to use Chunk templating for an order confirmation email. The email template is laid out in Chunk as:

```text
Dear {$headers.lastName}, {$headers.firstName}

Thanks for the order of {$headers.item}.

Regards Camel Riders Bookstore
{$body}
```

## Security

The Chunk engine renders the template provided by the route author. Message data (the body, headers and variables) that is printed with a direct tag such as `{$body}` or `{$headers.name}` is rendered literally, so template tags that appear inside that data are printed verbatim and not evaluated.

Chunk does, however, re-parse any string it produces while rendering. The output of a filter (`{$body|trim}`), a string property of a bean body (`{$body.name}`, `{$exception.message}`) and string items bound by a `{% loop %}` are parsed as template code. Do not pass untrusted message data through Chunk filters, bean properties or loops, and do not enable `allowTemplateFromHeader` for messages from untrusted senders.

Chunk has no escape for tags that appear inside data, so if untrusted data must go through one of those paths, remove the `{` and `}` characters from it in the route before the `chunk` endpoint, for example:

```java
from("direct:start")
    // strip Chunk tag delimiters from the untrusted body before templating
    .process(e -> {
        String body = e.getMessage().getBody(String.class);
        if (body != null) {
            e.getMessage().setBody(body.replace("{", "").replace("}", ""));
        }
    })
    .to("chunk:mytemplate");
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Chunk endpoint is configured using URI syntax:

```
chunk:resourceUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **resourceUri** (producer) | **Required** Path to the resource. You can prefix with: classpath, file, http, ref, or bean. classpath, file and http load the resource using these protocols (classpath is default). ref will lookup the resource in the registry. bean will call a method on a bean to be used as the resource. For bean you can specify the method name after dot, eg bean:myBean.myMethod. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowContextMapAll** (producer) | Sets whether the context map should allow access to all details. By default only the message body and headers can be accessed. This option can be enabled for full access to the current Exchange and CamelContext. Doing so imposes a potential security risk as this opens access to the full power of CamelContext API. | false | boolean |
| **allowTemplateFromHeader** (producer) | Whether the producer uses the template of the CamelChunkResourceUri header or the template text of the CamelChunkTemplate header instead of the resourceUri. If false, the producer ignores both headers. Enable it only when the route sets these headers, not a message sender. | false | boolean |
| **contentCache** (producer) | Sets whether to use resource content cache or not. | true | boolean |
| **encoding** (producer) | The character encoding of the template files that Chunk loads from the theme folder, for example ISO-8859-1. If not set, Chunk uses UTF-8, or the value of the chunk.template.charset system property. It does not apply to a resourceUri with a scheme such as classpath: or file:. |  | String |
| **extension** (producer) | The file extension, without the dot, of the template files that Chunk loads from the theme folder. For example, with html Chunk loads a resourceUri without a scheme, such as mytemplate, from the file mytemplate.html. | chtml | String |
| **themeFolder** (producer) | The folder of the template files, as a path on the classpath, for example mythemes. The folder can be a directory of the file system or a folder inside a JAR. Chunk looks up a resourceUri without a scheme, and the templates that a template includes, in this folder. If not set, Chunk uses the themes folder of the working directory, then the themes folder on the classpath. |  | String |
| **themeLayer** (producer) | The name of a subtemplate in the template file, for example example\_1 for the part that starts with the tag \\{#example\_1}. The producer then renders only this part. It applies only to a resourceUri without a scheme. |  | String |
| **themeSubfolder** (producer) | The subfolder of themeFolder that holds the template files. Chunk reads it as a comma-separated list of theme layers, and a later layer takes precedence when several hold the same template. It needs the themeFolder option. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.chunk.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowContextMapAll** (producer) | Sets whether the context map should allow access to all details. By default only the message body and headers can be accessed. This option can be enabled for full access to the current Exchange and CamelContext. Doing so imposes a potential security risk as this opens access to the full power of CamelContext API. | false | boolean |
| **allowTemplateFromHeader** (producer) | Whether the producer uses the template of the CamelChunkResourceUri header or the template text of the CamelChunkTemplate header instead of the resourceUri. If false, the producer ignores both headers. Enable it only when the route sets these headers, not a message sender. | false | boolean |
| **contentCache** (producer) | Sets whether to use resource content cache or not. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Chunk component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelChunkResourceUri** (producer) Constant: [`CHUNK_RESOURCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-chunk/latest/org/apache/camel/component/chunk/ChunkConstants.html#CHUNK_RESOURCE_URI) | The URI of the template that the producer uses instead of the resourceUri, in the same format, for example letter or file:templates/letter.chtml. The producer reads it only when allowTemplateFromHeader is true, and removes it. When the CamelChunkTemplate header is set as well, that header wins and the producer only removes this one. |  | String |
| **CamelChunkTemplate** (producer) Constant: [`CHUNK_TEMPLATE`](https://javadoc.io/doc/org.apache.camel/camel-chunk/latest/org/apache/camel/component/chunk/ChunkConstants.html#CHUNK_TEMPLATE) | The template text that the producer renders instead of the resourceUri. The producer reads it only when allowTemplateFromHeader is true, and removes it. It wins over the CamelChunkResourceUri header. |  | String |

## Message Body

The message body at each side of the Chunk component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The template gets the body as {$body}, as it is: text, or a Map, a List or a POJO to read from; no body prints as empty text, and bytes or a stream are not read as text. The template is the resource, or the CamelChunkTemplate header with allowTemplateFromHeader=true, never the body. |
| **Producer output** | `text` (`java.lang.String`) | The text the template writes. The headers are kept. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).