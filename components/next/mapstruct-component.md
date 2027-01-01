# MapStruct

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The camel-mapstruct component is used for converting POJOs using [MapStruct](https://mapstruct.org/).

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_transforming_a_message) for transformations.

-   **Category**: Transformation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/mapstruct.md), [Quarkus](../../camel-quarkus/next/reference/extensions/mapstruct.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-mapstruct</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-mapstruct-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mapstruct</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-mapstruct` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
mapstruct:className[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (3) | [Component Options](#_generated_component) (4) | [Message Body](#_generated_body)

Where `className` is the fully qualified class name of the POJO to convert to.

## Usage

### Setting up MapStruct

The camel-mapstruct component must be configured with one or more package names for classpath scanning MapStruct _Mapper_ classes. This is necessary because the _Mapper_ classes are to be used for converting POJOs with MapStruct.

For example, to set up two packages, you can do the following:

_Java-only: configuring MapStruct mapper packages programmatically_

```java
MapstructComponent mc = context.getComponent("mapstruct", MapstructComponent.class);
mc.setMapperPackageName("com.foo.mapper,com.bar.mapper");
```

This can also be configured in `application.properties`:

```properties
camel.component.mapstruct.mapper-package-name = com.foo.mapper,com.bar.mapper
```

Camel will on startup scan these packages for classes which names ends with _Mapper_. These classes are then introspected to discover the mapping methods. These mapping methods are then registered into the Camel [Type Converter](../../manual/type-converter.md) registry. This means that you can also use type converter to convert the POJOs with MapStruct, such as:

**Java**

```java
from("direct:foo")
    .convertBodyTo(MyFooDto.class);
```

**XML**

```xml
<route>
  <from uri="direct:foo"/>
  <convertBodyTo type="MyFooDto"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:foo
      steps:
        - convertBodyTo:
            type: MyFooDto
```

Where `MyFooDto` is a POJO that MapStruct is able to convert to/from.

### Using the mapstruct endpoint

The same conversion can be a step of the route with the `mapstruct` endpoint, whose path is the fully qualified class name of the POJO to convert the message body to. This makes the mapping visible in the route, and with `mandatory=false` a body that no mapper can convert becomes null (no body) instead of failing:

**Java**

```java
from("direct:foo")
    .to("mapstruct:com.foo.MyFooDto")
    .to("direct:process");
```

**XML**

```xml
<route>
  <from uri="direct:foo"/>
  <to uri="mapstruct:com.foo.MyFooDto"/>
  <to uri="direct:process"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:foo
      steps:
        - to:
            uri: mapstruct:com.foo.MyFooDto
        - to:
            uri: direct:process
```

> **Note**
> Camel does not support mapper methods defined with a `void` return type such as those used with `@MappingTarget`.

> **Warning**
> If you define multiple mapping methods for the same from / to types, then the implementation chosen by Camel to do its type conversion is potentially non-deterministic.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The MapStruct endpoint is configured using URI syntax:

```
mapstruct:className
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **className** (producer) | **Required** The fully qualified class name of the type to convert the message body to. The class is loaded when the endpoint is created. The body is converted with the Camel type converters, which include a converter for each mapping method of the MapStruct mappers that the component found; a body that already is of this type is left as it is. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **mandatory** (producer) | Whether the message body must be converted. When true, a body that no type converter can convert to the className type fails the exchange with an InvalidPayloadException. When false, such a body is replaced with null. A null body is never converted. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.mapstruct.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **mapperPackageName** (producer) | **Required** The packages (separated by comma, sub packages included) that Camel scans on startup for MapStruct mappers: only the interfaces and abstract classes whose name ends with Mapper are used. For each one, Camel gets the generated implementation with Mappers.getMapper and registers every public mapping method with one parameter and a non-primitive return type as a Camel type converter from the parameter type to the return type. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **mapStructConverter** (advanced) | **Autowired** A custom MapStructMapperFinder that finds the MapStruct mappers and registers their mapping methods as Camel type converters, for example for a runtime where classpath scanning does not work. When set, the component does not create the default finder, and passes the mapperPackageName option on to the custom finder when it has no package name of its own. |  | MapStructMapperFinder |

## Message Body

The message body at each side of the MapStruct component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` or `null` | A POJO that a mapper of the mapperPackageName packages maps to the className type; a body of that type already is left as it is. Any other body fails with an InvalidPayloadException, unless mandatory is false. |
| **Producer output** | `pojo` or `null` | The object of the className type the mapper returns, or null when there is no body. With mandatory=false, a body that no mapper converts becomes null.
With `className` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).