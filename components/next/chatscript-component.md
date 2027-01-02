# ChatScript

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Talk to a bot on a [ChatScript](https://github.com/ChatScript/ChatScript) server. ChatScript uses rules that you write, and no language model.

-   **Category**: AI, Chat
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/chatscript.md), [Quarkus](../../camel-quarkus/next/reference/extensions/chatscript.md) (JVM only)
-   **Run it locally**: `camel infra run chat-script` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-chatscript</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-chatscript-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-chatscript</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-chatscript` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Start a server with the bot `Harry`:

```bash
camel infra run chat-script
```

Then each HTTP request is a message to it:

**Java**

```java
from("platform-http:/chat")
    .convertBodyTo(String.class)
    .setBody().groovy("""
        groovy.json.JsonOutput.toJson(
            [username: headers.user, message: body])""")
    .to("chatscript:localhost:1024/Harry")
    .setBody(simple("${body.reply}"));
```

**XML**

```xml
<route>
  <from uri="platform-http:/chat"/>
  <convertBodyTo type="String"/>
  <setBody>
    <groovy>
      groovy.json.JsonOutput.toJson(
          [username: headers.user, message: body])
    </groovy>
  </setBody>
  <to uri="chatscript:localhost:1024/Harry"/>
  <setBody>
    <simple>${body.reply}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/chat
      steps:
        - convertBodyTo:
            type: String
        - setBody:
            expression:
              groovy:
                expression: |-
                  groovy.json.JsonOutput.toJson(
                      [username: headers.user, message: body])
        - to:
            uri: chatscript:localhost:1024/Harry
        - setBody:
            expression:
              simple:
                expression: "${body.reply}"
```

```bash
curl -H 'user: anna' -H 'Content-Type: text/plain' \
  -d 'Hello, how are you?' http://localhost:8080/chat
```

-   The body is JSON with the name of the user and the message. Groovy makes it, so that a `"` in the message is no problem. In Java, you can also send a `ChatScriptMessage`
    
-   The answer is in the field `reply`
    
-   The server keeps the conversation of each user, and Camel does not
    
-   To leave out the name in the JSON, set the option `chatUserName`
    

## The exact rules

The rest of the page is for looking up.

## Messages and Conversations

This component expects a `ChatScriptMessage`, or its JSON as a String with the following fields:

```json
{
  "username": "name here",
  "botname": "name here",
  "message": "message here"
}
```

The bot name comes from the endpoint, and the reply is the `reply` field of the `ChatScriptMessage` the producer returns (`response` in its JSON form). The headers of the message are kept.

The first message of each user starts the conversation of that user with an empty message, as the ChatScript protocol requires, and is then sent to the bot. A first message with an empty text only starts the conversation, and its reply is the greeting of the bot. The endpoint remembers which users it started a conversation for while it runs. The messages are sent in UTF-8, and the reply is the whole text the server sends back, also when it has several lines. With `resetChat=true` every message first resets the conversation of its user (the `username` of the message, or the `chatUserName` option when the message has none) and then starts a new one.

Every message opens a new connection to the server. The `connectTimeout` and `readTimeout` options (30 seconds each by default, in milliseconds or as a duration such as `5s`) limit how long the component waits for the connection and for the reply; a timeout fails the message.

For the class, see [`ChatScriptMessage.java`](https://github.com/apache/camel/blob/main/components/camel-ai/camel-chatscript/src/main/java/org/apache/camel/component/chatscript/ChatScriptMessage.java).

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The ChatScript endpoint is configured using URI syntax:

```
chatscript:host:port/botName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (producer) | **Required** The hostname or IP address of the ChatScript server. |  | String |
| **port** (producer) | The TCP port of the ChatScript server. The component opens a new connection for every message and waits up to connectTimeout to connect and up to readTimeout for the reply. | 1024 | int |
| **botName** (producer) | **Required** The name of the bot to talk to. It is sent as the bot name of every message, in place of the botname of the message body. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **chatUserName** (producer) | The user name of the conversation for a message that has no username of its own. When neither is set, the message is sent with an empty user name. |  | String |
| **connectTimeout** (producer) | How long to wait for the connection to the ChatScript server, in milliseconds or as a duration such as 5s. It must be greater than zero. | 30000 | long |
| **readTimeout** (producer) | How long to wait for the reply of the ChatScript server, in milliseconds or as a duration such as 5s. It must be greater than zero. | 30000 | long |
| **resetChat** (producer) | Whether to reset the conversation of the user of the message with the ChatScript :reset command before every message, so each message starts a new conversation with the bot. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.chatscript.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the ChatScript component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` or `text` | A ChatScriptMessage, or its JSON as text with the username and the message fields. Bytes, a stream, a Map or plain text fail; the bot name always comes from the endpoint. |
| **Producer output** | `pojo` (`org.apache.camel.component.chatscript.ChatScriptMessage`) | The ChatScriptMessage that was sent, with the answer of the bot in its reply (the response field in JSON). |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).