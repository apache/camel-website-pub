# ClickUp

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This component is for receiving events from ClickUp.

-   **Category**: Cloud
-   **Use it as**: Consumer only (`from`)
-   **Status**: Preview, since Camel 4.9
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/clickup.md)
-   **Secrets**: [`authorizationToken`](#_endpoint_query_option_authorizationToken), [`webhookSecret`](#_endpoint_query_option_webhookSecret)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-clickup</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-clickup-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-clickup` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
clickup:workspaceId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Usage

The ClickUp component supports only webhook mode.

## Examples

### Webhook Mode

The ClickUp component supports usage in the **webhook mode** using the **camel-webhook** component.

To enable webhook mode, the application needs a REST component that receives the calls of the webhook, such as [Platform HTTP](platform-http-component.md), which uses the HTTP server of the runtime. With Camel Main, add `camel-platform-http-main` to the `pom.xml` file, and turn on the HTTP server with `camel.server.enabled=true`:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-platform-http-main</artifactId>
</dependency>
```

With Spring Boot, add `camel-platform-http-starter` instead. `camel run` has the HTTP server already.

In Java DSL:

_Java-only: processing ClickUp webhook events with Java types and lambdas_

```java
from("webhook:clickup:<workspaceId>?&authorizationToken=<authorizationToken>&events=taskTimeTrackedUpdated")
                .choice()
                    .when(exchange -> exchange.getIn().getBody() instanceof TaskTimeTrackedUpdatedEvent)
                        .process(exchange -> {
                            TaskTimeTrackedUpdatedEvent event = exchange.getIn().getBody(TaskTimeTrackedUpdatedEvent.class);
                            LOG.info("TaskTimeTrackedUpdatedEvent {}", event);
                            exchange.getMessage().setBody(event);
                        })
                    .otherwise()
                        .log("Unknown Event: ${body}")
                .end();
```

In YAML, the `is` operator of the simple language checks the type of the event:

```yaml
- route:
    from:
      uri: "webhook:clickup:{{clickup.workspace-id}}"
      parameters:
        authorizationToken: "{{clickup.authorization-token}}"
        events: taskTimeTrackedUpdated
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} is 'org.apache.camel.component.clickup.model.TaskTimeTrackedUpdatedEvent'"
                steps:
                  - log:
                      message: "TaskTimeTrackedUpdatedEvent ${body}"
            otherwise:
              steps:
                - log:
                    message: "Unknown Event: ${body}"
```

The `events` option accepts only `taskTimeTrackedUpdated`, the one kind with a class of its own, `TaskTimeTrackedUpdatedEvent`. A webhook set up in ClickUp itself (`webhookAutoRegister=false`) can send other kinds too: such an event reaches the route as a `GenericEvent`, where `getEvent()` gives the kind (such as `taskCreated`) and `getProperties()` the other fields of the JSON as they are. ClickUp gets 204 for it, as for any event the route processes without failing.

You can follow the [set-up webhooks guide](https://clickup.com/api/developer-portal/webhooks) to enable and configure the webhook.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The ClickUp endpoint is configured using URI syntax:

```
clickup:workspaceId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **workspaceId** (consumer) | **Required** The ID of the ClickUp Workspace whose events are received, called team\_id in the ClickUp API. |  | Long |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **events** (consumer) | **Required** The comma-separated list of the ClickUp events that the webhook subscribes to. Values are trimmed, so spaces around commas are accepted. Only taskTimeTrackedUpdated is supported: the endpoint cannot be created with any other event. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **baseUrl** (advanced) | The base URL of the ClickUp API, used to register, list and delete the webhook. If not set, [https://api.clickup.com/api/v2](https://api.clickup.com/api/v2) is used. Set it to use another server, for example a mock of the ClickUp API in tests. | [https://api.clickup.com/api/v2](https://api.clickup.com/api/v2) | String |
| **authorizationToken** (security) | **Required** The token that is sent as is in the Authorization header of the ClickUp API calls that register, list and delete the webhook, for example a personal API token (pk\_…​). The endpoint cannot be created without it. |  | String |
| **webhookSecret** (security) | The shared secret of the webhook, which ClickUp returns when the webhook is created. Set it when the webhook is created outside Camel (webhookAutoRegister=false). When Camel registers the webhook, it uses the secret of the registration response instead. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.clickup.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The ClickUp component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **x-signature** (consumer) Constant: [`SIGNATURE`](https://javadoc.io/doc/org.apache.camel/camel-clickup/latest/org/apache/camel/component/clickup/ClickUpConstants.html#SIGNATURE) | The signature that ClickUp sends in the X-Signature HTTP header of a webhook request: the HMAC-SHA256 of the request body with the secret of the webhook, as a hexadecimal String. The consumer checks it against webhookSecret before the event reaches the route, and fails the request when it is missing or does not match. |  | String |

## Message Body

The message body at each side of the ClickUp component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.apache.camel.component.clickup.model.Event`) | The event that ClickUp posts to the webhook: a TaskTimeTrackedUpdatedEvent, or a GenericEvent with the raw fields for an event of another kind. An event without a valid x-signature fails with 500 and does not reach the route. |
| **Consumer reply** | `any` | The body at the end of the route is not sent: ClickUp gets 204 without a body, or 500 when the route fails. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).