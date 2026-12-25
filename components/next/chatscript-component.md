# ChatScript

**Since Camel 3.0**

**Only producer is supported**

The ChatScript component allows you to interact with [ChatScript Server](https://github.com/ChatScript/ChatScript) and have conversations. This component is stateless and relies on ChatScript to maintain chat history.

> **Note**
> Refer to the file [`ChatScriptMessage.java`](https://github.com/apache/camel/blob/main/components/camel-ai/camel-chatscript/src/main/java/org/apache/camel/component/chatscript/ChatScriptMessage.java) for details and samples.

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

The ChatScript component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The ChatScript endpoint is configured using URI syntax:

chatscript:host:port/botName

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

## Message Body

The message body at each side of the ChatScript component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` or `text` | A ChatScriptMessage, or its JSON as text with the username and the message fields. Bytes, a stream, a Map or plain text fail; the bot name always comes from the endpoint. |
| **Producer output** | `pojo` (`org.apache.camel.component.chatscript.ChatScriptMessage`) | The ChatScriptMessage that was sent, with the answer of the bot in its reply (the response field in JSON). |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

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

The following route sends the message body to the bot `Harry` as the user in the `user` header:

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - setBody:
            expression:
              simple:
                expression: '{"username": "${header.user}", "message": "${body}"}'
        - to:
            uri: chatscript:localhost:1024/Harry
        - log:
            message: "${body.reply}"
```