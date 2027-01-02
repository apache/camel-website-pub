# AI Prompt

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Give the users of an AI application ready questions for your system. In many applications, they show up in a menu. The user fills in the gaps, your route makes the text, and the model answers it. Clients find them through the [MCP Server](others/mcp-server.md).

-   **Category**: AI
-   **Use it as**: Consumer only (`from`)
-   **Status**: Preview, since Camel 4.24
-   **Runtimes**: Camel Main, [Quarkus](../../camel-quarkus/next/reference/extensions/ai-prompt.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ai-prompt</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ai-prompt</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ai-prompt` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (7) | [Message Body](#_generated_body)

## Example

**Java**

```java
from("ai-prompt:complaint?tags=shop&title=Answer a complaint"
    + "&description=Writes a letter to a customer who complains"
    + "&argument.orderId.description=The number of the order"
    + "&argument.orderId.required=true")
    .setBody(simple("Look up order ${header.orderId}, and write a friendly letter to the customer. Offer a new delivery."));
```

**XML**

```xml
<route>
  <from uri="ai-prompt:complaint?tags=shop&amp;title=Answer a complaint&amp;
             description=Writes a letter to a customer who complains&amp;
             argument.orderId.description=The number of the order&amp;
             argument.orderId.required=true"/>
  <setBody>
    <simple>Look up order ${header.orderId}, and write a friendly letter to the customer. Offer a new delivery.</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-prompt:complaint
      parameters:
        tags: shop
        title: Answer a complaint
        description: Writes a letter to a customer who complains
        argument.orderId.description: The number of the order
        argument.orderId.required: true
      steps:
        - setBody:
            expression:
              simple:
                expression: "Look up order ${header.orderId}, and write a friendly letter to the customer. Offer a new delivery."
```

```properties
camel.server.mcp-enabled = true
camel.server.mcp-tags = shop
```

In Claude Code, for example, the user types `/mcp_shop_complaint 42`. The model gets the text of the route. It can then call your [tools](ai-tool-component.md) to look up the order.

-   Each argument is a header with a text. When one that is `required` is missing, the route does not start
    
-   The route can do more, such as read the order from the database, and put it into the text
    
-   A prompt without `tags` is never shown to clients
    
-   Arguments for all prompts can be set on the component
    

## More than One Message

The body can also be a `List`. A text is a message of the user, and a `Map` can also be one of the `assistant`. So you can show the model how to answer:

**Java**

```java
from("ai-prompt:review?tags=shop&description=Checks a product text"
    + "&argument.text.required=true")
    .setBody().groovy("[\n  'Check this text: The lamp is good.',\n  [role: 'assistant', content: 'Too short. Tell what makes it good.'],\n  [role: 'user', content: 'Check this text: ' + headers.text]\n]");
```

**XML**

```xml
<route>
  <from uri="ai-prompt:review?tags=shop&amp;
             description=Checks a product text&amp;
             argument.text.required=true"/>
  <setBody>
    <groovy>[
  'Check this text: The lamp is good.',
  [role: 'assistant', content: 'Too short. Tell what makes it good.'],
  [role: 'user', content: 'Check this text: ' + headers.text]
]</groovy>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-prompt:review
      parameters:
        tags: shop
        description: Checks a product text
        argument.text.required: true
      steps:
        - setBody:
            expression:
              groovy:
                expression: "[\n  'Check this text: The lamp is good.',\n  [role: 'assistant', content: 'Too short. Tell what makes it good.'],\n  [role: 'user', content: 'Check this text: ' + headers.text]\n]"
```

## Good to Know

-   When the client has logged in, the exchange properties `CamelAiToolSecurityPrincipalName` and `CamelAiToolSecurityPrincipalRoles` tell who it is. Look only there, and never at a value of the client. To refuse, throw an exception. See [Who Is the Caller](others/mcp-server-security.md#_who_is_the_caller)
    
-   When the route fails, the client gets a general error. The reason is in your log
    
-   After 20 seconds, the client gets an error. Change it with `camel.server.mcp-prompt-timeout`
    
-   When the route starts or stops, connected clients are told that the list has changed
    
-   Text from outside, such as a mail, can try to give the model orders. Put it between clear marks, and tell the model that it is only data
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AI Prompt endpoint is configured using URI syntax:

```
ai-prompt:promptName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **promptName** (consumer) | **Required** The name of the prompt, which MCP clients see in prompts/list and pass to prompts/get. It must not contain a slash. A route whose prompt name is already registered under one of its tags, or in the pool of prompts without tags, fails to start. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **arguments** (consumer) | The arguments of the prompt, set as argument.NAME.description=TEXT and argument.NAME.required=true or false, where either option declares the argument NAME and an argument is optional by default. The route receives each argument as a String header named NAME; undeclared arguments of a request are ignored, and a request without a required argument is rejected before the route runs. A NAME that starts with camel or org.apache.camel. in any case is not allowed. This is a multi-value option with prefix: argument. |  | Map |
| **description** (consumer) | The description of what the prompt provides, which MCP clients see in prompts/list and receive in the prompts/get result. If not set or blank, the prompt name is used. |  | String |
| **tags** (consumer) | A comma-separated list of tags to register the prompt under. The MCP server exposes the prompts whose tags match its tag patterns. Without tags, the prompt goes into a default pool that the MCP server never exposes. |  | String |
| **title** (consumer) | The human-readable title of the prompt, which MCP clients can show in prompts/list instead of the name. If not set, the prompt has no title. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ai-prompt.`

All 7 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **arguments** (consumer) | The arguments of the prompt, set as argument.NAME.description=TEXT and argument.NAME.required=true or false, where either option declares the argument NAME and an argument is optional by default. The route receives each argument as a String header named NAME; undeclared arguments of a request are ignored, and a request without a required argument is rejected before the route runs. A NAME that starts with camel or org.apache.camel. in any case is not allowed. This is a multi-value option with prefix: argument. |  | Map |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configuration** (consumer) | The configuration that every endpoint starts from. The endpoint copies it, and the options of the endpoint URI replace its values. |  | AiPromptConfiguration |
| **description** (consumer) | The description of what the prompt provides, which MCP clients see in prompts/list and receive in the prompts/get result. If not set or blank, the prompt name is used. |  | String |
| **tags** (consumer) | A comma-separated list of tags to register the prompt under. The MCP server exposes the prompts whose tags match its tag patterns. Without tags, the prompt goes into a default pool that the MCP server never exposes. |  | String |
| **title** (consumer) | The human-readable title of the prompt, which MCP clients can show in prompts/list instead of the name. If not set, the prompt has no title. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the AI Prompt component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | No body is sent to the route. Each prompt argument is available as a message header with its configured argument name; values are strings. |
| **Consumer reply** | `text`, `list`, `bytes`, `stream` or `file` | A String, byte array, stream or file is converted to one user message. A List may contain Strings or Maps with role (user or assistant) and content. Content may be a String or an MCP content block. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).