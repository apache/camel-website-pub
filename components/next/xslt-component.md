# XSLT

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The XSLT component allows you to process a message using an [XSLT](http://www.w3.org/TR/xslt) template. This can be ideal when using Templating to generate response for requests.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_transforming_a_message) for transformations.

-   **Category**: Core, Transformation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 1.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/xslt.md), [Quarkus](../../camel-quarkus/next/reference/extensions/xslt.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-xslt</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-xslt-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-xslt</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-xslt` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
xslt:templateName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (18) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

The URI format contains **templateName**, which can be one of the following:

-   the classpath-local URI of the template to invoke
    
-   the complete URL of the remote template.
    

You can append query options to the URI in the following format:

**?option=value&option=value&…​**

Table 1. Example URIs  
| URI | Description |
| --- | --- |
| xslt:com/acme/mytransform.xsl | Refers to the file com/acme/mytransform.xsl on the classpath |
| xslt:file:///foo/bar.xsl | Refers to the file /foo/bar.xsl |
| xslt:http://acme.com/cheese/foo.xsl | Refers to the remote http resource |

## Which XSLT processor

The `xslt` component gets its `TransformerFactory` from JAXP (`TransformerFactory.newInstance()`). Without other configuration, this is the processor built into the JDK (XSLTC), which supports XSLT 1.0 only.

-   For XSLT 2.0 or 3.0, use the [XSLT Saxon](xslt-saxon-component.md) component.
    
-   JAXP picks another implementation when one is on the class path. Saxon registers itself this way, so with Saxon on the class path (for example from `camel-xslt-saxon` or `camel-saxon`), plain `xslt` endpoints run on Saxon as well.
    
-   To choose the processor yourself, set the `transformerFactoryClass` or `transformerFactory` option.
    

The transformer factory that Camel creates denies access to external resources from a stylesheet, see [Getting Usable Parameters into the XSLT](#_getting_usable_parameters_into_the_xslt).

### Message bodies with a DOCTYPE

A message body that Camel has to parse, such as a `String`, an `InputStream` or a file, is refused when it has a `<!DOCTYPE ...>` declaration. The transformation fails with an error that names the `disallow-doctype-decl` feature.

If your application only gets trusted documents, set this system property when you start it. It applies to the SAX parser that Camel uses to convert message bodies, and external entities are still not read:

```text
-Dorg.apache.camel.xmlconverter.saxParserFactory.feature:http://apache.org/xml/features/disallow-doctype-decl=false
```

To accept a `DOCTYPE` in a single route only, set the message body to a `javax.xml.transform.sax.SAXSource` with your own `XMLReader` before the `xslt` step. Camel does not change the features of that reader.

### Secure processing and extension functions

The transformer factory that Camel creates turns on `FEATURE_SECURE_PROCESSING`. It also sets `ACCESS_EXTERNAL_DTD` and `ACCESS_EXTERNAL_STYLESHEET` to the empty value, which denies all external access.

With the JDK processor, secure processing turns off extension functions. A stylesheet that calls Java, such as `math:abs(-3)` with `xmlns:math="http://xml.apache.org/xalan/java/java.lang.Math"`, then fails with `Use of the extension function ... is not allowed when the secure processing feature is set to true`. JDK 25 turns extension functions off by default as well, with `jdk.xml.enableExtensionFunctions=false` in its `conf/jaxp.properties`. With Saxon as the processor, see the secure processing section of the [XSLT Saxon](xslt-saxon-component.md) component.

To allow extension functions on the factory that Camel creates, turn off secure processing with a `transformerFactoryConfigurationStrategy`. The strategy runs after Camel has configured the factory, so external access stays denied:

_Java-only: allowing extension functions_

```java
XsltComponent xslt = context.getComponent("xslt", XsltComponent.class);
xslt.setTransformerFactoryConfigurationStrategy((factory, endpoint) -> {
    try {
        factory.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, false);
    } catch (TransformerConfigurationException e) {
        throw new IllegalStateException(e);
    }
});
```

The strategy can also be set on one endpoint, with `transformerFactoryConfigurationStrategy=#myStrategy`. The JVM system property `jdk.xml.enableExtensionFunctions=true` allows extension functions in the JDK processor as well, for every factory in the JVM.

Camel does not turn on secure processing or deny external access on a factory that you set with `transformerFactory`, nor on one it creates from `transformerFactoryClass`. Configure that factory yourself, for example in the strategy, which runs on it as well.

## Using XSLT endpoints

The message body, or the input that the `source` option names, is the source document of the transformation, so it must be XML: a text body that is not XML fails to parse. To transform text, such as lines of `a|b|c` values, convert it to XML in the route first, or keep the text in a header and give the endpoint a small XML document, such as `<lines/>`, as the body. Headers are parameters of the stylesheet (see below), and with [XSLT Saxon](xslt-saxon-component.md) (XSLT 2.0 and 3.0) the stylesheet can split the text with `tokenize()`.

The following format is an example of using an XSLT template to formulate a response for a message for InOut message exchanges (where there is a `JMSReplyTo` header)

**Java**

```java
from("activemq:My.Queue")
    .to("xslt:com/acme/mytransform.xsl");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="xslt:com/acme/mytransform.xsl"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: xslt:com/acme/mytransform.xsl
```

If you want to use InOnly and consume the message and send it to another destination, you could use the following route:

**Java**

```java
from("activemq:My.Queue")
    .to("xslt:com/acme/mytransform.xsl")
    .to("activemq:Another.Queue");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="xslt:com/acme/mytransform.xsl"/>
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
            uri: xslt:com/acme/mytransform.xsl
        - to:
            uri: activemq:Another.Queue
```

## Getting Usable Parameters into the XSLT

By default, all headers and variables are added as parameters which are then available in the XSLT.  
To make the parameters usable, you will need to declare them.

-   Header
    

**Java**

```java
from("direct:start")
    .setHeader("myParam", constant("42"))
    .to("xslt:MyTransform.xsl");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="myParam"><constant>42</constant></setHeader>
  <to uri="xslt:MyTransform.xsl"/>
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
            uri: xslt:MyTransform.xsl
```

-   Variable
    

**Java**

```java
from("direct:start")
    .setVariable("myParam", constant("42"))
    .to("xslt:MyTransform.xsl");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setVariable name="myParam"><constant>42</constant></setVariable>
  <to uri="xslt:MyTransform.xsl"/>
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
            uri: xslt:MyTransform.xsl
```

The parameter also needs to be declared in the top level of the XSLT for it to be available:

```xml
<xsl: ...... >

   <xsl:param name="myParam"/>

    <xsl:template ...>
```

> **Warning**
> The automatic binding adds **every** message header as a stylesheet parameter, including headers that arrived from outside the route (for example HTTP query parameters, or headers set by an upstream sender). A stylesheet that passes a parameter into the XPath `document()` function therefore lets an external sender influence which resource the transform reads.
>
> When the `xslt` endpoint is reachable from an untrusted source and the stylesheet is not meant to take parameters from the wire, strip all incoming headers before the `xslt` step, then set any parameters the stylesheet expects in the route. A parameter set after removing the incoming headers is controlled by the route, not by the sender:
>
> ```java
> from("jetty:http://0.0.0.0:8080/transform")
>     .removeHeaders("*")
>     .setHeader("myParam", constant("42"))
>     .to("xslt:MyTransform.xsl");
> ```

> **Note**
> The `xslt` endpoint’s transformer factory sets `ACCESS_EXTERNAL_DTD` and `ACCESS_EXTERNAL_STYLESHEET` to the empty (deny-all) value. Since Camel 4.23 the always-installed resolver honours that setting, so when `document()` resolves an external `http:`, `https:`, `ftp:` or `file:` URI at transform time, the reference is refused by default: the transform fails with a document-retrieval error (and the reason is logged as a warning) instead of reading the resource. This includes a **relative** `document()` when the stylesheet itself was loaded from `file:` (it resolves to a `file:` URI beside the stylesheet); stylesheets loaded from `classpath:` are unaffected, since a relative `document()` there resolves to a `classpath:` URI. Camel’s internal `classpath:`, `ref:` and `bean:` schemes are resource lookups outside the JAXP external-access model and remain available.
>
> When the document is an application resource, prefer loading it with `classpath:` instead of enabling an external protocol. To permit a specific external protocol, prefer a `transformerFactoryConfigurationStrategy` over supplying a `TransformerFactory`. Camel applies the strategy after its default security configuration, so the strategy can narrowly override `ACCESS_EXTERNAL_STYLESHEET` while retaining Camel’s other factory settings. A factory supplied through the `transformerFactory` option, or created from `transformerFactoryClass`, does not get Camel’s security configuration, so configure its security settings yourself, for example in the strategy, which runs on it as well.
>
> For example, this strategy permits `file:` resources while leaving `ACCESS_EXTERNAL_DTD` denied and all other external stylesheet protocols denied. To permit several protocols, use a comma-separated list such as `http,https`; the value `all` removes the protocol restriction:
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
>     .to("xslt:transform.xsl?transformerFactoryConfigurationStrategy=#allowFileXsltAccess");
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
>       <camel:to uri="xslt:transform.xsl?transformerFactoryConfigurationStrategy=#allowFileXsltAccess"/>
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
>             uri: "xslt:transform.xsl?transformerFactoryConfigurationStrategy=#allowFileXsltAccess"
> ```
>
> Since allowing `file:` lets the stylesheet read files accessible to the JVM, do not let an untrusted sender choose the URI through a stylesheet parameter. See the WARNING in [Getting Usable Parameters into the XSLT](#_getting_usable_parameters_into_the_xslt) and strip untrusted headers.
>
> A stylesheet’s `xsl:include` / `xsl:import` references are resolved when the stylesheet is compiled and are not affected by this runtime check.

## Between two queues

This route transforms the messages of a queue, and sends the result to another queue:

**Java**

```java
from("activemq:My.Queue")
    .to("xslt:org/apache/camel/spring/processor/example.xsl")
    .to("activemq:Another.Queue");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="xslt:org/apache/camel/spring/processor/example.xsl"/>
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
            uri: xslt:org/apache/camel/spring/processor/example.xsl
        - to:
            uri: activemq:Another.Queue
```

## Using xsl:include

Camel provides its own implementation of `URIResolver`. This allows Camel to load included files from the classpath.

The included file is located relative to the stylesheet that has the `xsl:include`. For the stylesheet of the endpoint, this is relative to the endpoint. An included stylesheet can include another one next to it, and `xsl:import` is resolved the same way. For example, the included file in the following code is located next to the stylesheet of the endpoint.

```xml
<xsl:include href="staff_template.xsl"/>
```

This means that Camel will locate the file in the **classpath** as **org/apache/camel/component/xslt/staff\_template.xsl**  

You can use `classpath:` or `file:` to instruct Camel to look either in the classpath or file system. If you omit the prefix, then Camel uses the prefix from the endpoint configuration. If no prefix is specified in the endpoint configuration, the default is `classpath:`.

You can also refer backwards in the included paths. In the following example, the XSL file will be resolved under `org/apache/camel/component`.

```xml
    <xsl:include href="../staff_other_template.xsl"/>
```

## Using `xsl:include` and default prefix

Camel will use the prefix from the endpoint configuration as the default prefix.

You can explicitly specify `file:` or `classpath:` loading. The two loading types can be mixed in an XSLT script, if necessary.

## Dynamic stylesheets

To provide a dynamic stylesheet at runtime, you can either:

-   Define a dynamic URI. See [toD](eips/toD-eip.md) EIP.
    
-   Use header with the stylesheet.
    

When using a header for dynamic stylesheet, then you can either refer to the stylesheet as a `file` or `classpath` with the header `CamelXsltResourceUri`, such as:

**Java**

```java
from("direct:transform")
    .setHeader("CamelXsltResourceUri", simple("file:styles/${header.region}.xsl"))
    .to("xslt:template.xsl?allowTemplateFromHeader=true");
```

**XML**

```xml
<route>
  <from uri="direct:transform"/>
  <setHeader name="CamelXsltResourceUri">
    <simple>file:styles/${header.region}.xsl</simple>
  </setHeader>
  <to uri="xslt:template.xsl?allowTemplateFromHeader=true"/>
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
            uri: xslt:template.xsl
            parameters:
              allowTemplateFromHeader: true
```

Here we set the `CamelXsltResourceUri` header to refer to a stylesheet to be loaded from the file system, with a dynamic name that is computed from another header (`region`).

Notice how the `allowTemplateFromHeader` must be set to `true` on the XSLT endpoint to support dynamic templates.

You can also use the header `CamelXsltStylesheet` which instead should contain the content of the stylesheet to use, instead of referring to a file as the example from above.

> **Tip**
> You can set `contentCache=false` and refer to a non-existing template, such as `"xslt:dummy.xsl?contentCache=false&allowTemplateFromHeader=true"` as this will tell Camel to not load `dummy.xsl` on startup but to load the stylesheet on demand. And because you provide the stylesheet via headers, then it is fully dynamic.

## Live reload in dev mode

When routes-reload is enabled (`camel.main.routesReloadEnabled=true`, automatically set by `camel run --dev`), Camel disables `contentCache` on the XSLT component so that edits to the stylesheet file are picked up on the next message without having to restart the route. User properties (e.g. `camel.component.xslt.contentCache=true`) and explicit endpoint/URI settings are always respected: set `contentCache=true` to keep caching even in dev mode.

## Accessing warnings, errors and fatalErrors from XSLT ErrorListener

Any warning/error or fatalError is stored on the current Exchange as a property with the keys `Exchange.XSLT_ERROR`, `Exchange.XSLT_FATAL_ERROR`, or `Exchange.XSLT_WARNING` which allows end users to get hold of any errors happening during transformation.

For example, in the stylesheet below, we want to terminate if a staff has an empty dob field. And to include a custom error message using xsl:message.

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

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The XSLT endpoint is configured using URI syntax:

```
xslt:resourceUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **resourceUri** (producer) | **Required** The stylesheet to transform with. Camel’s default URI resolver loads it from the classpath when it has no scheme, and also supports file:, http:, https:, ref: (a resource in the registry) and bean: (the result of a bean method, such as bean:myBean.myMethod). The xsl:include and xsl:import references of the stylesheet are resolved relative to it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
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
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **entityResolver** (advanced) | A custom org.xml.sax.EntityResolver that resolves the external entities of the input document. It is set on the XMLReader of the input only when the input reaches the transformer as a javax.xml.transform.sax.SAXSource. It is not called for a message body that Camel parses, such as a String or InputStream, as external entities are disabled for it, but a DOCTYPE declaration in such a body is then accepted. |  | EntityResolver |
| **errorListener** (advanced) | A custom javax.xml.transform.ErrorListener for the warnings and errors of the stylesheet compilation and of the transformation. It replaces the default listener, which logs the compilation errors and, during the transformation, stores the warnings and errors on the exchange as the properties CamelXsltWarning, CamelXsltError and CamelXsltFatalError and fails the exchange on an error. |  | ErrorListener |
| **resultHandlerFactory** (advanced) | A custom org.apache.camel.component.xslt.ResultHandlerFactory that creates, for each message, the javax.xml.transform.Result the transformer writes to and sets the message body from it. Used instead of the output option. |  | ResultHandlerFactory |
| **transformerFactory** (advanced) | A custom javax.xml.transform.TransformerFactory to compile the stylesheet with. When set, transformerFactoryClass is not used. |  | TransformerFactory |
| **transformerFactoryClass** (advanced) | The fully qualified class name of the javax.xml.transform.TransformerFactory implementation to compile the stylesheet with. Not used when transformerFactory is set. The endpoint option takes precedence over the component option. |  | String |
| **transformerFactoryConfigurationStrategy** (advanced) | A strategy that configures the javax.xml.transform.TransformerFactory, for example its features or attributes, before the stylesheet is compiled with it. The endpoint option takes precedence over the component option. |  | TransformerFactoryConfigurationStrategy |
| **uriResolver** (advanced) | A custom javax.xml.transform.URIResolver to load the stylesheet (resourceUri), its xsl:include and xsl:import references, and the documents of the document() function. Camel’s default resolver loads them as Camel resources (classpath:, file:, http:, ref: or bean:), relative to the stylesheet. |  | URIResolver |
| **xpathTotalOpLimit** (advanced) | The maximum total number of XPath operators in the stylesheet, set as the jdk.xml.xpathTotalOpLimit attribute on the TransformerFactory of the endpoint; a stylesheet that exceeds it fails to compile. 0 or less (default) leaves the JDK default of jdk.xml.xpathTotalOpLimit in effect (10000 unless overridden by the -Djdk.xml.xpathTotalOpLimit system property or jaxp.properties). The endpoint option takes precedence over the component option. A TransformerFactory that does not support this attribute, such as the one of Saxon, ignores it. | 0 | int |
| **xsltMessageLogger** (advanced) | A consumer (org.apache.camel.component.xslt.XsltMessageLogger) for the text that the xsl:message instructions of the stylesheet output during the transformation. Only the xslt-saxon component passes this text to it; the xslt component does not use it. |  | XsltMessageLogger |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.xslt.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowTemplateFromHeader** (producer) | Whether a message can replace the stylesheet of the endpoint with the CamelXsltResourceUri header (the URI of another stylesheet) or the CamelXsltStylesheet header (the stylesheet itself, compiled for each message). Enable it only when these headers are set by the route, not taken from incoming messages. | false | boolean |
| **contentCache** (producer) | Whether the endpoints load and compile their stylesheet once, at startup, and reuse it for every message. When false, the stylesheet is loaded and compiled again for each message, which picks up changes during development. A cached stylesheet can be reloaded at runtime with the JMX operation clearCachedStylesheet. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **transformerFactoryClass** (advanced) | The fully qualified class name of the javax.xml.transform.TransformerFactory implementation to compile the stylesheets with, for the endpoints that do not set their own. |  | String |
| **transformerFactoryConfigurationStrategy** (advanced) | A strategy that configures the javax.xml.transform.TransformerFactory, for example its features or attributes, before the stylesheet is compiled with it. Used by the endpoints that do not set their own. |  | TransformerFactoryConfigurationStrategy |
| **uriResolver** (advanced) | A custom javax.xml.transform.URIResolver for the endpoints of this component that do not set their own: it loads the stylesheet, its xsl:include and xsl:import references, and the documents of the document() function. When set, uriResolverFactory is not used. |  | URIResolver |
| **uriResolverFactory** (advanced) | A custom factory (org.apache.camel.component.xslt.XsltUriResolverFactory) that creates the javax.xml.transform.URIResolver of each endpoint from the resource URI of the endpoint, for example to resolve references relative to the stylesheet. Not used when uriResolver is set. |  | XsltUriResolverFactory |
| **xpathTotalOpLimit** (advanced) | The maximum total number of XPath operators in a stylesheet, set as the jdk.xml.xpathTotalOpLimit attribute on the TransformerFactory of each endpoint that does not set its own; a stylesheet that exceeds it fails to compile. 0 or less (default) leaves the JDK default of jdk.xml.xpathTotalOpLimit in effect (10000 unless overridden by the -Djdk.xml.xpathTotalOpLimit system property or jaxp.properties). A TransformerFactory that does not support this attribute, such as the one of Saxon, ignores it. | 0 | int |

## Message Headers

The XSLT component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelXsltResourceUri** (producer) Constant: [`XSLT_RESOURCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-xslt/latest/org/apache/camel/component/xslt/XsltConstants.html#XSLT_RESOURCE_URI) | The URI of a stylesheet to use for this message instead of the one of the endpoint, in the same format as the resourceUri option. Used only when allowTemplateFromHeader is enabled. It is removed from the message. When the CamelXsltStylesheet header is set as well, that header wins. |  | String |
| **CamelXsltStylesheet** (producer) Constant: [`XSLT_STYLESHEET`](https://javadoc.io/doc/org.apache.camel/camel-xslt/latest/org/apache/camel/component/xslt/XsltConstants.html#XSLT_STYLESHEET) | The stylesheet (the XSLT text) to use for this message instead of the one of the endpoint. It is compiled for each message. Used only when allowTemplateFromHeader is enabled. It wins over the CamelXsltResourceUri header. |  | String |
| **CamelXsltFileName** (producer) Constant: [`XSLT_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-xslt/latest/org/apache/camel/component/xslt/XsltConstants.html#XSLT_FILE_NAME) | The name of the file to write the result to when the output option is file. It is also the file that the deleteOutputFile option deletes. |  | String |

## Message Body

The message body at each side of the XSLT component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | The XML to transform: text, bytes, a stream, a file, a DOM or another javax.xml.transform.Source. A Map, a List or no body fails.
-   With `failOnNullBody=false`: `null`, `text`, `bytes`, `stream`, `file` or `pojo`
    

Not known when `source` is set.

 |
| **Producer output** | `text` (`java.lang.String`) | The result of the transformation.

-   With `output=bytes`: `bytes` (`byte[]`)
    
-   With `output=DOM`: `pojo` (`org.w3c.dom.Document`)
    
-   With `output=file`: `file` (`java.io.File`)
    

Not known when `resultHandlerFactory` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).