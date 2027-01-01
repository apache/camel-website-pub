# String Template

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The String Template component allows you to process a message using a [String Template](http://www.stringtemplate.org/). This can be ideal when using Templating to generate responses for requests.

-   **Category**: Transformation, Script
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 1.2
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/stringtemplate.md), [Quarkus](../../camel-quarkus/next/reference/extensions/stringtemplate.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-stringtemplate</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-stringtemplate-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-stringtemplate</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-stringtemplate` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
string-template:templateName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

Where **templateName** is the classpath-local URI of the template to invoke; or the complete URL of the remote template.

## Usage

### Headers

Camel sets the uri of the template resource in the message header `CamelStringTemplateResourceUri`.

### Attributes from the exchange

Camel adds data of the exchange to the template as StringTemplate attributes. The `body`, `header`, `headers`, `variable`, `variables` and `exception` attributes are always there; the others only when the endpoint has `allowContextMapAll=true`.

 
| attribute | value |
| --- | --- |
| `body` | The message body. |
| `header`, `headers` | The message headers. |
| `variable`, `variables` | The variables of the exchange. |
| `exception` | The exception of the exchange, if any. |
| `exchange` | The `Exchange` itself. |
| `exchangeProperty`, `exchangeProperties` | The exchange properties. |
| `in`, `request` | The message. |
| `out`, `response` | The message. |
| `camelContext` | The Camel Context. |

### Hot reloading

The template resource is by default read only once, as `contentCache` is `true` by default, so changes to the resource are not picked up. If you set `contentCache=false`, Camel reads the resource on each exchange, which makes file and classpath resources (expanded jar) hot-reloadable.

### Dynamic templates

Camel provides two headers by which you can define a different resource location for a template or the template content itself. If any of these headers is set, and the endpoint has `allowTemplateFromHeader=true`, then Camel uses this over the endpoint configured resource. This allows you to provide a dynamic template at runtime.

### StringTemplate Attributes

You can define the custom context map by setting the message header "**CamelStringTemplateVariableMap**" just like the below code. The endpoint must have `allowTemplateFromHeader=true`, and the entries of the map replace the attributes that Camel builds from the exchange.

_Java-only: setting up a custom StringTemplate variable map_

```java
Map<String, Object> variableMap = new HashMap<String, Object>();
Map<String, Object> headersMap = new HashMap<String, Object>();
headersMap.put("name", "Willem");
variableMap.put("headers", headersMap);
variableMap.put("body", "Monday");
variableMap.put("exchange", exchange);
exchange.getIn().setHeader("CamelStringTemplateVariableMap", variableMap);
```

## Examples

For example, you could use a string template as follows in order to formulate a response to a message:

**Java**

```java
from("activemq:My.Queue")
    .to("string-template:com/acme/MyResponse.tm");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="string-template:com/acme/MyResponse.tm"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: string-template:com/acme/MyResponse.tm
```

### The Email Example

In this sample, we want to use a string template to send an order confirmation email. The email template is laid out in `StringTemplate` as:

```
Dear <headers.lastName>, <headers.firstName>

Thanks for the order of <headers.item>.

Regards Camel Riders Bookstore
<body>
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The String Template endpoint is configured using URI syntax:

```
string-template:resourceUri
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
| **allowTemplateFromHeader** (producer) | Whether the producer reads the CamelStringTemplateResourceUri, CamelStringTemplateTemplate and CamelStringTemplateVariableMap headers. If false, the producer ignores all three headers. Enable it only when the route sets these headers, not a message sender. | false | boolean |
| **contentCache** (producer) | Sets whether to use resource content cache or not. | true | boolean |
| **delimiterStart** (producer) | The character that starts an expression in the template, by default the less-than sign. The producer compiles the template with an STGroup that has this start delimiter and the delimiterStop character. Set both, for example to $ and $ to write $body$, when the template text has less-than and greater-than signs of its own, such as XML or HTML. | < | char |
| **delimiterStop** (producer) | The character that ends an expression in the template, by default the greater-than sign. Used together with delimiterStart. | \> | char |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.string-template.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowContextMapAll** (producer) | Whether the attributes that the producer adds to the template from the exchange also include exchange, in, request, out, response, exchangeProperty, exchangeProperties and camelContext. If false, the template gets only the body, header, headers, variable, variables and exception attributes. Enabling it lets the template read the properties (getters and public fields) of the whole Exchange and CamelContext. The default for the endpoints of the component. | false | boolean |
| **allowTemplateFromHeader** (producer) | Whether the producer reads the CamelStringTemplateResourceUri, CamelStringTemplateTemplate and CamelStringTemplateVariableMap headers. If false, the producer ignores all three headers. Enable it only when the route sets these headers, not a message sender. The default for the endpoints of the component. | false | boolean |
| **contentCache** (producer) | Whether the endpoints of the component cache their template, unless the contentCache option of the endpoint says otherwise. The producer then reads the template of resourceUri once and keeps its text, so it does not see changes to the resource until the cache is cleared, for example with the clearContentCache JMX operation of the endpoint. If false, the producer reads the resource on each exchange. The template text is compiled into an ST on each exchange in both cases. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The String Template component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelStringTemplateResourceUri** (producer) Constant: [`STRINGTEMPLATE_RESOURCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-stringtemplate/latest/org/apache/camel/component/stringtemplate/StringTemplateConstants.html#STRINGTEMPLATE_RESOURCE_URI) | The URI of a template that the producer renders in place of the template of resourceUri, in the same form as resourceUri. Only used when allowTemplateFromHeader is true. The producer removes the header and hands the exchange to the string-template endpoint of that URI, with the options of this endpoint URI, which renders the text of a CamelStringTemplateTemplate header instead if one is set. After rendering, the producer sets this header to the resourceUri of the endpoint that rendered the message. |  | String |
| **CamelStringTemplateVariableMap** (producer) Constant: [`STRINGTEMPLATE_VARIABLE_MAP`](https://javadoc.io/doc/org.apache.camel/camel-stringtemplate/latest/org/apache/camel/component/stringtemplate/StringTemplateConstants.html#STRINGTEMPLATE_VARIABLE_MAP) | A Map whose entries the producer adds to the template as its attributes, in place of the attributes that it builds from the exchange (body, headers and the other entries). The key of an entry is the name of the attribute, and must not contain a dot. Only used when allowTemplateFromHeader is true. |  | Map |
| **CamelStringTemplateTemplate** (producer) Constant: [`STRINGTEMPLATE_TEMPLATE`](https://javadoc.io/doc/org.apache.camel/camel-stringtemplate/latest/org/apache/camel/component/stringtemplate/StringTemplateConstants.html#STRINGTEMPLATE_TEMPLATE) | The text of a template that the producer renders in place of the template of resourceUri, with the delimiters of delimiterStart and delimiterStop. Only used when allowTemplateFromHeader is true. The producer removes the header after reading it. |  | String |

## Message Body

The message body at each side of the String Template component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The template gets the body as body, as it is: text, or a Map, a List or a POJO to read from; convert bytes or a stream to a String first. The template is the resource, or the CamelStringTemplateTemplate or CamelStringTemplateResourceUri header with allowTemplateFromHeader=true, and never the body. |
| **Producer output** | `text` (`java.lang.String`) | The text the template writes, also when it is JSON or XML: unmarshal it to read its fields. The headers are kept, and the CamelStringTemplateResourceUri header is set to the uri of the resource. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).