# OpenSearch

**Since Camel 4.0**

**Only producer is supported**

The OpenSearch component allows you to interface with an [OpenSearch](https://opensearch.org/) 3.x API using the Java API Client library.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-opensearch</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

opensearch://clusterName\[?options\]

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

The OpenSearch component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The connect timeout in milliseconds: the longest time that the client waits to establish the connection to a node. Not used when the client or openSearchClient option is set. | 30000 | int |
| **hostAddresses** (producer) | The comma-separated list of the nodes to connect to, each as host:port or \[host\]:port for IPv6, for example os1:9200,os2:9200. The port is 9200 if not set, and the scheme is https when enableSSL is set. Required unless the client or openSearchClient option is set. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxRetryTimeout** (producer) | **Deprecated** Deprecated: this option has no effect. It was used by the old low-level REST client and is ignored by the current client. | 30000 | int |
| **socketTimeout** (producer) | The socket timeout in milliseconds: the longest time that the client waits for data from a node before the request fails. Not used when the client or openSearchClient option is set. | 30000 | int |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | **Autowired** To use an existing org.opensearch.client.RestClient, shared by all the endpoints of the component, instead of a client that each producer creates. The hostAddresses, timeout, authentication, SSL, sniffer and disconnect options are then not used, and the producers do not close the client. The openSearchClient option takes precedence over it. |  | RestClient |
| **enableSniffer** (advanced) | Whether to start the Sniffer of the OpenSearch REST client, which reads the nodes of the cluster from its Nodes Info API at an interval and updates the nodes that the client uses. The nodes it finds get the scheme of the configured hosts: https when enableSSL is set. Not used when the client or openSearchClient option is set. | false | boolean |
| **openSearchClient** (advanced) | **Autowired** To use an existing org.opensearch.client.opensearch.OpenSearchClient, shared by all the endpoints of the component that do not set their own, instead of a client that each producer creates. It takes precedence over the client option. The hostAddresses, timeout, authentication, SSL, sniffer and disconnect options are then not used, and the producers do not close the client. |  | OpenSearchClient |
| **sniffAfterFailureDelay** (advanced) | The delay in milliseconds before the Sniffer reads the nodes of the cluster after a failed request, when enableSniffer is set. The sniffer schedules a read after the delay, in addition to its regular interval. | 60000 | int |
| **snifferInterval** (advanced) | The interval in milliseconds between two reads of the nodes of the cluster, when enableSniffer is set. It must be greater than 0. | 300000 | int |
| **apiKey** (security) | API key to authenticate with, sent in the Authorization header instead of a user and password: the token OpenSearch returns when the key is created (it starts with os\_), as is. API keys need OpenSearch 3.7 or newer. The key is only sent to the configured hosts and the nodes found by the sniffer. Not used when the client or openSearchClient option is set. |  | String |
| **enableSSL** (security) | Whether to connect to the nodes of hostAddresses with HTTPS instead of HTTP. The default SSLContext of the JVM is used unless sslContextParameters, or the certificatePath option of the endpoint, is set. | false | boolean |
| **password** (security) | The password for HTTP basic authentication to the nodes, used only together with user. Not used when the client or openSearchClient option is set. |  | String |
| **sslContextParameters** (security) | To configure security using SSLContextParameters, which sets the protocols, cipher suites, named groups and signature schemes of the HTTPS connection. It takes precedence over the certificatePath option of the endpoint, and it needs enableSSL. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSLContextParameters of the CamelContext for an endpoint that has no sslContextParameters. | false | boolean |
| **user** (security) | The user name for HTTP basic authentication to the nodes, used only together with password. It cannot be combined with apiKey. Not used when the client or openSearchClient option is set. |  | String |

## Endpoint Options

The OpenSearch endpoint is configured using URI syntax:

opensearch:clusterName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterName** (producer) | **Required** The name of the OpenSearch cluster. The producer uses it only in its log messages: the hostAddresses option, the client option of the component or the openSearchClient option sets the nodes to connect to. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The connect timeout in milliseconds: the longest time that the client waits to establish the connection to a node. Not used when the client option of the component or the openSearchClient option is set. | 30000 | int |
| **disconnect** (producer) | Whether the producer creates the client for each exchange and closes it when the exchange is done, instead of keeping one client from its start to its stop. Not used when the client option of the component or the openSearchClient option is set. | false | boolean |
| **from** (producer) | The offset of the first hit that Search returns when the body is JSON text or a Map. It replaces the from of the body, and the CamelOpensearchFrom header replaces this option. |  | Integer |
| **hostAddresses** (producer) | The comma-separated list of the nodes to connect to, each as host:port or \[host\]:port for IPv6, for example os1:9200,os2:9200. The port is 9200 if not set, and the scheme is https when enableSSL is set. Required unless the client option of the component or the openSearchClient option is set. |  | String |
| **indexName** (producer) | The name of the index that the operation acts on. Bulk uses it as the default index of its operations, and DeleteIndex deletes this index instead of the one named by the body. The CamelOpensearchIndexName header replaces this option, and a request of the OpenSearch Java client in the body keeps its own index. |  | String |
| **maxRetryTimeout** (producer) | **Deprecated** Deprecated: this option has no effect. It was used by the old low-level REST client and is ignored by the current client. Deprecation note: This option has no effect and is ignored by the current client. | 30000 | int |
| **operation** (producer) | 
The operation that the producer performs. The CamelOpensearchOperation header replaces this option. A request of the OpenSearch Java client in the body, such as an IndexRequest or a SearchRequest, sets the operation by its type and replaces both.

Enum values:

-   Index
    
-   Update
    
-   Bulk
    
-   GetById
    
-   MultiGet
    
-   MultiSearch
    
-   Delete
    
-   DeleteIndex
    
-   Search
    
-   Exists
    
-   Ping
    





 |  | OpensearchOperation |
| **scrollKeepAliveMs** (producer) | The time in milliseconds that OpenSearch keeps the search context of a scroll alive between two scroll requests, when useScroll is set. The CamelOpensearchScrollKeepAliveMs header replaces this option. | 60000 | int |
| **size** (producer) | The maximum number of hits that Search returns when the body is JSON text or a Map. It replaces the size of the body, and the CamelOpensearchSize header replaces this option. |  | Integer |
| **socketTimeout** (producer) | The socket timeout in milliseconds: the longest time that the client waits for data from a node before the request fails. Not used when the client option of the component or the openSearchClient option is set. | 30000 | int |
| **useScroll** (producer) | Whether Search reads all the hits with the scroll API. The body is then an OpensearchScrollRequestIterator of the hits, which sends the scroll requests while it is read and is to be closed after use. The CamelOpensearchUseScroll header replaces this option. | false | boolean |
| **waitForActiveShards** (producer) | The number of active shard copies that Index and Update wait for before they write. The default of 1 waits only for the primary shard. The CamelOpensearchWaitForActiveShards header replaces this option. | 1 | int |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowDocumentClassFromHeader** (advanced) | Whether the CamelOpensearchDocumentClass header, when set, is used instead of the documentClass option as the class to use when deserializing the documents. The header is ignored by default. Enable it only when the routes control the value of the header. | false | boolean |
| **documentClass** (advanced) | The class to use when deserializing the documents. The CamelOpensearchDocumentClass header replaces this option when allowDocumentClassFromHeader is enabled. | ObjectNode | Class |
| **enableSniffer** (advanced) | Whether to start the Sniffer of the OpenSearch REST client, which reads the nodes of the cluster from its Nodes Info API at an interval and updates the nodes that the client uses. The nodes it finds get the scheme of the configured hosts: https when enableSSL is set. Not used when the client option of the component or the openSearchClient option is set. | false | boolean |
| **hostnameVerifier** (advanced) | The HostnameVerifier to use for the HTTPS connections, when enableSSL is set. By default none is set, and the HTTP client checks the host name itself. |  | HostnameVerifier |
| **openSearchClient** (advanced) | **Autowired** To use an existing org.opensearch.client.opensearch.OpenSearchClient for this endpoint. It takes precedence over the client and openSearchClient options of the component. The hostAddresses, timeout, SSL, sniffer and disconnect options are then not used. The application is responsible for closing the client. |  | OpenSearchClient |
| **sniffAfterFailureDelay** (advanced) | The delay in milliseconds before the Sniffer reads the nodes of the cluster after a failed request, when enableSniffer is set. The sniffer schedules a read after the delay, in addition to its regular interval. | 60000 | int |
| **snifferInterval** (advanced) | The interval in milliseconds between two reads of the nodes of the cluster, when enableSniffer is set. It must be greater than 0. | 300000 | int |
| **certificatePath** (security) | The CA certificate, in X.509 format, that the client trusts for the HTTPS connections to the OpenSearch cluster. It is loaded from the classpath by default, or with the prefix classpath:, file: or http:. It needs enableSSL, and sslContextParameters takes precedence. |  | String |
| **enableSSL** (security) | Whether to connect to the nodes of hostAddresses with HTTPS instead of HTTP. The default SSLContext of the JVM is used unless sslContextParameters or certificatePath is set. | false | boolean |
| **sslContextParameters** (security) | To configure security using SSLContextParameters, which sets the protocols, cipher suites, named groups and signature schemes of the HTTPS connection. It takes precedence over certificatePath, and it needs enableSSL. |  | SSLContextParameters |

## Message Headers

The OpenSearch component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelOpensearchOperation** (producer) Constant: [`PARAM_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_OPERATION) | 
The operation that the producer performs. It replaces the operation option. A request of the OpenSearch Java client in the body sets the operation by its type and replaces both.

Enum values:

-   Index
    
-   Update
    
-   Bulk
    
-   GetById
    
-   MultiGet
    
-   MultiSearch
    
-   Delete
    
-   DeleteIndex
    
-   Search
    
-   Exists
    
-   Ping
    





 |  | OpensearchOperation |
| **CamelOpensearchIndexId** (producer) Constant: [`PARAM_INDEX_ID`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_INDEX_ID) | The id of the document for Index and Update. If it is not set for Index, OpenSearch generates the id. |  | String |
| **CamelOpensearchIndexName** (producer) Constant: [`PARAM_INDEX_NAME`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_INDEX_NAME) | The name of the index that the operation acts on. It replaces the indexName option. |  | String |
| **CamelOpensearchDocumentClass** (producer) Constant: [`PARAM_DOCUMENT_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_DOCUMENT_CLASS) | The fully qualified name of the class of the document to unmarshal. It is used only when the allowDocumentClassFromHeader option is enabled, otherwise it is ignored. | ObjectNode | Class |
| **CamelOpensearchWaitForActiveShards** (producer) Constant: [`PARAM_WAIT_FOR_ACTIVE_SHARDS`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_WAIT_FOR_ACTIVE_SHARDS) | The number of active shard copies that Index and Update wait for before they write. It replaces the waitForActiveShards option. |  | Integer |
| **CamelOpensearchScrollKeepAliveMs** (producer) Constant: [`PARAM_SCROLL_KEEP_ALIVE_MS`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_SCROLL_KEEP_ALIVE_MS) | The time in milliseconds that OpenSearch keeps the search context of a scroll alive between two scroll requests. It replaces the scrollKeepAliveMs option. |  | Integer |
| **CamelOpensearchUseScroll** (producer) Constant: [`PARAM_SCROLL`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_SCROLL) | Whether Search reads all the hits with the scroll API. It replaces the useScroll option. The body is then an OpensearchScrollRequestIterator of the hits, to be closed after use. |  | Boolean |
| **CamelOpensearchSize** (producer) Constant: [`PARAM_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_SIZE) | The maximum number of hits that Search returns when the body is JSON text or a Map. It replaces the size option. |  | Integer |
| **CamelOpensearchFrom** (producer) Constant: [`PARAM_FROM`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_FROM) | The offset of the first hit that Search returns when the body is JSON text or a Map. It replaces the from option. |  | Integer |

## Message Body

The message body at each side of the OpenSearch component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo` | 
By the operation, set by the operation option or the CamelOpensearchOperation header, or by the request of the OpenSearch client in the body. Index and Update take the document as JSON text, bytes, a stream or a file of it, or a Map or a POJO (written as JSON); text that is not JSON, a List or no body fail. Update takes the partial document, or the Update API form {"doc": {…​}}. GetById and Delete take the id as text, Bulk and MultiGet a List of documents or ids, Search the search request as JSON text or a Map, with its query, size, sort, aggregations and the rest (an object with a single member other than query is the query alone), and DeleteIndex the name of the index as text, used when neither the CamelOpensearchIndexName header nor indexName is set. Each also takes its request of the OpenSearch client, or the builder of it, which is sent as it is; MultiSearch takes only those. Exists and Ping do not use the body.

-   With `operation=Index`: `text`, `bytes`, `stream`, `file`, `map` or `pojo`
    
-   With `operation=Update`: `text`, `bytes`, `stream`, `file`, `map` or `pojo`
    
-   With `operation=Bulk`: `list` or `pojo`
    
-   With `operation=GetById`: `text` or `pojo`
    
-   With `operation=MultiGet`: `list` or `pojo`
    
-   With `operation=MultiSearch`: `pojo`
    
-   With `operation=Delete`: `text` or `pojo`
    
-   With `operation=DeleteIndex`: `text` or `pojo`
    
-   With `operation=Search`: `text`, `map` or `pojo`
    
-   With `operation=Exists`: `any`
    
-   With `operation=Ping`: `any`
    





 |
| **Producer output** | `text`, `value`, `pojo`, `list` or `iterator` | 

The id of the document as text for Index and Update. GetById gives the GetResponse of the OpenSearch client (found() is false for no document), Search the HitsMetadata of the hits, or with useScroll an OpensearchScrollRequestIterator of the hits to close after use; the source of a hit is a Jackson ObjectNode unless documentClass is set. MultiGet, MultiSearch and Bulk give a List of the response item of each document or search, Delete the Result enum (Deleted or NotFound), and DeleteIndex, Exists and Ping a Boolean.

-   With `operation=Index`: `text` (`java.lang.String`)
    
-   With `operation=Update`: `text` (`java.lang.String`)
    
-   With `operation=Bulk`: `list`
    
-   With `operation=GetById`: `pojo` (`org.opensearch.client.opensearch.core.GetResponse`)
    
-   With `operation=MultiGet`: `list`
    
-   With `operation=MultiSearch`: `list`
    
-   With `operation=Delete`: `value` (`org.opensearch.client.opensearch._types.Result`)
    
-   With `operation=DeleteIndex`: `value` (`java.lang.Boolean`)
    
-   With `operation=Search`: `pojo` or `iterator`
    
-   With `operation=Exists`: `value` (`java.lang.Boolean`)
    
-   With `operation=Ping`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Message Operations

The following [OpenSearch](https://opensearch.org/) operations are currently supported. Set the `operation` endpoint URI option or the `CamelOpensearchOperation` header to one of the following. Some operations also require other parameters or the message body to be set.

A request of the OpenSearch client in the message body, such as an `IndexRequest`, a `GetRequest` or a `SearchRequest`, sets the operation by its type, whatever the option or header say, and is sent as it is: its index, id and the rest are not changed by the headers or options.

  
| operation | message body | description |
| --- | --- | --- |
| `Index` | `Map`, `String`, `byte[]`, `Reader`, `InputStream`, a file (`java.io.File`, `Path` or the file of the file component), `IndexRequest` or `IndexRequest.Builder` content to index | Adds content to an index and returns the content’s indexId in the body. A file is read as the JSON of the document, and a null body fails. You can set the name of the target index by setting the message header `CamelOpensearchIndexName`. You can set the indexId by setting the message header `CamelOpensearchIndexId`. |
| `GetById` | `String`, `GetRequest` or `GetRequest.Builder` index id of content to retrieve | Retrieves the document corresponding to the given index id and returns a GetResponse object in the body. You can set the name of the target index by setting the message header `CamelOpensearchIndexName`. You can set the type of document with the `documentClass` option, or with the `CamelOpensearchDocumentClass` header when the `allowDocumentClassFromHeader` option is enabled (see Document type below). |
| `Delete` | `String`, `DeleteRequest` or `DeleteRequest.Builder` index id of content to delete | Deletes the document with the given id and returns a Result object in the body. You can set the name of the target index by setting the message header `CamelOpensearchIndexName`. |
| `DeleteIndex` | `String` name of the index, `DeleteIndexRequest` or `DeleteIndexRequest.Builder` | Deletes the index named by the indexName header or option, or else the one named by a `String` body, and returns a `Boolean` in the body that is true when the deletion is acknowledged. You can set the name of the target index by setting the message header `CamelOpensearchIndexName`. |
| `Bulk` | `Iterable`, `BulkRequest` or `BulkRequest.Builder` of any type that is already accepted (DeleteOperation.Builder for delete operation, UpdateOperation.Builder for update operation, CreateOperation.Builder for create operation, byte\[\], InputStream, String, Reader, Map or any document type for index operation) | Adds/Updates/Deletes content from/to an index and returns a List<BulkResponseItem> object in the body You can set the name of the target index by setting the message header `CamelOpensearchIndexName`. |
| `Search` | `Map`, `String`, `SearchRequest` or `SearchRequest.Builder` | Search the content with the search request as a JSON `String` or a `Map`: its query, size, from, sort, aggregations, \_source and the rest are used. A JSON object with a single member other than query, such as `{"match": {…​}}`, is the query alone. You can set the name of the target index by setting the message header `CamelOpensearchIndexName`. You can set the number of hits to return by setting the message header `CamelOpensearchSize`. You can set the starting document offset by setting the message header `CamelOpensearchFrom`. The size and from headers or options, when set, override those of the body. |
| `MultiSearch` | `MsearchRequest` or `MsearchRequest.Builder` | Multiple search in one |
| `MultiGet` | `Iterable<String>`, `MgetRequest` or `MgetRequest.Builder` the id of the document to retrieve | Multiple get in one You can set the name of the target index by setting the message header `CamelOpensearchIndexName`. |
| `Exists` | None | Checks whether the index exists or not and returns a Boolean flag in the body. You must set the name of the target index by setting the message header `CamelOpensearchIndexName`. |
| `Update` | `byte[]`, `InputStream`, `String`, `Reader`, `Map`, a file, `UpdateRequest`, `UpdateRequest.Builder` or any document type content to update | Updates content to an index and returns the content’s indexId in the body. A file is read as JSON, and a null body fails. You can set the name of the target index by setting the message header `CamelOpensearchIndexName`. You can set the indexId by setting the message header `CamelOpensearchIndexId`. |
| Ping | None | Pings the OpenSearch cluster and returns true if the ping succeeded, false otherwise |

### Configure the component and enable basic authentication

To use the OpenSearch component, it has to be configured with a minimum configuration.

_Java-only: programmatic CamelContext configuration_

```java
OpensearchComponent opensearchComponent = new OpensearchComponent();
opensearchComponent.setHostAddresses("opensearch-host:9200");
camelContext.addComponent("opensearch", opensearchComponent);
```

For basic authentication with OpenSearch or using reverse http proxy in front of the OpenSearch cluster, simply setup basic authentication and SSL on the component like the example below

_Java-only: programmatic CamelContext configuration_

```java
OpensearchComponent opensearchComponent = new OpensearchComponent();
opensearchComponent.setHostAddresses("opensearch-host:9200");
opensearchComponent.setUser("opensearchuser");
opensearchComponent.setPassword("secure!!");

camelContext.addComponent("opensearch", opensearchComponent);
```

### Authenticate with an API key

Since OpenSearch 3.7, the Security plugin has API keys. Instead of a user and password, the component can log in with one: set the `apiKey` option to the token OpenSearch returns when the key is created (it starts with `os_`). Camel sends it as the `Authorization: ApiKey …​` header.

```properties
camel.component.opensearch.host-addresses=myopensearchhost:9200
camel.component.opensearch.enable-ssl=true
camel.component.opensearch.api-key={{opensearch.api-key}}
```

The key is only sent to the hosts of `hostAddresses` and to the nodes the sniffer finds, never to another host, such as the target of a redirect. Setting `apiKey` together with `user` and `password` fails when the endpoint is created; a `user` without a `password` is not used, and the `apiKey` is sent. When the component uses a client set with the `client` or `openSearchClient` option, the `apiKey` option is not used, as for `user` and `password`.

> **Note**
> A key to index documents needs the `indices:data/write/bulk` cluster permission, besides its index permissions: OpenSearch runs the index of a single document as a bulk request.

### Custom clients per endpoint

Use the `openSearchClient` endpoint option to reference an `org.opensearch.client.opensearch.OpenSearchClient` in the Camel registry. Each endpoint can use a different client, allowing a single route to connect to different OpenSearch services with their own authentication and transport settings.

```java
camelContext.getRegistry().bind("firstClient", firstClient);
camelContext.getRegistry().bind("secondClient", secondClient);

from("direct:ping")
    .to("opensearch:first?operation=Ping&openSearchClient=#bean:firstClient")
    .to("opensearch:second?operation=Ping&openSearchClient=#bean:secondClient");
```

The endpoint client takes precedence over the component’s `openSearchClient` and `client` options. Without an endpoint override, the component’s client configuration continues to apply. Configure connection and authentication settings on the supplied client; `hostAddresses` is not required when supplying a client.

The application owns supplied clients and must close them when they are no longer needed. Camel does not close them when a route stops or when `disconnect=true`.

### Document type

For all the search operations, it is possible to indicate the type of document to retrieve to get the result already unmarshalled with the expected type.

The document type is set with the `documentClass` option of the endpoint. The default is the Jackson `ObjectNode`.

The `CamelOpensearchDocumentClass` header, set to a `Class` or to the fully qualified name of a class, replaces the `documentClass` option only when the `allowDocumentClassFromHeader` option is enabled; otherwise the header is ignored. Enable it only when the routes control the value of the header.

## Examples

### Index Example

Below is a simple INDEX example

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:index")
    .to("opensearch://opensearch?operation=Index&indexName=twitter");
```

```xml
<route>
    <from uri="direct:index"/>
    <to uri="opensearch://opensearch?operation=Index&amp;indexName=twitter"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:index
      steps:
        - to:
            uri: opensearch://opensearch
            parameters:
              operation: Index
              indexName: twitter
```

> **Note**
> The indexId header (`CamelOpensearchIndexId`) is optional: without it, the server generates the id of the document.

A client would simply need to pass a body message containing a Map to the route. The result body contains the indexId created.

_Java-only: Java test API (ProducerTemplate)_

```java
Map<String, String> map = new HashMap<String, String>();
map.put("content", "test");
String indexId = template.requestBody("direct:index", map, String.class);
```

### Search Example

Searching on specific field(s) and value use the Operation ´Search´. Pass in the search request as a JSON String or a Map: its size, sort, aggregations and the other members are used with its query.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:search")
    .to("opensearch://opensearch?operation=Search&indexName=twitter");
```

```xml
<route>
    <from uri="direct:search"/>
    <to uri="opensearch://opensearch?operation=Search&amp;indexName=twitter"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: opensearch://opensearch
            parameters:
              operation: Search
              indexName: twitter
```

_Java-only: Java test API (ProducerTemplate)_

```java
String query = "{\"query\":{\"match\":{\"doc.content\":\"new release of ApacheCamel\"}},\"size\":5}";
HitsMetadata<?> response = template.requestBody("direct:search", query, HitsMetadata.class);
```

Search on specific field(s) using Map.

_Java-only: Java test API (ProducerTemplate)_

```java
Map<String, Object> actualQuery = new HashMap<>();
actualQuery.put("doc.content", "new release of ApacheCamel");

Map<String, Object> match = new HashMap<>();
match.put("match", actualQuery);

Map<String, Object> query = new HashMap<>();
query.put("query", match);
HitsMetadata<?> response = template.requestBody("direct:search", query, HitsMetadata.class);
```

Search using OpenSearch scroll api to fetch all results.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:search")
    .to("opensearch://opensearch?operation=Search&indexName=twitter&useScroll=true&scrollKeepAliveMs=30000");
```

```xml
<route>
    <from uri="direct:search"/>
    <to uri="opensearch://opensearch?operation=Search&amp;indexName=twitter&amp;useScroll=true&amp;scrollKeepAliveMs=30000"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: opensearch://opensearch
            parameters:
              operation: Search
              indexName: twitter
              useScroll: true
              scrollKeepAliveMs: 30000
```

_Java-only: Java test API (ProducerTemplate)_

```java
String query = "{\"query\":{\"match\":{\"doc.content\":\"new release of ApacheCamel\"}}}";
try (OpensearchScrollRequestIterator response = template.requestBody("direct:search", query, OpensearchScrollRequestIterator.class)) {
    // do something smart with results
}
```

The iterator sends a scroll request for each page while it is read, and clears the scroll when it is closed. It closes itself once `hasNext()` returns `false` at the end of the scroll. When you stop reading before the end, close the iterator, as above: with `disconnect=true` it holds the client of the exchange until it is closed.

[Split EIP](eips/split-eip.md) can also be used.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:search")
  .to("opensearch://opensearch?operation=Search&indexName=twitter&useScroll=true&scrollKeepAliveMs=30000")
  .split()
  .body()
  .streaming()
  .to("mock:output")
  .end();
```

```xml
<route>
  <from uri="direct:search"/>
  <to uri="opensearch://opensearch?operation=Search&amp;indexName=twitter&amp;useScroll=true&amp;scrollKeepAliveMs=30000"/>
  <split streaming="true">
    <simple>${body}</simple>
    <to uri="mock:output"/>
  </split>
</route>
```

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: opensearch://opensearch
            parameters:
              operation: Search
              indexName: twitter
              useScroll: true
              scrollKeepAliveMs: 30000
        - split:
            simple: "${body}"
            streaming: true
            steps:
              - to:
                  uri: mock:output
```

### MultiSearch Example

MultiSearching on specific field(s) and value uses the Operation `MultiSearch`. Pass in the MultiSearchRequest instance

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:multiSearch")
    .to("opensearch://opensearch?operation=MultiSearch");
```

```xml
<route>
    <from uri="direct:multiSearch"/>
    <to uri="opensearch://opensearch?operation=MultiSearch"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:multiSearch
      steps:
        - to:
            uri: opensearch://opensearch
            parameters:
              operation: MultiSearch
```

MultiSearch on specific field(s)

_Java-only: Java SDK builder API (ProducerTemplate)_

```java
MsearchRequest.Builder builder = new MsearchRequest.Builder().index("twitter").searches(
        new RequestItem.Builder().header(new MultisearchHeader.Builder().build())
                .body(new MultisearchBody.Builder().query(b -> b.matchAll(x -> x)).build()).build(),
        new RequestItem.Builder().header(new MultisearchHeader.Builder().build())
                .body(new MultisearchBody.Builder().query(b -> b.matchAll(x -> x)).build()).build());
List<MultiSearchResponseItem<?>> response = template.requestBody("direct:multiSearch", builder, List.class);
```

### Custom OpenSearchClient Example

You can provide a pre-configured `OpenSearchClient` instance instead of letting the component build one from host addresses. This is useful when you need a custom transport, for example when connecting to AWS OpenSearch Service with IAM-based authentication.

_Java-only: programmatic CamelContext configuration_

```java
// Build a custom OpenSearchClient (e.g., with AWS SDK transport)
OpenSearchClient customClient = new OpenSearchClient(myCustomTransport);

// Bind it to the registry so it can be autowired
context.getRegistry().bind("myOpenSearchClient", customClient);
```

The component will automatically pick up the `OpenSearchClient` from the registry via autowiring. When both a `RestClient` and an `OpenSearchClient` are available, the `OpenSearchClient` takes precedence.

### JSON data type transformer

The `opensearch:application-json` data type transformer converts OpenSearch Java client response payloads to JSON strings. It accepts:

-   A `JsonpSerializable` body (`SearchResponse`, `GetResponse`, `HitsMetadata`, `BulkResponse`, etc.) — serializes to JSON via the JSONP SPI that the `opensearch-java` client provides.
    
-   A `List` or `Iterable` of `JsonpSerializable` elements (such as `List<BulkResponseItem>` from a Bulk operation, or `List<MultiGetResponseItem>` from a MultiGet) — serializes each element and wraps them in a JSON array.
    
-   A `String` or `byte[]` body — passes through unchanged.
    
-   Other body types (`Boolean` from `Exists`/`Ping`, `String` id from `Index`/`Update`, `Result` enum from `Delete`, `OpensearchScrollRequestIterator` from a scroll `Search`, etc.) pass through unchanged without a `Content-Type` header. The scroll iterator is an `Iterator`, not an `Iterable`, so it is not drained by the transformer.
    

The transformer sets the `Content-Type` header to `application/json` when it converts a body.

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: opensearch:myCluster
            parameters:
              operation: Search
              indexName: myIndex
        - transformDataType:
            toType: opensearch:application-json
        - log:
            message: "JSON result: ${body}"
```