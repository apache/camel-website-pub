# FHIR JSon

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The FHIR-JSON Data Format leverages [HAPI-FHIR’s](https://github.com/jamesagnew/hapi-fhir/blob/master/hapi-fhir-base/src/main/java/ca/uhn/fhir/parser/JsonParser.java) JSON parser to parse to/from JSON format to/from a HAPI-FHIR’s `IBaseResource`.

-   **Category**: Health, JSON
-   **Use it as**: `fhirJson` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.21
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/fhir.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/fhir.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-fhir</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-fhir-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-fhir</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-fhir` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (18) | [Message Body](#_generated_body)

## FHIR JSON Format Options

The FHIR JSon dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **fhirVersion** (common) | `R4` | `Enum` | 
The version of FHIR to use. Possible values are: DSTU2, DSTU2\_HL7ORG, DSTU2\_1, DSTU3, R4, R5.

Enum values:

-   DSTU2
    
-   DSTU2\_HL7ORG
    
-   DSTU2\_1
    
-   DSTU3
    
-   R4
    
-   R5
    





 |
| **fhirContext** (advanced) |  | `String` | To use a custom fhir context. Reference to object of type ca.uhn.fhir.context.FhirContext. |
| **prettyPrint** (common) | `false` | `Boolean` | Sets the pretty print flag, meaning that the parser will encode resources with human-readable spacing and newlines between elements. |
| **parserErrorHandler** (advanced) |  | `String` | Registers an error handler which will be invoked when any parse errors are found. Reference to object of type ca.uhn.fhir.parser.IParserErrorHandler. |
| **parserOptions** (advanced) |  | `String` | Sets the parser options object which will be used to supply default options to newly created parsers. Reference to object of type ca.uhn.fhir.context.ParserOptions. |
| **preferTypes** (advanced) |  | `String` | If set (FQN class names), when parsing resources the parser will try to use the given types when possible. Multiple class names can be separated by comma. |
| **forceResourceId** (advanced) |  | `String` | When encoding, force this resource ID to be encoded as the resource ID. Reference to object of type org.hl7.fhir.instance.model.api.IIdType. |
| **serverBaseUrl** (advanced) |  | `String` | Sets the server’s base URL used by this parser. If a value is set, resource references will be turned into relative references if they are provided as absolute URLs but have a base matching the given base. |
| **omitResourceId** (advanced) | `false` | `Boolean` | If set to true (default is false) the ID of any resources being encoded will not be included in the output. This applies only to root resources, not to contained resources. |
| **encodeElementsAppliesToChildResourcesOnly** (advanced) | `false` | `Boolean` | If set to true (default is false), the values supplied to setEncodeElements will not be applied to the root resource (typically a Bundle), but will be applied to any sub-resources contained within it. |
| **encodeElements** (advanced) |  | `String` | If provided, specifies the elements which should be encoded, to the exclusion of all others. Multiple elements can be separated by comma. |
| **dontEncodeElements** (advanced) |  | `String` | If provided, specifies the elements which should NOT be encoded. Multiple elements can be separated by comma. |
| **stripVersionsFromReferences** (advanced) | `false` | `Boolean` | If set to true (which is the default), resource references containing a version will have the version removed when the resource is encoded. |
| **overrideResourceIdWithBundleEntryFullUrl** (advanced) | `false` | `Boolean` | If set to true (which is the default), the Bundle.entry.fullUrl will override the Bundle.entry.resource’s resource id if the fullUrl is defined. |
| **summaryMode** (advanced) | `false` | `Boolean` | If set to true (default is false) only elements marked by the FHIR specification as being summary elements will be included. |
| **suppressNarratives** (advanced) | `false` | `Boolean` | If set to true (default is false), narratives will not be included in the encoded values. |
| **dontStripVersionsFromReferencesAtPaths** (advanced) |  | `String` | If supplied value(s), any resource references at the specified paths will have their resource versions encoded instead of being automatically stripped during the encoding process. Multiple elements can be separated by comma. |
| **contentTypeHeader** (common) | `true` | `Boolean` | Whether the data format should set the Content-Type header with the type from the data format. For example application/xml for data formats marshalling to XML, or application/json for data formats marshalling to JSON. |

## Message Body

The message body at each side of the FHIR JSon data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `pojo` (`org.hl7.fhir.instance.model.api.IBaseResource`) | A HAPI FHIR resource of the fhirVersion, such as a Patient or a Bundle. Text fails: no type converter makes a resource of it. |
| **Marshal output** | `stream`, as json | The FHIR JSON in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as json | 
 |
| **Unmarshal output** | `pojo` (`org.hl7.fhir.instance.model.api.IBaseResource`) | The HAPI FHIR resource of the model of the fhirVersion, such as an org.hl7.fhir.r4.model.Patient with R4. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

The following route parses a FHIR resource from JSON and writes it as XML. The `fhirVersion` must match the version of the resources (R4 is the default):

```yaml
- route:
    from:
      uri: direct:patient
      steps:
        - unmarshal:
            fhirJson:
              fhirVersion: R4
        - marshal:
            fhirXml:
              fhirVersion: R4
              prettyPrint: true
        - to:
            uri: mock:result
```