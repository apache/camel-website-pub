# MapStruct

**Since Camel 3.19**

**Only producer is supported**

The camel-mapstruct component is used for converting POJOs using [MapStruct](https://mapstruct.org/).

## URI format

mapstruct:className\[?options\]

Where `className` is the fully qualified class name of the POJO to convert to.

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

The MapStruct component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **mapperPackageName** (producer) | **Required** The packages (separated by comma, sub packages included) that Camel scans on startup for MapStruct mappers: only the interfaces and abstract classes whose name ends with Mapper are used. For each one, Camel gets the generated implementation with Mappers.getMapper and registers every public mapping method with one parameter and a non-primitive return type as a Camel type converter from the parameter type to the return type. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **mapStructConverter** (advanced) | **Autowired** A custom MapStructMapperFinder that finds the MapStruct mappers and registers their mapping methods as Camel type converters, for example for a runtime where classpath scanning does not work. When set, the component does not create the default finder, and passes the mapperPackageName option on to the custom finder when it has no package name of its own. |  | MapStructMapperFinder |

## Endpoint Options

The MapStruct endpoint is configured using URI syntax:

mapstruct:className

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

## Message Body

The message body at each side of the MapStruct component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` or `null` | A POJO that a mapper of the mapperPackageName packages maps to the className type; a body of that type already is left as it is. Any other body fails with an InvalidPayloadException, unless mandatory is false. |
| **Producer output** | `pojo` or `null` | The object of the className type the mapper returns, or null when there is no body. With mandatory=false, a body that no mapper converts becomes null.
With `className` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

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

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:foo")
    .convertBodyTo(MyFooDto.class);
```

```xml
<route>
  <from uri="direct:foo"/>
  <convertBodyTo type="MyFooDto"/>
</route>
```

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

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:foo")
    .to("mapstruct:com.foo.MyFooDto")
    .to("direct:process");
```

```xml
<route>
  <from uri="direct:foo"/>
  <to uri="mapstruct:com.foo.MyFooDto"/>
  <to uri="direct:process"/>
</route>
```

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