# JSON Schema Validator

**Since Camel 2.20**

**Only producer is supported**

The JSON Schema Validator component validates the JSON in the message body against JSON Schemas v4, v6, v7, v2019-09 draft and v2020-12(partial) using the NetworkNT JSON Schema library ([https://github.com/networknt/json-schema-validator](https://github.com/networknt/json-schema-validator)).

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-json-validator</artifactId>
    <version>x.y.z</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

json-validator:resourceUri\[?options\]

Where **resourceUri** is some URL to a local resource on the classpath or a full URL to a remote resource or resource on the file system which contains the JSON Schema to validate against.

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

The JSON Schema Validator component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **contentCache** (producer) | The contentCache value that the component sets on each endpoint that it creates. If true, the endpoint loads the schema on the first message and keeps it; the JMX operation clearContentCache makes the endpoint load the schema again on the next message. If false, the endpoint loads the schema for each message, so a changed schema is used. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **useDefaultObjectMapper** (producer) | Whether the endpoints use the Jackson 3 (tools.jackson) ObjectMapper of the registry to parse the JSON to validate, when the registry holds exactly one. The objectMapper option takes precedence. If no mapper is found, the endpoint creates one with the Jackson 2 defaults. | true | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **objectMapper** (advanced) | The id of a Jackson 3 (tools.jackson) ObjectMapper in the registry that the endpoints use to parse the JSON to validate. Takes precedence over useDefaultObjectMapper. Creating an endpoint fails when the registry has no ObjectMapper with this id. |  | String |

## Endpoint Options

The JSON Schema Validator endpoint is configured using URI syntax:

json-validator:resourceUri

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **resourceUri** (producer) | **Required** Path to the resource. You can prefix with: classpath, file, http, ref, or bean. classpath, file and http load the resource using these protocols (classpath is default). ref will lookup the resource in the registry. bean will call a method on a bean to be used as the resource. For bean you can specify the method name after dot, eg bean:myBean.myMethod. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **contentCache** (producer) | Sets whether to use resource content cache or not. | true | boolean |
| **failOnNullBody** (producer) | Whether to fail with a NoJsonBodyValidationException when the message has no body. If false, a message without a body is not validated and continues unchanged. Not used with headerName, where failOnNullHeader applies instead. | true | boolean |
| **failOnNullHeader** (producer) | Whether to fail with a NoJsonHeaderValidationException when the header of the headerName option is missing or null. If false, the message is then not validated and continues unchanged. Only used with headerName. | true | boolean |
| **headerName** (producer) | The name of the header that holds the JSON to validate, in place of the message body. If not set, the message body is validated. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **disabledDeserializationFeatures** (advanced) | Comma-separated list of Jackson 3 DeserializationFeature names to disable on a copy of the ObjectMapper that parses the JSON to validate. An unknown name fails the start of the endpoint. The schema itself is parsed with a separate mapper. |  | String |
| **enabledDeserializationFeatures** (advanced) | Comma-separated list of Jackson 3 DeserializationFeature names, such as FAIL\_ON\_TRAILING\_TOKENS, to enable on a copy of the ObjectMapper that parses the JSON to validate. An unknown name fails the start of the endpoint. The schema itself is parsed with a separate mapper. |  | String |
| **errorHandler** (advanced) | A custom JsonValidatorErrorHandler that receives the schema validation errors, or the exception when the JSON cannot be read or parsed. The default handler throws a JsonValidationException. A handler that does not throw lets the message continue. |  | JsonValidatorErrorHandler |
| **objectMapper** (advanced) | The Jackson 3 (tools.jackson) ObjectMapper that parses the JSON to validate. If not set, the objectMapper and useDefaultObjectMapper options of the component decide, and otherwise the endpoint creates a mapper with the Jackson 2 defaults. |  | ObjectMapper |
| **uriSchemaLoader** (advanced) | A custom JsonUriSchemaLoader that creates the schema from the resourceUri, for example to add custom formats or keywords. The default loader takes the JSON Schema version from the $schema property of the schema, and uses draft 2019-09 when $schema is missing or unknown. |  | JsonUriSchemaLoader |

## Message Body

The message body at each side of the JSON Schema Validator component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file`, as json | The JSON to validate: text, bytes, a stream or a file. A Map, a POJO or no body fails: marshal it first; with headerName the header is validated instead.
-   With `failOnNullBody=false`: `null`, `text`, `bytes`, `stream` or `file`
    

Not known when `headerName` is set.

 |
| **Producer output** | `unchanged` | Unchanged: JSON that does not match the schema, or text that is not JSON, fails with a JsonValidationException. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Example

Assuming we have the following JSON Schema:

**myschema.json**

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "definitions": {},
  "id": "my-schema",
  "properties": {
    "id": {
      "default": 1,
      "description": "An explanation about the purpose of this instance.",
      "id": "/properties/id",
      "title": "The id schema",
      "type": "integer"
    },
    "name": {
      "default": "A green door",
      "description": "An explanation about the purpose of this instance.",
      "id": "/properties/name",
      "title": "The name schema",
      "type": "string"
    },
    "price": {
      "default": 12.5,
      "description": "An explanation about the purpose of this instance.",
      "id": "/properties/price",
      "title": "The price schema",
      "type": "number"
    }
  },
  "required": [
    "name",
    "id",
    "price"
  ],
  "type": "object"
}
```

We can validate incoming JSON with the following Camel route, where `myschema.json` is loaded from the classpath.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("json-validator:myschema.json")
    .to("mock:end");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="json-validator:myschema.json"/>
  <to uri="mock:end"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: json-validator:myschema.json
        - to:
            uri: mock:end
```

If you use the default schema loader, it will try to determine the schema version from the $schema property and instruct the [validator](https://github.com/networknt) appropriately. If it can’t find (or doesn’t recognize) the $schema property, it will assume your schema is version [2019-09](https://json-schema.org/specification-links.html#draft-2019-09-formerly-known-as-draft-8).

If your schema is local to your application (e.g. a classpath location as opposed to URL), your schema can also contain `$ref` links to a relative subschema in the classpath. Per the JSON schema spec, your schema must not have an $id identifier property for this to work properly. See the [unit test](https://github.com/apache/camel/blob/main/components/camel-json-validator/src/test/java/org/apache/camel/component/jsonvalidator/LocalRefSchemaTest.java) and [schema](https://github.com/apache/camel/blob/main/components/camel-json-validator/src/test/resources/org/apache/camel/component/jsonvalidator/Order.json) for an example.

### Custom schema loader

The `uriSchemaLoader` option takes a custom `JsonUriSchemaLoader`, which creates the schema from the endpoint path. Use one to configure the `SchemaRegistry` of the JSON Schema Validator (version 3) yourself.

For example, schemas with an `$id` resolve each `$ref` against that `$id`, so `"$ref": "customer.json"` in a schema with the `$id` `[https://example.com/schemas/order.json](https://example.com/schemas/order.json)` points to `[https://example.com/schemas/customer.json](https://example.com/schemas/customer.json)`. The loader below maps that prefix to the `schemas` folder on the classpath, so the schemas are not downloaded:

```java
import com.networknt.schema.Schema;
import com.networknt.schema.SchemaLocation;
import com.networknt.schema.SchemaRegistry;
import com.networknt.schema.SpecificationVersion;
import org.apache.camel.CamelContext;
import org.apache.camel.component.jsonvalidator.JsonUriSchemaLoader;

public class ClasspathSchemaLoader implements JsonUriSchemaLoader {

    @Override
    public Schema createSchema(CamelContext camelContext, String schemaUri) throws Exception {
        SchemaRegistry registry = SchemaRegistry.withDefaultDialect(SpecificationVersion.DRAFT_2020_12,
                builder -> builder.schemaIdResolvers(resolvers -> resolvers
                        .mapPrefix("https://example.com/schemas/", "classpath:schemas/")));
        return registry.getSchema(SchemaLocation.of(schemaUri));
    }
}
```

Bind the loader as a bean named `classpathSchemaLoader`, and use the `$id` of the root schema as the endpoint path:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("json-validator:https://example.com/schemas/order.json?uriSchemaLoader=#classpathSchemaLoader")
    .to("mock:end");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="json-validator:https://example.com/schemas/order.json?uriSchemaLoader=#classpathSchemaLoader"/>
  <to uri="mock:end"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: json-validator:https://example.com/schemas/order.json
            parameters:
              uriSchemaLoader: "#classpathSchemaLoader"
        - to:
            uri: mock:end
```

### Reading the validation errors

When the JSON is not valid, the endpoint throws a `JsonValidationException`. Its message lists all the errors, and `getErrors()` returns them as `com.networknt.schema.Error` objects. Each error has the location in the JSON (`getInstanceLocation()`) and a message (`getMessage()`).

The route below sends the errors to the `mock:invalid` endpoint in the `validationErrors` header:

```java
onException(JsonValidationException.class)
    .handled(true)
    .process(exchange -> {
        JsonValidationException cause
                = exchange.getProperty(Exchange.EXCEPTION_CAUGHT, JsonValidationException.class);
        List<String> messages = new ArrayList<>();
        for (Error error : cause.getErrors()) {
            messages.add(error.getInstanceLocation() + ": " + error.getMessage());
        }
        exchange.getMessage().setHeader("validationErrors", messages);
    })
    .to("mock:invalid");

from("direct:start")
    .to("json-validator:myschema.json")
    .to("mock:valid");
```

An entry of the header reads like `/customer: required property 'name' not found`.