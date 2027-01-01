# YAML SnakeYAML

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

YAML is a Data Format to marshal and unmarshal Java objects to and from [YAML](http://www.yaml.org/).

For YAML to object marshalling, Camel provides integration with three popular YAML libraries:

-   The [SnakeYAML](https://bitbucket.org/snakeyaml/snakeyaml) library
    

Every library requires adding the special camel component (see "Dependency…​" paragraphs further down). By default Camel uses the SnakeYAML library.

-   **Category**: YAML
-   **Use it as**: `yaml` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/snakeyaml.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/snakeyaml.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-snakeyaml</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-snakeyaml-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-snakeyaml</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-snakeyaml` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (12) | [Message Body](#_generated_body)

## YAML Options

The YAML SnakeYAML dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **library** (common) | `SnakeYAML` | `Enum` | 
Which yaml library to use. By default it is SnakeYAML.

Enum values:

-   SnakeYAML
    





 |
| **unmarshalType** (common) |  | `String` | Class name of the java type to use when unmarshalling. |
| **constructor** (advanced) |  | `String` | BaseConstructor to construct incoming documents. |
| **representer** (advanced) |  | `String` | Representer to emit outgoing objects. |
| **dumperOptions** (advanced) |  | `String` | DumperOptions to configure outgoing objects. |
| **resolver** (advanced) |  | `String` | Resolver to detect implicit type. |
| **useApplicationContextClassLoader** (common) | `true` | `Boolean` | Use ApplicationContextClassLoader as custom ClassLoader. |
| **prettyFlow** (common) | `false` | `Boolean` | Force the emitter to produce a pretty YAML document when using the flow style. |
| **allowAnyType** (common) | `false` | `Boolean` | Allow any class to be un-marshaled. |
| **typeFilter** (advanced) |  | `String` | Set the types SnakeYAML is allowed to un-marshall. Multiple types can be separated by comma. |
| **maxAliasesForCollections** (advanced) | `50` | `Integer` | Set the maximum amount of aliases allowed for collections. |
| **allowRecursiveKeys** (advanced) | `false` | `Boolean` | Set whether recursive keys are allowed. |

## Message Body

The message body at each side of the YAML SnakeYAML data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `any` | A Map, a List or a POJO to write as YAML. |
| **Marshal output** | `stream`, as yaml | The YAML in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as yaml | 
 |
| **Unmarshal output** | `map` or `list` | A Map (LinkedHashMap) for a mapping, a List (ArrayList) for a sequence; a document that is a single value gives that value.

With `unmarshalType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

> **Warning**
> SnakeYAML can load any class from YAML definition which may lead to security breach so by default, SnakeYAML DataForma restrict the object it can load to standard Java objects like List or Long. If you want to load custom POJOs you need to add theirs type to SnakeYAML DataFormat type filter list. If your source is trusted, you can set the property allowAnyType to true so SnakeYAML DataForma won’t perform any filter on the types.

## Using YAML data format with the SnakeYAML library

-   Turn Object messages into yaml then send to MQSeries
    
    **Java**
    
    ```java
    from("activemq:My.Queue")
        .marshal().yaml()
        .to("mqseries:Another.Queue");
    ```
    
    **XML**
    
    ```xml
    <route>
      <from uri="activemq:My.Queue"/>
      <marshal><yaml/></marshal>
      <to uri="mqseries:Another.Queue"/>
    </route>
    ```
    
    **YAML DSL**
    
    ```yaml
    - route:
        from:
          uri: activemq:My.Queue
          steps:
            - marshal:
                yaml: {}
            - to:
                uri: mqseries:Another.Queue
    ```
    

_Java-only: selecting the SnakeYAML library explicitly_

```java
from("activemq:My.Queue")
  .marshal().yaml(YAMLLibrary.SnakeYAML)
  .to("mqseries:Another.Queue");
```

-   Restrict classes to be loaded from YAML
    

_Java-only: programmatic type filter configuration_

```java
// Creat a SnakeYAMLDataFormat instance
SnakeYAMLDataFormat yaml = new SnakeYAMLDataFormat();

// Restrict classes to be loaded from YAML
yaml.addTypeFilters(TypeFilters.types(MyPojo.class, MyOtherPojo.class));

from("activemq:My.Queue")
  .unmarshal(yaml)
  .to("mqseries:Another.Queue");
```

## Using YAML in the XML DSL

To use a data format in several routes, declare it once. This is done in the `dataFormats` XML tag:

_XML-only: data formats with type filters_

```xml
<dataFormats>
  <!--
    here we define a YAML data format with the id snake and that it should use
    the TestPojo as the class type when doing unmarshal. The unmarshalType
    is optional
  -->
  <yaml
    id="snake"
    library="SnakeYAML"
    unmarshalType="org.apache.camel.component.yaml.model.TestPojo"/>

  <!--
    here we define a YAML data format with the id snake-safe which restricts the
    classes to be loaded from YAML to TestPojo and those belonging to package
    com.mycompany (comma-separated names, wildcards or regular expressions)
  -->
  <yaml id="snake-safe" typeFilter="org.apache.camel.component.yaml.model.TestPojo,com.mycompany.*"/>
</dataFormats>
```

And then you can refer to those ids in the route:

**Java**

```java
from("direct:unmarshal")
    .unmarshal("snake")
    .to("mock:unmarshal");

from("direct:unmarshal-safe")
    .unmarshal("snake-safe")
    .to("mock:unmarshal-safe");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:unmarshal"/>
    <unmarshal>
      <custom ref="snake"/>
    </unmarshal>
    <to uri="mock:unmarshal"/>
  </route>
  <route>
    <from uri="direct:unmarshal-safe"/>
    <unmarshal>
      <custom ref="snake-safe"/>
    </unmarshal>
    <to uri="mock:unmarshal-safe"/>
  </route>
</routes>
```

**YAML DSL**

```yaml
- route:
    from:
      uri: direct:unmarshal
      steps:
        - unmarshal:
            custom:
              ref: snake
        - to:
            uri: mock:unmarshal
- route:
    from:
      uri: direct:unmarshal-safe
      steps:
        - unmarshal:
            custom:
              ref: snake-safe
        - to:
            uri: mock:unmarshal-safe
```