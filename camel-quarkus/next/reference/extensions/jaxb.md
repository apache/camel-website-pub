# JAXB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since1.0.0 Native since1.0.0

Unmarshal XML payloads to POJOs and back using JAXB2 XML marshalling standard

## What’s inside

-   [JAXB data format](../../../../components/next/dataformats/jaxb-dataformat.md)
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-jaxb)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jaxb</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Usage

### Native mode `ObjectFactory` instantiation of non-JAXB annotated classes

When performing JAXB marshal operations with a custom `ObjectFactory` to instantiate POJO classes that do not have JAXB annotations, you must register those POJO classes for reflection in order for them to be instantiated in native mode. E.g. via the `@RegisterForReflection` annotation or configuration property `quarkus.camel.native.reflection.include-patterns`.

Refer to the [Native mode](../../user-guide/native-mode.md#reflection) user guide for more information.

### Native mode `jaxb.index` files

When the `contextPath` of the JAXB data format refers to a package that has a `jaxb.index` file instead of an `ObjectFactory` class, the `jaxb.index` file must be embedded in the native executable. E.g. via the configuration property `quarkus.native.resources.includes`.

```properties
quarkus.native.resources.includes = org/acme/model/jaxb.index
```

Refer to the [Native mode](../../user-guide/native-mode.md#embedding-resource-in-native-executable) user guide for more information.