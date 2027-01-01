# ServiceNow

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The ServiceNow component provides access to ServiceNow platform through their REST API.

The component supports multiple versions of ServiceNow platform with default to Helsinki.

-   **Category**: API, Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/servicenow.md), [Quarkus](../../camel-quarkus/next/reference/extensions/servicenow.md) (JVM and native)
-   **Secrets**: [`oauthClientSecret`](#_endpoint_query_option_oauthClientSecret), [`password`](#_endpoint_query_option_password), [`oauthClientId`](#_endpoint_query_option_oauthClientId), [`userName`](#_endpoint_query_option_userName), [`proxyPassword`](#_endpoint_query_option_proxyPassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-servicenow</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-servicenow-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-servicenow</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-servicenow` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
servicenow://instanceName?[options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (45) | [Component Options](#_generated_component) (48) | [Message Headers](#_generated_headers) (68) | [Message Body](#_generated_body)

Table 1. API Mapping    
| CamelServiceNowResource | CamelServiceNowAction | Method | API URI |
| --- | --- | --- | --- |
| TABLE | RETRIEVE | GET | /api/now/v1/table/{table\_name}/{sys\_id} |
| CREATE | POST | /api/now/v1/table/{table\_name} |
| MODIFY | PUT | /api/now/v1/table/{table\_name}/{sys\_id} |
| DELETE | DELETE | /api/now/v1/table/{table\_name}/{sys\_id} |
| UPDATE | PATCH | /api/now/v1/table/{table\_name}/{sys\_id} |
| AGGREGATE | RETRIEVE | GET | /api/now/v1/stats/{table\_name} |
| IMPORT | RETRIEVE | GET | /api/now/import/{table\_name}/{sys\_id} |
| CREATE | POST | /api/now/import/{table\_name} |
> **Note**
> [Fuji REST API Documentation](http://wiki.servicenow.com/index.php?title=REST_API#Available_APIs)

Table 2. API Mapping     
| CamelServiceNowResource | CamelServiceNowAction | CamelServiceNowActionSubject | Method | API URI |
| --- | --- | --- | --- | --- |
| TABLE | RETRIEVE | 
 | GET | /api/now/v1/table/{table\_name}/{sys\_id} |
| CREATE | 

 | POST | /api/now/v1/table/{table\_name} |
| MODIFY | 

 | PUT | /api/now/v1/table/{table\_name}/{sys\_id} |
| DELETE | 

 | DELETE | /api/now/v1/table/{table\_name}/{sys\_id} |
| UPDATE | 

 | PATCH | /api/now/v1/table/{table\_name}/{sys\_id} |
| AGGREGATE | RETRIEVE | 

 | GET | /api/now/v1/stats/{table\_name} |
| IMPORT | RETRIEVE | 

 | GET | /api/now/import/{table\_name}/{sys\_id} |
| CREATE | 

 | POST | /api/now/import/{table\_name} |
| ATTACHMENT | RETRIEVE | 

 | GET | /api/now/api/now/attachment/{sys\_id} |
| CONTENT | 

 | GET | /api/now/attachment/{sys\_id}/file |
| UPLOAD | 

 | POST | /api/now/api/now/attachment/file |
| DELETE | 

 | DELETE | /api/now/attachment/{sys\_id} |
| SCORECARDS | RETRIEVE | PERFORMANCE\_ANALYTICS | GET | /api/now/pa/scorecards |
| MISC | RETRIEVE | USER\_ROLE\_INHERITANCE | GET | /api/global/user\_role\_inheritance |
| CREATE | IDENTIFY\_RECONCILE | POST | /api/now/identifyreconcile |
| SERVICE\_CATALOG | RETRIEVE | 

 | GET | /sn\_sc/servicecatalog/catalogs/{sys\_id} |
| RETRIEVE | CATEGORIES | GET | /sn\_sc/servicecatalog/catalogs/{sys\_id}/categories |
| SERVICE\_CATALOG\_ITEMS | RETRIEVE | 

 | GET | /sn\_sc/servicecatalog/items/{sys\_id} |
| RETRIEVE | SUBMIT\_GUIDE | POST | /sn\_sc/servicecatalog/items/{sys\_id}/submit\_guide |
| RETRIEVE | CHECKOUT\_GUIDE | POST | /sn\_sc/servicecatalog/items/{sys\_id}/checkout\_guide |
| CREATE | SUBJECT\_CART | POST | /sn\_sc/servicecatalog/items/{sys\_id}/add\_to\_cart |
| CREATE | SUBJECT\_PRODUCER | POST | /sn\_sc/servicecatalog/items/{sys\_id}/submit\_producer |
| SERVICE\_CATALOG\_CARTS | RETRIEVE | 

 | GET | /sn\_sc/servicecatalog/cart |
| RETRIEVE | DELIVERY\_ADDRESS | GET | /sn\_sc/servicecatalog/cart/delivery\_address/{user\_id} |
| RETRIEVE | CHECKOUT | POST | /sn\_sc/servicecatalog/cart/checkout |
| UPDATE | 

 | POST | /sn\_sc/servicecatalog/cart/{cart\_item\_id} |
| UPDATE | CHECKOUT | POST | /sn\_sc/servicecatalog/cart/submit\_order |
| DELETE | 

 | DELETE | /sn\_sc/servicecatalog/cart/{sys\_id}/empty |
| SERVICE\_CATALOG\_CATEGORIES | RETRIEVE | 

 | GET | /sn\_sc/servicecatalog/categories/{sys\_id} |
> **Note**
> [Helsinki REST API Documentation](https://docs.servicenow.com/bundle/helsinki-servicenow-platform/page/integrate/inbound-rest/reference/r_RESTResources.html)

## Examples:

Retrieve 10 Incidents

```java
context.addRoutes(new RouteBuilder() {
    public void configure() {
       from("direct:servicenow")
           .to("servicenow:{{env:SERVICENOW_INSTANCE}}"
               + "?userName={{env:SERVICENOW_USERNAME}}"
               + "&password={{env:SERVICENOW_PASSWORD}}"
               + "&oauthClientId={{env:SERVICENOW_OAUTH2_CLIENT_ID}}"
               + "&oauthClientSecret={{env:SERVICENOW_OAUTH2_CLIENT_SECRET}}")
           .to("mock:servicenow");
    }
});

FluentProducerTemplate.on(context)
    .withHeader(ServiceNowConstants.RESOURCE, "table")
    .withHeader(ServiceNowConstants.ACTION, ServiceNowConstants.ACTION_RETRIEVE)
    .withHeader(ServiceNowConstants.SYSPARM_LIMIT.getId(), "10")
    .withHeader(ServiceNowConstants.TABLE, "incident")
    .withHeader(ServiceNowConstants.MODEL, Incident.class)
    .to("direct:servicenow")
    .send();
```

In YAML, the route sets the action and the limit as headers, and the resource and the table as endpoint options:

```yaml
- route:
    from:
      uri: direct:servicenow
      steps:
        - setHeader:
            name: CamelServiceNowAction
            expression:
              constant:
                expression: retrieve
        - setHeader:
            name: CamelServiceNowLimit
            expression:
              constant:
                expression: "10"
        - to:
            uri: "servicenow:{{env:SERVICENOW_INSTANCE}}"
            parameters:
              resource: table
              table: incident
              userName: "{{env:SERVICENOW_USERNAME}}"
              password: "{{env:SERVICENOW_PASSWORD}}"
              oauthClientId: "{{env:SERVICENOW_OAUTH2_CLIENT_ID}}"
              oauthClientSecret: "{{env:SERVICENOW_OAUTH2_CLIENT_SECRET}}"
        - log:
            message: "${body}"
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The ServiceNow endpoint is configured using URI syntax:

```
servicenow:instanceName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **instanceName** (producer) | **Required** The name of the ServiceNow instance, the first part of its host name {instanceName}.service-now.com. The producer builds the default apiUrl and oauthTokenUrl from it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiUrl** (producer) | The base URL of the ServiceNow REST API. If not set, [https://{instanceName}.service-now.com/api](https://{instanceName}.service-now.com/api) is used. |  | String |
| **display** (producer) | 
Which scorecards a scorecards request returns by the Display field of their indicator: true for only those with Display selected, all for any (sysparm\_display). The CamelServiceNowDisplay header replaces this option.

Enum values:

-   false
    
-   true
    
-   all
    





 | true | String |
| **displayValue** (producer) | 

Whether ServiceNow returns the display values (true), the actual values (false) or both (all) of the fields (sysparm\_display\_value). The CamelServiceNowDisplayValue header replaces this option.

Enum values:

-   false
    
-   true
    
-   all
    





 | false | String |
| **excludeReferenceLink** (producer) | Whether ServiceNow leaves out the Table API links of reference fields in the response (sysparm\_exclude\_reference\_link). The CamelServiceNowExcludeReferenceLink header replaces this option. | false | Boolean |
| **favorites** (producer) | Whether a scorecards request returns only the scorecards that are favorites of the user (sysparm\_favorites). The CamelServiceNowFavorites header replaces this option. |  | Boolean |
| **includeAggregates** (producer) | Whether a scorecards request returns all available aggregates of an indicator, also when an aggregate is already applied (sysparm\_include\_aggregates). The CamelServiceNowIncludeAggregates header replaces this option. | false | Boolean |
| **includeAvailableAggregates** (producer) | Whether a scorecards request returns all available aggregates of an indicator when no aggregate is applied (sysparm\_include\_available\_aggregates). The CamelServiceNowIncludeAvailableAggregates header replaces this option. | false | Boolean |
| **includeAvailableBreakdowns** (producer) | Whether a scorecards request returns all available breakdowns of an indicator (sysparm\_include\_available\_breakdowns). The CamelServiceNowIncludeAvailableBreakdowns header replaces this option. | false | Boolean |
| **includeScoreNotes** (producer) | Whether a scorecards request returns the notes of each score, with their text, author and time (sysparm\_include\_score\_notes). The CamelServiceNowIncludeScoreNotes header replaces this option. | false | Boolean |
| **includeScores** (producer) | Whether a scorecards request returns all scores of a scorecard instead of only the most recent one (sysparm\_include\_scores). The CamelServiceNowIncludeScores header replaces this option. | false | Boolean |
| **inputDisplayValue** (producer) | Whether ServiceNow treats the field values of a create or change as display values instead of actual values (sysparm\_input\_display\_value). The CamelServiceNowInputDisplayValue header replaces this option. | false | Boolean |
| **key** (producer) | Whether a scorecards request returns only the scorecards of key indicators (sysparm\_key). The CamelServiceNowKey header replaces this option. |  | Boolean |
| **models** (producer) | The model class per table name, used for both the request and the response. A table with no class uses a Map. The CamelServiceNowModel header replaces this option. This is a multi-value option with prefix: model. |  | Map |
| **perPage** (producer) | The maximum number of scorecards that a scorecards request returns per page, at most 100 (sysparm\_per\_page). The CamelServiceNowPerPage header replaces this option. | 10 | Integer |
| **release** (producer) | 

The ServiceNow release whose REST APIs the producer calls. FUJI supports the table, aggregate and import resources, and HELSINKI all resources. GENEVA is not supported.

Enum values:

-   FUJI
    
-   GENEVA
    
-   HELSINKI
    





 | HELSINKI | ServiceNowRelease |
| **requestModels** (producer) | The class of the request body per table name. The producer fails when the body is not an instance of it, and a table with no class uses a Map. The CamelServiceNowRequestModel and CamelServiceNowModel headers replace this option. This is a multi-value option with prefix: request-model. |  | Map |
| **resource** (producer) | The REST API that the producer calls when the CamelServiceNowResource header is not set: table, aggregate, import, attachment, scorecards, misc, service\_catalog, service\_catalog\_items, service\_catalog\_cart or service\_catalog\_categories. The FUJI release supports only table, aggregate and import. |  | String |
| **responseModels** (producer) | The class per table name that the producer converts the result to. A table with no class uses a Map. The CamelServiceNowResponseModel and CamelServiceNowModel headers replace this option. This is a multi-value option with prefix: response-model. |  | Map |
| **sortBy** (producer) | 

The value that a scorecards request sorts the scorecards by (sysparm\_sortby). If not set, ServiceNow sorts by value. The CamelServiceNowSortBy header replaces this option.

Enum values:

-   value
    
-   change
    
-   changeperc
    
-   gap
    
-   gapperc
    
-   duedate
    
-   name
    
-   order
    
-   default
    
-   group
    
-   indicator\_group
    
-   frequency
    
-   target
    
-   date
    
-   trend
    
-   bullet
    
-   direction
    





 |  | String |
| **sortDir** (producer) | 

The sort direction of a scorecards request, asc or desc (sysparm\_sortdir). If not set, ServiceNow sorts in descending order. The CamelServiceNowSortDir header replaces this option.

Enum values:

-   asc
    
-   desc
    





 |  | String |
| **suppressAutoSysField** (producer) | Whether ServiceNow does not generate the system fields, such as sys\_updated\_on, when a record is created or changed (sysparm\_suppress\_auto\_sys\_field). The CamelServiceNowSuppressAutoSysField header replaces this option. | false | Boolean |
| **suppressPaginationHeader** (producer) | Whether ServiceNow leaves out the Link header of the response (sysparm\_suppress\_pagination\_header), from which the producer sets the CamelServiceNowOffsetNext, CamelServiceNowOffsetPrev, CamelServiceNowOffsetFirst and CamelServiceNowOffsetLast headers. The CamelServiceNowSuppressPaginationHeader header replaces this option. | false | Boolean |
| **table** (producer) | The name of the table, for example incident, for the table, aggregate and import resources. The CamelServiceNowTable header replaces this option. The table name also selects the class of the models, requestModels and responseModels options. |  | String |
| **target** (producer) | Whether a scorecards request returns only the scorecards that have a target (sysparm\_target). The CamelServiceNowTarget header replaces this option. |  | Boolean |
| **topLevelOnly** (producer) | Whether the categories of a catalog (the categories subject of the service\_catalog resource) are only those whose parent is the catalog (sysparm\_top\_level\_only). The CamelServiceNowTopLevelOnly header replaces this option. |  | Boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **apiVersion** (advanced) | The version of the REST API, for example v1, which the producer adds to the request path. If not set, the path has no version and ServiceNow uses the latest one. The CamelServiceNowApiVersion header replaces this option. |  | String |
| **dateFormat** (advanced) | The java.time.format.DateTimeFormatter pattern of the LocalDate fields of the models in the JSON. It is not used when the mapper option is set. | yyyy-MM-dd | String |
| **dateTimeFormat** (advanced) | The java.time.format.DateTimeFormatter pattern of the LocalDateTime fields of the models in the JSON. It is not used when the mapper option is set. | yyyy-MM-dd HH:mm:ss | String |
| **httpClientPolicy** (advanced) | To use a custom Apache CXF org.apache.cxf.transports.http.configuration.HTTPClientPolicy for the HTTP connection, for example for timeouts. When it is set, the proxyHost and proxyPort options are not used. |  | HTTPClientPolicy |
| **mapper** (advanced) | To use a custom Jackson tools.jackson.databind.ObjectMapper, which must be a JsonMapper, to convert the request and the response. When it is set, the dateFormat, timeFormat and dateTimeFormat options are not used. |  | ObjectMapper |
| **proxyAuthorizationPolicy** (advanced) | To use a custom Apache CXF org.apache.cxf.configuration.security.ProxyAuthorizationPolicy for the authentication to the proxy. When it is set, the proxyUserName and proxyPassword options are not used. |  | ProxyAuthorizationPolicy |
| **retrieveTargetRecordOnImport** (advanced) | Whether the create action of the import resource returns the record that the import inserted into the target table, which the producer reads with a second request, instead of the import set result. The CamelServiceNowRetrieveTargetRecord header replaces this option. | false | Boolean |
| **timeFormat** (advanced) | The java.time.format.DateTimeFormatter pattern of the LocalTime fields of the models in the JSON. It is not used when the mapper option is set. | HH:mm:ss | String |
| **proxyHost** (proxy) | The host name of the HTTP proxy. The proxy is used only when proxyPort is also set and httpClientPolicy is not set. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy, used with proxyHost. |  | Integer |
| **oauthClientId** (security) | The client ID of the OAuth application in ServiceNow. When it and oauthClientSecret are set, the producer gets an access token from oauthTokenUrl with the password grant of userName and password, and sends the token instead of basic authentication. |  | String |
| **oauthClientSecret** (security) | The client secret of the OAuth application in ServiceNow, used with oauthClientId. |  | String |
| **oauthTokenUrl** (security) | The URL of the OAuth token endpoint of ServiceNow. If not set, [https://{instanceName}.service-now.com/oauth\_token.do](https://{instanceName}.service-now.com/oauth_token.do) is used. |  | String |
| **password** (security) | **Required** The password of the ServiceNow account, used with userName. |  | String |
| **proxyPassword** (security) | The password for basic authentication to the proxy, used with proxyUserName. |  | String |
| **proxyUserName** (security) | The user name for basic authentication to the proxy. It is used only when proxyPassword is also set and proxyAuthorizationPolicy is not set. |  | String |
| **sslContextParameters** (security) | The TLS configuration of the connection to the REST API. If not set and useGlobalSslContextParameters is enabled on the component, the global SSL context parameters are used. |  | SSLContextParameters |
| **userName** (security) | **Required** The user name of the ServiceNow account. The producer sends it with basic authentication, or in the OAuth password grant when oauthClientId and oauthClientSecret are set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.servicenow.`

All 48 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiUrl** (producer) | The base URL of the ServiceNow REST API. If not set, [https://{instanceName}.service-now.com/api](https://{instanceName}.service-now.com/api) is used. |  | String |
| **configuration** (producer) | The shared configuration of the endpoints. Each endpoint starts from a copy of it. |  | ServiceNowConfiguration |
| **display** (producer) | 
Which scorecards a scorecards request returns by the Display field of their indicator: true for only those with Display selected, all for any (sysparm\_display). The CamelServiceNowDisplay header replaces this option.

Enum values:

-   false
    
-   true
    
-   all
    





 | true | String |
| **displayValue** (producer) | 

Whether ServiceNow returns the display values (true), the actual values (false) or both (all) of the fields (sysparm\_display\_value). The CamelServiceNowDisplayValue header replaces this option.

Enum values:

-   false
    
-   true
    
-   all
    





 | false | String |
| **excludeReferenceLink** (producer) | Whether ServiceNow leaves out the Table API links of reference fields in the response (sysparm\_exclude\_reference\_link). The CamelServiceNowExcludeReferenceLink header replaces this option. | false | Boolean |
| **favorites** (producer) | Whether a scorecards request returns only the scorecards that are favorites of the user (sysparm\_favorites). The CamelServiceNowFavorites header replaces this option. |  | Boolean |
| **includeAggregates** (producer) | Whether a scorecards request returns all available aggregates of an indicator, also when an aggregate is already applied (sysparm\_include\_aggregates). The CamelServiceNowIncludeAggregates header replaces this option. | false | Boolean |
| **includeAvailableAggregates** (producer) | Whether a scorecards request returns all available aggregates of an indicator when no aggregate is applied (sysparm\_include\_available\_aggregates). The CamelServiceNowIncludeAvailableAggregates header replaces this option. | false | Boolean |
| **includeAvailableBreakdowns** (producer) | Whether a scorecards request returns all available breakdowns of an indicator (sysparm\_include\_available\_breakdowns). The CamelServiceNowIncludeAvailableBreakdowns header replaces this option. | false | Boolean |
| **includeScoreNotes** (producer) | Whether a scorecards request returns the notes of each score, with their text, author and time (sysparm\_include\_score\_notes). The CamelServiceNowIncludeScoreNotes header replaces this option. | false | Boolean |
| **includeScores** (producer) | Whether a scorecards request returns all scores of a scorecard instead of only the most recent one (sysparm\_include\_scores). The CamelServiceNowIncludeScores header replaces this option. | false | Boolean |
| **inputDisplayValue** (producer) | Whether ServiceNow treats the field values of a create or change as display values instead of actual values (sysparm\_input\_display\_value). The CamelServiceNowInputDisplayValue header replaces this option. | false | Boolean |
| **key** (producer) | Whether a scorecards request returns only the scorecards of key indicators (sysparm\_key). The CamelServiceNowKey header replaces this option. |  | Boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **models** (producer) | The model class per table name, used for both the request and the response. A table with no class uses a Map. The CamelServiceNowModel header replaces this option. This is a multi-value option with prefix: model. |  | Map |
| **perPage** (producer) | The maximum number of scorecards that a scorecards request returns per page, at most 100 (sysparm\_per\_page). The CamelServiceNowPerPage header replaces this option. | 10 | Integer |
| **release** (producer) | 

The ServiceNow release whose REST APIs the producer calls. FUJI supports the table, aggregate and import resources, and HELSINKI all resources. GENEVA is not supported.

Enum values:

-   FUJI
    
-   GENEVA
    
-   HELSINKI
    





 | HELSINKI | ServiceNowRelease |
| **requestModels** (producer) | The class of the request body per table name. The producer fails when the body is not an instance of it, and a table with no class uses a Map. The CamelServiceNowRequestModel and CamelServiceNowModel headers replace this option. This is a multi-value option with prefix: request-model. |  | Map |
| **resource** (producer) | The REST API that the producer calls when the CamelServiceNowResource header is not set: table, aggregate, import, attachment, scorecards, misc, service\_catalog, service\_catalog\_items, service\_catalog\_cart or service\_catalog\_categories. The FUJI release supports only table, aggregate and import. |  | String |
| **responseModels** (producer) | The class per table name that the producer converts the result to. A table with no class uses a Map. The CamelServiceNowResponseModel and CamelServiceNowModel headers replace this option. This is a multi-value option with prefix: response-model. |  | Map |
| **sortBy** (producer) | 

The value that a scorecards request sorts the scorecards by (sysparm\_sortby). If not set, ServiceNow sorts by value. The CamelServiceNowSortBy header replaces this option.

Enum values:

-   value
    
-   change
    
-   changeperc
    
-   gap
    
-   gapperc
    
-   duedate
    
-   name
    
-   order
    
-   default
    
-   group
    
-   indicator\_group
    
-   frequency
    
-   target
    
-   date
    
-   trend
    
-   bullet
    
-   direction
    





 |  | String |
| **sortDir** (producer) | 

The sort direction of a scorecards request, asc or desc (sysparm\_sortdir). If not set, ServiceNow sorts in descending order. The CamelServiceNowSortDir header replaces this option.

Enum values:

-   asc
    
-   desc
    





 |  | String |
| **suppressAutoSysField** (producer) | Whether ServiceNow does not generate the system fields, such as sys\_updated\_on, when a record is created or changed (sysparm\_suppress\_auto\_sys\_field). The CamelServiceNowSuppressAutoSysField header replaces this option. | false | Boolean |
| **suppressPaginationHeader** (producer) | Whether ServiceNow leaves out the Link header of the response (sysparm\_suppress\_pagination\_header), from which the producer sets the CamelServiceNowOffsetNext, CamelServiceNowOffsetPrev, CamelServiceNowOffsetFirst and CamelServiceNowOffsetLast headers. The CamelServiceNowSuppressPaginationHeader header replaces this option. | false | Boolean |
| **table** (producer) | The name of the table, for example incident, for the table, aggregate and import resources. The CamelServiceNowTable header replaces this option. The table name also selects the class of the models, requestModels and responseModels options. |  | String |
| **target** (producer) | Whether a scorecards request returns only the scorecards that have a target (sysparm\_target). The CamelServiceNowTarget header replaces this option. |  | Boolean |
| **topLevelOnly** (producer) | Whether the categories of a catalog (the categories subject of the service\_catalog resource) are only those whose parent is the catalog (sysparm\_top\_level\_only). The CamelServiceNowTopLevelOnly header replaces this option. |  | Boolean |
| **apiVersion** (advanced) | The version of the REST API, for example v1, which the producer adds to the request path. If not set, the path has no version and ServiceNow uses the latest one. The CamelServiceNowApiVersion header replaces this option. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **dateFormat** (advanced) | The java.time.format.DateTimeFormatter pattern of the LocalDate fields of the models in the JSON. It is not used when the mapper option is set. | yyyy-MM-dd | String |
| **dateTimeFormat** (advanced) | The java.time.format.DateTimeFormatter pattern of the LocalDateTime fields of the models in the JSON. It is not used when the mapper option is set. | yyyy-MM-dd HH:mm:ss | String |
| **httpClientPolicy** (advanced) | To use a custom Apache CXF org.apache.cxf.transports.http.configuration.HTTPClientPolicy for the HTTP connection, for example for timeouts. When it is set, the proxyHost and proxyPort options are not used. |  | HTTPClientPolicy |
| **instanceName** (advanced) | The name of the ServiceNow instance for the endpoints whose URI does not name one. |  | String |
| **mapper** (advanced) | To use a custom Jackson tools.jackson.databind.ObjectMapper, which must be a JsonMapper, to convert the request and the response. When it is set, the dateFormat, timeFormat and dateTimeFormat options are not used. |  | ObjectMapper |
| **proxyAuthorizationPolicy** (advanced) | To use a custom Apache CXF org.apache.cxf.configuration.security.ProxyAuthorizationPolicy for the authentication to the proxy. When it is set, the proxyUserName and proxyPassword options are not used. |  | ProxyAuthorizationPolicy |
| **retrieveTargetRecordOnImport** (advanced) | Whether the create action of the import resource returns the record that the import inserted into the target table, which the producer reads with a second request, instead of the import set result. The CamelServiceNowRetrieveTargetRecord header replaces this option. | false | Boolean |
| **timeFormat** (advanced) | The java.time.format.DateTimeFormatter pattern of the LocalTime fields of the models in the JSON. It is not used when the mapper option is set. | HH:mm:ss | String |
| **proxyHost** (proxy) | The host name of the HTTP proxy. The proxy is used only when proxyPort is also set and httpClientPolicy is not set. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy, used with proxyHost. |  | Integer |
| **oauthClientId** (security) | The client ID of the OAuth application in ServiceNow. When it and oauthClientSecret are set, the producer gets an access token from oauthTokenUrl with the password grant of userName and password, and sends the token instead of basic authentication. |  | String |
| **oauthClientSecret** (security) | The client secret of the OAuth application in ServiceNow, used with oauthClientId. |  | String |
| **oauthTokenUrl** (security) | The URL of the OAuth token endpoint of ServiceNow. If not set, [https://{instanceName}.service-now.com/oauth\_token.do](https://{instanceName}.service-now.com/oauth_token.do) is used. |  | String |
| **password** (security) | **Required** The password of the ServiceNow account, used with userName. |  | String |
| **proxyPassword** (security) | The password for basic authentication to the proxy, used with proxyUserName. |  | String |
| **proxyUserName** (security) | The user name for basic authentication to the proxy. It is used only when proxyPassword is also set and proxyAuthorizationPolicy is not set. |  | String |
| **sslContextParameters** (security) | The TLS configuration of the connection to the REST API. If not set and useGlobalSslContextParameters is enabled on the component, the global SSL context parameters are used. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSL context parameters of the CamelContext when the sslContextParameters option is not set. | false | boolean |
| **userName** (security) | **Required** The user name of the ServiceNow account. The producer sends it with basic authentication, or in the OAuth password grant when oauthClientId and oauthClientSecret are set. |  | String |

## Message Headers

The ServiceNow component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelServiceNowResource** (producer) Constant: [`RESOURCE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#RESOURCE) | The REST API to call: table, aggregate, import, attachment, scorecards, misc, service\_catalog, service\_catalog\_items, service\_catalog\_cart or service\_catalog\_categories. It replaces the resource option. |  | String |
| **CamelServiceNowAction** (producer) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#ACTION) | The action to perform on the resource: retrieve, content, create, modify, delete, update or upload. For the table resource, modify replaces a record (PUT) and update changes only the fields in the body (PATCH). |  | String |
| **CamelServiceNowActionSubject** (producer) Constant: [`ACTION_SUBJECT`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#ACTION_SUBJECT) | The subject that selects the operation when a resource has several for the same action: categories, cart, producer, submit\_guide, checkout\_guide, performance\_analytics, user\_role\_inheritance, identify\_reconcile, delivery\_address or checkout. The scorecards and misc resources always need one. |  | String |
| **CamelServiceNowModel** (producer) Constant: [`MODEL`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#MODEL) | The class used as both the request model and the response model. It replaces the models option. After a call, the producer sets it to the name of the response model class if it is not set. |  | Class |
| **CamelServiceNowRequestModel** (producer) Constant: [`REQUEST_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#REQUEST_MODEL) | The class of the request body. The producer fails when the body is not an instance of it. It replaces the CamelServiceNowModel header and the requestModels option. |  | Class |
| **CamelServiceNowResponseModel** (producer) Constant: [`RESPONSE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#RESPONSE_MODEL) | The class that the producer converts the result to. It replaces the CamelServiceNowModel header and the responseModels option. After a call, the producer sets it to the name of the response model class if it is not set. |  | Class |
| **CamelServiceNowOffsetNext** (producer) Constant: [`OFFSET_NEXT`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#OFFSET_NEXT) | The sysparm\_offset of the next page of the result, which the producer takes from the Link header of the response, when the response has one. Set it as the CamelServiceNowOffset header of the next call to read that page. |  | String |
| **CamelServiceNowOffsetPrev** (producer) Constant: [`OFFSET_PREV`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#OFFSET_PREV) | The sysparm\_offset of the previous page of the result, which the producer takes from the Link header of the response, when the response has one. Set it as the CamelServiceNowOffset header of the next call to read that page. |  | String |
| **CamelServiceNowOffsetFirst** (producer) Constant: [`OFFSET_FIRST`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#OFFSET_FIRST) | The sysparm\_offset of the first page of the result, which the producer takes from the Link header of the response, when the response has one. Set it as the CamelServiceNowOffset header of the next call to read that page. |  | String |
| **CamelServiceNowOffsetLast** (producer) Constant: [`OFFSET_LAST`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#OFFSET_LAST) | The sysparm\_offset of the last page of the result, which the producer takes from the Link header of the response, when the response has one. Set it as the CamelServiceNowOffset header of the next call to read that page. |  | String |
| **CamelServiceNowContentType** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#CONTENT_TYPE) | The content type of the file that the upload action of the attachment resource sends, which the upload requires. The producer sets it to the Content-Type of the response. |  | String |
| **CamelServiceNowContentEncoding** (producer) Constant: [`CONTENT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#CONTENT_ENCODING) | The Content-Encoding of the response, which the producer sets after a call when the response has one. |  | String |
| **CamelServiceNowContentMeta** (producer) Constant: [`CONTENT_META`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#CONTENT_META) | The metadata of the attachment as a Map, which the producer reads from the X-Attachment-Metadata header of the response of the content action. |  | Map |
| **CamelServiceNowResponseMeta** (producer) Constant: [`RESPONSE_META`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#RESPONSE_META) | The fields of the response other than result, as a Map of their text values. |  | Map |
| **CamelServiceNowApiVersion** (producer) Constant: [`API_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#API_VERSION) | The version of the REST API, for example v1. It replaces the apiVersion option. |  | String |
| **CamelServiceNowResponseType** (producer) Constant: [`RESPONSE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#RESPONSE_TYPE) | The class of the body that the producer set from the result. |  | Class |
| **CamelServiceNowRetrieveTargetRecord** (producer) Constant: [`RETRIEVE_TARGET_RECORD`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#RETRIEVE_TARGET_RECORD) | Whether the create action of the import resource returns the record inserted into the target table instead of the import set result. It replaces the retrieveTargetRecordOnImport option. |  | Boolean |
| **CamelServiceNowTable** (producer) Constant: [`PARAM_TABLE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#PARAM_TABLE_NAME) | The name of the table. It replaces the table option. For the upload action of the attachment resource, it is the table of the record to attach the file to (table\_name). |  | String |
| **CamelServiceNowSysId** (producer) Constant: [`PARAM_SYS_ID`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#PARAM_SYS_ID) | The sys\_id of the record, attachment, catalog, category, item or cart to act on. Without it, the retrieve action of the table and attachment resources lists the records. |  | String |
| **CamelServiceNowUserSysId** (producer) Constant: [`PARAM_USER_SYS_ID`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#PARAM_USER_SYS_ID) | The sys\_id of the user whose roles the user\_role\_inheritance subject of the misc resource returns (user\_sysid). |  | String |
| **CamelServiceNowUserId** (producer) Constant: [`PARAM_USER_ID`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#PARAM_USER_ID) | The ID of the user whose delivery address the delivery\_address subject of the service\_catalog\_cart resource returns. |  | String |
| **CamelServiceNowCartItemId** (producer) Constant: [`PARAM_CART_ITEM_ID`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#PARAM_CART_ITEM_ID) | The ID of the cart item that the update action of the service\_catalog\_cart resource changes. |  | String |
| **CamelServiceNowFileName** (producer) Constant: [`PARAM_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#PARAM_FILE_NAME) | The name of the file that the upload action of the attachment resource creates (file\_name). |  | String |
| **CamelServiceNowTableSysId** (producer) Constant: [`PARAM_TABLE_SYS_ID`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#PARAM_TABLE_SYS_ID) | The sys\_id of the record that the upload action of the attachment resource attaches the file to (table\_sys\_id). |  | String |
| **CamelServiceNowEncryptionContext** (producer) Constant: [`PARAM_ENCRYPTION_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#PARAM_ENCRYPTION_CONTEXT) | The sys\_id of the encryption context that the upload action of the attachment resource encrypts the file with (encryption\_context). |  | String |
| **CamelServiceNowCategory** (producer) Constant: [`SYSPARM_CATEGORY`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_CATEGORY) | The sys\_id of the category to filter the service catalog items by (sysparm\_category). |  | String |
| **CamelServiceNowType** (producer) Constant: [`SYSPARM_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_TYPE) | The type of the service catalog items to return (sysparm\_type). |  | String |
| **CamelServiceNowCatalog** (producer) Constant: [`SYSPARM_CATALOG`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_CATALOG) | The sys\_id of the catalog to filter the service catalog items by (sysparm\_catalog). |  | String |
| **CamelServiceNowQuery** (producer) Constant: [`SYSPARM_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_QUERY) | The encoded query that filters the records, for example active=truepriority=1 (sysparm\_query). |  | String |
| **CamelServiceNowDisplayValue** (producer) Constant: [`SYSPARM_DISPLAY_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_DISPLAY_VALUE) | Whether ServiceNow returns the display values (true), the actual values (false) or both (all) of the fields. It replaces the displayValue option. | false | String |
| **CamelServiceNowInputDisplayValue** (producer) Constant: [`SYSPARM_INPUT_DISPLAY_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_INPUT_DISPLAY_VALUE) | Whether ServiceNow treats the field values of a create or change as display values. It replaces the inputDisplayValue option. | false | Boolean |
| **CamelServiceNowExcludeReferenceLink** (producer) Constant: [`SYSPARM_EXCLUDE_REFERENCE_LINK`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_EXCLUDE_REFERENCE_LINK) | Whether ServiceNow leaves out the Table API links of reference fields. It replaces the excludeReferenceLink option. | false | Boolean |
| **CamelServiceNowFields** (producer) Constant: [`SYSPARM_FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_FIELDS) | The comma-separated names of the fields to return (sysparm\_fields). |  | String |
| **CamelServiceNowLimit** (producer) Constant: [`SYSPARM_LIMIT`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_LIMIT) | The maximum number of records to return (sysparm\_limit). |  | Integer |
| **CamelServiceNowText** (producer) Constant: [`SYSPARM_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_TEXT) | The text to search the service catalog items for (sysparm\_text). |  | String |
| **CamelServiceNowOffset** (producer) Constant: [`SYSPARM_OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_OFFSET) | The index of the first record to return, for paging (sysparm\_offset). |  | Integer |
| **CamelServiceNowView** (producer) Constant: [`SYSPARM_VIEW`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_VIEW) | The UI view whose fields to return: desktop, mobile or both (sysparm\_view). |  | String |
| **CamelServiceNowSuppressAutoSysField** (producer) Constant: [`SYSPARM_SUPPRESS_AUTO_SYS_FIELD`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_SUPPRESS_AUTO_SYS_FIELD) | Whether ServiceNow does not generate the system fields when a record is created or changed. It replaces the suppressAutoSysField option. | false | Boolean |
| **CamelServiceNowSuppressPaginationHeader** (producer) Constant: [`SYSPARM_SUPPRESS_PAGINATION_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_SUPPRESS_PAGINATION_HEADER) | Whether ServiceNow leaves out the Link header of the response, from which the producer reads the paging offsets. It replaces the suppressPaginationHeader option. |  | Boolean |
| **CamelServiceNowMinFields** (producer) Constant: [`SYSPARM_MIN_FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_MIN_FIELDS) | The comma-separated fields whose minimum the aggregate resource returns (sysparm\_min\_fields). |  | String |
| **CamelServiceNowMaxFields** (producer) Constant: [`SYSPARM_MAX_FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_MAX_FIELDS) | The comma-separated fields whose maximum the aggregate resource returns (sysparm\_max\_fields). |  | String |
| **CamelServiceNowSumFields** (producer) Constant: [`SYSPARM_SUM_FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_SUM_FIELDS) | The comma-separated fields whose sum the aggregate resource returns (sysparm\_sum\_fields). |  | String |
| **CamelServiceNowAvgFields** (producer) Constant: [`SYSPARM_AVG_FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_AVG_FIELDS) | The comma-separated fields whose average the aggregate resource returns (sysparm\_avg\_fields). |  | String |
| **CamelServiceNowCount** (producer) Constant: [`SYSPARM_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_COUNT) | Whether the aggregate resource returns the number of records (sysparm\_count). |  | Boolean |
| **CamelServiceNowGroupBy** (producer) Constant: [`SYSPARM_GROUP_BY`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_GROUP_BY) | The comma-separated fields to group the aggregate results by (sysparm\_group\_by). |  | String |
| **CamelServiceNowOrderBy** (producer) Constant: [`SYSPARM_ORDER_BY`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_ORDER_BY) | The comma-separated fields to order the aggregate groups by (sysparm\_order\_by). |  | String |
| **CamelServiceNowHaving** (producer) Constant: [`SYSPARM_HAVING`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_HAVING) | The condition on an aggregate that the groups must meet, as aggregatefieldoperatorvalue, for example countpriority>3 (sysparm\_having). |  | String |
| **CamelServiceNowUUID** (producer) Constant: [`SYSPARM_UUID`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_UUID) | The colon-separated sys\_ids of the indicator, and optionally of its breakdown, element and aggregate, whose scorecards to return (sysparm\_uuid). |  | String |
| **CamelServiceNowBreakdown** (producer) Constant: [`SYSPARM_BREAKDOWN`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_BREAKDOWN) | The sys\_id of the breakdown that organizes the returned scorecards (sysparm\_breakdown). |  | String |
| **CamelServiceNowIncludeScores** (producer) Constant: [`SYSPARM_INCLUDE_SCORES`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_INCLUDE_SCORES) | Whether to return all scores of a scorecard instead of only the most recent one. It replaces the includeScores option. |  | Boolean |
| **CamelServiceNowIncludeScoreNotes** (producer) Constant: [`SYSPARM_INCLUDE_SCORE_NOTES`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_INCLUDE_SCORE_NOTES) | Whether to return the notes of each score. It replaces the includeScoreNotes option. |  | Boolean |
| **CamelServiceNowIncludeAggregates** (producer) Constant: [`SYSPARM_INCLUDE_AGGREGATES`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_INCLUDE_AGGREGATES) | Whether to return all available aggregates of an indicator, also when an aggregate is already applied. It replaces the includeAggregates option. |  | Boolean |
| **CamelServiceNowIncludeAvailableBreakdowns** (producer) Constant: [`SYSPARM_INCLUDE_AVAILABLE_BREAKDOWNS`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_INCLUDE_AVAILABLE_BREAKDOWNS) | Whether to return all available breakdowns of an indicator. It replaces the includeAvailableBreakdowns option. |  | Boolean |
| **CamelServiceNowIncludeAvailableAggregates** (producer) Constant: [`SYSPARM_INCLUDE_AVAILABLE_AGGREGATES`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_INCLUDE_AVAILABLE_AGGREGATES) | Whether to return all available aggregates of an indicator when no aggregate is applied. It replaces the includeAvailableAggregates option. |  | Boolean |
| **CamelServiceNowFavorites** (producer) Constant: [`SYSPARM_FAVORITES`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_FAVORITES) | Whether to return only the scorecards that are favorites of the user. It replaces the favorites option. |  | Boolean |
| **CamelServiceNowKey** (producer) Constant: [`SYSPARM_KEY`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_KEY) | Whether to return only the scorecards of key indicators. It replaces the key option. |  | Boolean |
| **CamelServiceNowTarget** (producer) Constant: [`SYSPARM_TARGET`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_TARGET) | Whether to return only the scorecards that have a target. It replaces the target option. |  | Boolean |
| **CamelServiceNowDisplay** (producer) Constant: [`SYSPARM_DISPLAY`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_DISPLAY) | Which scorecards to return by the Display field of their indicator: true for only those with Display selected, all for any. It replaces the display option. | true | String |
| **CamelServiceNowPerPage** (producer) Constant: [`SYSPARM_PER_PAGE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_PER_PAGE) | The maximum number of scorecards to return per page, at most 100. It replaces the perPage option. | 10 | Integer |
| **CamelServiceNowSortBy** (producer) Constant: [`SYSPARM_SORT_BY`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_SORT_BY) | The value to sort the scorecards by. It replaces the sortBy option. |  | String |
| **CamelServiceNowSortDir** (producer) Constant: [`SYSPARM_SORT_DIR`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_SORT_DIR) | The sort direction of the scorecards, asc or desc. It replaces the sortDir option. |  | String |
| **CamelServiceNowContains** (producer) Constant: [`SYSPARM_CONTAINS`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_CONTAINS) | The comma-separated names or descriptions of the indicators whose scorecards to return (sysparm\_contains). |  | String |
| **CamelServiceNowTags** (producer) Constant: [`SYSPARM_TAGS`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_TAGS) | The comma-separated sys\_ids of the indicator groups whose scorecards to return (sysparm\_tags). |  | String |
| **CamelServiceNowPage** (producer) Constant: [`SYSPARM_PAGE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_PAGE) | The number of the page of scorecards to return, with perPage scorecards per page (sysparm\_page). |  | String |
| **CamelServiceNowElementsFilter** (producer) Constant: [`SYSPARM_ELEMENTS_FILTER`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_ELEMENTS_FILTER) | The sys\_id of the elements filter to apply to the returned scorecards (sysparm\_elements\_filter). |  | String |
| **CamelServiceNowBreakdownRelation** (producer) Constant: [`SYSPARM_BREAKDOWN_RELATION`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_BREAKDOWN_RELATION) | The sys\_id of the breakdown relation to break down the returned scorecards by (sysparm\_breakdown\_relation). |  | String |
| **CamelServiceNowDataSource** (producer) Constant: [`SYSPARM_DATA_SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_DATA_SOURCE) | The source of the configuration item data that the identify\_reconcile subject of the misc resource sends (sysparm\_data\_source). |  | String |
| **CamelServiceNowTopLevelOnly** (producer) Constant: [`SYSPARM_TOP_LEVEL_ONLY`](https://javadoc.io/doc/org.apache.camel/camel-servicenow/latest/org/apache/camel/component/servicenow/ServiceNowConstants.html#SYSPARM_TOP_LEVEL_ONLY) | Whether to return only the categories whose parent is the catalog. It replaces the topLevelOnly option. |  | Boolean |

## Message Body

The message body at each side of the ServiceNow component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `map`, `pojo`, `text`, `bytes`, `stream`, `file` or `null` | The record to create, modify or update must be an instance of the request model: a Map by default, an object of the class set with models or requestModels or the CamelServiceNowRequestModel header, or JSON text with a String model; another body fails. An attachment upload sends the body as a stream, with its content type in the CamelServiceNowContentType header. A retrieve or delete does not read the body: the action, table and sys\_id are headers. |
| **Producer output** | `map`, `list`, `pojo`, `text`, `stream` or `unchanged` | The result of the call: a Map of the record, or a List of Maps for many, or objects of the response model class set with models or responseModels or the CamelServiceNowResponseModel header (the JSON text with a String model). The content of an attachment is an InputStream. A response with no content, such as a delete, leaves the body; the paging offsets and the other response fields are headers. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).