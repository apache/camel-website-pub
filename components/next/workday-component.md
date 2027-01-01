# Workday

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The **Workday** component reads custom reports through Workday Report-as-a-Service (RaaS) and resources of the Workday REST API.

-   **Category**: Cloud, API, SaaS
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/workday.md), [Quarkus](../../camel-quarkus/next/reference/extensions/workday.md) (JVM only)
-   **Secrets**: [`clientSecret`](#_endpoint_query_option_clientSecret), [`tokenRefresh`](#_endpoint_query_option_tokenRefresh), [`clientId`](#_endpoint_query_option_clientId)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-workday</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-workday-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-workday</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-workday` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Usage

The entity is `report` (a Workday report as a service) or `commonAPI` (the Workday REST API), and the path is the path of the report or of the API resource.

The credentials come from the API client that Workday generates for the integration. Configure them as an OAuth profile of `camel-oauth`, which must be on the classpath, and set the name of the profile in the `oauthProfile` option:

```properties
camel.oauth.workday.grant-type=refresh-token
camel.oauth.workday.client-id=my-client
camel.oauth.workday.client-secret=my-secret
camel.oauth.workday.refresh-token=my-refresh-token
camel.oauth.workday.token-endpoint=https://impl.workday.com/ccx/oauth2/my-tenant/token
```

The access token is cached and used for all calls until it expires. When Workday refuses it earlier with HTTP 401, the component requests a new one and sends the call once more. For all the properties of a profile, see [OAuth](../4.22.x/others/oauth.md).

The `clientId`, `clientSecret` and `tokenRefresh` options are deprecated: with them, the component requests a new access token before each call. They are not used when `oauthProfile` is set.

The following route reads a report every hour. The body is the JSON of the report:

```yaml
- route:
    from:
      uri: timer:employees
      parameters:
        period: 3600000
      steps:
        - to:
            uri: workday:report:/ISU_Camel/Custom_Report_Employees
            parameters:
              host: impl.workday.com
              tenant: "{{workday.tenant}}"
              oauthProfile: workday
        - log:
            message: "${body}"
```

The following route reads the workers through the Common API:

```yaml
- route:
    from:
      uri: direct:workers
      steps:
        - to:
            uri: workday:commonAPI:/workers
            parameters:
              host: impl.workday.com
              tenant: "{{workday.tenant}}"
              oauthProfile: workday
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Workday endpoint is configured using URI syntax:

```
workday:entity:path
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **entity** (producer) | 
**Required** What the producer reads: report reads a custom report through Workday Report-as-a-Service (RaaS), and commonAPI reads a resource of the Workday REST API (Common API v1).

Enum values:

-   report
    
-   commonAPI
    





 |  | Entity |
| **path** (producer) | **Required** The path of what to read. For report, the path of the custom report as /\\{report owner}/\\{report name}, which is added to [https://{host}/ccx/service/customreport2/{tenant}](https://{host}/ccx/service/customreport2/{tenant}); the endpoint parameters that are not options of this component are added to the report URL as query parameters. For commonAPI, the path of a REST API resource, such as /workers or /workers/{ID} with a 32-character Workday ID, which is added to [https://{host}/ccx/api/v1/{tenant}](https://{host}/ccx/api/v1/{tenant}); only the resources the component knows are accepted. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The host name of the Workday API service of the tenant, such as wd2-impl-services1.workday.com, without scheme or path. The component always calls it over HTTPS. |  | String |
| **reportFormat** (common) | 
The output format that Report-as-a-Service is asked for, sent as the format query parameter of the report URL. Only used by the report entity.

Enum values:

-   json
    





 | json | String |
| **tenant** (common) | **Required** The name of the Workday tenant, which is part of the token, report and REST API URLs. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **httpConnectionManager** (advanced) | The Apache HttpClient connection pool (PoolingHttpClientConnectionManager) that is used for the token requests and the Workday calls. By default each endpoint has its own pool, with the HttpClient defaults of 25 connections in total and 5 per route. |  | PoolingHttpClientConnectionManager |
| **clientId** (security) | **Deprecated** The client ID of the API client that is registered in Workday for the integration. It is sent with the client secret (HTTP Basic authentication) to the OAuth 2.0 token endpoint of the tenant. Deprecation note: Use oauthProfile instead. |  | String |
| **clientSecret** (security) | **Deprecated** The client secret of the API client that is registered in Workday for the integration. It is sent with the client ID (HTTP Basic authentication) to the OAuth 2.0 token endpoint of the tenant. Deprecation note: Use oauthProfile instead. |  | String |
| **oauthProfile** (security) | The name of a camel-oauth profile that gives the access token of the Workday calls. Its properties are camel.oauth.NAME.\*, with grant-type=refresh-token and the token endpoint of the tenant, [https://{host}/ccx/oauth2/{tenant}/token](https://{host}/ccx/oauth2/{tenant}/token). The access token is cached until it expires, and requested again when Workday refuses it (HTTP 401). Requires camel-oauth on the classpath. When set, clientId, clientSecret and tokenRefresh are not used. |  | String |
| **tokenRefresh** (security) | **Deprecated** The OAuth 2.0 refresh token that Workday generated for the integration system user. Before each call the component exchanges it for an access token at [https://{host}/ccx/oauth2/{tenant}/token](https://{host}/ccx/oauth2/{tenant}/token). Deprecation note: Use oauthProfile instead. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.workday.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Workday component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelWorkdayURL** (producer) Constant: [`WORKDAY_URL_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-workday/latest/org/apache/camel/component/workday/producer/WorkdayDefaultProducer.html#WORKDAY_URL_HEADER) | The URL that the producer called: the report URL with its query parameters, or the URL of the REST API resource. |  | String |

## Message Body

The message body at each side of the Workday component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body is not read: the report or the API resource is the path, and the report parameters are the other options of the endpoint. |
| **Producer output** | `text` (`java.lang.String`), as json | The JSON that Workday answers, as text: the report (in the reportFormat) or the API resource; unmarshal it to work with its fields. The URL called is in the CamelWorkdayURL header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).