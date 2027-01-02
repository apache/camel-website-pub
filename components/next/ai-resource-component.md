# AI Resource

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Give AI applications something to read, such as a price list, a report or a configuration. They find it through the [MCP Server](others/mcp-server.md), and the user or the application decides to open it. When the _model_ should decide, or when something is done, use an [AI Tool](ai-tool-component.md).

-   **Category**: AI
-   **Use it as**: Consumer only (`from`)
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ai-resource.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ai-resource.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ai-resource</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ai-resource-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ai-resource</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ai-resource` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (10) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

This route gives the file `prices.json` to clients:

**Java**

```java
from("ai-resource:prices?tags=shop&resourceUri=shop:///prices"
    + "&mimeType=application/json&description=The price list")
    .pollEnrich("file:data?fileName=prices.json&noop=true&idempotent=false", 5000);
```

**XML**

```xml
<route>
  <from uri="ai-resource:prices?tags=shop&amp;resourceUri=shop:///prices&amp;
             mimeType=application/json&amp;description=The price list"/>
  <pollEnrich timeout="5000">
    <constant>file:data?fileName=prices.json&amp;noop=true&amp;idempotent=false</constant>
  </pollEnrich>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-resource:prices
      parameters:
        tags: shop
        resourceUri: shop:///prices
        mimeType: application/json
        description: The price list
      steps:
        - pollEnrich:
            timeout: 5000
            expression:
              constant:
                expression: "file:data?fileName=prices.json&noop=true&idempotent=false"
```

```properties
camel.server.mcp-enabled = true
camel.server.mcp-tags = shop
```

-   The route runs each time that a client reads, and its body is the content
    
-   You choose the address in `resourceUri`. It does not need to exist anywhere, but must be unique
    
-   **Always set a `timeout` for `pollEnrich`**. Without it, the route waits forever when the file is missing
    
-   `idempotent=false` is needed to read the same file again
    
-   A resource without `tags` is never shown to clients
    

## One Route for Many Addresses

With `uriTemplate`, a part of the address is free. Here, a client can read `shop:///orders/42`:

**Java**

```java
from("ai-resource:order?tags=shop&uriTemplate=shop:///orders/{id}"
    + "&mimeType=text/plain")
    .choice()
        .when(simple("${header[CamelAiResourceTemplateVariable.id]} regex '[0-9]{1,8}'"))
            .setBody(simple("Order ${header[CamelAiResourceTemplateVariable.id]} is on its way"))
        .otherwise()
            .setBody(constant("There is no such order"))
    .end();
```

**XML**

```xml
<route>
  <from uri="ai-resource:order?tags=shop&amp;
             uriTemplate=shop:///orders/{id}&amp;mimeType=text/plain"/>
  <choice>
    <when>
      <simple>${header[CamelAiResourceTemplateVariable.id]} regex '[0-9]{1,8}'</simple>
      <setBody>
        <simple>Order ${header[CamelAiResourceTemplateVariable.id]} is on its way</simple>
      </setBody>
    </when>
    <otherwise>
      <setBody>
        <constant>There is no such order</constant>
      </setBody>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-resource:order
      parameters:
        tags: shop
        uriTemplate: shop:///orders/{id}
        mimeType: text/plain
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header[CamelAiResourceTemplateVariable.id]} regex '[0-9]{1,8}'"
                steps:
                  - setBody:
                      expression:
                        simple:
                          expression: "Order ${header[CamelAiResourceTemplateVariable.id]} is on its way"
            otherwise:
              steps:
                - setBody:
                    expression:
                      constant:
                        expression: There is no such order
```

-   **The value is what the client sent.** Check it, as in the example, before you use it for a file name, a query or an address
    
-   It is not decoded, so a space is `%20`. The whole address is in the header `CamelAiResourceUri`
    
-   A variable stands for a whole part between two `/`. A value with `..` does not match
    
-   When a fixed `resourceUri` fits too, it wins. Two templates that fit to the same address stop the start
    

## Pictures, PDF and Other Files

The `mimeType` says what the content is. Text types, such as `text/plain`, JSON, XML and YAML, go as text. All others go as bytes:

**Java**

```java
from("ai-resource:report?tags=shop&resourceUri=shop:///report"
    + "&mimeType=application/pdf"
    + "&description=The sales report of this month")
    .to("aws2-s3:reports?keyName=latest.pdf&operation=getObject");
```

**XML**

```xml
<route>
  <from uri="ai-resource:report?tags=shop&amp;resourceUri=shop:///report&amp;
             mimeType=application/pdf&amp;
             description=The sales report of this month"/>
  <to uri="aws2-s3:reports?keyName=latest.pdf&amp;operation=getObject"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-resource:report
      parameters:
        tags: shop
        resourceUri: shop:///report
        mimeType: application/pdf
        description: The sales report of this month
      steps:
        - to:
            uri: aws2-s3:reports
            parameters:
              keyName: latest.pdf
              operation: getObject
```

## Good to Know

-   When the client has logged in, the exchange properties `CamelAiToolSecurityPrincipalName` and `CamelAiToolSecurityPrincipalRoles` tell who it is. Look only there, and never at a value of the client. To refuse, throw an exception. See [Who Is the Caller](others/mcp-server-security.md#_who_is_the_caller)
    
-   When the route fails, the client gets a general error. The reason is in your log
    
-   After 20 seconds, the client gets an error. Change it with `camel.server.mcp-resource-timeout`
    
-   When the route starts or stops, connected clients are told that the list has changed
    
-   The content goes to the model. Text from outside can try to give the model orders
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AI Resource endpoint is configured using URI syntax:

```
ai-resource:resourceName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **resourceName** (consumer) | **Required** The name of the resource, which MCP clients see in resources/list, or in resources/templates/list for a uriTemplate. It must not contain a slash. It is also the description when description is not set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **description** (consumer) | The description of what the resource contains, which MCP clients see in resources/list, or in resources/templates/list for a uriTemplate. If not set or blank, the resource name is used. |  | String |
| **mimeType** (consumer) | The MIME type of the content, which MCP clients see in the resource listing and in the read result. It also decides how the message body is converted: a text type (text/\*, a +json, +xml or +yaml suffix, or application/json, xml, yaml, x-yaml, javascript, ecmascript, sql, graphql or x-www-form-urlencoded; parameters such as charset are ignored) is converted to a String and returned as text, and any other type is converted to a byte\[\] and returned as a Base64 blob. A blank value means text/plain. | text/plain | String |
| **resourceUri** (consumer) | The fixed URI that clients read the resource by, for example camel:///config/app.json. It must not contain \\{ or }: use uriTemplate for a URI with variables. Set either resourceUri or uriTemplate, not both. The route fails to start when another resource has the same URI under one of its tags, or in the default pool when it has no tags. The MCP server refuses to expose a second resource with a URI it already exposes. |  | String |
| **tags** (consumer) | A comma-separated list of tags to register the resource under. The MCP server exposes the resources whose tags match its tag patterns. Without tags, the resource goes into a default pool that the MCP server never exposes. |  | String |
| **title** (consumer) | The human-readable title of the resource, which MCP clients can show in the resource listing instead of the name. If not set or blank, the resource has no title. |  | String |
| **uriTemplate** (consumer) | A URI template (RFC 6570 level 1) for a family of resources, for example crm://customers/{id}. It needs a scheme, a path and at least one variable, and each variable must be a whole path segment; a query or fragment is not allowed. The route receives the URI that the client read in the CamelAiResourceUri header, and each variable in a CamelAiResourceTemplateVariable.NAME header. Set either uriTemplate or resourceUri, not both. The route fails to start when its template can match the same URI as the template of another route with tags. A URI that is also the resourceUri of a resource is read from that resource. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ai-resource.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configuration** (consumer) | The configuration that every endpoint starts from. The endpoint copies it, and the options of the endpoint URI replace its values. |  | AiResourceConfiguration |
| **description** (consumer) | The description of what the resource contains, which MCP clients see in resources/list, or in resources/templates/list for a uriTemplate. If not set or blank, the resource name is used. |  | String |
| **mimeType** (consumer) | The MIME type of the content, which MCP clients see in the resource listing and in the read result. It also decides how the message body is converted: a text type (text/\*, a +json, +xml or +yaml suffix, or application/json, xml, yaml, x-yaml, javascript, ecmascript, sql, graphql or x-www-form-urlencoded; parameters such as charset are ignored) is converted to a String and returned as text, and any other type is converted to a byte\[\] and returned as a Base64 blob. A blank value means text/plain. | text/plain | String |
| **resourceUri** (consumer) | The fixed URI that clients read the resource by, for example camel:///config/app.json. It must not contain \\{ or }: use uriTemplate for a URI with variables. Set either resourceUri or uriTemplate, not both. The route fails to start when another resource has the same URI under one of its tags, or in the default pool when it has no tags. The MCP server refuses to expose a second resource with a URI it already exposes. |  | String |
| **tags** (consumer) | A comma-separated list of tags to register the resource under. The MCP server exposes the resources whose tags match its tag patterns. Without tags, the resource goes into a default pool that the MCP server never exposes. |  | String |
| **title** (consumer) | The human-readable title of the resource, which MCP clients can show in the resource listing instead of the name. If not set or blank, the resource has no title. |  | String |
| **uriTemplate** (consumer) | A URI template (RFC 6570 level 1) for a family of resources, for example crm://customers/{id}. It needs a scheme, a path and at least one variable, and each variable must be a whole path segment; a query or fragment is not allowed. The route receives the URI that the client read in the CamelAiResourceUri header, and each variable in a CamelAiResourceTemplateVariable.NAME header. Set either uriTemplate or resourceUri, not both. The route fails to start when its template can match the same URI as the template of another route with tags. A URI that is also the resourceUri of a resource is read from that resource. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The AI Resource component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAiResourceUri** (consumer) Constant: [`RESOURCE_URI_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-ai-resource/latest/org/apache/camel/component/ai/resource/AiResource.html#RESOURCE_URI_HEADER) | The URI that the client read. Set only for a resource with a uriTemplate. It is untrusted client input. |  | String |
| **CamelAiResourceTemplateVariable.** (consumer) Constant: [`TEMPLATE_VARIABLE_HEADER_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-ai-resource/latest/org/apache/camel/component/ai/resource/AiResource.html#TEMPLATE_VARIABLE_HEADER_PREFIX) | The value of a variable of the uriTemplate, in a header named CamelAiResourceTemplateVariable. followed by the variable name, for example CamelAiResourceTemplateVariable.id. The value is the path segment as the client sent it, with its percent-encoding. It is untrusted client input: validate it before use. |  | String |

## Message Body

The message body at each side of the AI Resource component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | No request body is supplied. A template read carries the concrete requested URI and raw path-segment variables in the CamelAiResourceUri and CamelAiResourceTemplateVariable.\* headers. These values are untrusted client input and must be validated before use. |
| **Consumer reply** | `text`, `bytes`, `stream` or `file` | The content the route ends with: converted to a String when the mimeType is textual (the default text/plain, json, xml, yaml), else to a byte\[\] sent as a blob. A Map, a List or another object is sent as its toString as text and fails as a blob: marshal it first. No body is an error. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).