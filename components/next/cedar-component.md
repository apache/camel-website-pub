# Cedar

**Since Camel 4.24**

**Only producer is supported**

Cedar evaluates embedded authorization policies using `com.cedarpolicy:cedar-java:4.11.0` and its bundled JNI engine. It supports a producer and an `AuthorizationPolicy` bean, preserves the application body, and makes no authorization-server request. The caller supplies principal, action, resource, explicit optional context, and relevant entity data. It complements [SPIFFE identity](spiffe-component.md) and [OpenFGA relationships](openfga-component.md). AWS Verified Permissions and remote policy servers are separate integrations.

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-cedar</artifactId>
    <version>x.x.x</version>
</dependency>
```

## URI format

```text
cedar:authorize[?options]
```

`policiesResource` and `schemaResource` are required `classpath:` or `file:` resource URIs containing Cedar policy text and Cedar schema text. `entitiesResource` optionally supplies static Cedar entity JSON through the same local resource schemes. Remote resource schemes are rejected; this preview does not manage HTTP resource-fetch deadlines. `principal`, `action` and `resource` are required configured `Expression` references returning an SDK `EntityUID` or a canonical UID string, for example `Action::"read"`. An optional `context` expression explicitly selects a POJO or map; nothing implicitly reads the body or forwards headers. Expression references use normal registry binding, for example `principal=#bean:workloadPrincipal`. Policy selection and input expressions are fixed by configuration; there are no dispatch headers.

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

The Cedar component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Cedar endpoint is configured using URI syntax:

cedar:operation

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | **Required** The operation to perform. Only authorize is supported: it evaluates the Cedar authorization request of the message against the policy set and stores the result (outcome ALLOW, DENY or ERROR, the engine decision, the determining policies, the diagnostics and the policy revision) in the CamelCedarAuthorizationResult exchange property. It does not change the message body and does not stop the message on a DENY or ERROR outcome: the route decides, or use the CedarSecurityPolicy to enforce the decision. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | **Required** The action of the Cedar authorization request, that is what the principal wants to do. A reference to an Expression evaluated for each message, such as a CedarEntityUidExpression, that yields a Cedar EntityUID or a String with an entity UID in Cedar syntax (the entity type, two colons and the identifier in double quotes), usually of the entity type Action. The schema must declare the action. Any other result, a String that is not an entity UID, or a failing expression gives the ERROR outcome. |  | Expression |
| **context** (producer) | The context of the Cedar authorization request: more request data that the policies read as context, such as the source IP address or the time. A reference to an Expression evaluated for each message that yields a Map or a POJO, which is converted to a Cedar record with the JSON mapping of Cedar Java: a String is a string, a whole number a Long, a Collection a set, a nested Map or POJO a record, and a Cedar Java value such as an EntityUID, IpAddress or Decimal an entity reference or extension value of that type. Cedar has no floating-point numbers, so a number with a fractional part gives the ERROR outcome rather than being truncated to a whole number: use a whole number or a Decimal. When not set, the context is empty; the body and the headers are never added on their own. A null result, a result that cannot be converted, a context larger than maxResourceSize, or a context that does not match the type the schema declares for the action gives the ERROR outcome. |  | Expression |
| **entitiesResource** (producer) | The location of the static Cedar entities that the policies can read, such as the attributes and parents of users and resources, in the Cedar entities JSON format (an array of entities, each with uid, attrs and parents, and optionally tags), with a classpath: or file: prefix; other prefixes are rejected. They are loaded and validated against the schema together with the policies and the schema, as one revision: a failed load fails the start, and a failed reload keeps the active revision. Cedar has no floating-point numbers, so a number with a fractional part in the entities fails the load rather than being truncated to a whole number: use a whole number or a Decimal. When not set, there are no static entities. |  | String |
| **entityProvider** (producer) | A CedarEntityProvider that returns, for each message, the Cedar entities JSON (the format of entitiesResource) of the entities this request needs in addition to the static entities, such as the attributes and parents of the principal or the resource loaded from a store. They are added to the static entities for this message only and validated against the schema. A provider that throws an exception, or returns null, more than maxResourceSize bytes, JSON that is malformed, carries a number with a fractional part, or does not match the schema, or an entity UID that is already defined gives the ERROR outcome. The provider owns its I/O timeouts and caching: Camel neither limits how long it runs nor checks how current its data is. |  | CedarEntityProvider |
| **maxResourceSize** (producer) | The maximum size, in bytes, of each of the policies, schema and entities resources, of the context (measured as Cedar JSON) and of the entities JSON that the entityProvider returns for one message. A larger resource fails the start, or fails a reload, which keeps the active revision; a larger context or provider result gives the ERROR outcome. Must be between 1 and 2147483646, otherwise the start fails. | 1048576 | int |
| **policiesResource** (producer) | **Required** The location of the Cedar policies, as text in the Cedar policy language (permit and forbid policies, not the JSON policy format), with a classpath: or file: prefix; other prefixes are rejected. It is read as UTF-8, parsed and validated against the schema when the endpoint or policy bean starts and on an explicit reload. A missing resource, or a policy that fails to parse or validate, fails the start; a failed reload keeps the active policy set. Cedar denies by default: a request that no permit policy matches, also with an empty policy set, gives the DENY outcome, and a matching forbid policy overrides every permit. |  | String |
| **principal** (producer) | **Required** The principal of the Cedar authorization request, that is who asks for access. A reference to an Expression evaluated for each message, such as a CedarEntityUidExpression, that yields a Cedar EntityUID or a String with an entity UID in Cedar syntax (the entity type, two colons and the identifier in double quotes). Any other result, a String that is not an entity UID, or a failing expression gives the ERROR outcome. Use an exchange property set by an authentication step, not a header the caller can set. |  | Expression |
| **resource** (producer) | **Required** The resource of the Cedar authorization request, that is what the principal wants to act on. A reference to an Expression evaluated for each message, such as a CedarEntityUidExpression, that yields a Cedar EntityUID or a String with an entity UID in Cedar syntax (the entity type, two colons and the identifier in double quotes). Any other result, a String that is not an entity UID, or a failing expression gives the ERROR outcome. |  | Expression |
| **schemaResource** (producer) | **Required** The location of the Cedar schema, in the Cedar schema format (the human-readable format, not the JSON schema format), with a classpath: or file: prefix; other prefixes are rejected. The schema declares the entity types, the actions and the principal, resource and context types each action applies to. The policies and the static entities are validated against it at start and on reload, which fails as described for policiesResource. For each message the authorization request (principal, action, resource and context) and the entities of the entityProvider are validated against it: a mismatch gives the ERROR outcome. |  | String |
| **strict** (producer) | Whether a decision with evaluation errors gives the ERROR outcome. Cedar skips a policy whose evaluation fails (for example on an attribute that an entity does not have) and decides with the other policies, so an erroneous forbid policy can let a permit policy allow the request. When enabled (the default), any evaluation error gives the ERROR outcome, whatever the engine decision (allow or deny). When disabled, the engine decision is the outcome (ALLOW or DENY) and the errors are kept only as diagnostics in the result; disable it only when the skip-on-error semantics of Cedar are intended. A request that fails validation or cannot be evaluated gives the ERROR outcome in both cases. The CedarSecurityPolicy rejects ERROR like DENY. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Decision and enforcement

The producer records an immutable `CedarAuthorizationResult` in the `CamelCedarAuthorizationResult` exchange property. The body, including stream bodies, remains unchanged unless an explicitly configured expression or provider consumes it. Every evaluation clears the previous result property and a same-named inbound header.

 
| Result member | Meaning |
| --- | --- |
| `outcome` | Effective `ALLOW`, `DENY` or `ERROR`. |
| `engineDecision` | Cedar’s raw `ALLOW` or `DENY`; `UNKNOWN` if no engine decision was produced. |
| `policyIds` | Determining policy identifiers from the engine. |
| `diagnostics` | Evaluation policy IDs and error codes. Raw error messages, policy text and request values are omitted. |
| `revision` | SHA-256 revision of the exact policy, schema and static entity content used for this exchange. |

Cedar has default deny and forbid precedence. Its native semantics skip erroneous policies, so an erroneous forbid and a matching permit can produce a raw allow. The default `strict=true` returns effective `ERROR` whenever evaluation diagnostics are present, including that case. Explicit `strict=false` honors the raw decision and retains diagnostics; use it only when native skip-on-error semantics are intended. Request/schema/entity failures and engine failures remain `ERROR` in both modes. There is no `failOpen` option.

The producer returns structured results for callers to inspect; it does not enforce access itself. `CedarSecurityPolicy` uses the same evaluator and throws `CamelAuthorizationException` on effective deny or error, preventing the guarded processor from running. Its denial message contains the effective outcome, and the result remains available to error handling. It sets `Exchange.AUTHENTICATION_FAILURE_POLICY_ID` to `CedarSecurityPolicy` on rejection and clears that header before the next check. Result `toString()` omits input and diagnostic contents. An evaluation failure of one exchange is logged at `WARN` with the exception class, or with the evaluator’s own reason when it rejected the input (an expression that did not yield an entity UID, a null or oversized context, invalid provider entity data); the SDK’s message is never logged. Do not use principal/resource values as metric labels or log an entire exchange to diagnose a decision.

## Validated resources and reload

Startup loads bounded resources, parses policy and schema, validates their compatibility, and validates static entities. Every authorization enables SDK request validation; the entities a provider adds are validated against the same schema for that request, while the static entities were validated when the snapshot was loaded. `maxResourceSize` defaults to 1 MiB per resource, explicit context JSON, and provider entity JSON. Resources close after loading; a Rust toolchain and a remote authorization service are not required.

An endpoint’s `reload()` explicitly loads and validates a complete candidate before publishing it atomically. A failed reload throws a sanitized exception and keeps the previous revision active. Its message, also logged at `WARN`, names the step (reading, parsing or validating), the option (`policiesResource`, `schemaResource` or `entitiesResource`), the exception class and, for a failed policy validation, the policy identifiers and error kinds; the SDK message, which can contain policy text or entity attributes, is neither logged nor kept as the cause. A failed first start says that no revision is active. Concurrent exchanges use a single old or new immutable snapshot, never partially mutated policy/schema/entity collections. No SDK `PolicySet` or mutable entity collection is exposed. There is no filesystem watcher or per-message resource reload.

`CedarSecurityPolicy.reload()` reloads its active evaluator. One policy bean can guard several route segments in the same CamelContext; the last segment stopping releases the evaluator. Use separate policy beans for separate CamelContexts. Stopping and starting an endpoint or policy reloads resources and rechecks native availability. JNI loading is JVM-scoped and the SDK has no per-engine native close operation.

An optional `CedarEntityProvider` returns request-scoped Cedar entity JSON:

```java
CedarEntityProvider provider = exchange -> entityRepository.loadCedarEntities(exchange);
```

The provider owns its I/O deadlines, cache freshness and authorization-data provenance. Provider entities are combined with static entities for this request; duplicate UIDs are rejected. Malformed or schema-invalid provider data produces `ERROR`. No exchange, provider data or credential is retained in the result.

## SPIFFE identity and DSL examples

Authenticate the transport first. A `SpiffeSecurityPolicy` on a consumer configured for verified mutual TLS records `CamelSpiffePeerId` as an exchange property. These examples enter `direct:verifiedWorkload` only from that authenticated route segment:

```java
from("netty-http:https://0.0.0.0:8443/orders?sslContextParameters=#spiffeSsl")
    .policy(spiffePolicy) // configured to verify/authorize the peer certificate
    .to("direct:verifiedWorkload");
```

`spiffeSsl` and `spiffePolicy` must be configured as described in [SPIFFE mutual TLS](spiffe-component.md). An untrusted message header is not a verified identity. Do not route unauthenticated callers directly to the internal entry point or copy caller headers into the identity property.

The supplied `CedarEntityUidExpression` constructs UID values as data from a configured entity type and exactly one constant `id` or `exchangeProperty`. It safely handles quotes in identifiers; never concatenate an external identifier into policy text.

Use these files on the classpath:

```cedar
// authz.cedar
permit(principal == User::"spiffe://example.org/frontend",
       action == Action::"read", resource == Doc::"budget");
```

```cedar
// authz.cedarschema
entity User;
entity Doc;
action "read" appliesTo {principal: User, resource: Doc, context: {}};
```

### Java

```java
CedarEntityUidExpression principal = new CedarEntityUidExpression();
principal.setEntityType("User");
principal.setExchangeProperty("CamelSpiffePeerId");
CedarEntityUidExpression action = new CedarEntityUidExpression();
action.setEntityType("Action");
action.setId("read");
CedarEntityUidExpression resource = new CedarEntityUidExpression();
resource.setEntityType("Doc");
resource.setId("budget");
CedarSecurityPolicy cedar = new CedarSecurityPolicy();
cedar.setPoliciesResource("classpath:authz.cedar");
cedar.setSchemaResource("classpath:authz.cedarschema");
cedar.setPrincipal(principal);
cedar.setAction(action);
cedar.setResource(resource);
from("direct:verifiedWorkload").policy(cedar).to("bean:orderService");
```

For decision-only evaluation, register the three expressions and use:

```java
from("direct:verifiedWorkload")
    .to("cedar:authorize?policiesResource=classpath:authz.cedar"
        + "&schemaResource=classpath:authz.cedarschema&principal=#bean:principal"
        + "&action=#bean:action&resource=#bean:resource")
    .process(exchange -> {
        CedarAuthorizationResult result = exchange.getProperty(
            CedarConstants.AUTHORIZATION_RESULT, CedarAuthorizationResult.class);
        // The route decides what to do with ALLOW, DENY and ERROR.
    });
```

### XML

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:camel="http://camel.apache.org/schema/spring">
  <bean id="principal" class="org.apache.camel.component.cedar.CedarEntityUidExpression">
    <property name="entityType" value="User"/>
    <property name="exchangeProperty" value="CamelSpiffePeerId"/>
  </bean>
  <bean id="action" class="org.apache.camel.component.cedar.CedarEntityUidExpression">
    <property name="entityType" value="Action"/><property name="id" value="read"/>
  </bean>
  <bean id="resource" class="org.apache.camel.component.cedar.CedarEntityUidExpression">
    <property name="entityType" value="Doc"/><property name="id" value="budget"/>
  </bean>
  <bean id="cedarPolicy" class="org.apache.camel.component.cedar.CedarSecurityPolicy">
    <property name="policiesResource" value="classpath:authz.cedar"/>
    <property name="schemaResource" value="classpath:authz.cedarschema"/>
    <property name="principal" ref="principal"/><property name="action" ref="action"/>
    <property name="resource" ref="resource"/>
  </bean>
  <camel:camelContext>
    <camel:route>
      <camel:from uri="direct:verifiedWorkload"/>
      <camel:policy ref="cedarPolicy"><camel:to uri="bean:orderService"/></camel:policy>
    </camel:route>
  </camel:camelContext>
</beans>
```

### YAML

```yaml
- beans:
    - name: principal
      type: org.apache.camel.component.cedar.CedarEntityUidExpression
      properties:
        entityType: User
        exchangeProperty: CamelSpiffePeerId
    - name: action
      type: org.apache.camel.component.cedar.CedarEntityUidExpression
      properties: {entityType: Action, id: read}
    - name: resource
      type: org.apache.camel.component.cedar.CedarEntityUidExpression
      properties: {entityType: Doc, id: budget}
    - name: cedarPolicy
      type: org.apache.camel.component.cedar.CedarSecurityPolicy
      properties:
        policiesResource: classpath:authz.cedar
        schemaResource: classpath:authz.cedarschema
        principal: '#bean:principal'
        action: '#bean:action'
        resource: '#bean:resource'
- from:
    uri: direct:verifiedWorkload
    steps:
      - policy:
          ref: cedarPolicy
          steps:
            - to: bean:orderService
```

## Deployment targets

This preview uses Cedar Java 4.11.0’s `uber` classifier, including its native library. Execution is tested on Linux amd64 with glibc and Java 21. The artifact also packages Linux arm64 GNU/glibc, macOS amd64/arm64, and Windows amd64 libraries; packaging inspection is not runtime validation of those targets. Stock musl Linux, ppc64le and s390x have no matching bundled library. GraalVM native image is not validated or advertised by this component.

Native extraction needs an appropriate writable, executable location. Use a tested glibc JVM image and verify startup in your deployment image; a read-only or `noexec` temporary filesystem requires an explicit native-loading configuration following the Cedar Java and JNE documentation. Startup errors name the exception class, the operating system and the architecture when the native library cannot be initialized, and the engine version when the SDK JAR declares one. Cedar uses Jackson 2 in its normal packages; it does not use Camel’s Jackson 3 serializer. The first implementation does not modify the SDK’s JVM-global native cache settings.