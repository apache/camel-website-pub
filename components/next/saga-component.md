# Saga

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Saga component provides a bridge to execute custom actions within a route using the Saga EIP.

The component should be used for advanced tasks, such as deciding to complete or compensate a Saga with completionMode set to **MANUAL**.

Refer to the [Saga EIP](eips/saga-eip.md) documentation for help on using sagas in common scenarios.

-   **Category**: Clustering
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.21
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/saga.md), [Quarkus](../../camel-quarkus/next/reference/extensions/saga.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-saga</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-saga-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-saga</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-saga` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
saga:action
```

Jump to: [Endpoint Options](#_generated_endpoint) (2) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Usage

The two endpoints are `saga:complete` and `saga:compensate`. A route that is part of a saga with the completion mode `MANUAL` sends to one of them to end the saga. Camel then calls the completion or the compensation endpoint of the saga.

The example below uses the in-memory saga service, which is not meant for production. The first route starts a saga for an order and asks for the payment. The second route gets the payment result, in the same saga: it completes the saga when the order is paid, and compensates it otherwise. The `orderId` option is a header in the completion and compensation routes.

```yaml
- beans:
    - name: sagaService
      type: org.apache.camel.saga.InMemorySagaService
- route:
    from:
      uri: direct:order
      steps:
        - saga:
            completionMode: MANUAL
            timeout: 1m
            completion: direct:orderCompleted
            compensation: direct:orderCancelled
            option:
              - key: orderId
                expression:
                  simple:
                    expression: "${header.orderId}"
            steps:
              - to:
                  uri: seda:payment
- route:
    from:
      uri: seda:paymentResult
      steps:
        - saga:
            propagation: MANDATORY
            steps:
              - choice:
                  when:
                    - expression:
                        simple:
                          expression: "${body} == 'paid'"
                      steps:
                        - to:
                            uri: saga:complete
                  otherwise:
                    steps:
                      - to:
                          uri: saga:compensate
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Saga endpoint is configured using URI syntax:

```
saga:action
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
**Required** Whether to complete or to compensate the saga that the exchange takes part in. The saga service then calls the completion or the compensation endpoint of the saga. The exchange fails if it does not take part in a saga.

Enum values:

-   COMPLETE
    
-   COMPENSATE
    





 |  | SagaEndpointAction |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.saga.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Saga component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **Long-Running-Action** (producer) Constant: [`SAGA_LONG_RUNNING_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-saga/latest/org/apache/camel/component/saga/SagaConstants.html#SAGA_LONG_RUNNING_ACTION) | The id of the saga, which the Saga EIP sets on the message. The producer reads it only when the exchange is not bound to a saga and the saga service carries the id in this header, as the LRA saga service does. |  | String |

## Message Body

The message body at each side of the Saga component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
 |
| **Producer output** | `unchanged` | Unchanged: the saga service calls the completion or compensation endpoints with messages of its own. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).