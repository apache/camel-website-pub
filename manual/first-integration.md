# Your First Integration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

In this tutorial, you build a small service that receives orders over HTTP. Orders up to a limit are accepted. Larger ones are saved in a folder, for someone to approve. Along the way you run, change, configure, test and export an integration, which is what you do with every other one.

You need the Camel CLI, see [Getting Started](getting-started.md), and `curl` to send orders. The tutorial uses YAML. The finished route is also in Java and XML at the [end of the page](#_the_finished_route).

## 1\. Run a route

Make a new folder. In it, save this file as `orders.camel.yaml`:

```yaml
- route:
    id: orders
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - log:
            message: "Received ${body}"
        - setBody:
            expression:
              constant:
                expression: '{"status": "accepted"}'
```

Run it in dev mode, which loads the file again whenever you save it:

```bash
$ camel run orders.camel.yaml --dev
```

When the log says `Started orders (platform-http:///orders)`, send an order from another terminal:

```bash
$ curl --json '{"id": 1, "customer": "Anna", "total": 250}' localhost:8080/orders
{"status": "accepted"}
```

The log of Camel shows what came in:

```text
Received {"id": 1, "customer": "Anna", "total": 250}
```

> **Note**
> `--json` needs curl 7.82 or later. With an older one, use `-H 'Content-Type: application/json' -d` in its place. Without that content type, the order arrives as a web form, and not as JSON.

## 2\. Read the route

 
| Line | What it means |
| --- | --- |
| `route` | A [route](routes.md) takes messages from one place, and does a number of steps with each message. Its `id` is the name you see in the log. |
| `from`, `uri` | Where the messages come from. The first part of the URI, `platform-http`, is the [component](../components/4.22.x/index.md): the code that knows how to talk to a system. There are components for Kafka, databases, files, cloud services and many more. The rest, `/orders`, is what the component needs to know. |
| `parameters` | The options of the component. Here, only `POST` requests are allowed. |
| `steps` | What to do with each message, in order. |
| `log` | Writes a line in the log. `${body}` is the content of the message, in the [Simple](../components/4.22.x/languages/simple-language.md) language. |
| `setBody` | Replaces the content of the message. What the message has at the end of the route is the answer to the caller. |

## 3\. Make a decision

Orders of 1000 or more need an approval. For that, the route takes the total out of the order, and then chooses. Replace the content of `orders.camel.yaml`, and save it:

```yaml
- route:
    id: orders
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - setVariable:
            name: total
            expression:
              jsonpath:
                expression: $.total
                resultType: java.lang.Integer
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${variable.total} >= 1000"
                steps:
                  - to:
                      uri: file:approval
                      parameters:
                        fileName: "${exchangeId}.json"
                  - setBody:
                      expression:
                        constant:
                          expression: '{"status": "needs approval"}'
            otherwise:
              steps:
                - setBody:
                    expression:
                      constant:
                        expression: '{"status": "accepted"}'
        - log:
            message: "Order of ${variable.total}: ${body}"
```

Dev mode has loaded the new route already. Send a small and a large order:

```bash
$ curl --json '{"id": 1, "customer": "Anna", "total": 250}' localhost:8080/orders
{"status": "accepted"}
$ curl --json '{"id": 2, "customer": "Ben", "total": 4200}' localhost:8080/orders
{"status": "needs approval"}
```

The large order is now a file in the folder `approval`.

-   `setVariable` reads the total with [JSONPath](../components/4.22.x/languages/jsonpath-language.md), and keeps it in a [variable](variables.md). The message itself does not change.
    
-   `choice` is one of the [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md), the [Content-Based Router](../components/4.22.x/eips/choice-eip.md). Most steps of a route are such patterns.
    
-   `to` sends the message to another system, here a folder with the [File](../components/4.22.x/file-component.md) component. It is `from` in the other direction.
    

This is the route as a picture. `camel cmd route-diagram orders.camel.yaml` draws it in the terminal:

![Diagram of the route orders: from platform-http /orders to setVariable total, then a choice. When the total is at least 1000: to file approval, then setBody needs approval. Otherwise: setBody accepted. Both end in a log.](_images/first-integration-route.png)

## 4\. Configure it

The limit does not belong in the route, because it can change. Stop Camel with `Ctrl+C`, and save this as `application.properties` in the same folder:

```properties
orders.large = 1000
```

In the route, replace `1000` with the name of the property in double curly braces:

```yaml
expression: "${variable.total} >= {{orders.large}}"
```

Run it again with the same command. Camel finds the `application.properties` of the folder when it starts:

```bash
$ camel run orders.camel.yaml --dev
```

A setting from the command line wins over the file, such as `--prop=orders.large=5000`. An environment variable does too: `ORDERS_LARGE=5000`. See [Property Placeholder](using-propertyplaceholder.md).

## 5\. Answer errors

Send something that is not an order:

```bash
$ curl -i --json 'hello' localhost:8080/orders
HTTP/1.1 500 Internal Server Error
```

The log has the error, with the step where it happened. That is right for a mistake in the route, but this one is a mistake of the caller, who should get a `400` with an explanation. Add this at the top of the file, before `- route:`:

```yaml
- onException:
    exception:
      - org.apache.camel.ExpressionEvaluationException
    handled:
      constant:
        expression: "true"
    steps:
      - log:
          message: "Not a valid order: ${exception.message}"
          loggingLevel: WARN
      - setHeader:
          name: CamelHttpResponseCode
          expression:
            constant:
              expression: "400"
      - setBody:
          expression:
            constant:
              expression: '{"error": "An order is JSON with a total"}'
```

```bash
$ curl --json 'hello' localhost:8080/orders
{"error": "An order is JSON with a total"}
$ curl --json '{"id": 3}' localhost:8080/orders
{"error": "An order is JSON with a total"}
```

`onException` says what to do with a type of exception. The one here comes when JSONPath cannot read the total. `handled` means that the caller gets the answer you made, and not the exception. For systems that are down for a moment, Camel can also try again. See [Error Handler](error-handler.md) and [Exception Clause](exception-clause.md).

## 6\. Test it

Now write down what you tried with `curl` as a test, so it can be repeated after each change. Save this as `test/orders.citrus.it.yaml`:

```yaml
name: orders-test
description: An order over the limit needs an approval
actions:
  - camel:
      cli:
        run:
          integration:
            name: orders
            file: ../orders.camel.yaml
            systemProperties:
              properties:
                - name: camel.server.port
                  value: "8081"
          resources:
            - application.properties
  - http:
      client: http://localhost:8081
      sendRequest:
        POST:
          path: /orders
          contentType: application/json
          body:
            data: '{"id": 1, "customer": "Anna", "total": 250}'
  - http:
      client: http://localhost:8081
      receiveResponse:
        response:
          status: 200
          body:
            data: '{"status": "accepted"}'
  - http:
      client: http://localhost:8081
      sendRequest:
        POST:
          path: /orders
          contentType: application/json
          body:
            data: '{"id": 2, "customer": "Ben", "total": 4200}'
  - http:
      client: http://localhost:8081
      receiveResponse:
        response:
          status: 200
          body:
            data: '{"status": "needs approval"}'
  - http:
      client: http://localhost:8081
      sendRequest:
        POST:
          path: /orders
          contentType: application/json
          body:
            data: 'not json'
  - http:
      client: http://localhost:8081
      receiveResponse:
        response:
          status: 400
```

The test starts the integration on a port of its own, sends three orders, and checks each answer. Run it from the folder of the route:

```bash
$ camel test run test/orders.citrus.it.yaml
```

The last lines say that the test passed. Change `orders.large` to `5000`, and run it again to see it fail: the last line says which answer was not the expected one. The tests are written with [Citrus](https://citrusframework.org/), see [Testing Plugin](camel-jbang-test.md). For unit tests in Java, see [Testing](testing.md).

## 7\. Export it to a project

Up to here you needed no project. When you want one, to build it with Maven, add Java code or deploy it, `camel export` makes it, for the [runtime](runtimes-and-deployment.md) of your choice:

**Spring Boot**

```bash
$ camel export . --runtime=spring-boot --gav=com.acme:orders:1.0 --dir=../orders-app
```

**Quarkus**

```bash
$ camel export . --runtime=quarkus --gav=com.acme:orders:1.0 --dir=../orders-app
```

**Camel Main**

```bash
$ camel export . --runtime=camel-main --gav=com.acme:orders:1.0 --dir=../orders-app
```

The project has the same route, `application.properties` and test, and a `pom.xml` with the dependencies of the components that the route uses. Its `readme.md` says how to build and run it.

## The finished route

All three do the same. `camel run Orders.java` and `camel run orders.camel.xml` run them the same way as the YAML file.

**YAML**

```yaml
- onException:
    exception:
      - org.apache.camel.ExpressionEvaluationException
    handled:
      constant:
        expression: "true"
    steps:
      - log:
          message: "Not a valid order: ${exception.message}"
          loggingLevel: WARN
      - setHeader:
          name: CamelHttpResponseCode
          expression:
            constant:
              expression: "400"
      - setBody:
          expression:
            constant:
              expression: '{"error": "An order is JSON with a total"}'

- route:
    id: orders
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - setVariable:
            name: total
            expression:
              jsonpath:
                expression: $.total
                resultType: java.lang.Integer
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${variable.total} >= {{orders.large}}"
                steps:
                  - to:
                      uri: file:approval
                      parameters:
                        fileName: "${exchangeId}.json"
                  - setBody:
                      expression:
                        constant:
                          expression: '{"status": "needs approval"}'
            otherwise:
              steps:
                - setBody:
                    expression:
                      constant:
                        expression: '{"status": "accepted"}'
        - log:
            message: "Order of ${variable.total}: ${body}"
```

**Java**

```java
import org.apache.camel.ExpressionEvaluationException;
import org.apache.camel.LoggingLevel;
import org.apache.camel.builder.RouteBuilder;

public class Orders extends RouteBuilder {

    @Override
    public void configure() {
        onException(ExpressionEvaluationException.class)
            .handled(true)
            .log(LoggingLevel.WARN, "Not a valid order: ${exception.message}")
            .setHeader("CamelHttpResponseCode", constant(400))
            .setBody(constant("{\"error\": \"An order is JSON with a total\"}"));

        from("platform-http:/orders?httpMethodRestrict=POST").routeId("orders")
            .setVariable("total", jsonpath("$.total", Integer.class))
            .choice()
                .when(simple("${variable.total} >= {{orders.large}}"))
                    .to("file:approval?fileName=${exchangeId}.json")
                    .setBody(constant("{\"status\": \"needs approval\"}"))
                .otherwise()
                    .setBody(constant("{\"status\": \"accepted\"}"))
            .end()
            .log("Order of ${variable.total}: ${body}");
    }
}
```

**XML**

```xml
<camel>
  <route id="orders">
    <from uri="platform-http:/orders?httpMethodRestrict=POST"/>
    <onException>
      <exception>org.apache.camel.ExpressionEvaluationException</exception>
      <handled><constant>true</constant></handled>
      <log message="Not a valid order: ${exception.message}" loggingLevel="WARN"/>
      <setHeader name="CamelHttpResponseCode"><constant>400</constant></setHeader>
      <setBody><constant>{"error": "An order is JSON with a total"}</constant></setBody>
    </onException>
    <setVariable name="total"><jsonpath resultType="java.lang.Integer">$.total</jsonpath></setVariable>
    <choice>
      <when>
        <simple>${variable.total} &gt;= {{orders.large}}</simple>
        <to uri="file:approval?fileName=${exchangeId}.json"/>
        <setBody><constant>{"status": "needs approval"}</constant></setBody>
      </when>
      <otherwise>
        <setBody><constant>{"status": "accepted"}</constant></setBody>
      </otherwise>
    </choice>
    <log message="Order of ${variable.total}: ${body}"/>
  </route>
</camel>
```

## Where to go next

 
| You want to | Go to |
| --- | --- |
| Save the messages of Kafka in a database | [From Kafka to a Database](kafka-to-database.md) |
| Connect to another system | The list of [components](../components/4.22.x/index.md). Each page has examples. |
| Split, combine, filter or retry messages | [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md) |
| Describe a complete API | [REST APIs](rest-dsl.md) |
| Understand the words, such as exchange and endpoint | [Core Concepts](architecture.md) |
| Write routes in Java, in a Maven project | [Your First Maven Project](first-maven-project.md) |
| Watch and debug a running integration | [Camel TUI](camel-jbang-tui.md) |
| Let an AI assistant write the next one | [Getting Started with an AI coding assistant](getting-started.md#_getting_started_with_an_ai_coding_assistant) |