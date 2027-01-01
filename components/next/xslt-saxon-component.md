# XSLT Saxon

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The XSLT Saxon component allows you to process a message using an [XSLT](http://www.w3.org/TR/xslt) template using Saxon. This can be ideal when using Templating to generate responses for requests.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_transforming_a_message) for transformations.

-   **Category**: Core, Transformation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/xslt-saxon.md), [Quarkus](../../camel-quarkus/next/reference/extensions/xslt-saxon.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-xslt-saxon</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-xslt-saxon-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-xslt-saxon</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-xslt-saxon` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
xslt-saxon:templateName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (23) | [Component Options](#_generated_component) (13) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

The URI format contains **templateName**, which can be one of the following:

-   the classpath-local URI of the template to invoke
    
-   the complete URL of the remote template.
    

You can append query options to the URI in the following format:

**?option=value&option=value&…​**

Table 1. Example URIs  
| URI | Description |
| --- | --- |
| `xslt-saxon:com/acme/mytransform.xsl` | Refers to the file `com/acme/mytransform.xsl` on the classpath |
| `xslt-saxon:file:///foo/bar.xsl` | Refers to the file `/foo/bar.xsl` |
| `xslt-saxon:http://acme.com/cheese/foo.xsl` | Refers to the remote http resource |

## Usage

### Using XSLT endpoints

The following format is an example of using an XSLT template to formulate a response for a message for InOut message exchanges (where there is a `JMSReplyTo` header)

**Java**

```java
from("activemq:My.Queue")
    .to("xslt-saxon:com/acme/mytransform.xsl");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="xslt-saxon:com/acme/mytransform.xsl"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: xslt-saxon:com/acme/mytransform.xsl
```

If you want to use InOnly and consume the message and send it to another destination, you could use the following route:

**Java**

```java
from("activemq:My.Queue")
    .to("xslt-saxon:com/acme/mytransform.xsl")
    .to("activemq:Another.Queue");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="xslt-saxon:com/acme/mytransform.xsl"/>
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
            uri: xslt-saxon:com/acme/mytransform.xsl
        - to:
            uri: activemq:Another.Queue
```

### Getting Usable Parameters into the XSLT

By default, all headers and variables are added as parameters which are then available in the XSLT.  
To make the parameters usable, you will need to declare them.

-   Header
    

**Java**

```java
from("direct:start")
    .setHeader("myParam", constant("42"))
    .to("xslt-saxon:MyTransform.xsl");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="myParam"><constant>42</constant></setHeader>
  <to uri="xslt-saxon:MyTransform.xsl"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: myParam
            expression:
              constant:
                expression: "42"
        - to:
            uri: xslt-saxon:MyTransform.xsl
```

-   Variable
    

**Java**

```java
from("direct:start")
    .setVariable("myParam", constant("42"))
    .to("xslt-saxon:MyTransform.xsl");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setVariable name="myParam"><constant>42</constant></setVariable>
  <to uri="xslt-saxon:MyTransform.xsl"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setVariable:
            name: myParam
            expression:
              constant:
                expression: "42"
        - to:
            uri: xslt-saxon:MyTransform.xsl
```

The parameter also needs to be declared in the top level of the XSLT for it to be available:

```xml
<xsl: ...... >

   <xsl:param name="myParam"/>

    <xsl:template ...>
```

> **Warning**
> The automatic binding adds **every** message header as a stylesheet parameter, including headers that arrived from outside the route (for example HTTP query parameters, or headers set by an upstream sender). A stylesheet that uses one of these parameters as the URI to `document()` / `doc()`, `unparsed-text()`, `json-doc()` or `collection()` lets an external sender influence which resource the transform reads.
>
> When the `xslt-saxon` endpoint is reachable from an untrusted source and the stylesheet is not meant to take parameters from the wire, strip all incoming headers before the `xslt-saxon` step, then set any parameters the stylesheet expects in the route. A parameter set after removing the incoming headers is controlled by the route, not by the sender:
>
> ```java
> from("jetty:http://0.0.0.0:8080/transform")
>     .removeHeaders("*")
>     .setHeader("myParam", constant("42"))
>     .to("xslt-saxon:MyTransform.xsl");
> ```

> **Note**
> The `xslt-saxon` endpoint sets `ACCESS_EXTERNAL_DTD` and `ACCESS_EXTERNAL_STYLESHEET` on the Saxon `TransformerFactory` it creates to the empty (deny-all) value. At transform time, an external `http:`, `https:`, `ftp:` or `file:` URI is then refused by `document()` / `doc()` (since Camel 4.23), by the XSLT 3.0 functions `unparsed-text()`, `unparsed-text-lines()`, `unparsed-text-available()` and `json-doc()` (since Camel 4.24), and by `collection()` and `uri-collection()`: the transform fails (and the reason is logged as a warning), and `unparsed-text-available()` returns `false`. This also applies in a stylesheet run with `fn:transform()`, and to a **relative** reference when the stylesheet itself was loaded from `file:`; for a stylesheet loaded from `classpath:` a relative reference resolves to a `classpath:` URI. Camel’s internal `classpath:`, `ref:` and `bean:` schemes remain available to `document()`, `unparsed-text()` and `json-doc()`.
>
> When the document is an application resource, prefer loading it with `classpath:` instead of enabling an external protocol. To permit a specific external protocol, prefer a `transformerFactoryConfigurationStrategy` over supplying a `TransformerFactory`. Camel applies the strategy after its secure defaults and Saxon configuration have been applied, so the strategy can narrowly override `ACCESS_EXTERNAL_STYLESHEET` while retaining the rest of Camel’s factory setup. A factory supplied through the `transformerFactory` option bypasses that setup, including secure processing, `saxonConfiguration`, Saxon configuration properties, extension functions and the external-access settings. The strategy is not applied to a factory supplied through `transformerFactory` either; set `ACCESS_EXTERNAL_STYLESHEET` on that factory yourself.
>
> For example, this strategy permits `file:` resources while leaving `ACCESS_EXTERNAL_DTD` denied and all other external stylesheet protocols denied. To permit several protocols, use a comma-separated list such as `http,https`; the value `all` removes the protocol restriction. Saxon stores the allowed protocols on its `Configuration` (`Feature.ALLOWED_PROTOCOLS`), so endpoints that share the same `saxonConfiguration` must use the same strategy and allowed-protocol setting.
>
> ```java
> package com.acme;
>
> import javax.xml.XMLConstants;
> import javax.xml.transform.TransformerFactory;
>
> import org.apache.camel.component.xslt.TransformerFactoryConfigurationStrategy;
> import org.apache.camel.component.xslt.XsltEndpoint;
>
> public class AllowFileXsltAccess implements TransformerFactoryConfigurationStrategy {
>     @Override
>     public void configure(TransformerFactory factory, XsltEndpoint endpoint) {
>         factory.setAttribute(XMLConstants.ACCESS_EXTERNAL_STYLESHEET, "file");
>     }
> }
> ```
>
> In a Java application, bind the strategy and reference it from the endpoint:
>
> ```java
> context.getRegistry().bind("allowFileXsltAccess", new AllowFileXsltAccess());
> from("direct:start")
>     .to("xslt-saxon:transform.xsl?transformerFactoryConfigurationStrategy=#allowFileXsltAccess");
> ```
>
> In Spring XML, declare the bean in the application context:
>
> ```xml
> <beans xmlns="http://www.springframework.org/schema/beans"
>        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
>        xmlns:camel="http://camel.apache.org/schema/spring"
>        xsi:schemaLocation="
>           http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
>           http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd">
>   <bean id="allowFileXsltAccess" class="com.acme.AllowFileXsltAccess"/>
>   <camel:camelContext>
>     <camel:route>
>       <camel:from uri="direct:start"/>
>       <camel:to uri="xslt-saxon:transform.xsl?transformerFactoryConfigurationStrategy=#allowFileXsltAccess"/>
>     </camel:route>
>   </camel:camelContext>
> </beans>
> ```
>
> In YAML DSL, declare the bean and refer to it from the endpoint URI:
>
> ```yaml
> - beans:
>     - name: allowFileXsltAccess
>       type: com.acme.AllowFileXsltAccess
> - route:
>     from:
>       uri: direct:start
>       steps:
>         - to:
>             uri: "xslt-saxon:transform.xsl?transformerFactoryConfigurationStrategy=#allowFileXsltAccess"
> ```
>
> Since allowing `file:` lets the stylesheet read files accessible to the JVM, do not let an untrusted sender choose the URI through a stylesheet parameter. See the WARNING in [Getting Usable Parameters into the XSLT](#_getting_usable_parameters_into_the_xslt) and strip untrusted headers.
>
> A stylesheet’s `xsl:include` / `xsl:import` references are resolved when the stylesheet is compiled and are not affected by this runtime restriction.

### Between two queues

This route transforms the messages of a queue, and sends the result to another queue:

**Java**

```java
from("activemq:My.Queue")
    .to("xslt-saxon:org/apache/camel/spring/processor/example.xsl")
    .to("activemq:Another.Queue");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="xslt-saxon:org/apache/camel/spring/processor/example.xsl"/>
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
            uri: xslt-saxon:org/apache/camel/spring/processor/example.xsl
        - to:
            uri: activemq:Another.Queue
```

### Using `xsl:include`

Camel provides its own implementation of `URIResolver`. This allows Camel to load included files from the classpath.

For example, the included file in the following code will be located relative to the starting endpoint.

```xml
<xsl:include href="staff_template.xsl"/>
```

This means that Camel will locate the file in the **classpath** as **org/apache/camel/component/xslt/staff\_template.xsl**  

You can use `classpath:` or `file:` to instruct Camel to look either in the classpath or file system. If you omit the prefix, then Camel uses the prefix from the endpoint configuration. If no prefix is specified in the endpoint configuration, the default is `classpath:`.

You can also refer backwards in the included paths. In the following example, the XSL file will be resolved under `org/apache/camel/component`.

```xml
    <xsl:include href="../staff_other_template.xsl"/>
```

### Using `xsl:include` and default prefix

Camel will use the prefix from the endpoint configuration as the default prefix.

You can explicitly specify `file:` or `classpath:` loading. The two loading types can be mixed in an XSLT script, if necessary.

### Using Saxon extension functions

Since Saxon 9.2, writing extension functions has been supplemented by a new mechanism, referred to as [extension functions](https://www.saxonica.com/html/documentation12/extensibility/extension-functions.html) you can now easily use camel as shown in the below example:

_Java-only: registering Saxon extension functions and using them in a route_

```java
SimpleRegistry registry = new SimpleRegistry();
registry.put("function1", new MyExtensionFunction1());
registry.put("function2", new MyExtensionFunction2());

from("direct:start")
    .to("xslt-saxon:org/apache/camel/component/xslt/extensions/extensions.xslt?saxonExtensionFunctions=#function1,#function2");
```

In XML:

_XML-only: registering Saxon extension functions as beans_

```xml
<camel>
  <bean name="function1" type="org.apache.camel.component.xslt.extensions.MyExtensionFunction1"/>
  <bean name="function2" type="org.apache.camel.component.xslt.extensions.MyExtensionFunction2"/>

  <route>
    <from uri="direct:extensions"/>
    <to uri="xslt-saxon:org/apache/camel/component/xslt/extensions/extensions.xslt?saxonExtensionFunctions=#function1,#function2"/>
  </route>
</camel>
```

### Secure processing

The `secureProcessing` option is `true` by default. It sets `FEATURE_SECURE_PROCESSING` on the Saxon `TransformerFactory`, which turns off the Saxon feature `allow-external-functions`. A stylesheet then cannot use:

-   `xsl:result-document`: the stylesheet fails to compile with `XTSE0010: xsl:result-document is disabled when extension functions are disabled`.
    
-   Calls of Java methods from the stylesheet (the reflexive extension functions of Saxon-PE and Saxon-EE).
    
-   Java system properties: `system-property('my.prop')` returns an empty string. The XSLT properties, such as `system-property('xsl:version')`, still work.
    
-   Environment variables: `environment-variable('HOME')` returns an empty string.
    

The integrated extension functions of `saxonExtensionFunctions` remain available. With secure processing, an input that is still to be parsed is also parsed without access to external resources.

To allow `xsl:result-document`, set the Saxon feature back with the component option `saxonConfigurationProperties`. It is applied after secure processing, and the input is still parsed without access to external resources:

_Java-only: allowing xsl:result-document with secure processing_

```java
XsltSaxonComponent xslt = context.getComponent("xslt-saxon", XsltSaxonComponent.class);
xslt.setSaxonConfigurationProperties(Map.of("http://saxon.sf.net/feature/allow-external-functions", true));
```

This also allows `system-property()` and `environment-variable()` to read the JVM and the environment, and calls of Java methods with Saxon-PE and Saxon-EE. Setting `secureProcessing=false` allows all of these as well, but then the input is parsed with access to external resources.

A custom `saxonConfiguration` does not relax secure processing: the `secureProcessing` option is applied to it. Saxon uses that configuration by reference, so endpoints that share one must use the same `secureProcessing` value.

### Dynamic stylesheets

To provide a dynamic stylesheet at runtime, you can either:

-   Define a dynamic URI. See [toD](eips/toD-eip.md) EIP.
    
-   Use header with the stylesheet.
    

When using a header for dynamic stylesheet, then you can either refer to the stylesheet as a `file` or `classpath` with the header `CamelXsltResourceUri`, such as:

**Java**

```java
from("direct:transform")
    .setHeader("CamelXsltResourceUri", simple("file:styles/${header.region}.xsl"))
    .to("xslt-saxon:template.xsl?allowTemplateFromHeader=true");
```

**XML**

```xml
<route>
  <from uri="direct:transform"/>
  <setHeader name="CamelXsltResourceUri">
    <simple>file:styles/${header.region}.xsl</simple>
  </setHeader>
  <to uri="xslt-saxon:template.xsl?allowTemplateFromHeader=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:transform
      steps:
        - setHeader:
            name: CamelXsltResourceUri
            expression:
              simple:
                expression: "file:styles/${header.region}.xsl"
        - to:
            uri: xslt-saxon:template.xsl
            parameters:
              allowTemplateFromHeader: true
```

Here we set the `CamelXsltResourceUri` header to refer to a stylesheet to be loaded from the file system, with a dynamic name that is computed from another header (`region`).

Notice how the `allowTemplateFromHeader` must be set to `true` on the XSLT endpoint to support dynamic templates.

You can also use the header `CamelXsltStylesheet` which instead should contain the content of the stylesheet to use, instead of referring to a file as the example from above.

> **Tip**
> You can set `contentCache=false` and refer to a non-existing template, such as `"xslt-saxon:dummy.xsl?contentCache=false&allowTemplateFromHeader=true"` as this will tell Camel to not load `dummy.xsl` on startup but to load the stylesheet on demand. And because you provide the stylesheet via headers, then it is fully dynamic.

### Accessing warnings, errors and fatalErrors from XSLT ErrorListener

Any warning/error or fatalError is stored on the current Exchange as a property with the keys `Exchange.XSLT_ERROR`, `Exchange.XSLT_FATAL_ERROR`, or `Exchange.XSLT_WARNING` which allows end users to get hold of any errors happening during transformation.

For example, in the stylesheet below, we want to determinate whether a staff has an empty dob field. And to include a custom error message using `xsl:message`.

```xml
<xsl:template match="/">
  <html>
    <body>
      <xsl:for-each select="staff/programmer">
        <p>Name: <xsl:value-of select="name"/><br />
          <xsl:if test="dob=''">
            <xsl:message terminate="yes">Error: DOB is an empty string!</xsl:message>
          </xsl:if>
        </p>
      </xsl:for-each>
    </body>
  </html>
</xsl:template>
```

The exception is stored on the Exchange as a warning with the key `Exchange.XSLT_WARNING.`

### Consume JSON body

By default, the input body is assumed as XML. You can set `useJsonBody=true` to consume JSON data from Camel Message body.

**Java**

```java
from("direct:transform")
    .to("xslt-saxon:template.xsl?useJsonBody=true");
```

**XML**

```xml
<route>
  <from uri="direct:transform"/>
  <to uri="xslt-saxon:template.xsl?useJsonBody=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:transform
      steps:
        - to:
            uri: xslt-saxon:template.xsl
            parameters:
              useJsonBody: true
```

If `useJsonBody=true` is set, the JSON body is transformed into XML representation of JSON [defined in XSLT 3.0 specification](https://www.w3.org/TR/xslt-30/#json-to-xml-mapping).

For example, when we have following JSON data

```json
{
    "name": "John Doe",
    "age": 30,
    "email": "john.doe@example.com",
    "address": {
        "street": "123 Main St",
        "city": "New York",
        "zipcode": "10001"
    },
    "hobbies": ["reading", "cycling", "swimming"]
}
```

XSLT 3.0 XML representation of JSON is

```xml
<?xml version="1.0" encoding="UTF-8"?>
<map xmlns="http://www.w3.org/2005/xpath-functions">
   <string key="name">John Doe</string>
   <number key="age">30</number>
   <string key="email">john.doe@example.com</string>
   <map key="address">
      <string key="street">123 Main St</string>
      <string key="city">New York</string>
      <string key="zipcode">10001</string>
   </map>
   <array key="hobbies">
      <string>reading</string>
      <string>cycling</string>
      <string>swimming</string>
   </array>
</map>
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The XSLT Saxon endpoint is configured using URI syntax:

```
xslt-saxon:resourceUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **resourceUri** (producer) | **Required** The stylesheet to transform with. Camel’s default URI resolver loads it from the classpath when it has no scheme, and also supports file:, http:, https:, ref: (a resource in the registry) and bean: (the result of a bean method, such as bean:myBean.myMethod). The xsl:include and xsl:import references of the stylesheet are resolved relative to it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowStAX** (producer) | Whether the transformer may read the input as a javax.xml.transform.stax.StAXSource. The endpoint converts the message body to a StAXSource when it can; when false, such a StAXSource is turned into a javax.xml.transform.sax.SAXSource before the transformation, for a TransformerFactory that does not support StAXSource. | true | boolean |
| **allowTemplateFromHeader** (producer) | Whether a message can replace the stylesheet of the endpoint with the CamelXsltResourceUri header (the URI of another stylesheet) or the CamelXsltStylesheet header (the stylesheet itself, compiled for each message). Enable it only when these headers are set by the route, not taken from incoming messages. | false | boolean |
| **contentCache** (producer) | Whether to load and compile the stylesheet once, at startup, and reuse it for every message. When false, the stylesheet is loaded and compiled again for each message, which picks up changes during development. A cached stylesheet can be reloaded at runtime with the JMX operation clearCachedStylesheet. | true | boolean |
| **deleteOutputFile** (producer) | Whether to delete the file named in the CamelXsltFileName header when the exchange is done, whether it completed or failed. Use it with output=file when the result file is only needed during routing. | false | boolean |
| **failOnNullBody** (producer) | Whether to fail when the input is null or cannot be converted to a javax.xml.transform.Source. When false, an empty XML document is transformed instead. | true | boolean |
| **output** (producer) | 
The type of the message body that holds the result: string (java.lang.String), bytes (byte\[\]), DOM (org.w3c.dom.Document) or file. With file, the transformer writes the result to the file named in the CamelXsltFileName header and the body becomes that java.io.File. The JDK XSLT processor fails when the parent directory of the file does not exist; Saxon creates it.

Enum values:

-   string
    
-   bytes
    
-   DOM
    
-   file
    





 | string | XsltOutput |
| **source** (producer) | Where to read the input from instead of the message body: header:name for a header, exchangeProperty:name (or property:name) for an exchange property, or variable:name for a variable. A name without a prefix is a variable. When empty, the message body is used. |  | String |
| **transformerCacheSize** (producer) | The number of javax.xml.transform.Transformer instances to keep for reuse, so that a message does not need a new Transformer from the compiled stylesheet (Templates.newTransformer()). 0 creates a new Transformer for each message. | 0 | int |
| **useJsonBody** (producer) | Whether the message body is JSON. When enabled, the body is converted to the XML representation of JSON of the XPath 3.1 function json-to-xml() (map, array, string, number, boolean and null elements in the namespace [http://www.w3.org/2005/xpath-functions](http://www.w3.org/2005/xpath-functions)), which the stylesheet then transforms. A body that cannot be converted is read as XML. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **entityResolver** (advanced) | A custom org.xml.sax.EntityResolver that resolves the external entities of the input document. It is set on the XMLReader of the input only when the input reaches the transformer as a javax.xml.transform.sax.SAXSource. It is not called for a message body that Camel parses, such as a String or InputStream, as external entities are disabled for it, but a DOCTYPE declaration in such a body is then accepted. |  | EntityResolver |
| **errorListener** (advanced) | A custom javax.xml.transform.ErrorListener for the warnings and errors of the stylesheet compilation and of the transformation. It replaces the default listener, which logs the compilation errors and, during the transformation, stores the warnings and errors on the exchange as the properties CamelXsltWarning, CamelXsltError and CamelXsltFatalError and fails the exchange on an error. |  | ErrorListener |
| **resultHandlerFactory** (advanced) | A custom org.apache.camel.component.xslt.ResultHandlerFactory that creates, for each message, the javax.xml.transform.Result the transformer writes to and sets the message body from it. Used instead of the output option. |  | ResultHandlerFactory |
| **saxonConfiguration** (advanced) | A custom Saxon configuration (net.sf.saxon.Configuration) for the Saxon TransformerFactory that the endpoint creates. The secureProcessing option is applied to this configuration, which Saxon uses by reference, so endpoints that share the same configuration must use the same secureProcessing value. |  | Configuration |
| **saxonExtensionFunctions** (advanced) | Saxon integrated extension functions (net.sf.saxon.lib.ExtensionFunctionDefinition) to register on the Saxon configuration, so that the stylesheet can call them. Refer to the beans in the registry by name, separated by commas. |  | String |
| **transformerFactory** (advanced) | A custom javax.xml.transform.TransformerFactory to compile the stylesheet with. When set, transformerFactoryClass is not used. |  | TransformerFactory |
| **transformerFactoryClass** (advanced) | The fully qualified class name of the javax.xml.transform.TransformerFactory implementation to compile the stylesheet with. Not used when transformerFactory is set. The endpoint option takes precedence over the component option. |  | String |
| **transformerFactoryConfigurationStrategy** (advanced) | A strategy that configures the javax.xml.transform.TransformerFactory, for example its features or attributes, before the stylesheet is compiled with it. The endpoint option takes precedence over the component option. |  | TransformerFactoryConfigurationStrategy |
| **uriResolver** (advanced) | A custom javax.xml.transform.URIResolver to load the stylesheet (resourceUri), its xsl:include and xsl:import references, and the documents of the document() function. Camel’s default resolver loads them as Camel resources (classpath:, file:, http:, ref: or bean:), relative to the stylesheet. |  | URIResolver |
| **xpathTotalOpLimit** (advanced) | The maximum total number of XPath operators in the stylesheet, set as the jdk.xml.xpathTotalOpLimit attribute on the TransformerFactory of the endpoint; a stylesheet that exceeds it fails to compile. 0 or less (default) leaves the JDK default of jdk.xml.xpathTotalOpLimit in effect (10000 unless overridden by the -Djdk.xml.xpathTotalOpLimit system property or jaxp.properties). The endpoint option takes precedence over the component option. A TransformerFactory that does not support this attribute, such as the one of Saxon, ignores it. | 0 | int |
| **xsltMessageLogger** (advanced) | A consumer (org.apache.camel.component.xslt.XsltMessageLogger) for the text that the xsl:message instructions of the stylesheet output during the transformation. Only the xslt-saxon component passes this text to it; the xslt component does not use it. |  | XsltMessageLogger |
| **secureProcessing** (security) | Whether to enable XML secure processing (javax.xml.XMLConstants.FEATURE\_SECURE\_PROCESSING) on the Saxon TransformerFactory, and to parse an input that is still to be parsed without access to external resources. With secure processing, Saxon does not allow xsl:result-document and calls of Java methods from the stylesheet (the reflexive extension functions of Saxon-PE and Saxon-EE); the integrated extension functions of saxonExtensionFunctions remain available. With a saxonConfiguration, the feature is set on that configuration, so endpoints that share the same configuration must use the same secureProcessing value. | true | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.xslt-saxon.`

All 13 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowTemplateFromHeader** (producer) | Whether a message can replace the stylesheet of the endpoint with the CamelXsltResourceUri header (the URI of another stylesheet) or the CamelXsltStylesheet header (the stylesheet itself, compiled for each message). Enable it only when these headers are set by the route, not taken from incoming messages. | false | boolean |
| **contentCache** (producer) | Whether the endpoints load and compile their stylesheet once, at startup, and reuse it for every message. When false, the stylesheet is loaded and compiled again for each message, which picks up changes during development. A cached stylesheet can be reloaded at runtime with the JMX operation clearCachedStylesheet. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **saxonConfiguration** (advanced) | A custom Saxon configuration (net.sf.saxon.Configuration) for the endpoints of this component that do not set their own. The secureProcessing option is applied to this configuration, which Saxon uses by reference, so endpoints that share the same configuration must use the same secureProcessing value. |  | Configuration |
| **saxonConfigurationProperties** (advanced) | Saxon configuration properties to set on the Saxon configuration of each endpoint, as feature names (the URIs of net.sf.saxon.lib.Feature, such as [http://saxon.sf.net/feature/allow-external-functions](http://saxon.sf.net/feature/allow-external-functions)) mapped to their values. They are applied after secureProcessing and can override it. |  | Map |
| **saxonExtensionFunctions** (advanced) | Saxon integrated extension functions (net.sf.saxon.lib.ExtensionFunctionDefinition) to register on the Saxon configuration of each endpoint, so that the stylesheets can call them. Refer to the beans in the registry by name, separated by commas. |  | String |
| **transformerFactoryClass** (advanced) | The fully qualified class name of the javax.xml.transform.TransformerFactory implementation to compile the stylesheets with, for the endpoints that do not set their own. |  | String |
| **transformerFactoryConfigurationStrategy** (advanced) | A strategy that configures the javax.xml.transform.TransformerFactory, for example its features or attributes, before the stylesheet is compiled with it. Used by the endpoints that do not set their own. |  | TransformerFactoryConfigurationStrategy |
| **uriResolver** (advanced) | A custom javax.xml.transform.URIResolver for the endpoints of this component that do not set their own: it loads the stylesheet, its xsl:include and xsl:import references, and the documents of the document() function. When set, uriResolverFactory is not used. |  | URIResolver |
| **uriResolverFactory** (advanced) | A custom factory (org.apache.camel.component.xslt.XsltUriResolverFactory) that creates the javax.xml.transform.URIResolver of each endpoint from the resource URI of the endpoint, for example to resolve references relative to the stylesheet. Not used when uriResolver is set. |  | XsltUriResolverFactory |
| **xpathTotalOpLimit** (advanced) | The maximum total number of XPath operators in a stylesheet, set as the jdk.xml.xpathTotalOpLimit attribute on the TransformerFactory of each endpoint that does not set its own; a stylesheet that exceeds it fails to compile. 0 or less (default) leaves the JDK default of jdk.xml.xpathTotalOpLimit in effect (10000 unless overridden by the -Djdk.xml.xpathTotalOpLimit system property or jaxp.properties). A TransformerFactory that does not support this attribute, such as the one of Saxon, ignores it. | 0 | int |
| **secureProcessing** (security) | Whether to enable XML secure processing (javax.xml.XMLConstants.FEATURE\_SECURE\_PROCESSING) on the Saxon TransformerFactory of each endpoint, and to parse an input that is still to be parsed without access to external resources. With secure processing, Saxon does not allow xsl:result-document and calls of Java methods from the stylesheet (the reflexive extension functions of Saxon-PE and Saxon-EE); the integrated extension functions of saxonExtensionFunctions remain available. With a saxonConfiguration, the feature is set on that configuration, so endpoints that share the same configuration must use the same secureProcessing value. | true | boolean |

## Message Headers

The XSLT Saxon component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelXsltResourceUri** (producer) Constant: [`XSLT_RESOURCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-xslt-saxon/latest/org/apache/camel/component/xslt/XsltConstants.html#XSLT_RESOURCE_URI) | The URI of a stylesheet to use for this message instead of the one of the endpoint, in the same format as the resourceUri option. Used only when allowTemplateFromHeader is enabled. It is removed from the message. When the CamelXsltStylesheet header is set as well, that header wins. |  | String |
| **CamelXsltStylesheet** (producer) Constant: [`XSLT_STYLESHEET`](https://javadoc.io/doc/org.apache.camel/camel-xslt-saxon/latest/org/apache/camel/component/xslt/XsltConstants.html#XSLT_STYLESHEET) | The stylesheet (the XSLT text) to use for this message instead of the one of the endpoint. It is compiled for each message. Used only when allowTemplateFromHeader is enabled. It wins over the CamelXsltResourceUri header. |  | String |
| **CamelXsltFileName** (producer) Constant: [`XSLT_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-xslt-saxon/latest/org/apache/camel/component/xslt/XsltConstants.html#XSLT_FILE_NAME) | The name of the file to write the result to when the output option is file. It is also the file that the deleteOutputFile option deletes. |  | String |

## Message Body

The message body at each side of the XSLT Saxon component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | The XML to transform: text, bytes, a stream, a file, a DOM or another javax.xml.transform.Source; JSON text with useJsonBody. A Map, a List or no body fails.
-   With `failOnNullBody=false`: `null`, `text`, `bytes`, `stream`, `file` or `pojo`
    

Not known when `source` or `useJsonBody` is set.

 |
| **Producer output** | `text` (`java.lang.String`) | The result of the transformation.

-   With `output=bytes`: `bytes` (`byte[]`)
    
-   With `output=DOM`: `pojo` (`org.w3c.dom.Document`)
    
-   With `output=file`: `file` (`java.io.File`)
    

Not known when `resultHandlerFactory` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).