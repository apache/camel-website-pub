# XQuery

**Since Camel 1.0**

**Only producer is supported**

Camel supports [XQuery](http://www.w3.org/TR/xquery/) component for message transformation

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

The XQuery component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | A custom Saxon Configuration that the endpoints compile and run their queries with. Without it, each endpoint creates a Configuration whose ParseOptions apply the stripsAllWhiteSpace option, disallow DOCTYPE declarations and do not load external entities or DTDs. A Configuration set here is used as it is, without these ParseOptions. |  | Configuration |
| **configurationProperties** (advanced) | Saxon configuration properties that the endpoints set on their Configuration with setConfigurationProperty, as a map of feature name to value, such as [http://saxon.sf.net/feature/allow-external-functions](http://saxon.sf.net/feature/allow-external-functions). They are also set on a custom configuration. An endpoint that sets its own configurationProperties uses those instead. |  | Map |
| **moduleURIResolver** (advanced) | The Saxon ModuleURIResolver that the StaticQueryContext uses to load the library modules of the import module declarations of the queries. The default resolver loads each location of the at clause as a Camel resource, not relative to the query: from the classpath, or with a prefix such as file: or http:. |  | ModuleURIResolver |

## Endpoint Options

The XQuery endpoint is configured using URI syntax:

xquery:resourceUri

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **resourceUri** (producer) | **Required** The XQuery query to run: a resource on the classpath (the default), or with a prefix such as classpath:, file:, http:, ref: or bean:. The producer loads and compiles it once, when the endpoint starts, and reads it with the default charset of the JVM. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowStAX** (producer) | Whether the producer first tries to convert the message body to a javax.xml.transform.stax.StAXSource for Saxon to read, before SAXSource, StreamSource and DOMSource. It is not used when the body is already a javax.xml.transform.Source or converts to a Saxon Item. | false | boolean |
| **namespacePrefixes** (producer) | The namespaces to declare in the StaticQueryContext of the query, as a map of prefix to namespace URI, so the query can use these prefixes without declaring them in its prolog. The prefixes xml and xmlns are skipped. |  | Map |
| **resultsFormat** (producer) | 
The type of the result that the producer sets as the message body. DOM: an org.w3c.dom.Document, which fails when the result is text, a number or more than one element. Bytes: the result serialized by Saxon to a byte\[\], with the serialization parameters of the properties option; BytesSource: the same as a BytesSource. String: the string values of the result items concatenated, which is the text without the XML markup; StringSource: the same as a StringSource. List: a java.util.List of the result items, with a Saxon NodeInfo for each node and a Java object for each atomic value. DOMSource gives the same as String. The resultType option takes precedence over this option.

Enum values:

-   Bytes
    
-   BytesSource
    
-   DOM
    
-   DOMSource
    
-   List
    
-   String
    
-   StringSource
    





 | DOM | ResultFormat |
| **resultType** (producer) | The Java type of the result, which takes precedence over the resultsFormat option: java.lang.String gives the String format, java.util.Collection (or java.lang.Object) the List format and org.w3c.dom.Node the DOM format. Any other type, such as java.util.List or org.w3c.dom.Document, fails with an IllegalArgumentException. |  | Class |
| **source** (producer) | Source to use, instead of message body. You can prefix with variable:, header:, or property: to specify kind of source. Otherwise, the source is assumed to be a variable. Use empty or null to use default source, which is the message body. |  | String |
| **stripsAllWhiteSpace** (producer) | Whether Saxon removes all the whitespace-only text nodes of the input document (AllElementsSpaceStrippingRule). If false, it removes only the ignorable whitespace, which is the whitespace in element-only content that a DTD or schema declares (IgnorableSpaceStrippingRule). It applies when the producer builds the Saxon tree of the input, and not when the configuration option is set. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **configuration** (advanced) | A custom Saxon Configuration to compile and run the query with. Without it, the producer creates a Configuration whose ParseOptions apply the stripsAllWhiteSpace option, disallow DOCTYPE declarations and do not load external entities or DTDs. A Configuration set here is used as it is, without these ParseOptions. |  | Configuration |
| **configurationProperties** (advanced) | Saxon configuration properties that the producer sets on the Configuration with setConfigurationProperty, as a map of feature name to value, such as [http://saxon.sf.net/feature/allow-external-functions](http://saxon.sf.net/feature/allow-external-functions). They are also set on a custom configuration. When set on the endpoint, they replace the configurationProperties of the component. |  | Map |
| **moduleURIResolver** (advanced) | Not used: the endpoint always uses the moduleURIResolver of the component, which replaces a resolver set on the endpoint. The Saxon ModuleURIResolver loads the library modules of the import module declarations of the query. |  | ModuleURIResolver |
| **parameters** (advanced) | Additional external variables of the query, as a map of variable name to value, for the variables that the query declares with declare variable $name external. Besides these, the query gets each exchange property by its name, each header as in.headers.name, the body as in.body and the Exchange as exchange. The producer sets these parameters on the DynamicQueryContext after the exchange properties, so they replace an exchange property of the same name. A String, Boolean, Long, BigInteger, Double or Float value becomes the matching XML Schema atomic value; any other value, such as an Integer, is passed as an external Java object (ObjectValue). |  | Map |
| **properties** (advanced) | The serialization parameters (output properties) of the result, such as method, indent or omit-xml-declaration (the names of javax.xml.transform.OutputKeys). They replace the output declarations of the query, and Saxon drops an invalid one with a warning. Saxon uses them when it writes the result, with the resultsFormat Bytes, BytesSource and DOM, and not with String, StringSource and List. |  | Properties |
| **staticQueryContext** (advanced) | Not used: the producer always creates the Saxon StaticQueryContext from the Configuration (Configuration.newStaticQueryContext), so a StaticQueryContext set here is ignored. Use the namespacePrefixes and moduleURIResolver options instead. |  | StaticQueryContext |

## Message Body

The message body at each side of the XQuery component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | The XML to query: text, bytes, a stream, a file, a DOM or another javax.xml.transform.Source. A Map or no body fails.
Not known when `source` is set.

 |
| **Producer output** | `pojo` (`org.w3c.dom.Document`) | The result of the query as a DOM Document. A query that gives text, a number or more than one element fails with the default DOM: set resultsFormat to String or List.

-   With `resultsFormat=Bytes`: `bytes` (`byte[]`)
    
-   With `resultsFormat=BytesSource`: `pojo` (`org.apache.camel.util.xml.BytesSource`)
    
-   With `resultsFormat=DOMSource`: `text` (`java.lang.String`)
    
-   With `resultsFormat=List`: `list`
    
-   With `resultsFormat=String`: `text` (`java.lang.String`)
    
-   With `resultsFormat=StringSource`: `pojo` (`org.apache.camel.util.xml.StringSource`)
    

Not known when `resultType` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Examples

-   Java
    
-   XML
    
-   YAML
    

```java
from("queue:foo")
  .filter().xquery("//foo")
    .to("queue:bar");
```

```xml
<route>
  <from uri="queue:foo"/>
  <filter>
    <xquery>//foo</xquery>
    <to uri="queue:bar"/>
  </filter>
</route>
```

```yaml
- route:
    from:
      uri: queue:foo
      steps:
        - filter:
            xquery:
              expression: //foo
            steps:
              - to:
                  uri: queue:bar
```

You can also use functions inside your query, in which case you need an explicit type conversion (otherwise you will get a `org.w3c.dom.DOMException: HIERARCHY_REQUEST_ERR`), by passing the Class as a second argument to the **xquery()** method.

_Java-only: xquery() with class literal parameter_

```java
from("direct:start")
  .recipientList().xquery("concat('mock:foo.', /person/@city)", String.class);
```

## Usage

### Variables

The IN message body will be set as the `contextItem`. Besides this, these Variables are also added as parameters:

  
| Variable | Type | Description |
| --- | --- | --- |
| `exchange` | Exchange | The current Exchange |
| `in.body` | Object | The In message’s body |
| `out.body` | Object | The OUT message’s body (if any) |
| `in.headers.*` | Object | You can access the value of exchange.in.headers with key **foo** by using the variable which name is in.headers.foo |
| `out.headers.*` | Object | You can access the value of exchange.out.headers with key **foo** by using the variable which name is out.headers.foo variable |
| `**key name**` | Object | Any exchange.properties and any additional parameters set using the `parameters` option. These parameters are added with their own key name, for instance, if there is an exchange property with the key name **foo** then it is added as **foo**. |

### Using XML configuration

If you prefer to configure your routes in your Spring XML file, then you can use XPath expressions as follows

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:MyQueue")
    .filter().xquery("/foo:person[@name='James']")
        .to("mqseries:SomeOtherQueue");
```

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:foo="http://example.com/person"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
       http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd">

  <camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
    <route>
      <from uri="activemq:MyQueue"/>
      <filter>
        <xquery>/foo:person[@name='James']</xquery>
        <to uri="mqseries:SomeOtherQueue"/>
      </filter>
    </route>
  </camelContext>
</beans>
```

```yaml
- route:
    from:
      uri: activemq:MyQueue
      steps:
        - filter:
            xquery:
              expression: "/foo:person[@name='James']"
            steps:
              - to:
                  uri: mqseries:SomeOtherQueue
```

Notice how we can reuse the namespace prefixes, **foo** in this case, in the XPath expression for easier namespace-based XQuery expressions!

When you use functions in your XQuery expression, you need an explicit type conversion which is done in the xml configuration via the **resultType** attribute:

```xml
<xquery resultType="java.lang.String">concat('mock:foo.', /person/@city)</xquery>
```

### Using XQuery as an endpoint

Sometimes an XQuery expression can be quite large; it can essentially be used for Templating. So you may want to use an XQuery Endpoint, so you can route using XQuery templates.

The following example shows how to take a message of an ActiveMQ queue (MyQueue) and transform it using XQuery and send it to MQSeries.

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:MyQueue")
    .to("xquery:com/acme/someTransform.xquery")
    .to("mqseries:SomeOtherQueue");
```

```xml
<camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
  <route>
    <from uri="activemq:MyQueue"/>
    <to uri="xquery:com/acme/someTransform.xquery"/>
    <to uri="mqseries:SomeOtherQueue"/>
  </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: activemq:MyQueue
      steps:
        - to:
            uri: xquery:com/acme/someTransform.xquery
        - to:
            uri: mqseries:SomeOtherQueue
```

### Loading script from external resource

You can externalize the script and have Apache Camel load it from a resource such as `"classpath:"`, `"file:"`, or `"http:"`. This is done using the following syntax: `"resource:scheme:location"`, e.g., to refer to a file on the classpath you can do:

_Java-only: setHeader with xquery() and class literal_

```java
.setHeader("myHeader").xquery("resource:classpath:myxquery.txt", String.class)
```

### Learning XQuery

XQuery is a very powerful language for querying, searching, sorting and returning XML. For help learning XQuery, try these tutorials

-   Mike Kay’s [XQuery Primer](http://www.stylusstudio.com/xquery_primer.md)
    
-   The W3Schools [XQuery Tutorial](https://www.w3schools.com/xml/xquery_intro.asp)
    

## Dependencies

To use XQuery in your Camel routes, you need to add the dependency on **camel-saxon**, which implements the XQuery language.

If you use Maven, you could add the following to your `pom.xml`, substituting the version number for the latest release.

```xml
<dependency>
  <groupId>org.apache.camel</groupId>
  <artifactId>camel-saxon</artifactId>
  <version>x.x.x</version>
</dependency>
```