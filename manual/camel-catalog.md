# Camel Catalog

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Camel catalog knows everything in a Camel release: every component, data format, language and EIP, with all their options and their documentation. Use it to write a tool for Camel, such as an editor, a validator or an AI agent. It does not start Camel.

## Example

This program checks an endpoint URI with a typo, lists the main options of the component, and builds a URI:

_Java-only: validate and build endpoint URIs with the catalog_

```java
import java.util.Map;

import org.apache.camel.catalog.CamelCatalog;
import org.apache.camel.catalog.DefaultCamelCatalog;
import org.apache.camel.catalog.EndpointValidationResult;
import org.apache.camel.tooling.model.ComponentModel;

public class Check {

    public static void main(String[] args) throws Exception {
        CamelCatalog catalog = new DefaultCamelCatalog(true);

        EndpointValidationResult result = catalog.validateEndpointProperties("timer:orders?perid=5000");
        if (!result.isSuccess()) {
            System.out.println(result.summaryErrorMessage(false));
        }

        for (ComponentModel.EndpointOptionModel option : catalog.componentModel("timer").getEndpointParameterOptions()) {
            if ("consumer".equals(option.getGroup())) {
                System.out.println(option.getName() + " (" + option.getType() + "), default: " + option.getDefaultValue());
            }
        }

        System.out.println(catalog.asEndpointUri("timer", Map.of("timerName", "orders", "period", "5s"), false));
    }
}
```

It prints:

```text
timer:orders?perid=5000

                   perid    Unknown option. Did you mean: [period]
delay (duration), default: 1000
fixedRate (boolean), default: false
includeMetadata (boolean), default: false
period (duration), default: 1000
repeatCount (integer), default: null
timer:orders?period=5s
```

Add the dependency:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-catalog</artifactId>
    <version>${camel.version}</version>
</dependency>
```

`new DefaultCamelCatalog(true)` keeps the JSON that it has loaded in memory, which is faster when you call it often.

Without Java, you read the same catalog with the Camel CLI: [`camel catalog component`](jbang-commands/camel-jbang-catalog.md) lists the components, and [`camel doc timer`](jbang-commands/camel-jbang-doc.md) shows the documentation of one.

## What is in the catalog

-   The components, data formats, languages, EIPs, transformers, dev consoles, beans and other artifacts of the release, each as a JSON file with all its options: type, default value, description, labels, enums, and whether it is required, deprecated or secret.
    
-   The AsciiDoc documentation pages of all of them.
    
-   The configuration options of Camel Main and of the Camel CLI.
    
-   The XML schemas of the XML DSLs, and the model of the YAML DSL.
    
-   The Camel and Camel Quarkus releases, and the Apache Camel security advisories.
    
-   The entries of the Camel 4.x upgrade guides (see [The upgrade guides as JSON](camel-4x-upgrade-guide.md#_the_upgrade_guides_as_json)).
    
-   The OpenAPI specification of the dev console endpoints, the model of the camel-chaos rules, and pattern recipes for AI tools.
    

## The Java API

`CamelCatalog` has about 100 methods. These are the main ones:

 
| Methods | What they do |
| --- | --- |
| `findComponentNames`, `findDataFormatNames`, `findLanguageNames`, `findModelNames`, `findOtherNames`, `findTransformerNames`, `findDevConsoleNames`, `findBeansNames`, `findApiReferenceNames`, `findNames(Kind)` | List the names of each kind. The `find...Names(filter)` variants filter by label, such as `database`. |
| `suggestComponentNames`, `suggestDataFormatNames`, `suggestLanguageNames`, `suggestEipNames` | Find names by a protocol or product name (see [below](#_finding_components_by_protocol_or_product_name)). |
| `componentJSonSchema`, `dataFormatJSonSchema`, `languageJSonSchema`, `modelJSonSchema`, `otherJSonSchema`, `transformerJSonSchema` | The JSON of one artifact. |
| `componentModel`, `dataFormatModel`, `languageModel`, `eipModel`, `otherModel`, `transformerModel`, `devConsoleModel`, `pojoBeanModel`, `apiReferenceModel`, `mainModel`, `jbangModel`, `model(Kind, name)` | The same information as Java models (from `camel-tooling-model`). |
| `listComponentsAsJson`, `listDataFormatsAsJson`, `listLanguagesAsJson`, `listModelsAsJson`, `listOthersAsJson`, `listTransformersAsJson`, `listDevConsolesAsJson`, `listBeansAsJson`, `summaryAsJson` | A summary of all artifacts of a kind, as JSON. |
| `findComponentLabels`, `findDataFormatLabels`, `findLanguageLabels`, `findModelLabels`, `findOtherLabels` | The labels (categories) in use. |
| `findDocNames`, `asciiDoc`, `componentAsciiDoc`, `dataFormatAsciiDoc`, `languageAsciiDoc`, `modelAsciiDoc`, `otherAsciiDoc` | The AsciiDoc documentation (see [below](#_documentation_in_the_catalog)). |
| `validateEndpointProperties`, `validateLanguageExpression`, `validateLanguagePredicate`, `validateConfigurationProperty`, `validateTimePattern` | Validate an endpoint URI, an expression or predicate, a configuration property such as `camel.main.name = foo`, or a time pattern such as `5s`. The language checks need `camel-core` and the language on the classpath. |
| `endpointProperties`, `endpointLenientProperties`, `endpointComponentName`, `asEndpointUri`, `asEndpointUriXml`, `matchEndpointIdentity` | Parse an endpoint URI into its options, and build one from options. |
| `springSchemaAsXml`, `xmlIoSchemaAsXml`, `mainJsonSchema`, `jbangJsonSchema` | The XML schemas of the XML DSLs, and the options of Camel Main and the Camel CLI. |
| `camelReleases`, `camelQuarkusReleases`, `camelSecurityAdvisories` | The releases of Camel and Camel Quarkus, and the Apache Camel security advisories. |
| `camelUpgradeGuideEntries` | The entries of the Camel 4.x upgrade guides. `UpgradeGuideHelper.entries` finds those that apply to an upgrade from one version to another. |
| `devConsolesOpenApiSpec`, `chaosModelJSon`, `patternRecipesJSon` | The OpenAPI specification of the dev consoles, the model of the camel-chaos rules, and the pattern recipes. |
| `loadVersion`, `getLoadedVersion`, `loadRuntimeProviderVersion`, `setRuntimeProvider`, `setVersionManager` | Switch to another Camel version or runtime (see below). |

## Finding components by protocol or product name

People and AI agents often refer to a component by the protocol or product it connects to, not by its Camel scheme. The catalog can look components, data formats and languages up by such a term:

 
| Term | Components |
| --- | --- |
| _mqtt_ | `paho-mqtt5`, `vertx-mqtt` |
| _s3_ | `aws2-s3` |
| _rabbitmq_ | `spring-rabbitmq` |
| _pubsub_ | `google-pubsub` |

The best matches come first, in this order:

1.  the exact scheme or name
    
2.  declared aliases
    
3.  alternative schemes
    
4.  words of the title
    
5.  words of the scheme or name
    
6.  names containing the term
    

A component that shares one implementation under several schemes (such as `imap`, `pop3` and `smtp`) is returned once.

```java
CamelCatalog catalog = new DefaultCamelCatalog();

catalog.suggestComponentNames("mqtt", 5);       // [paho-mqtt5, vertx-mqtt]
catalog.suggestComponentNames("s3", 5);         // [aws2-s3, aws2-s3-vectors]
catalog.suggestComponentNames("amq", 5);        // [activemq, activemq6, amqp]
catalog.suggestComponentNames("aws", 5);        // at most five of the many AWS components
catalog.suggestDataFormatNames("yaml", 5);      // [snakeYaml]
catalog.suggestLanguageNames("path", 5);        // [jsonpath, xpath]
```

Component developers can declare the shorthands a title cannot provide with the `aliases` attribute of `@Metadata` on the endpoint class, as the mail component does for _mail_ and _email_:

```java
@Metadata(aliases = { "mail", "email" })
@UriEndpoint(firstVersion = "1.0.0", scheme = "imap,imaps,pop3,pop3s,smtp,smtps", ...)
public class MailEndpoint extends ScheduledPollEndpoint {
```

Aliases are descriptive names for discovery only; they cannot be used as the scheme in an endpoint URI.

## Another Camel Version

The `camel-catalog` JAR describes its own release. To read the catalog of another Camel version, add `camel-catalog-maven` and use its `MavenVersionManager`, which downloads the `camel-catalog` JAR of that version with Maven (from the local repository, Maven Central and the repositories of your `settings.xml`, plus those you add):

```java
CamelCatalog catalog = new DefaultCamelCatalog(true);
catalog.setVersionManager(new MavenVersionManager());

if (catalog.loadVersion("4.18.0")) {
    catalog.componentModel("kafka");   // the kafka component of Camel 4.18.0
}
```

`loadVersion` returns `false` when the version cannot be downloaded. `addMavenRepository(name, url)` adds a repository, such as the Apache snapshot repository for a SNAPSHOT version.

### Spring Boot and Quarkus

By default the catalog lists what exists for Camel Main. A runtime provider narrows it to what a runtime supports, with the artifacts of that runtime: `SpringBootRuntimeProvider` from `org.apache.camel.springboot:camel-catalog-provider-springboot`, and `QuarkusRuntimeProvider` from `org.apache.camel.quarkus:camel-quarkus-catalog`:

```java
catalog.setRuntimeProvider(new SpringBootRuntimeProvider());
```

With `MavenVersionManager`, `loadRuntimeProviderVersion(groupId, artifactId, version)` loads the provider of another version.

## Documentation in the Catalog

The catalog includes the AsciiDoc documentation pages from all modules. This makes the full documentation available to tooling such as AI agents (via MCP tools), the Camel CLI/TUI, and IDE plugins — for every Camel version, including SNAPSHOT and non-LTS releases.

The documentation filenames follow the naming convention used in each module’s `src/main/docs/` directory:

-   Components: `<name>-component.adoc` (e.g., `kafka-component.adoc`)
    
-   Data formats: `<name>-dataformat.adoc` (e.g., `jackson2-dataformat.adoc`)
    
-   Languages: `<name>-language.adoc` (e.g., `simple-language.adoc`)
    
-   EIPs: `<name>-eip.adoc` (e.g., `split-eip.adoc`)
    
-   Others: `<name>.adoc` (e.g., `yaml-dsl.adoc`)
    

The Java API provides the following methods for accessing documentation:

```java
CamelCatalog catalog = new DefaultCamelCatalog();

// list all available documentation names
List<String> docNames = catalog.findDocNames();

// load documentation by exact name (without .adoc extension)
String doc = catalog.asciiDoc("kafka-component");

// convenience methods that append the type suffix automatically
String componentDoc = catalog.componentAsciiDoc("kafka");        // loads kafka-component.adoc
String dataFormatDoc = catalog.dataFormatAsciiDoc("jackson2");   // loads jackson2-dataformat.adoc
String languageDoc = catalog.languageAsciiDoc("simple");         // loads simple-language.adoc
String modelDoc = catalog.modelAsciiDoc("split-eip");            // loads split-eip.adoc
String otherDoc = catalog.otherAsciiDoc("yaml-dsl");             // loads yaml-dsl.adoc
```

## Dev Console information in the Catalog

The catalog also includes the query options and response schema for every [Dev Console](camel-console.md), so tooling can discover what a console accepts and what it returns without having to start a running Camel application first.

The Java API provides the following methods for accessing dev console information:

```java
CamelCatalog catalog = new DefaultCamelCatalog();

// list all available dev console names
List<String> consoleNames = catalog.findDevConsoleNames();

// look up a single dev console's model, including its query options and response schema
DevConsoleModel model = catalog.devConsoleModel("circuit-breaker");

// summary of every dev console as JSON
String summary = catalog.listDevConsolesAsJson();

// the OpenAPI 3.0 specification aggregated across every dev console endpoint
String openApiSpec = catalog.devConsolesOpenApiSpec();

// the model of the chaos rules of camel-chaos
String chaosModel = catalog.chaosModelJSon();
```

## Body types in the Catalog

The options of a component say how to configure it, but not what the message body is after a step. That is the question people, IDEs and AI agents ask most when they write the next step of a route: the file consumer gives the file it read, the `http` producer leaves the response as a byte array or a stream, and after `unmarshal: json` the body is a `Map` or a `List`.

A component, data format, language or EIP that declares its body types has a `bodyTypes` section in the catalog, with an entry per side: what a consumer gives, what a producer needs and leaves, what a data format marshals and unmarshals to, what an expression reads and gives, and what an EIP needs, leaves and starts its own steps with:

```json
"bodyTypes": {
  "producerIn": { "carriers": [ "text", "bytes", "stream", "file" ],
    "description": "What converts to an InputStream: text, bytes, a stream or a file. A Map or a List fails: marshal it first" },
  "producerOut": { "carriers": [ "unchanged" ] }
}
```

The Java API gives them on the model:

```java
CamelCatalog catalog = new DefaultCamelCatalog();

BodyTypeModel out = catalog.componentModel("xslt").getBodyType(BodyTypeModel.PRODUCER_OUT);
out.getCarriers();     // [text]
out.getJavaType();     // java.lang.String
```

See [Message Body Types](body-types-reference.md) for what the body types are, the tools that use them, how components declare them, and the JSON of each side with the rule to read it for the options of a step.

## Layout of camel-catalog

The JAR holds the information in this layout:

```text
org
└── apache
    └── camel
        └── catalog
            ├── advisories (the Apache Camel security advisories)
            ├── apis (JSON of the main Camel APIs, such as Exchange and Processor)
            ├── beans (JSON schema)
            ├── chaos-model.json (the model of the chaos rules)
            ├── components (JSON schema)
            ├── dataformats (JSON schema)
            ├── dev-consoles (JSON schema)
            ├── dev-consoles-openapi.json (OpenAPI 3.0 specification)
            ├── docs (AsciiDoc documentation)
            ├── jbang (JSON schema of the Camel CLI options)
            ├── languages (JSON schema)
            ├── main (JSON schema of the Camel Main options)
            ├── models (JSON schema of the EIPs and other DSL models)
            ├── models-app (JSON schema)
            ├── others (JSON schema)
            ├── patterns (JSON recipes)
            ├── releases (JSON of the Camel and Camel Quarkus releases)
            ├── schemas (XML and JSON schemas)
            ├── simple (a Simple language validator for the browser)
            ├── test-infra (JSON schema)
            └── transformers (JSON schema)
```

Each directory holds one file per artifact. For example, the Timer component is the file `components/timer.json`. Most directories have an index file beside them, such as `components.properties`, with all the names.

The `dev-consoles` directory has a JSON file per [developer console](camel-console.md), with its query options and the schema of its JSON response, generated from the `Response` record of the console. The `dev-consoles-openapi.json` file puts them together into one OpenAPI 3.0 specification of all the dev console endpoints: the same document that the `api` console serves from a running application.

The `chaos-model.json` file is the model of the rules of [camel-chaos](../components/next/others/chaos.md): the targets, the hooks of each target and the faults each one offers, the parameters of each fault, the options, the expectations, the limits, and recipes (known rules in plain words, as templates). It is for tools that help to write rules, such as a form or an AI.

The `docs` directory has the AsciiDoc documentation pages of all components, EIPs, data formats, languages, and other artifacts.

The `schemas` directory has the XML schemas of the XML DSLs (`camel-spring.xsd`, `camel-xml-io.xsd`) and the YAML DSL model (`camelYamlDsl-model.json`). The YAML DSL model describes every valid key at every nesting level of the YAML DSL, with types, descriptions, required flags, default values, and enum choices. Editors, IDE plugins and visual designers can use it for code completion and validation of YAML routes.

## Pattern recipes for AI-assisted development

The catalog also ships a curated, machine-readable set of integration-pattern recipes at `org/apache/camel/catalog/patterns/recipes.json`. Tooling can load this resource from the same `camel-catalog` JAR as the component, EIP, and YAML DSL metadata. In the Camel CLI, [camel catalog recipe](jbang-commands/camel-jbang-catalog-recipe.md) searches and shows them.

The resource has a dedicated, version-aware accessor on `CamelCatalog`, following the same pattern as other structured catalog resources:

```java
import org.apache.camel.catalog.CamelCatalog;
import org.apache.camel.catalog.DefaultCamelCatalog;

CamelCatalog catalog = new DefaultCamelCatalog();
String recipesJson = catalog.patternRecipesJSon();
```

`patternRecipesJSon()` returns the resource belonging to the catalog version currently in use. When generating code for a different Camel release, call `loadVersion(version)` first and check its return value. Do not combine recipes from one release with component or EIP metadata from another release.

These recipes describe problem-level compositions, rather than replacing the individual EIP and component samples. Consumers can use the catalog accessor to retrieve recipes matching the same Camel version as the component, EIP, and YAML DSL metadata.

The top-level JSON document contains `schemaVersion`, `description`, and a `recipes` array. Each recipe describes:

 
| Field | What it has |
| --- | --- |
| `id`, `name`, `problem` | The stable identity, and the integration problem being addressed |
| `components`, `eips` | The Camel components and canonical EIP models involved. Top-level YAML declarations such as `onException` remain in `exampleRoute` and are not listed as EIPs. |
| `recommendedOptions` | Structured objects, see below |
| `componentRequirements` | Dependencies and runtime capabilities required by the recipe |
| `primaryEip` | The main EIP used when surfacing this recipe from a named EIP sample, when applicable |
| `exampleRoute` | The primary route snippet, including its DSL and source |
| `transportVariants` (optional) | Named transport-specific alternatives, each with its own component and YAML route snippet |
| `pitfalls` | Limitations and operational considerations |
| `examples` | Links to examples of the Camel CLI, with repository, path, URL, coverage, and explanatory note |
| `exampleAvailability` | An explanation used when no suitable example of the Camel CLI is available |
| `referenceDocs` (optional) | Version-neutral component or EIP names that can be resolved with `camel_catalog_doc` against the selected catalog version |

Each of the `recommendedOptions` has:

-   `target`: a Camel component or model
    
-   `name`: an option checked against that catalog model
    
-   `reason`: why the option is recommended
    
-   `value` (optional): a literal value. It is left out when the recommendation has no single literal setting, and the `reason` then explains the guidance.
    

AI tooling should use the recipe as a starting point, not as proof that a complete application can be deployed without further configuration. In particular:

1.  Select a recipe by its stable `id` or by matching the `problem` statement.
    
2.  Check `components` and `eips` against the same version’s `componentModel` and `eipModel`.
    
3.  Validate endpoint URIs and option names against the catalog, and validate YAML against the YAML DSL supported by that Camel release.
    
4.  Read `componentRequirements` and `pitfalls` before producing a route. External services, brokers, databases, repositories, transaction managers, credentials, and beans may still need application-specific configuration.
    
5.  Interpret `examples[].coverage` carefully:
    
    -   `direct` means the linked example demonstrates the pattern itself.
        
    -   `related` means it demonstrates a related EIP or a building block, not the complete recipe.
        
    -   `building-block` means it demonstrates an integration dependency or capability used by the recipe.
        
    
6.  Do not present a related or building-block example as an exact implementation of the recipe. When `examples` is empty, use `exampleAvailability` rather than inventing a link.
    

The recipe snippets are concise examples for AI-assisted development. They are not a substitute for reviewing the version-matched component and EIP documentation, supplying application configuration, or validating the generated integration before deployment.

## Simulation test worlds in the Catalog

The `camel-test-dst` module has deterministic simulation tests (DST), which run the consumer of a component against a fake of the external system. Such a fake world is a test class. A component that has one has a `dstWorlds` section in the catalog, with an entry per world class:

-   the fake of the external system, and what the world covers
    
-   the faults it injects, and the invariants it checks
    
-   its JIRA issues, and the DST tests that run it
    

So tools, and AI agents asked to test a consumer, find out which components have a world, and which have none yet.

The entries come from the `@DstWorld` annotation on each world class. The `javaType` is a test class, which is in no JAR:

```json
"dstWorlds": {
  "SqsWorld": { "javaType": "org.apache.camel.component.aws2.sqs.dst.SqsWorld",
    "fake": "FakeSqs: a standard SQS queue (ReceiveMessage, DeleteMessage, ChangeMessageVisibilityBatch) bound as amazonSQSClient",
    "covers": [ "the visibility timeout extender (extendMessageVisibility=true)", ... ],
    "faults": [ "ReceiveMessage fails", ... ], "invariants": [ ... ],
    "issues": [ "CAMEL-25700", "CAMEL-25737", "CAMEL-25738", "CAMEL-25911" ],
    "tests": [ "SqsRedeliveryDstTest", "SqsVisibilityDstTest" ] }
}
```

The Java API gives them on the model:

```java
CamelCatalog catalog = new DefaultCamelCatalog();

List<DstWorldModel> worlds = catalog.componentModel("aws2-sqs").getDstWorlds();
worlds.get(0).getTests();     // [SqsRedeliveryDstTest, SqsVisibilityDstTest]
```

## Tooling that uses the catalog

-   [Camel tooling for IntelliJ IDEA](https://plugins.jetbrains.com/plugin/9371-apache-camel-idea-plugin)
    
-   [Camel tooling for Eclipse](https://marketplace.eclipse.org/content/language-support-apache-camel)
    
-   [Camel tooling for VS Code](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-apache-camel)
    
-   [Camel Karavan for VS Code](https://marketplace.visualstudio.com/items?itemName=camel-karavan.karavan)
    
-   [Kaoto for VS Code](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-kaoto)
    
-   [Hawtio](https://hawt.io/)
    
-   The `validate` goal of the [Camel Report Maven Plugin](camel-report-maven-plugin.md), which validates the endpoints it finds in the source code.
    
-   The [Camel CLI](camel-jbang.md), the Camel TUI and the [Camel CLI MCP server](camel-jbang-mcp.md). `camel catalog` lists the components, data formats, languages, dev consoles and more of a Camel version (see [camel catalog](jbang-commands/camel-jbang-catalog.md)), and `camel doc` shows their documentation (see [camel doc](jbang-commands/camel-jbang-doc.md)).