# Once

**Since Camel 4.17**

**Only consumer is supported**

The Once component is used to generate a message only once. For example to trigger a message after Camel has been started, or for development and testing purposes.

This component is designed to be very basic and only a few options.

You can find more features when using the [Timer](timer-component.md) component, which also can be configured to only trigger once with `repeatCount=1`.

## URI format

once:name\[?options\]

Where `name` is a logical name.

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

The Once component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **delay** (advanced) | The default number of milliseconds that an endpoint of this component waits, after its route has started, before the consumer sends the message. The delay option of the endpoint replaces it. Use 0 or a negative value to send the message at once. | 1000 | long |
| **languages** (advanced) | Whether a value of the body, headers, variables or exchangeProperties option that starts with language:NAME: is evaluated as an expression of the Camel language NAME, for example language:simple:${camelId}. If false, or if NAME is not a known language, the consumer uses the value as plain text, including the language:NAME: prefix. | true | boolean |

## Endpoint Options

The Once endpoint is configured using URI syntax:

once:name

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (consumer) | **Required** A name of your choice for the endpoint. The consumer also uses it in the name of the thread that sends the message. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **body** (consumer) | The body of the message. The text true or false (in any case) becomes a Boolean, and a whole number becomes an Integer, or a Long if it is too large for an Integer. A value with a resource prefix such as file:, classpath: or http: is replaced by the text of that resource, and a value that starts with language:NAME: is evaluated as an expression, as described for the languages option of the component. The consumer sets the body last, so an expression can use the headers, exchange properties and variables. If not set, the body is null. |  | String |
| **headers** (consumer) | The headers of the message, as key=value pairs, for example header.foo=abc. Each value is converted, loaded from a resource or evaluated as an expression in the same way as the body option. A value that results in null sets no header. This is a multi-value option with prefix: header. |  | Map |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **delay** (advanced) | The number of milliseconds that the consumer waits, after the route has started, before it sends the message. Use 0 or a negative value to send the message at once. If not set, the delay option of the component applies. | 1000 | long |
| **exchangeProperties** (advanced) | The exchange properties, as key=value pairs, for example exchangeProperty.foo=abc. Each value is converted, loaded from a resource or evaluated as an expression in the same way as the body option. The consumer sets them after the variables and before the headers and the body. This is a multi-value option with prefix: exchangeProperty. |  | Map |
| **variables** (advanced) | The exchange variables, as key=value pairs, for example variable.foo=abc. Each value is converted, loaded from a resource or evaluated as an expression in the same way as the body option. The consumer sets the variables first, so an expression in the other options can use them. This is a multi-value option with prefix: variable. |  | Map |

## Message Body

The message body at each side of the Once component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | No body without the body option. The body option gives its text, the text of a file:, classpath: or http: resource, a Boolean for true or false, a number for a whole number, or with language:NAME: the result of the expression.
Not known when `body` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

## Example

To set up a route that generates a single event once when Camel starts:

-   Java
    
-   XML
    
-   YAML
    

```java
from("once:foo?body=file:data.json").to("bean:myBean?method=someMethodName");
```

```xml
<route>
  <from uri="once:foo?body=file:data.json"/>
  <to uri="bean:myBean?method=someMethodName"/>
</route>
```

```yaml
- route:
    from:
      uri: once:foo
      parameters:
        body: "file:data.json"
      steps:
        - to:
            uri: bean:myBean
            parameters:
              method: someMethodName
```

The above route will trigger once and load the `data.json` from file system and use as message body. And then route to call the bean.

### Using headers and variables

You can also specify headers and variables using _multivalue_, where each header is prefixed with `header.<key>`. In the sample below we set 2 headers as follows: `foo=abc` and `bar=123`.

-   Java
    
-   XML
    
-   YAML
    

```java
from("once:tick?body=world&header.foo=abc&header.bar=123")
    .to("bean:myBean");
```

```xml
<route>
  <from uri="once:tick?body=world&amp;header.foo=abc&amp;header.bar=123"/>
  <to uri="bean:myBean"/>
</route>
```

```yaml
- route:
    from:
      uri: once:tick
      parameters:
        body: world
        header.foo: abc
        header.bar: "123"
      steps:
        - to:
            uri: bean:myBean
```

You can do the same for variables with `variable.<key>`.

And in YAML DSL you can use YAML map’s directly as shown below:

```yaml
- route:
    from:
      uri: once
      parameters:
        name: hello
        body: Hello World
        headers:
          foo: foolish
          bar: 456
      steps:
        - to: mock:result
```

> **Important**
> This requires that the `uri` does not have any configuration so it must be `uri: once` and not `uri: once:hello`.

### Using custom languages

You can use the Camel languages such as simple, or groovy when specifying body, headers, exchange properties, and variables.

The once component will set the data in the following order:

-   variables
    
-   exchangeProperties
    
-   headers
    
-   body
    

This makes it possible to use groovy or simple language for setting the message body, based on data from the variables and headers.

For example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("once:tick?body=language:groovy:file:src/test/resources/calc.groovy&variable.amount=123")
        .to("mock:result");
```

```xml
<route>
  <from uri="once:tick?body=language:groovy:file:src/test/resources/calc.groovy&amp;variable.amount=123"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: once:tick
      parameters:
        body: "language:groovy:file:src/test/resources/calc.groovy"
        variable.amount: "123"
      steps:
        - to:
            uri: mock:result
```

You must use `language:groovy:` as prefix when using languages. And you can combine this with loading from file. The `calc.groovy` file is as follows:

```groovy
variable.amount * 3
```

As you can see this just tells groovy to multiply the amount variable with 3.

### Automatic type conversion

The body, headers, variables and exchange properties will automatically be converted to the best suitable type for boolean and integers:

-   boolean
    
-   int
    
-   long
    

This also applies to a value that is loaded from a resource (such as `file:` or `classpath:`). Spaces and line breaks around a boolean or a number in the resource do not matter (`123` followed by a line break becomes the `Integer` 123). Any other text from a resource is kept as is, line breaks included.

And for any other its `String` or the output from executing a language.

### Firing as soon as possible

By default, the component is fired after 1 seconds when Camel has been fully started. If you want to fire messages in a Camel route as soon as possible, you can use a negative delay:

-   Java
    
-   XML
    
-   YAML
    

```java
from("once:foo?body=file:data.json&delay=-1").to("bean:myBean?method=someMethodName");
```

```xml
<route>
  <from uri="once:foo?body=file:data.json&amp;delay=-1"/>
  <to uri="bean:myBean?method=someMethodName"/>
</route>
```

```yaml
- route:
    from:
      uri: once:foo
      parameters:
        body: file:data.json
        delay: -1
      steps:
        - to:
            uri: bean:myBean
            parameters:
              method: someMethodName
```

In this way, the timer will fire messages immediately.