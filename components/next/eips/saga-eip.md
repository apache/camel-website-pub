# Saga

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A saga is a number of steps in different systems that belong together: all of them happen, or the ones that did happen are undone. For example, an order is created in one system, and the credit of the customer is reserved in another one.

There is no transaction over both systems. Instead, each step has a _compensation_, which is a route that undoes it. When a step fails, Camel calls the compensations:

![When all steps work, the saga is complete. When a step fails, Camel calls the compensations of the steps that have started, the last one first](_images/eip/saga-steps.svg)

Use a saga when the systems have no common transaction, such as web services, or when the work takes minutes or days. For one database, or a database and a queue, a [transaction](transactional-client.md) is easier.

## Example

`direct:buy` starts the saga. The two routes that it calls take part in it, and each says how to undo its work:

**Java**

```java
from("direct:buy")
    .saga().timeout("1m")
        .to("direct:newOrder")
        .to("direct:reserveCredit")
    .end();

from("direct:newOrder")
    .saga().propagation(SagaPropagation.MANDATORY)
            .option("orderId", header("orderId"))
            .compensation("direct:cancelOrder")
        .to("bean:orders?method=create")
    .end();

from("direct:cancelOrder")
    .to("bean:orders?method=cancel");

from("direct:reserveCredit")
    .saga().propagation(SagaPropagation.MANDATORY)
            .option("orderId", header("orderId"))
            .compensation("direct:refundCredit")
        .to("bean:credit?method=reserve")
    .end();

from("direct:refundCredit")
    .to("bean:credit?method=refund");
```

**XML**

```xml
<camel>

  <route>
    <from uri="direct:buy"/>
    <saga timeout="1m">
      <to uri="direct:newOrder"/>
      <to uri="direct:reserveCredit"/>
    </saga>
  </route>

  <route>
    <from uri="direct:newOrder"/>
    <saga propagation="MANDATORY" compensation="direct:cancelOrder">
      <option key="orderId">
        <header>orderId</header>
      </option>
      <to uri="bean:orders?method=create"/>
    </saga>
  </route>

  <route>
    <from uri="direct:cancelOrder"/>
    <to uri="bean:orders?method=cancel"/>
  </route>

  <route>
    <from uri="direct:reserveCredit"/>
    <saga propagation="MANDATORY" compensation="direct:refundCredit">
      <option key="orderId">
        <header>orderId</header>
      </option>
      <to uri="bean:credit?method=reserve"/>
    </saga>
  </route>

  <route>
    <from uri="direct:refundCredit"/>
    <to uri="bean:credit?method=refund"/>
  </route>

</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:buy
      steps:
        - saga:
            timeout: 1m
            steps:
              - to:
                  uri: direct:newOrder
              - to:
                  uri: direct:reserveCredit
- route:
    from:
      uri: direct:newOrder
      steps:
        - saga:
            propagation: MANDATORY
            compensation: direct:cancelOrder
            option:
              - key: orderId
                expression:
                  header:
                    expression: orderId
            steps:
              - to:
                  uri: bean:orders?method=create
- route:
    from:
      uri: direct:cancelOrder
      steps:
        - to:
            uri: bean:orders?method=cancel
- route:
    from:
      uri: direct:reserveCredit
      steps:
        - saga:
            propagation: MANDATORY
            compensation: direct:refundCredit
            option:
              - key: orderId
                expression:
                  header:
                    expression: orderId
            steps:
              - to:
                  uri: bean:credit?method=reserve
- route:
    from:
      uri: direct:refundCredit
      steps:
        - to:
            uri: bean:credit?method=refund
```

-   `propagation=MANDATORY` means that this route is always part of a saga. Without one, it fails.
    
-   The `option` is for the compensation. It gets a new message, and not the one of the step. The options are headers in it, and the header `Long-Running-Action` has the id of the saga.
    
-   When a step fails, the message of `direct:buy` still fails with that exception, after the compensations.
    

A saga needs a _saga service_. To try the example, add the one that works in memory. For production, see [below](#_the_saga_service).

**Java**

```java
@BindToRegistry("sagaService")
public CamelSagaService sagaService() {
    return new InMemorySagaService();
}
```

**XML**

```xml
<camel>
  <bean name="sagaService" type="org.apache.camel.saga.InMemorySagaService"/>
</camel>
```

**YAML**

```yaml
- beans:
    - name: sagaService
      type: org.apache.camel.saga.InMemorySagaService
```

## What a Compensation Must Handle

 
| It can be called | So |
| --- | --- |
| For the step that failed | The credit may or may not be reserved. Look first, and do nothing when there is nothing to undo. |
| More than once | The second call must not refund the credit again. When the compensation fails, Camel tries again: the service in memory does this 5 times, every 5 seconds. |
| Before its step is done | This can happen after a timeout. Remember that the order is cancelled, so that the step does not create it later. |

When the compensation still fails after all attempts, somebody must look at it. Camel logs a warning, and the exception of the message has the failure as a suppressed exception.

## The Saga Service

  
|  | `InMemorySagaService` | [LRA](#_using_the_lra_saga_service) |
| --- | --- | --- |
| For | Development and tests | Production |
| When the application stops in the middle of a saga | The saga is lost, and nothing is undone | The coordinator knows it, and calls the compensations |
| Steps in other applications | No | Yes, over HTTP, also when they do not use Camel |
| What you need | Nothing, it is in Camel | `camel-lra`, and a coordinator that runs next to your applications |

## Which Steps Belong to the Saga

Only the steps in the block are part of the saga. When the block ends, the saga is complete, and later errors do not undo it:

**Java**

```java
from("direct:order")
    .saga().compensation("direct:cancelOrder")
        .to("direct:reserveCredit")
        .to("direct:reserveStock")
    .end()
    .to("direct:notify"); // not part of the saga
```

**XML**

```xml
<route>
    <from uri="direct:order"/>
    <saga compensation="direct:cancelOrder">
        <to uri="direct:reserveCredit"/>
        <to uri="direct:reserveStock"/>
    </saga>
    <!-- not part of the saga -->
    <to uri="direct:notify"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - saga:
            compensation: direct:cancelOrder
            steps:
              - to:
                  uri: direct:reserveCredit
              - to:
                  uri: direct:reserveStock
        - to:
            uri: direct:notify # not part of the saga
```

The route above, drawn by Camel:

![Diagram: from direct:order to a saga with direct:reserveCredit and direct:reserveStock in it, and then to direct:notify](_images/eip/route-saga.png)

> **Warning**
> Only an exception at the end of the block undoes the saga. When you handle the error in the block, such as with a `doCatch`, or with `onException` and `handled(true)`, the saga is complete. To undo it on purpose, use [Throw Exception](throwException-eip.md).

-   In Java, `end()` ends the block. Without it, all steps to the end of the route are in the saga. The same is true for a `saga` without `steps` in YAML.
    
-   `transacted`, `onException`, `onCompletion` and `intercept` are for the whole route, and must be before the saga.
    
-   A route can have more than one saga, and a saga can be in another one. See [Choosing Propagation](#_choosing_propagation).
    

## Do Something When the Saga Is Complete

The warehouse must not pack the order before the credit is reserved. A step can have a `completion`, which is called when the whole saga is complete. It gets the same options as the compensation:

**Java**

```java
from("direct:newOrder")
    .saga().propagation(SagaPropagation.MANDATORY)
            .option("orderId", header("orderId"))
            .compensation("direct:cancelOrder")
            .completion("direct:packOrder")
        .to("bean:orders?method=create")
    .end();

from("direct:packOrder")
    .setBody(header("orderId"))
    .to("jms:queue:pack");
```

**XML**

```xml
<camel>

  <route>
    <from uri="direct:newOrder"/>
    <saga propagation="MANDATORY" compensation="direct:cancelOrder"
          completion="direct:packOrder">
      <option key="orderId">
        <header>orderId</header>
      </option>
      <to uri="bean:orders?method=create"/>
    </saga>
  </route>

  <route>
    <from uri="direct:packOrder"/>
    <setBody>
      <header>orderId</header>
    </setBody>
    <to uri="jms:queue:pack"/>
  </route>

</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:newOrder
      steps:
        - saga:
            propagation: MANDATORY
            compensation: direct:cancelOrder
            completion: direct:packOrder
            option:
              - key: orderId
                expression:
                  header:
                    expression: orderId
            steps:
              - to:
                  uri: bean:orders?method=create
- route:
    from:
      uri: direct:packOrder
      steps:
        - setBody:
            expression:
              header:
                expression: orderId
        - to:
            uri: jms:queue:pack
```

A completion can also be called more than once. The [Idempotent Consumer](idempotentConsumer-eip.md) can skip the second one.

## Always Set a Timeout

There is no default. Without a `timeout`, a saga that is not finished stays open for ever. When the time is over, Camel calls the compensations.

You can set it on the saga, as in the example, and on each step. The earliest one counts. The value is a time such as `30s`, `5m` or `2h`.

## Choosing Propagation

`propagation` says what a saga block does when the message is in a saga already, and when it is not:

  
| Propagation | The message is in a saga | It is not |
| --- | --- | --- |
| `REQUIRED` | Joins it | Starts a saga. This is the default. |
| `MANDATORY` | Joins it | Fails |
| `SUPPORTS` | Joins it | Runs without a saga |
| `REQUIRES_NEW` | Starts its own saga, which is complete when the block ends. It is not undone when the outer saga fails later. | Starts a saga |
| `NOT_SUPPORTED` | Runs outside of the saga | Runs without a saga |
| `NEVER` | Fails | Runs without a saga |

Only the block that starts the saga ends it. A block that joins does not.

## A Saga That Takes Hours or Days

When a step waits for an answer that comes later, such as a payment, the saga cannot end with the block. With `completionMode=MANUAL`, it stays open until a route sends to `saga:complete` or `saga:compensate` of the [Saga](../saga-component.md) component:

**Java**

```java
from("direct:order")
    .saga().completionMode(SagaCompletionMode.MANUAL).timeout("2h")
            .option("orderId", header("orderId"))
            .completion("direct:packOrder")
            .compensation("direct:cancelOrder")
        .to("seda:askForPayment")
    .end();

from("seda:paymentResult")
    .saga().propagation(SagaPropagation.MANDATORY)
        .choice()
            .when(simple("${body} == 'paid'"))
                .to("saga:complete")
            .otherwise()
                .to("saga:compensate")
        .end()
    .end();
```

**XML**

```xml
<camel>

  <route>
    <from uri="direct:order"/>
    <saga completionMode="MANUAL" timeout="2h"
          completion="direct:packOrder" compensation="direct:cancelOrder">
      <option key="orderId">
        <header>orderId</header>
      </option>
      <to uri="seda:askForPayment"/>
    </saga>
  </route>

  <route>
    <from uri="seda:paymentResult"/>
    <saga propagation="MANDATORY">
      <choice>
        <when>
          <simple>${body} == 'paid'</simple>
          <to uri="saga:complete"/>
        </when>
        <otherwise>
          <to uri="saga:compensate"/>
        </otherwise>
      </choice>
    </saga>
  </route>

</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - saga:
            completionMode: MANUAL
            timeout: 2h
            completion: direct:packOrder
            compensation: direct:cancelOrder
            option:
              - key: orderId
                expression:
                  header:
                    expression: orderId
            steps:
              - to:
                  uri: seda:askForPayment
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

When the payment does not come in 2 hours, the order is cancelled.

The steps of the route after this block are still in the saga. This is also the case when the block is in another saga: a `saga:complete` there ends the inner one.

## Sagas in Production with LRA

LRA (_Long Running Actions_) is a specification of MicroProfile. A _coordinator_ is a service of its own that remembers the sagas, and calls your applications over HTTP to complete or compensate a step. Camel works with each coordinator that follows the specification, such as the one of [Narayana](https://www.narayana.io/). To try it, run it as a container:

```bash
docker run -p 8080:8080 quay.io/jbosstm/lra-coordinator
```

Add `camel-lra`, and a component that can serve the [Rest DSL](../../../manual/rest-dsl.md), because the coordinator calls your application. The steps stay as they are:

**Camel CLI**

application.properties

```properties
camel.jbang.dependencies = camel:lra,camel:platform-http
camel.server.port = 8081

camel.lra.coordinatorUrl = http://localhost:8080
camel.lra.localParticipantUrl = http://localhost:8081
```

**Camel Main**

pom.xml

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-lra</artifactId>
</dependency>
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-platform-http-main</artifactId>
</dependency>
```

application.properties

```properties
camel.server.enabled = true
camel.server.port = 8081

camel.lra.coordinatorUrl = http://localhost:8080
camel.lra.localParticipantUrl = http://localhost:8081
```

**Spring Boot**

pom.xml

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-lra-starter</artifactId>
</dependency>

<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-servlet-starter</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

application.properties

```properties
server.port = 8081
camel.servlet.mapping.context-path = /api/*

camel.lra.enabled = true
camel.lra.coordinator-url = http://localhost:8080
camel.lra.local-participant-url = http://localhost:8081/api
```

`localParticipantUrl` is the address at which the coordinator can reach your application, so it is often not `localhost`. Camel adds the path `/lra-participant` to it. With the servlet of Spring Boot, it needs the context path too, here `/api`.

The [saga example](https://github.com/apache/camel-spring-boot-examples/tree/main/saga) for Spring Boot has several applications in one saga.

### Steps in Other Applications

The header `Long-Running-Action` has the URL of the saga at the coordinator. Camel sends it with an HTTP request, and an application that gets it joins the saga, such as with `propagation=MANDATORY`.

Camel only joins a saga of its own coordinator. When your applications use different URLs for the same coordinator, such as two host names or a proxy, list the other ones, with the context path, in `camel.lra.allowedCoordinatorUrls`.

### Keep the Callbacks Safe

The path `/lra-participant` is for the coordinator only. Somebody else who can call it could cancel an order. So do one of these, or better both:

-   Do not make the path `/lra-participant` available outside the network of the coordinator.
    
-   Set a secret. Camel signs the URLs that it gives to the coordinator, and answers a call without the right signature with the status 403:
    

```properties
camel.lra.callbackSecret = {{env:LRA_CALLBACK_SECRET}}
```

Use a long random value, and the same one for all instances of the application, because the coordinator can call any of them. An empty value stops the start of the application. Change the secret only when no saga is open: the calls for older sagas are rejected after it.

> **Note**
> Who has a signed URL can call it again for its own saga. Keep the storage and the log of the coordinator private.

## Options

The Saga eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **sagaService** | Refers to the id to lookup in the registry for the specific CamelSagaService to use. |  | CamelSagaService |
| **propagation** | 
Set the Saga propagation mode. REQUIRED joins an existing saga or starts a new one. REQUIRES\_NEW always starts a new saga, suspending any existing one. MANDATORY requires an existing saga and fails if none is active. SUPPORTS joins an existing saga if present but does not start a new one. NOT\_SUPPORTED executes outside any saga, suspending an existing one. NEVER fails if a saga is already active.

Enum values:

-   REQUIRED
    
-   REQUIRES\_NEW
    
-   MANDATORY
    
-   SUPPORTS
    
-   NOT\_SUPPORTED
    
-   NEVER
    





 | REQUIRED | SagaPropagation |
| **completionMode** | 

Determine how the saga should be considered complete. When set to AUTO, a saga started by this block is completed when the block ends successfully, or compensated when a step of the block fails. When set to MANUAL, the user must complete or compensate the saga using the saga:complete or saga:compensate endpoints.

Enum values:

-   AUTO
    
-   MANUAL
    





 | AUTO | SagaCompletionMode |
| **timeout** | Set the maximum amount of time for the Saga. After the timeout is expired, the saga will be compensated automatically (unless a different decision has been taken in the meantime). |  | String |
| **compensation** | The compensation endpoint URI that must be called to compensate all changes done in the route. The route corresponding to the compensation URI must perform compensation and complete without error. |  | String |
| **completion** | The completion endpoint URI that will be called when the Saga is completed successfully. The route corresponding to the completion URI must perform completion tasks and terminate without error. |  | String |
| **option** | Allows to save properties of the current exchange in order to re-use them in a compensation/completion callback route. Option values will be transformed into input headers of the compensation/completion exchange. |  | List |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Saga EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange headers

The following exchange headers are set on each `Exchange` participating in a Saga (normal actions, compensating actions and completions):

  
| Property | Type | Description |
| --- | --- | --- |
| `` `Long-Running-Action` `` | `` `String` `` | A globally unique identifier for the Saga that can be propagated to remote systems using transport-level headers (e.g., HTTP). |