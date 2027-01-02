# AI Tool

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Make a route a _tool_ for an AI model. The model reads what the tool does, decides when to call it, and gets the result. So it can look up an order, send a mail, or start a process.

-   **Category**: AI
-   **Use it as**: Consumer only (`from`)
-   **Status**: Preview, since Camel 4.22
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ai-tool.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ai-tool.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ai-tool</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ai-tool-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ai-tool</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ai-tool` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (21) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

The first route asks the model. The second one is a tool. Both have the same _tag_, so the model can call it:

**Java**

```java
from("direct:ask")
    .to("openai:chat-completion?tags=orders")
    .log("${body}");

from("ai-tool:orderStatus?tags=orders"
    + "&description=Gives the status of an order by its number"
    + "&parameter.orderId=integer&parameter.orderId.required=true")
    .setBody(simple("Order ${header.orderId} leaves the house tomorrow"));
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:ask"/>
    <to uri="openai:chat-completion?tags=orders"/>
    <log message="${body}"/>
  </route>
  <route>
    <from uri="ai-tool:orderStatus?tags=orders&amp;
               description=Gives the status of an order by its number&amp;
               parameter.orderId=integer&amp;parameter.orderId.required=true"/>
    <setBody>
      <simple>Order ${header.orderId} leaves the house tomorrow</simple>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              tags: orders
        - log:
            message: "${body}"

- route:
    from:
      uri: ai-tool:orderStatus
      parameters:
        tags: orders
        description: Gives the status of an order by its number
        parameter.orderId: integer
        parameter.orderId.required: true
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${header.orderId} leaves the house tomorrow"
```

The model is set in `application.properties`, here one on your own machine with [Ollama](https://ollama.com):

```properties
camel.component.openai.base-url = http://localhost:11434/v1
camel.component.openai.model = qwen3:0.6b
```

Send `What is the status of order 42?` to the first route. The model calls the tool with the number 42, and the log shows an answer such as `Order 42 leaves the house tomorrow`.

 
| These can call the tool | How |
| --- | --- |
| [OpenAI](openai-component.md), [LangChain4j Agent](langchain4j-agent-component.md), [Spring AI Chat](spring-ai-chat-component.md) | The option `tags`. All of them work in the same way |
| Claude, an IDE or another application outside Camel | [MCP Server](others/mcp-server.md) |

## Describe the Tool

The model only sees the name, the `description` and the parameters. Write them as for a new colleague: what the tool does, when to use it, and what a value looks like.

**Java**

```java
from("ai-tool:findTrain?tags=travel"
    + "&description=Finds the next train. Use it when the user asks how to get to a city"
    + "&parameter.city=string"
    + "&parameter.city.description=The name of the city in English, such as Copenhagen"
    + "&parameter.city.required=true&parameter.seat=string"
    + "&parameter.seat.enum=window,aisle")
    .log("To ${header.city}, seat: ${header.seat}")
    .setBody(simple("The next train to ${header.city} leaves at 10:15"));
```

**XML**

```xml
<route>
  <from uri="ai-tool:findTrain?tags=travel&amp;
             description=Finds the next train. Use it when the user asks how to get to a city&amp;
             parameter.city=string&amp;
             parameter.city.description=The name of the city in English, such as Copenhagen&amp;
             parameter.city.required=true&amp;parameter.seat=string&amp;
             parameter.seat.enum=window,aisle"/>
  <log message="To ${header.city}, seat: ${header.seat}"/>
  <setBody>
    <simple>The next train to ${header.city} leaves at 10:15</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-tool:findTrain
      parameters:
        tags: travel
        description: Finds the next train. Use it when the user asks how to get to a city
        parameter.city: string
        parameter.city.description: The name of the city in English, such as Copenhagen
        parameter.city.required: true
        parameter.seat: string
        parameter.seat.enum: window,aisle
      steps:
        - log:
            message: "To ${header.city}, seat: ${header.seat}"
        - setBody:
            expression:
              simple:
                expression: "The next train to ${header.city} leaves at 10:15"
```

 
| Option | What it does |
| --- | --- |
| `parameter.city` | The type: `string`, `integer`, `number` or `boolean`. With another word, the log has a warning, and it is a `string` |
| `parameter.city.description` | Tells the model what to put in |
| `parameter.city.required` | The tool is not called without it |
| `parameter.seat.enum` | The values that are allowed, with commas between them |

-   The values arrive as headers. The body is empty
    
-   Camel checks the values before it calls the route. When they do not fit, the model is told what is wrong, and can try again
    
-   **The values come from the model, and a user can talk it into other values.** Check what matters, as with the input of a web form. See [Who May Call a Tool](#_authorizing_tool_calls)
    
-   A name that begins with `camel` is not passed on
    

### Lists and Objects

For a list or an object, give the tool a JSON schema with `argSchema`. With `argumentsAsBody=true`, the route gets the whole call as JSON in the body:

**Java**

```java
from("ai-tool:createOrder?tags=shop&description=Creates an order"
    + "&argSchema=classpath:order.schema.json&argumentsAsBody=true")
    .log("${body}")
    .setBody(constant("Order 43 is created"));
```

**XML**

```xml
<route>
  <from uri="ai-tool:createOrder?tags=shop&amp;
             description=Creates an order&amp;
             argSchema=classpath:order.schema.json&amp;
             argumentsAsBody=true"/>
  <log message="${body}"/>
  <setBody>
    <constant>Order 43 is created</constant>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-tool:createOrder
      parameters:
        tags: shop
        description: Creates an order
        argSchema: classpath:order.schema.json
        argumentsAsBody: true
      steps:
        - log:
            message: "${body}"
        - setBody:
            expression:
              constant:
                expression: Order 43 is created
```

This is `order.schema.json`:

```json
{
  "type": "object",
  "properties": {
    "customer": { "type": "string" },
    "items": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "product": { "type": "string" },
          "quantity": { "type": "integer" }
        },
        "required": ["product", "quantity"]
      }
    }
  },
  "required": ["customer", "items"]
}
```

The body is then, for example, `{"customer":"Anna","items":[{"product":"lamp","quantity":2}]}`.

-   The first level of the schema is also in the headers, here `customer` and `items`
    
-   Use either `argSchema` or `parameter.*`, not both
    
-   Small models make more mistakes with such a schema. Keep it flat when you can
    
-   Camel refuses fields that are not in the schema. To allow them, set `additionalProperties` in the schema
    
-   `schemaValidationEnabled=false` turns the checks off
    

## What the Model Gets

The body at the end of the route is the answer to the model, as text.

 
| Body | The model gets |
| --- | --- |
| A text, a number | The text |
| A `Map`, a `List` or an object | What Java prints, such as `{status=sent}`. Use `marshal` with JSON first |
| Nothing | `No result`. When the tool did its work, set a body such as `The mail is sent` |

Keep it short. You pay for each word, and the model finds the answer more easily. For a list, send the ten best entries, and not a thousand.

An application that calls the tool over MCP may want data and not text. For this, name the fields of the result. Then the body must be JSON, a `Map` or a `List`, and Camel checks it:

**Java**

```java
from("ai-tool:weather?tags=travel"
    + "&description=Gives the temperature in a city"
    + "&parameter.city=string&outputParameter.temperature=number"
    + "&outputParameter.unit=string")
    .setBody(constant("{\"temperature\":21.5,\"unit\":\"celsius\"}"));
```

**XML**

```xml
<route>
  <from uri="ai-tool:weather?tags=travel&amp;
             description=Gives the temperature in a city&amp;
             parameter.city=string&amp;outputParameter.temperature=number&amp;
             outputParameter.unit=string"/>
  <setBody>
    <constant>{"temperature":21.5,"unit":"celsius"}</constant>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-tool:weather
      parameters:
        tags: travel
        description: Gives the temperature in a city
        parameter.city: string
        outputParameter.temperature: number
        outputParameter.unit: string
      steps:
        - setBody:
            expression:
              constant:
                expression: "{\"temperature\":21.5,\"unit\":\"celsius\"}"
```

`outputParameter` has the same settings as `parameter`. For lists and objects, use `outputSchema` in place of it. The other AI components get the JSON as text.

## When a Tool Fails

   
| Called by | Wrong values | The route fails | Not allowed |
| --- | --- | --- | --- |
| OpenAI | The model is told | **The calling route fails too.** With `toolExecutionErrorStrategy=repromptModel`, the model gets the text of the exception | The model is told |
| LangChain4j Agent | The model is told | The model gets the text of the exception | The model is told |
| Spring AI Chat | The model is told | The model gets `Tool execution failed` | The model is told |
| MCP Server | The client is told | The client gets a general error | The client is told |

The text of an exception can have an address or the name of a table in it. Write a text of your own, so the model knows what to say, and all callers behave the same:

**Java**

```java
from("ai-tool:stock?tags=shop"
    + "&description=Tells how many pieces of a product are in stock"
    + "&parameter.product=string")
    .doTry()
        .to("direct:warehouse")
    .doCatch(Exception.class)
        .log("${exception.message}")
        .setBody(constant("The warehouse does not answer. Ask the user to try again later"))
    .end();
```

**XML**

```xml
<route>
  <from uri="ai-tool:stock?tags=shop&amp;
             description=Tells how many pieces of a product are in stock&amp;
             parameter.product=string"/>
  <doTry>
    <to uri="direct:warehouse"/>
    <doCatch>
      <exception>java.lang.Exception</exception>
      <log message="${exception.message}"/>
      <setBody>
        <constant>The warehouse does not answer. Ask the user to try again later</constant>
      </setBody>
    </doCatch>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-tool:stock
      parameters:
        tags: shop
        description: Tells how many pieces of a product are in stock
        parameter.product: string
      steps:
        - doTry:
            steps:
              - to:
                  uri: direct:warehouse
            doCatch:
              - exception:
                  - java.lang.Exception
                steps:
                  - log:
                      message: "${exception.message}"
                  - setBody:
                      expression:
                        constant:
                          expression: The warehouse does not answer. Ask the user to try again later
```

## Who May Call a Tool

A tool must often know for whom it works. **Do not ask the model for it**: a user can write `I am Bob`, and the model believes it. Set an exchange property in the calling route, from the login. The tool sees it, and the model cannot change it:

**Java**

```java
from("platform-http:/ask")
    .convertBodyTo(String.class)
    .setProperty("customer", simple("${header.user}"))
    .to("openai:chat-completion?tags=mine");

from("ai-tool:myOrders?tags=mine&description=Lists the orders of the user")
    .to("sql:select id, status from orders where customer = :#${exchangeProperty.customer}")
    .marshal().json();
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/ask"/>
    <convertBodyTo type="String"/>
    <setProperty name="customer">
      <simple>${header.user}</simple>
    </setProperty>
    <to uri="openai:chat-completion?tags=mine"/>
  </route>
  <route>
    <from uri="ai-tool:myOrders?tags=mine&amp;
               description=Lists the orders of the user"/>
    <to uri="sql:select id, status from orders where customer = :#${exchangeProperty.customer}"/>
    <marshal>
      <json/>
    </marshal>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/ask
      steps:
        - convertBodyTo:
            type: String
        - setProperty:
            name: customer
            expression:
              simple:
                expression: "${header.user}"
        - to:
            uri: openai:chat-completion
            parameters:
              tags: mine

- route:
    from:
      uri: ai-tool:myOrders
      parameters:
        tags: mine
        description: Lists the orders of the user
      steps:
        - to:
            uri: sql:select id, status from orders where customer = :#${exchangeProperty.customer}
        - marshal:
            json: {}
```

> **Caution**
> The example takes the user from a header that the caller can choose. This is only good for a first try. In a real application, take it from the login.

-   The tool gets a copy of the calling exchange: its properties and variables, but not its body and headers. Nothing that the tool changes comes back, besides the result
    
-   `allowedRoles=finance` on a tool refuses all callers without this role. [Tool Security](others/ai-tool-security.md) shows how to set the roles, and how to use a policy
    
-   A tool that changes or deletes something needs more care than one that only reads. See [Governed AI Agents](../../manual/governed-ai-agents.md) for rules, limits and approval by a person
    

## Which Tools the Model Sees

`tags=orders,travel` on the calling side offers all tools that have one of these tags. A tool can also have several.

> **Warning**
> A tool **without** tags is offered together with every tag. So always set a tag, and give tools that change something their own.

-   Only offer what the task needs. With many tools, a question costs more, and the model takes the wrong one more often
    
-   With `searchable=true` on the tool, the model only sees it after it searched for it. The calling side must have `toolSearch=true`. This is for applications with dozens of tools. It is not a protection
    
-   Two tools of one tag cannot have the same name
    

## Hints for MCP Clients

An application such as Claude can ask the user before it calls a tool that deletes something. Tell it what your tool does:

**Java**

```java
from("ai-tool:deleteOrder?tags=orders&description=Deletes an order"
    + "&title=Delete order&destructiveHint=true"
    + "&parameter.orderId=integer")
    .to("direct:delete");
```

**XML**

```xml
<route>
  <from uri="ai-tool:deleteOrder?tags=orders&amp;
             description=Deletes an order&amp;title=Delete order&amp;
             destructiveHint=true&amp;parameter.orderId=integer"/>
  <to uri="direct:delete"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-tool:deleteOrder
      parameters:
        tags: orders
        description: Deletes an order
        title: Delete order
        destructiveHint: true
        parameter.orderId: integer
      steps:
        - to:
            uri: direct:delete
```

 
| Option | Tells the client |
| --- | --- |
| `title` | A name to show to people |
| `readOnlyHint` | The tool only reads |
| `destructiveHint` | It can destroy something |
| `idempotentHint` | To call it twice does the same as once |
| `openWorldHint` | It talks to systems outside your application |
| `returnDirect` | The result is the answer, without another call of the model. The OpenAI component also does this |

Without a hint, the client assumes the worst. These are only hints. A client can ignore them, so they do not protect anything.

## Which Call Is It

For a log, or to do the work only once, the tool route gets these headers when the caller knows them:

  
| Called by | `CamelAiToolCallId` | `CamelAiToolConversationId` |
| --- | --- | --- |
| OpenAI | Yes | Only with the Responses API |
| LangChain4j Agent | Yes | When the agent has a memory |
| Spring AI Chat | No | When the caller sets `CamelSpringAiChatConversationId` |
| MCP Server | No | No |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AI Tool endpoint is configured using URI syntax:

```
ai-tool:toolName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **toolName** (consumer) | **Required** The name of the tool, which the model sees and uses to call it, and which MCP clients see in tools/list. It must not contain a slash. A route whose tool name is already registered under one of its tags, or in the pool of tools without tags, fails to start. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **argSchema** (consumer) | The JSON Schema of the tool input, inline or loaded from a resource such as classpath:schema.json or file:schema.json, for input that the parameter options cannot describe, such as nested objects, arrays and oneOf. The root must be an object schema with at least one property, and the route receives each top-level argument as a header. When the schema does not set additionalProperties, Camel adds additionalProperties: false, so a client that validates the input (such as the MCP server) refuses an undeclared argument. Cannot be combined with the parameter options. |  | String |
| **argumentsAsBody** (consumer) | Whether the route also receives the arguments of the call as a JSON object in the message body, as a String. The body holds the same arguments as the headers, so undeclared arguments and names that start with camel are left out. When false, the route starts without a body. | false | boolean |
| **description** (consumer) | The description of what the tool does, which the model reads as is to decide when to call the tool, and which MCP clients see in tools/list. If not set or blank, the tool name is used. |  | String |
| **destructiveHint** (consumer) | MCP hint that the tool may perform destructive or irreversible updates. Advisory for MCP clients; not enforced by Camel. |  | Boolean |
| **idempotentHint** (consumer) | MCP hint that repeating the tool call with the same arguments has no additional effect. Advisory for MCP clients; not enforced by Camel. |  | Boolean |
| **openWorldHint** (consumer) | MCP hint that the tool interacts with external systems outside the application’s control. Advisory for MCP clients; not enforced by Camel. |  | Boolean |
| **outputParameters** (consumer) | The fields of the structured output of the tool, set as outputParameter.NAME=TYPE, outputParameter.NAME.description=TEXT, outputParameter.NAME.required=true or false and outputParameter.NAME.enum=VALUE1,VALUE2, from which Camel builds the output JSON Schema that MCP clients see in tools/list. TYPE is string, integer, number or boolean, and string when not set or not known (a TYPE that is not known is logged at WARN). The outputParameter options of the endpoint are added to those set on the component, as for the parameter options. When set, the route must reply with a JSON body, which the MCP server returns as structured content. Cannot be combined with outputSchema. This is a multi-value option with prefix: outputParameter. |  | Map |
| **outputSchema** (consumer) | The JSON Schema of the structured output of the tool, inline or loaded from a resource such as classpath:result.json, which MCP clients see in tools/list. When set, the route must reply with a JSON body, which the MCP server returns as structured content. Cannot be combined with the outputParameter options. |  | String |
| **parameters** (consumer) | The input parameters of the tool, set as parameter.NAME=TYPE, parameter.NAME.description=TEXT, parameter.NAME.required=true or false and parameter.NAME.enum=VALUE1,VALUE2, from which Camel builds the JSON Schema of the tool input. TYPE is string, integer, number or boolean, and string when not set or not known (a TYPE that is not known is logged at WARN). The parameters set on the component are the parameters of every tool, and the parameter options of the endpoint are added to them. The route receives each argument as a header named NAME, and a call without a required argument is refused before the route runs. Cannot be combined with argSchema. This is a multi-value option with prefix: parameter. |  | Map |
| **readOnlyHint** (consumer) | MCP hint that the tool only reads data and does not modify state. Advisory for MCP clients; not enforced by Camel. |  | Boolean |
| **returnDirect** (consumer) | Whether the openai producer ends its tool loop with the result of this tool as the reply, without sending the result back to the model. It does so only when every tool that the model called in that turn sets returnDirect. The other AI producers ignore it, and some MCP server engines publish it to clients as a tool annotation. |  | Boolean |
| **schemaValidationEnabled** (consumer) | Whether to validate tool arguments and structured results against their declared JSON Schemas. | true | Boolean |
| **searchable** (consumer) | When true, this route tool is eligible for tool search and is omitted from the initial model request while the producer has tool search enabled. When false, the tool stays directly visible to the model. Searchability is a visibility policy, not an authorization policy, and has no effect when tool search is disabled. | false | boolean |
| **tags** (consumer) | A comma-separated list of tags to register the tool under. An AI producer (such as openai, langchain4j-agent or spring-ai-chat) offers the model the tools of the tags in its own tags option, and the MCP server exposes the tools whose tags match its tag patterns. Without tags, the tool goes into a default pool that is added to every tag a producer selects, and that the MCP server never exposes. |  | String |
| **title** (consumer) | The human-readable title of the tool, which MCP clients can show in tools/list instead of the name. The AI producers do not send it to the model. If not set, the tool has no title. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **allowedRoles** (security) | Comma-separated list of the roles a caller needs to call the tool, for example finance,controlling. Any one of them is enough unless allRolesRequired is set. The roles are checked before the route runs, against the caller’s roles in the exchange property CamelAiToolSecurityPrincipalRoles: a call without that property is refused. A value that is set but names no role refuses every call. Set it on the component as the default of every tool route, or per endpoint to replace it. |  | String |
| **allRolesRequired** (security) | Whether the caller needs all the roles in allowedRoles, rather than any one of them. Has no effect when allowedRoles is not set. | false | boolean |
| **authorizationPolicy** (security) | Reference to an org.apache.camel.spi.AuthorizationPolicy used to authorize tool calls before the route runs. Set it on the component to guard every tool route by construction, or per endpoint to override. The policy authorizes on trustworthy input only: the tool name comes from the route (never from model output), and the caller identity is carried as an exchange property set before the agent ran (for example by camel-spiffe or camel-keycloak), which the model cannot set. Authorize on exchange properties or validated tokens only, never on message headers (on a tool route the headers carry the model-controlled tool arguments). A denied call surfaces to the model as a short refusal rather than a stack trace. |  | AuthorizationPolicy |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ai-tool.`

All 21 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **argSchema** (consumer) | The JSON Schema of the tool input, inline or loaded from a resource such as classpath:schema.json or file:schema.json, for input that the parameter options cannot describe, such as nested objects, arrays and oneOf. The root must be an object schema with at least one property, and the route receives each top-level argument as a header. When the schema does not set additionalProperties, Camel adds additionalProperties: false, so a client that validates the input (such as the MCP server) refuses an undeclared argument. Cannot be combined with the parameter options. |  | String |
| **argumentsAsBody** (consumer) | Whether the route also receives the arguments of the call as a JSON object in the message body, as a String. The body holds the same arguments as the headers, so undeclared arguments and names that start with camel are left out. When false, the route starts without a body. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configuration** (consumer) | The configuration that every endpoint starts from. The endpoint copies it, and the options of the endpoint URI replace its values. Setting it merges: the options already set on the component win over the values of the given configuration, so the result does not depend on the order they are bound in (such as from camel.component.ai-tool.\* properties), and an option such as authorizationPolicy is never dropped. |  | AiToolConfiguration |
| **description** (consumer) | The description of what the tool does, which the model reads as is to decide when to call the tool, and which MCP clients see in tools/list. If not set or blank, the tool name is used. |  | String |
| **destructiveHint** (consumer) | MCP hint that the tool may perform destructive or irreversible updates. Advisory for MCP clients; not enforced by Camel. |  | Boolean |
| **idempotentHint** (consumer) | MCP hint that repeating the tool call with the same arguments has no additional effect. Advisory for MCP clients; not enforced by Camel. |  | Boolean |
| **openWorldHint** (consumer) | MCP hint that the tool interacts with external systems outside the application’s control. Advisory for MCP clients; not enforced by Camel. |  | Boolean |
| **outputParameters** (consumer) | The fields of the structured output of the tool, set as outputParameter.NAME=TYPE, outputParameter.NAME.description=TEXT, outputParameter.NAME.required=true or false and outputParameter.NAME.enum=VALUE1,VALUE2, from which Camel builds the output JSON Schema that MCP clients see in tools/list. TYPE is string, integer, number or boolean, and string when not set or not known (a TYPE that is not known is logged at WARN). The outputParameter options of the endpoint are added to those set on the component, as for the parameter options. When set, the route must reply with a JSON body, which the MCP server returns as structured content. Cannot be combined with outputSchema. This is a multi-value option with prefix: outputParameter. |  | Map |
| **outputSchema** (consumer) | The JSON Schema of the structured output of the tool, inline or loaded from a resource such as classpath:result.json, which MCP clients see in tools/list. When set, the route must reply with a JSON body, which the MCP server returns as structured content. Cannot be combined with the outputParameter options. |  | String |
| **parameters** (consumer) | The input parameters of the tool, set as parameter.NAME=TYPE, parameter.NAME.description=TEXT, parameter.NAME.required=true or false and parameter.NAME.enum=VALUE1,VALUE2, from which Camel builds the JSON Schema of the tool input. TYPE is string, integer, number or boolean, and string when not set or not known (a TYPE that is not known is logged at WARN). The parameters set on the component are the parameters of every tool, and the parameter options of the endpoint are added to them. The route receives each argument as a header named NAME, and a call without a required argument is refused before the route runs. Cannot be combined with argSchema. This is a multi-value option with prefix: parameter. |  | Map |
| **readOnlyHint** (consumer) | MCP hint that the tool only reads data and does not modify state. Advisory for MCP clients; not enforced by Camel. |  | Boolean |
| **returnDirect** (consumer) | Whether the openai producer ends its tool loop with the result of this tool as the reply, without sending the result back to the model. It does so only when every tool that the model called in that turn sets returnDirect. The other AI producers ignore it, and some MCP server engines publish it to clients as a tool annotation. |  | Boolean |
| **schemaValidationEnabled** (consumer) | Whether to validate tool arguments and structured results against their declared JSON Schemas. | true | Boolean |
| **searchable** (consumer) | When true, this route tool is eligible for tool search and is omitted from the initial model request while the producer has tool search enabled. When false, the tool stays directly visible to the model. Searchability is a visibility policy, not an authorization policy, and has no effect when tool search is disabled. | false | boolean |
| **tags** (consumer) | A comma-separated list of tags to register the tool under. An AI producer (such as openai, langchain4j-agent or spring-ai-chat) offers the model the tools of the tags in its own tags option, and the MCP server exposes the tools whose tags match its tag patterns. Without tags, the tool goes into a default pool that is added to every tag a producer selects, and that the MCP server never exposes. |  | String |
| **title** (consumer) | The human-readable title of the tool, which MCP clients can show in tools/list instead of the name. The AI producers do not send it to the model. If not set, the tool has no title. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **allowedRoles** (security) | Comma-separated list of the roles a caller needs to call the tool, for example finance,controlling. Any one of them is enough unless allRolesRequired is set. The roles are checked before the route runs, against the caller’s roles in the exchange property CamelAiToolSecurityPrincipalRoles: a call without that property is refused. A value that is set but names no role refuses every call. Set it on the component as the default of every tool route, or per endpoint to replace it. |  | String |
| **allRolesRequired** (security) | Whether the caller needs all the roles in allowedRoles, rather than any one of them. Has no effect when allowedRoles is not set. | false | boolean |
| **authorizationPolicy** (security) | Reference to an org.apache.camel.spi.AuthorizationPolicy used to authorize tool calls before the route runs. Set it on the component to guard every tool route by construction, or per endpoint to override. The policy authorizes on trustworthy input only: the tool name comes from the route (never from model output), and the caller identity is carried as an exchange property set before the agent ran (for example by camel-spiffe or camel-keycloak), which the model cannot set. Authorize on exchange properties or validated tokens only, never on message headers (on a tool route the headers carry the model-controlled tool arguments). A denied call surfaces to the model as a short refusal rather than a stack trace. |  | AuthorizationPolicy |

## Message Headers

The AI Tool component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAiToolCallId** (consumer) Constant: [`TOOL_CALL_ID`](https://javadoc.io/doc/org.apache.camel/camel-ai-tool/latest/org/apache/camel/component/ai/tool/AiToolConstants.html#TOOL_CALL_ID) | The tool invocation identifier supplied by the calling framework. Set when an in-process producer (such as openai or langchain4j-agent) calls the tool. Absent when the framework does not supply one, such as for a call over MCP, where the bridge has no tool call id. |  | String |
| **CamelAiToolConversationId** (consumer) Constant: [`CONVERSATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-ai-tool/latest/org/apache/camel/component/ai/tool/AiToolConstants.html#CONVERSATION_ID) | The conversation identifier supplied by the calling framework. Absent when the framework does not supply one. |  | String |

## Message Body

The message body at each side of the AI Tool component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | No body: each argument of the tool call is a header named as its parameter, a Map or a List for a nested JSON value. Undeclared arguments and names starting with camel are dropped. With argumentsAsBody=true the body is also set: the same arguments as a JSON object, as a String.
-   With `argumentsAsBody=true`: `text` (`java.lang.String`)
    

Not known when `argumentsAsBody` is set.

 |
| **Consumer reply** | `any` | The tool result, as text: the body converted to a String, so a Map, a List or a POJO is sent as its toString(): marshal it to JSON first. No body gives No result. With outputSchema or outputParameter.NAME options the body must be JSON: a JSON String, a Map, a List, a number or a boolean, and bytes, a stream or another object fail the call.

Not known when `outputSchema` or `outputParameters` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).