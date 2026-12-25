# OpenFeature

**Since Camel 4.23**

**Only producer is supported**

The OpenFeature component evaluates feature flags using the [OpenFeature specification](https://openfeature.dev/) with [flagd](https://flagd.dev/) as the default provider.

It supports boolean flags for toggle and detour patterns, and string flags for A/B testing, fractional targeting, and targeted rollout.

For boolean predicates in Java, XML and YAML DSL, use the [OpenFeature language](languages/openfeature-language.md) supplied by this component.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-openfeature</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

openfeature:domain\[/evaluationType\]\[?options\]

Where **domain** is the OpenFeature domain to bind the provider to and **evaluationType** is an optional path parameter that selects the evaluation type (`boolean`, `variant`, or `isEnabled`).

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

The OpenFeature component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The shared configuration of the endpoints: each endpoint starts with a copy of it. |  | OpenFeatureConfiguration |
| **contextFromBody** (common) | Whether a Map message body is the evaluation context: its entries become the context attributes, and a targetingKey entry the targeting key. A body of another type is ignored. Not used when the CamelOpenFeatureEvaluationContext header (or an exchange property of that name) holds a Map, which takes precedence. | false | boolean |
| **deadline** (common) | The deadline in milliseconds of the flagd provider. When the endpoint starts, it waits up to twice this time for the provider to be ready (connected to the flagd service, or the flag definitions of flags or flagsResource loaded), and fails to start when it is not. With host, it is also the gRPC deadline of each flag evaluation call. Use a value greater than 0, and a higher value, such as 5000, when the start times out under load. | 500 | int |
| **defaultValue** (common) | The default value that the evaluation returns when the flag cannot be evaluated, for example when the flag is not found, has another type, or the provider is not ready; the CamelOpenFeatureErrorCode header then holds the error code. For a boolean evaluation the text is parsed with Boolean.parseBoolean, so any value other than true (ignoring case) is false. When no evaluation type is set, true or false (ignoring case) selects a boolean evaluation, and any other value a string evaluation. | false | String |
| **evaluationType** (common) | 
The type of flag evaluation, used when the endpoint URI has no evaluationType path: boolean and isEnabled both evaluate a boolean flag (Client.getBooleanDetails), and variant evaluates a string flag (Client.getStringDetails). The CamelOpenFeatureEvaluationType header overrides it. When no type is set, the type follows defaultValue.

Enum values:

-   boolean
    
-   variant
    
-   isEnabled
    





 |  | String |
| **flagKey** (common) | The flag key of the feature flag to evaluate. The CamelOpenFeatureFlagKey header (or an exchange property of that name) overrides it for a message. One of them must be set. |  | String |
| **flags** (common) | The flag definitions in the flagd JSON format, given inline, for a flagd provider that evaluates the flags in this JVM. The JSON is written to a temporary file that the flagd provider reads in file mode. Used only when no provider bean is used. Cannot be combined with flagsResource, and host is ignored when it is set. |  | String |
| **flagsResource** (common) | The location of a file with flag definitions in the flagd JSON format, for a flagd provider that evaluates the flags in this JVM. Any Camel resource location, such as classpath:flags.json or file:/etc/camel/flags.json. A file: location is read by the flagd provider itself, which reloads the file when it changes; other locations are read once when the endpoint starts. Used only when no provider bean is used. Cannot be combined with flags, and host is ignored when it is set. |  | String |
| **host** (common) | The host name of a remote flagd service, which the flagd provider calls over gRPC for each flag evaluation. Used only when no provider bean is used and neither flags nor flagsResource is set. |  | String |
| **port** (common) | The gRPC port of the remote flagd service set by host. | 8013 | int |
| **provider** (common) | The name of a FeatureProvider bean in the registry that evaluates the flags (a leading # is optional). When not set, a FeatureProvider bean named flags is used when there is one, and otherwise the endpoint creates a flagd provider from flags, flagsResource or host. The flagd options do not apply to a provider bean. A provider bean, also the bean named flags, belongs to the application: Camel does not shut it down when the component stops. Because of a limitation of the OpenFeature SDK, the events of a provider bean (such as configuration changed or stale) are not forwarded to the OpenFeature API. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **resultProperty** (producer) | The name of the exchange property that receives the flag value. When set, the message body is not changed; when not set, the flag value replaces the message body. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **certPath** (security) | The path of a PEM file with the CA certificates that the TLS connection to the remote flagd service trusts, in place of the default trust store of the JVM. Used only when tls is true; a path to a file that does not exist is ignored. |  | String |
| **tls** (security) | Whether the gRPC connection to the remote flagd service set by host uses TLS. When false, the connection is plain text, unless the FLAGD\_TLS environment variable enables TLS. | false | boolean |

## Endpoint Options

The OpenFeature endpoint is configured using URI syntax:

openfeature:domain/evaluationType

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **domain** (producer) | **Required** The OpenFeature domain that the provider is bound to, and whose client evaluates the flags. The endpoints with the same domain share one provider. The provider options (provider, host, port, tls, certPath, deadline, flags and flagsResource) that any endpoint of the domain sets on its URI apply to that provider, whichever endpoint starts first (when the CamelContext starts; when routes are reloaded while it runs, the first endpoint that starts creates the provider), and an endpoint that sets no provider options uses it too. Endpoints of a domain that set the same provider option to different values fail, and so does an endpoint created after the CamelContext started that sets a provider option to another value than the provider of the domain was created from. Use another domain for a different provider. |  | String |
| **evaluationType** (producer) | 
The type of flag evaluation: boolean and isEnabled both evaluate a boolean flag (Client.getBooleanDetails), and variant evaluates a string flag (Client.getStringDetails). It overrides the evaluationType option, and the CamelOpenFeatureEvaluationType header overrides it. When no type is set, true or false (ignoring case) in defaultValue selects a boolean evaluation, and any other value a string evaluation.

Enum values:

-   boolean
    
-   variant
    
-   isEnabled
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **contextFromBody** (common) | Whether a Map message body is the evaluation context: its entries become the context attributes, and a targetingKey entry the targeting key. A body of another type is ignored. Not used when the CamelOpenFeatureEvaluationContext header (or an exchange property of that name) holds a Map, which takes precedence. | false | boolean |
| **deadline** (common) | The deadline in milliseconds of the flagd provider. When the endpoint starts, it waits up to twice this time for the provider to be ready (connected to the flagd service, or the flag definitions of flags or flagsResource loaded), and fails to start when it is not. With host, it is also the gRPC deadline of each flag evaluation call. Use a value greater than 0, and a higher value, such as 5000, when the start times out under load. | 500 | int |
| **defaultValue** (common) | The default value that the evaluation returns when the flag cannot be evaluated, for example when the flag is not found, has another type, or the provider is not ready; the CamelOpenFeatureErrorCode header then holds the error code. For a boolean evaluation the text is parsed with Boolean.parseBoolean, so any value other than true (ignoring case) is false. When no evaluation type is set, true or false (ignoring case) selects a boolean evaluation, and any other value a string evaluation. | false | String |
| **flagKey** (common) | The flag key of the feature flag to evaluate. The CamelOpenFeatureFlagKey header (or an exchange property of that name) overrides it for a message. One of them must be set. |  | String |
| **flags** (common) | The flag definitions in the flagd JSON format, given inline, for a flagd provider that evaluates the flags in this JVM. The JSON is written to a temporary file that the flagd provider reads in file mode. Used only when no provider bean is used. Cannot be combined with flagsResource, and host is ignored when it is set. |  | String |
| **flagsResource** (common) | The location of a file with flag definitions in the flagd JSON format, for a flagd provider that evaluates the flags in this JVM. Any Camel resource location, such as classpath:flags.json or file:/etc/camel/flags.json. A file: location is read by the flagd provider itself, which reloads the file when it changes; other locations are read once when the endpoint starts. Used only when no provider bean is used. Cannot be combined with flags, and host is ignored when it is set. |  | String |
| **host** (common) | The host name of a remote flagd service, which the flagd provider calls over gRPC for each flag evaluation. Used only when no provider bean is used and neither flags nor flagsResource is set. |  | String |
| **port** (common) | The gRPC port of the remote flagd service set by host. | 8013 | int |
| **provider** (common) | The name of a FeatureProvider bean in the registry that evaluates the flags (a leading # is optional). When not set, a FeatureProvider bean named flags is used when there is one, and otherwise the endpoint creates a flagd provider from flags, flagsResource or host. The flagd options do not apply to a provider bean. A provider bean, also the bean named flags, belongs to the application: Camel does not shut it down when the component stops. Because of a limitation of the OpenFeature SDK, the events of a provider bean (such as configuration changed or stale) are not forwarded to the OpenFeature API. |  | String |
| **resultProperty** (producer) | The name of the exchange property that receives the flag value. When set, the message body is not changed; when not set, the flag value replaces the message body. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **certPath** (security) | The path of a PEM file with the CA certificates that the TLS connection to the remote flagd service trusts, in place of the default trust store of the JVM. Used only when tls is true; a path to a file that does not exist is ignored. |  | String |
| **tls** (security) | Whether the gRPC connection to the remote flagd service set by host uses TLS. When false, the connection is plain text, unless the FLAGD\_TLS environment variable enables TLS. | false | boolean |

## Message Headers

The OpenFeature component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelOpenFeatureFlagKey** (producer) Constant: [`FLAG_KEY`](https://javadoc.io/doc/org.apache.camel/camel-openfeature/latest/org/apache/camel/component/openfeature/OpenFeatureConstants.html#FLAG_KEY) | The flag key to evaluate, in place of the flagKey option, for this message. Also read from an exchange property of this name. |  | String |
| **CamelOpenFeatureTargetingKey** (producer) Constant: [`TARGETING_KEY`](https://javadoc.io/doc/org.apache.camel/camel-openfeature/latest/org/apache/camel/component/openfeature/OpenFeatureConstants.html#TARGETING_KEY) | The targeting key of the evaluation context, which identifies the subject of the evaluation (such as a user or an order) for targeting rules and fractional rollouts. It overrides a targetingKey entry of the context map. Also read from an exchange property of this name. |  | String |
| **CamelOpenFeatureEvaluationContext** (producer) Constant: [`EVALUATION_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-openfeature/latest/org/apache/camel/component/openfeature/OpenFeatureConstants.html#EVALUATION_CONTEXT) | A Map with String keys whose entries become the attributes of the evaluation context, for the targeting rules of the provider; a targetingKey entry sets the targeting key. Nested Map and List values become structures and lists. It takes precedence over a Map body with contextFromBody. Also read from an exchange property of this name. |  | Map |
| **CamelOpenFeatureEvaluationType** (producer) Constant: [`EVALUATION_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-openfeature/latest/org/apache/camel/component/openfeature/OpenFeatureConstants.html#EVALUATION_TYPE) | The type of flag evaluation for this message: boolean, isEnabled or variant (ignoring case). It overrides the evaluationType path and option. Also read from an exchange property of this name. |  | String |
| **CamelOpenFeatureVariant** (producer) Constant: [`EVALUATION_VARIANT`](https://javadoc.io/doc/org.apache.camel/camel-openfeature/latest/org/apache/camel/component/openfeature/OpenFeatureConstants.html#EVALUATION_VARIANT) | The variant of the flag that the provider returned, such as on or off. Not set when the provider returns no variant, for example after an error. |  | String |
| **CamelOpenFeatureReason** (producer) Constant: [`EVALUATION_REASON`](https://javadoc.io/doc/org.apache.camel/camel-openfeature/latest/org/apache/camel/component/openfeature/OpenFeatureConstants.html#EVALUATION_REASON) | The reason that the provider gave for the value, such as STATIC, TARGETING\_MATCH, DEFAULT or ERROR. |  | String |
| **CamelOpenFeatureErrorCode** (producer) Constant: [`EVALUATION_ERROR_CODE`](https://javadoc.io/doc/org.apache.camel/camel-openfeature/latest/org/apache/camel/component/openfeature/OpenFeatureConstants.html#EVALUATION_ERROR_CODE) | The error code when the flag could not be evaluated and the default value was returned, such as FLAG\_NOT\_FOUND, TYPE\_MISMATCH or PROVIDER\_NOT\_READY. Not set when the evaluation succeeded. |  | String |

## Message Body

The message body at each side of the OpenFeature component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not read: the flag key, the targeting key and the context come from the options and the CamelOpenFeature headers. With contextFromBody, a Map body is the evaluation context, and any other body is ignored. |
| **Producer output** | `value` or `text` | The value of the flag: a Boolean for a boolean evaluation, which is the default when defaultValue is true or false, or else a String; the defaultValue when the flag is missing or of another type. The CamelOpenFeatureEvaluationType header overrides the evaluation type. With resultProperty the value goes to that exchange property and the body is unchanged.
-   With `evaluationType=boolean`: `value` (`java.lang.Boolean`)
    
-   With `evaluationType=isEnabled`: `value` (`java.lang.Boolean`)
    
-   With `evaluationType=variant`: `text` (`java.lang.String`)
    

Not known when `resultProperty` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Provider resolution

The component resolves the feature flag provider in this order:

1.  **Explicit provider bean** (`provider`): a bean reference (e.g., `#myProvider`) to a custom `FeatureProvider` looked up from the Camel registry. When set, `provider` takes precedence over `flags`, `flagsResource`, and `host`.
    
2.  **Default bean lookup**: a bean named `flags` of type `FeatureProvider` in the Camel registry.
    
3.  **Flagd fallback** (`flags`, `flagsResource`, or `host`): creates a flagd provider automatically. Use `flags` or `flagsResource` for local file-based evaluation, or `host` for a remote flagd gRPC service.
    

### Provider lifecycle

Camel shuts down only the providers that it creates itself: the flagd provider of `flags`, `flagsResource` or `host` is shut down when the component stops. A provider bean that you supply (with `provider`, or the bean named `flags`) belongs to your application, and Camel does not shut it down, so you can use it elsewhere or start the CamelContext again.

> **Note**
> Because of a limitation of the OpenFeature SDK, the events of a provider bean (such as configuration changed or stale) are not forwarded to the OpenFeature API.

### One provider per domain

OpenFeature binds one provider to a domain, so the endpoints with the same domain share one provider. The provider options (`provider`, `host`, `port`, `tls`, `certPath`, `deadline`, `flags` and `flagsResource`) that any endpoint of the domain sets on its own URI apply to that provider, whichever endpoint starts first (for routes that are reloaded while the CamelContext runs, see below). An endpoint that sets no provider options, such as the `openfeature:flags` endpoint of the [OpenFeature](languages/openfeature-language.md) language, uses the provider of the domain, with the options that the other endpoints of the domain set.

Endpoints of a domain that set the same provider option to different values fail, with a message that names the domain, the option and both values. An endpoint that is created after the CamelContext started (for example a dynamic endpoint of `toD`) fails to start when it sets a provider option to another value than the provider of the domain was created from. Use another domain for a different provider.

The provider options of the endpoints of a domain are merged when the CamelContext starts. When the routes of a domain are reloaded, or removed and added again, while the CamelContext runs, the domain releases its provider when its last endpoint is removed. The routes are then added one at a time, and the first endpoint of the domain that starts creates the provider from its own provider options and the component configuration. The endpoints that start after it are checked against that provider, and fail when they set a provider option to another value. So when you reload routes, set the provider options of a domain in the component configuration (`camel.component.openfeature.*`), or set the same provider options on every endpoint of the domain.

For example, the provider of the `checkout` domain below is a flagd provider for the host `flagd`, with a deadline of 1000 milliseconds, for both endpoints:

```java
from("direct:a")
    .to("openfeature:checkout?flagKey=new-checkout&host=flagd&deadline=1000");

from("direct:b")
    .to("openfeature:checkout?flagKey=express-shipping");
```

> **Note**
> When these routes are reloaded and `direct:b` is added first, its endpoint has to create the provider of the domain from its own options. It sets none, and there is no component configuration or `flags` bean, so it fails with "No provider found for domain checkout". (With some provider options in the component configuration, it would create the provider without the `host` and `deadline` of `direct:a`, and the endpoint of `direct:a` would fail.) To reload these routes, set `host` and `deadline` on both endpoints, or in the component configuration (`camel.component.openfeature.host` and `camel.component.openfeature.deadline`).

## Evaluation type

The evaluation type (boolean or string) can be set as a path parameter in the endpoint URI or as a query parameter / component property:

-   `boolean` — boolean evaluation (`getBooleanValue`)
    
-   `isEnabled` — same as `boolean`, semantically indicates a feature toggle check
    
-   `variant` — string evaluation (`getStringValue`)
    

When `evaluationType` appears both as a path parameter and as a query parameter or component property, the path parameter takes precedence.

Examples:

openfeature:flags/boolean?flagKey=enrichment-enabled
openfeature:flags/isEnabled?flagKey=enrichment-enabled
openfeature:flags/variant?flagKey=checkout-banner
openfeature:flags?flagKey=enrichment-enabled&evaluationType=boolean

When `evaluationType` is not set at all, the type is inferred from `defaultValue`:

-   When `defaultValue` is `"true"` or `"false"` (case-insensitive), boolean evaluation is used.
    
-   When `defaultValue` is any other string, string evaluation is used.
    

The default is `"false"` with no `evaluationType`, so boolean evaluation is the default.

## Evaluation context and targeting key

The OpenFeature evaluation context carries metadata about the current request — such as a user ID, customer tier, or region — so the provider can make targeting decisions. The **targeting key** is a special field that uniquely identifies the subject of the evaluation (e.g. a user, an order, or a session). Providers use the targeting key for consistent assignment in fractional rollouts and for per-subject targeting rules.

The evaluation context is built from these sources:

1.  **`CamelOpenFeatureEvaluationContext` header or exchange property**: when set to a `Map<String, Object>`, entries are added to the context. An entry with key `"targetingKey"` is treated as the targeting key. Context values preserve their original types (Boolean, Integer, Double, String, etc.) for accurate provider-side evaluation.
    
2.  **Message body** (opt-in): when `contextFromBody=true` is set and no `CamelOpenFeatureEvaluationContext` header or property is present, a `Map<String, Object>` body is used as the context. This is disabled by default to prevent untrusted inbound messages from supplying targeting attributes.
    
3.  **`CamelOpenFeatureTargetingKey` header or exchange property**: when set, overrides the targeting key from any of the above sources.
    

## Evaluation result details

The producer exposes evaluation details as message headers after each evaluation:

-   `CamelOpenFeatureVariant` — the variant name returned by the provider
    
-   `CamelOpenFeatureReason` — the reason string (e.g. `TARGETING_MATCH`, `DEFAULT`, `STATIC`)
    
-   `CamelOpenFeatureErrorCode` — the error code when evaluation failed (e.g. `FLAG_NOT_FOUND`, `TYPE_MISMATCH`)
    

When an evaluation error occurs, a warning is logged with the flag key, error code, and error message.

## Usage

The examples below use flagd flag definitions in [flagd JSON format](https://flagd.dev/reference/flag-definitions/). Store the flag definitions in a file (e.g. `flags.json`) and configure the component to load them:

```properties
camel.component.openfeature.flags-resource = classpath:flags.json
```

> **Note**
> For file-based providers (`flags` / `flagsResource`), the `deadline` option controls the initialization wait timeout (internally `deadline * 2` ms). The default of `500` ms is usually sufficient, but on heavily loaded machines or CI agents you may want to raise it (e.g. `deadline=5000`).

### Boolean flag (toggle / detour pattern)

A boolean flag enables or disables a feature. The flag definition declares two variants (`on` / `off`) mapping to `true` / `false`:

```json
{
  "flags": {
    "enrichment-enabled": {
      "state": "ENABLED",
      "variants": { "on": true, "off": false },
      "defaultVariant": "on"
    }
  }
}
```

The route evaluates the flag and stores the result in an exchange property so the original message body is preserved:

-   Java
    
-   YAML
    

```java
from("direct:start")
    .to("openfeature:flags?flagKey=enrichment-enabled&resultProperty=enrichEnabled")
    .choice()
        .when(exchangeProperty("enrichEnabled").isEqualTo(true))
            .to("direct:enrich-order")
        .otherwise()
            .to("direct:skip-enrichment")
    .end();
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: openfeature:flags
            parameters:
              flagKey: enrichment-enabled
              resultProperty: enrichEnabled
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${exchangeProperty.enrichEnabled} == true"
                steps:
                  - to:
                      uri: direct:enrich-order
            otherwise:
              steps:
                - to:
                    uri: direct:skip-enrichment
```

Boolean evaluation is the default (`evaluationType` is unset and `defaultValue` defaults to `"false"`).

### Variant flag (string evaluation)

A variant flag returns a string value rather than a boolean. Set `evaluationType` to `variant` — either as a path parameter or query parameter:

```json
{
  "flags": {
    "checkout-banner": {
      "state": "ENABLED",
      "variants": {
        "summer-sale": "Buy 2 get 1 free!",
        "common": "Free shipping on orders over $50"
      },
      "defaultVariant": "common"
    }
  }
}
```

-   Java
    
-   YAML
    

```java
from("direct:start")
    .to("openfeature:flags/variant?flagKey=checkout-banner&resultProperty=banner")
    .log("Banner: ${exchangeProperty.banner}");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: openfeature:flags/variant
            parameters:
              flagKey: checkout-banner
              resultProperty: banner
        - log:
            message: "Banner: ${exchangeProperty.banner}"
```

The `resultProperty` option stores the result in an exchange property instead of replacing the message body.

### Fractional variant (A/B testing)

A fractional targeting rule splits traffic across variants by percentage. The provider uses the targeting key to assign each request deterministically to a variant — the same targeting key always gets the same variant.

```json
{
  "flags": {
    "routing-algorithm": {
      "state": "ENABLED",
      "variants": {
        "legacy": "content-based-router",
        "new": "dynamic-router"
      },
      "defaultVariant": "legacy",
      "targeting": {
        "fractional": [
          ["legacy", 90],
          ["new", 10]
        ]
      }
    }
  }
}
```

The route passes a targeting key so each order ID is consistently assigned to the same variant:

-   Java
    
-   YAML
    

```java
from("direct:start")
    .setHeader("CamelOpenFeatureTargetingKey", simple("${header.orderId}"))
    .to("openfeature:flags/variant?flagKey=routing-algorithm&resultProperty=algorithm")
    .toD("direct:route-${exchangeProperty.algorithm}");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelOpenFeatureTargetingKey
            expression:
              simple:
                expression: "${header.orderId}"
        - to:
            uri: openfeature:flags/variant
            parameters:
              flagKey: routing-algorithm
              resultProperty: algorithm
        - toD:
            uri: "direct:route-${exchangeProperty.algorithm}"
```

Without a targeting key, fractional evaluation may fall back to a random assignment or the default variant, depending on the provider.

### Targeted variant (context-based rollout)

A targeted rule uses evaluation context attributes to decide which variant to return. In this example, enterprise and VIP customer orders get `v2` while all others get `v1`:

```json
{
  "flags": {
    "order-compliance-v2": {
      "state": "ENABLED",
      "variants": { "v1": "v1", "v2": "v2" },
      "defaultVariant": "v1",
      "targeting": {
        "if": [
          { "in": [{ "var": "customer_tier" }, ["ENTERPRISE", "VIP"]] },
          "v2",
          "v1"
        ]
      }
    }
  }
}
```

The route stores the result in an exchange property and routes dynamically:

-   Java
    
-   YAML
    

```java
from("direct:start")
    .to("openfeature:flags/variant?flagKey=order-compliance-v2&resultProperty=orderVariant")
    .toD("direct:orders-${exchangeProperty.orderVariant}");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: openfeature:flags/variant
            parameters:
              flagKey: order-compliance-v2
              resultProperty: orderVariant
        - toD:
            uri: "direct:orders-${exchangeProperty.orderVariant}"
```

The evaluation context is provided via a header — useful when the message body carries business data:

-   Java
    
-   YAML
    

```java
from("direct:start")
    .setHeader("CamelOpenFeatureTargetingKey", constant("order-123"))
    .setHeader("CamelOpenFeatureEvaluationContext",
        constant(Map.of("customer_tier", "ENTERPRISE")))
    .to("openfeature:flags/variant?flagKey=order-compliance-v2&resultProperty=orderVariant")
    .toD("direct:orders-${exchangeProperty.orderVariant}");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelOpenFeatureTargetingKey
            expression:
              constant:
                expression: order-123
        - setHeader:
            name: CamelOpenFeatureEvaluationContext
            expression:
              groovy:
                expression: "[customer_tier: 'ENTERPRISE']"
        - to:
            uri: openfeature:flags/variant
            parameters:
              flagKey: order-compliance-v2
              resultProperty: orderVariant
        - toD:
            uri: "direct:orders-${exchangeProperty.orderVariant}"
```

In YAML, the Groovy expression `[customer_tier: 'ENTERPRISE']` makes the map of the evaluation context.

Alternatively, enable `contextFromBody=true` to use a `Map` body as the evaluation context:

-   Java
    
-   YAML
    

```java
from("direct:start")
    .to("openfeature:flags/variant?flagKey=order-compliance-v2"
        + "&resultProperty=orderVariant&contextFromBody=true")
    .toD("direct:orders-${exchangeProperty.orderVariant}");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: openfeature:flags/variant
            parameters:
              flagKey: order-compliance-v2
              resultProperty: orderVariant
              contextFromBody: true
        - toD:
            uri: "direct:orders-${exchangeProperty.orderVariant}"
```

### Remote flagd service

For a remote flagd service, configure `host` (and optionally `port`, `tls`, `certPath`, and `deadline`):

```properties
camel.component.openfeature.host = flagd.example.com
camel.component.openfeature.port = 8013
camel.component.openfeature.tls = true
camel.component.openfeature.cert-path = /etc/tls/ca.crt
camel.component.openfeature.deadline = 1000
```

### Custom provider

OpenFeature is a vendor-neutral specification. Beyond the built-in flagd provider, the OpenFeature community maintains provider implementations for many feature flag services. Examples include LaunchDarkly, Split, Flagsmith, Flipt, ConfigCat, GrowthBook, and AWS AppConfig among others. See the [OpenFeature ecosystem page](https://openfeature.dev/ecosystem/) for the full list of available Java providers.

To use a custom provider, add the provider’s Maven dependency to your project and register it as a bean. For example, the `env-var` provider resolves flag values from environment variables:

```xml
<dependency>
    <groupId>dev.openfeature.contrib.providers</groupId>
    <artifactId>env-var</artifactId>
    <version>0.0.12</version>
</dependency>
```

Register the provider as a bean named `flags` (the default lookup name) or with a custom name:

-   Java
    
-   YAML
    

```java
import dev.openfeature.contrib.providers.envvar.EnvVarProvider;

registry.bind("flags", new EnvVarProvider());
```

```yaml
- beans:
    - name: flags
      type: dev.openfeature.contrib.providers.envvar.EnvVarProvider
```

Routes then use the provider without any additional configuration:

-   Java
    
-   YAML
    

```java
from("direct:start")
    .to("openfeature:flags?flagKey=MY_FEATURE_FLAG&resultProperty=flagValue");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: openfeature:flags
            parameters:
              flagKey: MY_FEATURE_FLAG
              resultProperty: flagValue
```

Or reference a named provider bean explicitly:

-   Java
    
-   YAML
    

```java
from("direct:start")
    .to("openfeature:myDomain?flagKey=enrichment-enabled&provider=#myFlagProvider");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: openfeature:myDomain
            parameters:
              flagKey: enrichment-enabled
              provider: "#myFlagProvider"
```

### InMemoryProvider (testing and simple use cases)

The OpenFeature SDK ships with an `InMemoryProvider` that requires no external service and no additional dependency. Register it as a bean named `flags` to make it the default provider, or reference it explicitly with the `provider` option.

```java
import dev.openfeature.sdk.providers.memory.Flag;
import dev.openfeature.sdk.providers.memory.InMemoryProvider;

InMemoryProvider provider = new InMemoryProvider(Map.of(
    "feature-x", Flag.<Boolean>builder()
        .variant("on", true)
        .variant("off", false)
        .defaultVariant("on")
        .build()));

registry.bind("flags", provider);
```

Routes then use the provider without any additional configuration:

-   Java
    
-   YAML
    

```java
from("direct:start")
    .to("openfeature:flags?flagKey=feature-x");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: openfeature:flags
            parameters:
              flagKey: feature-x
```

### Boolean predicate in filter (language)

For boolean predicates in EIP constructs, use the [OpenFeature language](languages/openfeature-language.md):

-   Java
    
-   YAML
    

```java
from("direct:start")
    .filter().language("openfeature", "enrichment-enabled")
        .to("direct:enrich-order")
    .end();
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            expression:
              language:
                language: openfeature
                expression: enrichment-enabled
            steps:
              - to:
                  uri: direct:enrich-order
```