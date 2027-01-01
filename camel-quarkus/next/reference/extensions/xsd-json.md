# XSD JSON

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since4.0.0 Native since4.0.0

Unmarshal XML to JSON and marshal JSON to XML, driven by an XML Schema (an XSD, or the types of a WSDL), which gives the types, arrays, order and namespaces.

## What’s inside

-   [XSD JSON data format](../../../../components/next/dataformats/xsdJson-dataformat.md)
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-xsd-json)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-xsd-json</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Usage

### Schemas in native mode

When the `schema` option refers to the classpath, the schema must be included in the native image. This also applies to any schemas that it imports or includes. For example, in `application.properties`:

```properties
quarkus.native.resources.includes = schemas/*.wsdl,schemas/*.xsd
```

More information about selecting resources for inclusion in the native image can be found in the [native mode user guide](../../user-guide/native-mode.md#embedding-resource-in-native-executable).