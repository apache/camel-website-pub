# Camel REST DSL OpenApi Maven Plugin

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You have the OpenAPI specification of an API that you must build. This plugin generates the [Rest DSL](rest-dsl.md) for it, in Java, XML or YAML, so you only write the routes behind it.

## Do you need to generate code?

Often not. [Contract first](rest-dsl-openapi.md) reads the specification when the application starts: `rest().openApi("openapi.json")`. When the API changes, you replace the file.

Generate the code when you want to see each operation in the source, or to change it by hand.

## Example

Put the specification in `src/spec/openapi.json`, and add the plugin to the `pom.xml`:

```xml
<plugin>
  <groupId>org.apache.camel</groupId>
  <artifactId>camel-restdsl-openapi-plugin</artifactId>
  <version>${camel.version}</version>
  <executions>
    <execution>
      <goals>
        <goal>generate</goal>
      </goals>
      <configuration>
        <packageName>com.acme.api</packageName>
        <className>OrdersApi</className>
      </configuration>
    </execution>
  </executions>
</plugin>
```

`mvn compile` now generates the class, and compiles it with your own code. For a specification with the operations `getOrder` and `createOrder`, the result is:

**Java**

```java
restConfiguration().component("platform-http");

rest("/api")
    .get("/orders/{id}")
        .id("getOrder")
        .produces("application/json")
        .param()
            .name("id")
            .type(RestParamType.path)
            .dataType("string")
            .required(true)
        .endParam()
        .to("direct:getOrder");

rest("/api")
    .post("/orders")
        .id("createOrder")
        .consumes("application/json")
        .param()
            .name("body")
            .type(RestParamType.body)
            .required(true)
        .endParam()
        .to("direct:createOrder");
```

**XML**

```xml
<camel xmlns="http://camel.apache.org/schema/xml-io">
    <restConfiguration component="platform-http"/>
    <rest path="/api">
        <get id="getOrder" path="/orders/{id}" produces="application/json">
            <param name="id" type="path"/>
            <to uri="direct:getOrder"/>
        </get>
        <post consumes="application/json" id="createOrder" path="/orders">
            <param name="body" type="body"/>
            <to uri="direct:createOrder"/>
        </post>
    </rest>
</camel>
```

**YAML**

```yaml
- restConfiguration:
    component: "platform-http"
- rest:
    path: "/api"
    get:
    - id: "getOrder"
      path: "/orders/{id}"
      produces: "application/json"
      param:
      - name: "id"
        type: "path"
      to:
        uri: "direct:getOrder"
    post:
    - id: "createOrder"
      path: "/orders"
      consumes: "application/json"
      param:
      - name: "body"
        type: "body"
      to:
        uri: "direct:createOrder"
```

You write the routes `direct:getOrder` and `direct:createOrder`.

The generated Java class needs `jakarta.annotation:jakarta.annotation-api` to compile.

> **Important**
> Only OpenAPI 3 is supported. Version 2 (Swagger) is not.

## Goals

  
| Goal | Rest DSL in | Also generates classes for the schemas |
| --- | --- | --- |
| `generate` | Java | no |
| `generate-with-dto` | Java | yes |
| `generate-xml` | XML | no |
| `generate-xml-with-dto` | XML | yes |
| `generate-yaml` | YAML | no |
| `generate-yaml-with-dto` | YAML | yes |

All of them run in the `generate-sources` phase.

XML and YAML files go to the `target` directory, where the application does not find them. Set the directory, and a file name that ends with `.camel.yaml` or `.camel.xml`:

```xml
<execution>
  <goals>
    <goal>generate-yaml</goal>
  </goals>
  <configuration>
    <outputDirectory>${project.build.outputDirectory}/camel</outputDirectory>
    <fileName>orders-api.camel.yaml</fileName>
  </configuration>
</execution>
```

To generate once and then change the file by hand, use `src/main/resources/camel` as directory and run `mvn camel-restdsl-openapi:generate-yaml` yourself, without the `<goals>` in the `pom.xml`.

## Options

Set the options in the `<configuration>` of the `pom.xml`. They cannot be set with `-D` on the command line.

  
| Option | Default | Description |
| --- | --- | --- |
| `specificationUri` | `src/spec/openapi.json` | The specification, JSON or YAML: a file, an HTTP URL or a classpath resource. |
| `auth` |  | Headers to fetch a remote specification: `name:value`, URL-encoded, several with commas. |
| `filterOperation` |  | Only these operation ids, with commas. `*` is a wildcard, such as `find*`. |
| `destinationToSyntax` | `direct:${operationId}` | The endpoint that each operation calls. |
| `destinationGenerator` |  | A class that implements `org.apache.camel.generator.openapi.DestinationGenerator`, for endpoints that the option above cannot express. |
| `basePath` | from the specification | The base path of the API. |
| `restConfiguration` | `true` | Whether to generate the `restConfiguration` too. |
| `apiContextPath` |  | The path where the application serves the specification. Needs `restConfiguration`. |
| `clientRequestValidation` | `false` | Whether to turn [validation](rest-dsl-validation.md) of the requests on. |
| `skip` | `false` | Generate nothing. |
| `outputDirectory` | `generated-sources/restdsl-openapi` in the `target` directory | Where the file goes. |
| `className` | from the title, or `RestDslRoute` | Java only: the name of the class. |
| `packageName` | from the host, or `rest.dsl.generated` | Java only: the package. |
| `indent` | four spaces | Java only: the indentation. `\t` is a tab. |
| `fileName` | `camel-rest.xml` or `camel-rest.yaml` | XML and YAML only: the name of the file. |

## Classes for the schemas

The goals that end with `-with-dto` also run the `swagger-codegen-maven-plugin`. It generates a Java class for each schema of the specification, such as `Order`. The classes use annotations of Gson and Swagger:

```xml
<dependency>
  <groupId>com.google.code.gson</groupId>
  <artifactId>gson</artifactId>
  <version>2.13.2</version>
</dependency>
<dependency>
  <groupId>io.swagger.core.v3</groupId>
  <artifactId>swagger-annotations</artifactId>
  <version>2.2.38</version>
</dependency>
```

These goals have all options above, and:

  
| Option | Default | Description |
| --- | --- | --- |
| `modelPackage` | `io.swagger.client.model` | The package of the classes. |
| `modelOutput` | `generated-sources/openapi` in the `target` directory | Where the classes go. |
| `modelNamePrefix`, `modelNameSuffix` |  | Text before or after the name of each class. |
| `modelWithXml` | `false` | Whether to add XML annotations. |
| `configOptions` |  | A map of options for the `swagger-codegen-maven-plugin`. |
| `swaggerCodegenMavenPluginVersion` | `3.0.54` | The version of the `swagger-codegen-maven-plugin`. |

When you need more than this, run the [Swagger Codegen Maven Plugin](https://github.com/swagger-api/swagger-codegen/tree/3.0.0/modules/swagger-codegen-maven-plugin) yourself, next to the goal without DTO.