# Property placeholders

Camel has extensive support for property placeholders, which can be used _almost anywhere_ in your Camel [routes](routes.md), [endpoints](endpoint.md), [DSL](dsl.md), and [route configuration](route-configuration.md), [bean integration](bean-integration.md) and elsewhere.

Property placeholders are used to define a _placeholder_ instead of the actual value. This is important as you would want to be able to make your applications external configurable, such as values for network addresses, port numbers, authentication credentials, login tokens, and configuration in general.

## Properties component

Camel provides the [Properties](../components/4.22.x/properties-component.md) out of the box from the core, which is responsible for handling and resolving the property placeholders.

See the [Properties](../components/4.22.x/properties-component.md) documentation for how to configure Camel to known from which location(a) to load properties.

## Property placeholder syntax

The value of a Camel property can be obtained by specifying its key name within a property placeholder, using the following syntax: `{{key}}`

For example:

```text
{{file.uri}}
```

where `file.uri` is the property key.

Property placeholders can for example be used to specify parts, or all, of an [endpoint uri](uris.md) by embedding one or more placeholders in the URI’s string definition.

For example as shown in the route below:

-   Java
    
-   XML
    
-   YAML
    

```java
from("{{file.uri}}")
  .to("kafka:{{orderTopic}}");
```

```xml
    <route>
        <from uri="{{file.uri}}"/>
        <to uri="kafka:{{orderTopic}}"/>
    </route>
```

```yaml
- route:
    from:
      uri: "{{file.uri}}"
      steps:
        - to:
            uri: "kafka:{{orderTopic}}"
```

Then the placeholder can be declared in `application.properties`:

```properties
file.uri = file:/var/orders/inbox?recursive=true
```

### Using property placeholder with default value

You can specify a default value to use if a property with the key does not exist, where the default value is the text after the colon:

```text
{{file.url:/some/path}}
```

In this case the default value is `/some/path`.

### Using optional property placeholders

Camel’s elaborate property placeholder feature supports optional placeholders, which is declared with the `?` (question mark) as prefix in the key name, as shown:

```text
{{?myBufferSize}}
```

If a value for the key exists then the value is used, however if the key does not exist, then Camel understands how to handle this. For example when used in [Endpoints](endpoint.md):

```text
file:foo?bufferSize={{?myBufferSize}}
```

Then the `bufferSize` option will only be configured in the endpoint, if a placeholder exists. Otherwise, the option will not be set on the endpoint, meaning the endpoint would be _restructured_ as:

```text
file:foo
```

Then the option `bufferSize` is not declared, and this would allow Camel to use the standard default value for `bufferSize` (if any exists).

### Reverse a boolean value

If a property placeholder is a boolean value, then it is possible to negate (reverse) the value by using `!` as prefix in the key.

For example given we have this property:

```properties
integration.ftpEnabled=true
```

Then this can be used to control which routes should be auto started.

-   Java
    
-   XML
    
-   YAML
    

```java
from("ftp:....").autoStartup("{{integration.ftpEnabled}}")
    .to("kafka:cheese");

from("jms:....").autoStartup("{{!integration.ftpEnabled}}")
    .to("kafka:cheese");
```

```xml
<route autoStartup="{{integration.ftpEnabled}}">
    <from uri="ftp:...."/>
    <to uri="kafka:cheese"/>
</route>

<route autoStartup="{{!integration.ftpEnabled}}">
    <from uri="jms:...."/>
    <to uri="kafka:cheese"/>
</route>
```

```yaml
- route:
    autoStartup: "{{integration.ftpEnabled}}"
    from:
      uri: ftp:....
      steps:
        - to:
            uri: kafka:cheese
- route:
    autoStartup: "{{!integration.ftpEnabled}}"
    from:
      uri: jms:....
      steps:
        - to:
            uri: kafka:cheese
```

In the example above then the FTP route or the JMS route should only be started. So if the FTP is enabled then JMS should be disabled, and vice versa. We can do this be negating the `autoStartup` in the JMS route, by using `!integration.ftpEnabled` as the key.

### When a placeholder is resolved

A `{{key}}` placeholder is resolved once, when Camel creates the route, bean or component that uses it. The value comes from the configured property sources, such as `application.properties`.

A placeholder is not an exchange property, a header or the message body. So `exchange.getProperty("key")` does not return its value.

To look up a property for each message, use `${properties:key}` in the [Simple](../components/4.22.x/languages/simple-language.md) language. The key can be computed from the message, such as `${properties:greet.${header.lang}}`. This also works in the URI of [toD](../components/4.22.x/eips/toD-eip.md):

```properties
greet.en = Hello
greet.da = Hej
topic.eu = orders-eu
```

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:greet")
    .setBody(simple("${properties:greet.${header.lang}}"))
    .toD("kafka:${properties:topic.${header.region}}");
```

```xml
<route>
    <from uri="direct:greet"/>
    <setBody>
        <simple>${properties:greet.${header.lang}}</simple>
    </setBody>
    <toD uri="kafka:${properties:topic.${header.region}}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:greet
      steps:
        - setBody:
            expression:
              simple:
                expression: "${properties:greet.${header.lang}}"
        - toD:
            uri: "kafka:${properties:topic.${header.region}}"
```

`PropertiesComponent.addOverrideProperty` changes the value that later `${properties:key}` lookups return. A `{{key}}` placeholder that a route already resolved keeps its old value. The route must be created again to use the new value, for example by a [context reload](context-reload.md).

To list the properties and their values, call `loadProperties()` on the `PropertiesComponent`:

```java
Properties props = camelContext.getPropertiesComponent().loadProperties();
```

## Using property placeholders

When using property placeholders in the endpoint [URIs](uris.md) you should use this with the syntax `{{key}}` as shown in this example:

```properties
cool.end = mock:result
where = cheese
```

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("{{cool.end}}");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="{{cool.end}}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{cool.end}}"
```

A property placeholder may also just be a one part in the endpoint URI.

A common use-case is to use a placeholder for an endpoint option such as the size of the write buffer in the file endpoint:

```properties
buf = 8192
```

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("file:outbox?bufferSize={{buf}}");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="file:outbox?bufferSize={{buf}}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: file:outbox
            parameters:
              bufferSize: "{{buf}}"
```

However, the placeholder can be anywhere, so it could also be the name of a mock endpoint

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("mock:{{where}}");
```

```xml
<route>
    <from uri="direct:start"/>
    <to uri="mock:{{where}}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "mock:{{where}}"
```

In the example above the mock endpoint, is already hardcoded to start with `mock:`, and the `where` placeholder has the value `cheese` so the resolved uri becomes `mock:cheese`.

### Property placeholders referring to other properties (nested placeholders)

You can also have properties with refer to each other such as:

```properties
cool.foo=result
cool.concat=mock:{{cool.foo}}
```

Notice how `cool.concat` refer to another property (above).

You can then use the `cool.concat` placeholder in the Camel routes:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("{{cool.concat}}");
```

```xml
<route>
    <from uri="direct:start"/>
    <to uri="{{cool.concat}}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{cool.concat}}"
```

#### Turning off nested placeholders (advanced)

The value of a placeholder is parsed for nested placeholders only when it contains `{{`. A value without `{{` is used as it is, even when it contains `}}`, such as JSON that ends with a nested object (`{"query":{"match_all":{}}}`).

If the placeholder value contains `{{` that is not a Camel placeholder (such as JSON with a Mustache template), you can be then explicit turn off nested placeholder by `?nested=false` in the key name, such as shown:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .setBody(constant("{{myQuery?nested=false}}"))
    .to("elasticsearch:foo?operation=Search");
```

```xml
<route>
    <from uri="direct:start"/>
    <setBody>
        <constant>{{myQuery?nested=false}}</constant>
    </setBody>
    <to uri="elasticsearch:foo?operation=Search"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            constant: "{{myQuery?nested=false}}"
        - to:
            uri: elasticsearch:foo
            parameters:
              operation: Search
```

In the example above the query of the search is the body, and the _myQuery_ placeholder value is as follows

```properties
myQuery = {"query":{"match":{"body":"Hello {{name}}"}}}
```

Notice how the JSON query searches for the text `{{name}}`, which interferes with the Camel property placeholder syntax.

Nested placeholders can also be turned off globally on the [Properties](../components/4.22.x/properties-component.md) component, such as:

```java
CamelContext context = ...
context.getPropertiesComponent().setNestedPlaceholder(false);
```

In the situation with the JSON query with `{{` which clashes with Camel’s property placeholder syntax, then it’s also possible to use escaping as explained in the following section.

#### Escaping a property placeholder

The property placeholder can be problematic if the double curly brackets are used by a third party library like for example a Mustache template, such as `Hello {{name}}`.

To work around that it is possible to escape the double curly brackets with a backslash character like for example `\{{ property-name \}}`. This way, it won’t be interpreted as a property placeholder to resolve and will be resolved as `{{ property-name }}`.

The previous example can then use escaping (see how `{{name}}` is written as `\\{{name\\}}`)

```properties
myQuery = {"query":{"match":{"body":"Hello \\{{name\\}}"}}}
```

If for some reason, the backslash character before the double curly brackets must not be interpreted as an escape character, it is possible to add another backslash in front of it to escape it, it will then be seen as a backslash.

Placeholders are resolved in all the text of a route: the endpoint URIs, the options of the EIPs, and the text of the expressions, also of `constant(…​)` and `simple(…​)`. So a text that comes from outside the application, such as a value read from a database or a file, must not become part of the route text, where a `{{` in it is taken as a placeholder. Pass it in the message body or a header instead, for example with a processor or `setHeader("query", () → sql)`, and refer to it with `${body}` or `${header.query}`. Simple uses the value of the header as it is.

### Using property placeholders multiple times

You can of course also use placeholders several times:

```properties
cool.start=direct:start
cool.showid=true
cool.result=result
```

And in this route we use `cool.start` two times:

-   Java
    
-   XML
    
-   YAML
    

```java
from("{{cool.start}}")
    .to("log:{{cool.start}}?showBodyType=false&showExchangeId={{cool.showid}}")
    .to("mock:{{cool.result}}");
```

```xml
<route>
    <from uri="{{cool.start}}"/>
    <to uri="log:{{cool.start}}?showBodyType=false&amp;showExchangeId={{cool.showid}}"/>
    <to uri="mock:{{cool.result}}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "log:{{cool.start}}"
            parameters:
              showBodyType: "false"
              showExchangeId: "{{cool.showid}}"
        - to:
            uri: "mock:{{cool.result}}"
```

### Using property placeholders with consumer and producer templates

You can also your property placeholders when using [ProducerTemplate](producertemplate.md) for example:

```java
template.sendBody("{{cool.start}}", "Hello World");
```

This can also be done when using [ConsumerTemplate](consumertemplate.md), such as:

```java
Object body = template.receiveBody("{{cool.start}}");
```

## Resolving property placeholders from Java code

If you need to resolve property placeholder(s) from some Java code, then Camel has two APIs for this:

-   You can use the method `resolveProperty` on the `PropertiesComponent` to resolve a single property from Java code.
    
-   Use the method `resolvePropertyPlaceholders` on the `CamelContext` to resolve (one or more) property placeholder(s) in a String.
    

For example to resolve a placeholder with key foo, you can do:

```java
Optional<String> prop = camelContext.getPropertiesComponent().resolveProperty("foo");
if (prop.isPresent()) {
    String value = prop.get();
    ....
}
```

This API is to lookup a single property and returns a `java.util.Optional` type.

The `CamelContext` have another API which is capable of resolving multiple placeholders, and interpolate placeholders from an input String. Let’s try with an example to explain this:

```java
String msg = camelContext.resolvePropertyPlaceholders("{{greeting}} Camel user, Camel is {{cool}} dont you think?");
```

The input string is a text statement which have two placeholders that will be resolved, for example:

```properties
greeting = Hi
cool = awesome
```

Will be resolved to:

```text
Hi Camel user, Camel is awesome dont you think?
```

## Resolving property placeholders on cloud

When you are running your Camel application on the cloud you may want to automatically scan any Configmap or Secret as it was an application properties. Given the following Secret:

```yaml
apiVersion: v1
data:
  my-property: Q2FtZWwgNC44
kind: Secret
metadata:
  name: my-secret
type: Opaque
```

You can mount it in your Pod container, for instance, under `/etc/camel/conf.d/_secrets/my-secret`. Now, just make your Camel application be aware where to scan your configuration via `camel.main.cloud-properties-location = /etc/camel/conf.d/_secrets/my-secret` application properties. It’s a comma separated value, so, you can add as many Secrets/Configmaps you need.

At runtime, you will be able to read the configuration transparently as `` `{{ my-property }}` `` as you’re doing with the rest of properties.

> **Note**
> the same configuration works with Configmap.

## Special features for legacy Spring XML files

Apache Camel started decade(s) ago when Spring Framework was heavily used with Spring XML files. This means Camel has special features that apply only to Spring XML.

### Using property placeholders for any kind of attribute in Spring XML files

Every attribute of the XML DSL is a string, so you can use a `{{key}}` placeholder in any attribute, also for an option that is a boolean or a number.

In the example below we use a placeholder for the `stopOnException` option of the [Multicast](../components/4.22.x/eips/multicast-eip.md) EIP:

```xml
<multicast stopOnException="{{stop}}">
  ...
</multicast>
```

In our properties file we have the value defined as:

```properties
stop = true
```

> **Note**
> The `prop:` placeholder namespace (`http://camel.apache.org/schema/placeholder`) was removed in Camel 3.1 (see [Property Placeholders](camel-3x-upgrade-guide-3_1.html#_property_placeholders)). An attribute such as `prop:stopOnException="stop"` fails the XML schema validation. Use `stopOnException="{{stop}}"` instead.

### Bridging Camel property placeholders with Spring XML files

> **Note**
> If you are using Spring Boot then this does not apply. This is only for legacy Camel and Spring applications which are using Spring XML files.

The Spring Framework does not allow third-party frameworks such as Apache Camel to seamless hook into the Spring property placeholder mechanism. However, you can bridge Spring and Camel by declaring a Spring bean with the type `org.apache.camel.spring.spi.BridgePropertyPlaceholderConfigurer`, which is a Spring `org.springframework.beans.factory.config.PropertyPlaceholderConfigurer` type.

To bridge Spring and Camel you must define a single bean as shown below:

Spring XML

```xml
<!-- bridge spring property placeholder with Camel -->
<!-- you must NOT use the <context:property-placeholder at the same time, only this bridge bean -->
<bean id="bridgePropertyPlaceholder" class="org.apache.camel.spring.spi.BridgePropertyPlaceholderConfigurer">
  <property name="location" value="classpath:org/apache/camel/component/properties/cheese.properties"/>
</bean>
```

You **must not** use the spring `<context:property-placeholder>` namespace at the same time; this is not possible.

After declaring this bean, you can define property placeholders using both the Spring style, and the Camel style within the `<camelContext>` tag as shown below:

Spring XML

```xml
<!-- a bean that uses Spring property placeholder -->
<!-- the ${hi} is a spring property placeholder -->
<bean id="hello" class="org.apache.camel.component.properties.HelloBean">
  <property name="greeting" value="${hi}"/>
</bean>

<camelContext xmlns="http://camel.apache.org/schema/spring">
  <!-- in this route we use Camels property placeholder {{ }} style -->
  <route>
    <from uri="direct:{{cool.bar}}"/>
    <bean ref="hello"/>
    <to uri="{{cool.end}}"/>
  </route>
</camelContext>
```

Notice how the hello bean is using pure Spring property placeholders using the `${}` notation. And in the Camel routes we use the Camel placeholder notation with `{{key}}`.

Spring resolves `${key}` placeholders only in the Spring beans. Camel reads the routes of `<camelContext>`, so a `${key}` in a route, such as in the `uri` of `<from>`, is not resolved: it stays as it is, and the endpoint gets the text `${key}`. Use `{{key}}` in the routes. With the bridge bean, Camel resolves it from the Spring properties.

## Property Placeholder Functions

Camel supports built-in functions for looking up properties from environment variables, system properties, Kubernetes, and custom sources.

See [Property Placeholder Functions](property-placeholder-functions.md) for details.

## Using third party property sources

The properties component allows to plugin 3rd party sources to load and lookup properties via the `PropertySource` API from camel-api.

The regular `PropertySource` will lookup the property on-demand, for example to lookup values from a backend source such as a database or HashiCorp Vault etc.

A `PropertySource` can define that it supports loading all its properties (by implementing `LoadablePropertiesSource`) from the source at once, for example from file system. This allows Camel properties component to load these properties at once during startup.

For example the `camel-microprofile-config` component is implemented using this. The 3rd-party `PropertySource` can automatically be discovered from classpath when Camel is starting up. This is done by including the file `META-INF/services/org/apache/camel/property-source-factory` which refers to the fully qualified class name of the `PropertySource` implementation.

See [MicroProfile Config](../components/4.22.x/others/microprofile-config.md) component as an example.

You can also register 3rd-party property sources via Java API on the `PropertiesComponent` as shown:

```java
PropertiesComponent pc = context.getPropertiesComponent();
pc.addPropertiesSource(myPropertySource);
```