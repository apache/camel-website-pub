# Shell

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Shell component provides an interactive terminal prompt using [JLine](https://github.com/jline/jline3). It allows Camel routes to read user input line-by-line (consumer) and write output back to the terminal.

Each line typed by the user becomes the body of a Camel `Exchange` that is routed normally. The response (exchange body after routing) is printed back to the terminal. Typing `exit`, sending EOF (Ctrl+D) or pressing Ctrl+C shuts down the Camel context.

-   **Category**: API
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 4.21
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/shell.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-shell</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-shell-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-shell` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```none
shell:prompt[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (4) | [Message Body](#_generated_body)

Where `prompt` is the label displayed before the `>` cursor. For example, `shell:myapp` displays \`myapp> \`.

## Usage

### Consumer

The shell consumer starts an interactive terminal session. Each line typed by the user is set as the body of a new `Exchange` and sent through the route. The route result body is then printed back to the terminal.

Errors occurring in the route are displayed in red.

## Examples

### Chat with an LLM

**Java**

```java
from("shell:myapp?color=green")
    .to("huggingface:chat?modelId=Qwen/Qwen2.5-3B-Instruct");
```

**XML**

```xml
<route>
  <from uri="shell:myapp?color=green"/>
  <to uri="huggingface:chat?modelId=Qwen/Qwen2.5-3B-Instruct"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: shell:myapp
      parameters:
        color: green
      steps:
        - to:
            uri: huggingface:chat
            parameters:
              modelId: Qwen/Qwen2.5-3B-Instruct
```

### Call a REST API

**Java**

```java
from("shell:myapp")
    .toD("http://api.example.com/chat?query=${body}");
```

**XML**

```xml
<route>
  <from uri="shell:myapp"/>
  <toD uri="http://api.example.com/chat?query=${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: shell:myapp
      steps:
        - toD:
            uri: "http://api.example.com/chat?query=${body}"
```

### Route to JMS (fire-and-forget)

_Java-only: using ExchangePattern.InOnly with shell consumer_

```java
from("shell:myapp")
    .setProperty("input", body())
    .to(ExchangePattern.InOnly, "activemq:queue:myqueue")
    .setBody(simple("Sent '${exchangeProperty.input}' to queue"));
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Shell endpoint is configured using URI syntax:

```
shell:prompt
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **prompt** (consumer) | **Required** The text of the prompt, which the terminal shows followed by '> '; for example shell:myapp shows the prompt 'myapp> '. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **color** (consumer) | The color of the prompt text, which is shown in bold: black, red, green, yellow, blue, magenta, cyan or white. The name is not case sensitive, and an unknown name falls back to cyan. | cyan | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.shell.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **bannerResource** (advanced) | The name of the classpath resource with the banner text, read as UTF-8, for example mybanner.txt. Only the classpath is searched: do not use a classpath: prefix or a leading slash. If the resource is not found, a WARN is logged and no banner is printed. | camel-shell-banner.txt | String |
| **showBanner** (advanced) | Whether to print the banner (from bannerResource, in bold yellow) to the terminal when the component starts, before the first prompt. The terminal screen is cleared at startup either way. | true | boolean |

## Message Body

The message body at each side of the Shell component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`) | The line the user typed at the prompt, as typed (an empty line too); exit or end of input stops the CamelContext. |
| **Consumer reply** | `text`, `bytes`, `stream`, `value` or `null` | The body the route ends with, converted to text and printed to the terminal; null prints nothing, and a failed exchange prints the message of its exception. A Map or a List prints as its Java toString: marshal it first. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).