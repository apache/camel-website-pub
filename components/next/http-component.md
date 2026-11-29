# HTTP

**Since Camel 2.3**

**Only producer is supported**

The HTTP component provides HTTP-based endpoints for calling external HTTP resources (as a client to call external servers using HTTP).

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-http</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

http:hostname\[:port\]\[/resourceUri\]\[?options\]

Will by default use port 80 for HTTP and 443 for HTTPS.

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

The HTTP component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **logHttpActivity** (producer) | To enable logging HTTP request and response. You can use a custom LoggingHttpActivityListener as httpActivityListener to control logging options. | false | boolean |
| **skipControlHeaders** (producer) | Whether to skip Camel control headers (CamelHttp…​ headers) to influence this endpoint. Control headers from previous HTTP components can influence how this Camel component behaves such as CamelHttpPath, CamelHttpQuery, etc. | false | boolean |
| **skipRequestHeaders** (producer) | Whether to skip mapping all the Camel headers as HTTP request headers. This is useful when you know that calling the HTTP service should not include any custom headers. | false | boolean |
| **skipResponseHeaders** (producer) | Whether to skip mapping all the HTTP response headers to Camel headers. | false | boolean |
| **contentTypeCharsetEnabled** (producer (advanced)) | Whether the Content-Type header should automatic include charset for string based content. | true | boolean |
| **cookieStore** (producer (advanced)) | To use a custom org.apache.hc.client5.http.cookie.CookieStore. By default the org.apache.hc.client5.http.cookie.BasicCookieStore is used which is an in-memory only cookie store. Notice if bridgeEndpoint=true then the cookie store is forced to be a noop cookie store as cookie shouldn’t be stored as we are just bridging (eg acting as a proxy). |  | CookieStore |
| **copyHeaders** (producer (advanced)) | If this option is true then IN exchange headers will be copied to OUT exchange headers according to copy strategy. Setting this to false, allows to only include the headers from the HTTP response (not propagating IN headers). | true | boolean |
| **followRedirects** (producer (advanced)) | Whether to the HTTP request should follow redirects. By default the HTTP request does not follow redirects. | false | boolean |
| **httpActivityListener** (producer (advanced)) | **Autowired** To use a custom activity listener. |  | HttpActivityListener |
| **responsePayloadStreamingThreshold** (producer (advanced)) | This threshold in bytes controls whether the response payload should be stored in memory as a byte array or be streaming based. Set this to -1 to always use streaming mode. | 8192 | int |
| **userAgent** (producer (advanced)) | To set a custom HTTP User-Agent request header. |  | String |
| **allowJavaSerializedObject** (advanced) | Whether to allow java serialization when a request uses context-type=application/x-java-serialized-object. This is by default turned off. If you enable this then be aware that Java will deserialize the incoming data from the request to Java and that can be a potential security risk. | false | boolean |
| **authCachingDisabled** (advanced) | Disables authentication scheme caching. | false | boolean |
| **automaticRetriesDisabled** (advanced) | Disables automatic request recovery and re-execution. This is useful when a server responds with HTTP 429 (Too Many Requests) and includes a long Retry-After header, which would otherwise cause the client to wait (and appear to hang) before retrying. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientConnectionManager** (advanced) | To use a custom and shared HttpClientConnectionManager to manage connections. If this has been configured then this is always used for all endpoints created by this component. |  | HttpClientConnectionManager |
| **connectionIdleTimeout** (advanced) | The maximum time (in millis) a pooled connection can stay idle and still be reused. A connection idle for longer is closed when it would be reused, and the request opens a new one, whatever Keep-Alive timeout the server announced. Set it below the idle timeout of a NAT, firewall or load balancer that drops idle connections silently: the next request on such a connection would otherwise wait for the read timeout and fail. Zero (the default) or a negative value means no limit. |  | long |
| **connectionsPerRoute** (advanced) | The maximum number of connections per route. | 20 | int |
| **connectionStateDisabled** (advanced) | Disables connection state tracking. | false | boolean |
| **connectionTimeToLive** (advanced) | The time for connection to live, the time unit is millisecond, the default value is always keepAlive. |  | long |
| **contentCompressionDisabled** (advanced) | Disables automatic content decompression. | false | boolean |
| **cookieManagementDisabled** (advanced) | Disables state (cookie) management. | false | boolean |
| **defaultUserAgentDisabled** (advanced) | Disables the default user agent set by this builder if none has been provided by the user. | false | boolean |
| **httpBinding** (advanced) | To use a custom HttpBinding to control the mapping between Camel message and HttpClient. |  | HttpBinding |
| **httpClientConfigurer** (advanced) | To use the custom HttpClientConfigurer to perform configuration of the HttpClient that will be used. |  | HttpClientConfigurer |
| **httpConfiguration** (advanced) | To use the shared HttpConfiguration as base configuration. |  | HttpConfiguration |
| **httpContext** (advanced) | To use a custom org.apache.hc.core5.http.protocol.HttpContext when executing requests. |  | HttpContext |
| **maxTotalConnections** (advanced) | The maximum number of connections. | 200 | int |
| **redirectHandlingDisabled** (advanced) | Disables automatic redirect handling. | false | boolean |
| **useSystemProperties** (advanced) | To use System Properties as fallback for configuration for configuring HTTP Client. | false | boolean |
| **validateAfterInactivity** (advanced) | The time (in millis) a pooled connection must have been idle before it is checked, prior to its reuse, for having been closed by the server. A request sent on a connection that the server closed fails with NoHttpResponseException, and HttpClient retries it only for idempotent methods. Zero checks the connection before each reuse, at the cost of a read of up to 1 millisecond per request; a negative value disables the check. The check cannot see a connection that a NAT or firewall dropped silently: use connectionIdleTimeout for that. | 2000 | long |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **nonProxyHosts** (proxy) | Comma-separated list of hosts that should bypass the proxy. Supports wildcards, e.g., localhost,**.example.com,192.168.**. |  | String |
| **proxyAuthDomain** (proxy) | Proxy authentication domain to use with NTLM. |  | String |
| **proxyAuthHost** (proxy) | **Deprecated** Proxy server host. |  | String |
| **proxyAuthMethod** (proxy) | 
Proxy authentication method to use (NTLM is deprecated).

Enum values:

-   Basic
    
-   Digest
    
-   NTLM
    





 |  | String |
| **proxyAuthNtHost** (proxy) | Proxy authentication domain (workstation name) to use with NTLM (NTLM is deprecated). |  | String |
| **proxyAuthPassword** (proxy) | Proxy server password. |  | String |
| **proxyAuthPort** (proxy) | **Deprecated** Proxy server port. |  | Integer |
| **proxyAuthScheme** (proxy) | 

Proxy server connection protocol scheme. Defaults to http regardless of the target endpoint scheme, because most corporate HTTP proxies expect a plain HTTP connection on their listener port.

Enum values:

-   http
    
-   https
    





 | http | String |
| **proxyAuthUsername** (proxy) | Proxy server username. |  | String |
| **proxyHost** (proxy) | Proxy server host. |  | String |
| **proxyPort** (proxy) | Proxy server port. |  | Integer |
| **deserializationFilter** (security) | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied when deserializing Java objects from requests or responses with Content-Type application/x-java-serialized-object (only used when allowJavaSerializedObject or transferException is enabled). When not set, the JVM-wide jdk.serialFilter is used if present; otherwise a conservative default filter denying java.net.\* and otherwise allowing java.**, javax.** and org.apache.camel.\* packages is applied. |  | String |
| **hostnameVerificationPolicy** (security) | 

Controls how hostname verification is performed during the TLS handshake. CLIENT (default) delegates entirely to the configured x509HostnameVerifier, preserving the behaviour of httpclient 5.5 and earlier a NoopHostnameVerifier will disable verification. BUILTIN uses the JDK SSLParameters hostname check only, ignoring the configured verifier. BOTH runs the JDK built-in check first and then the configured verifier; a NoopHostnameVerifier cannot bypass the built-in check under BUILTIN or BOTH. Prefer BOTH when no custom verifier semantics are needed for stronger out-of-the-box security.

Enum values:

-   CLIENT
    
-   BUILTIN
    
-   BOTH
    





 | CLIENT | HostnameVerificationPolicy |
| **sslContextParameters** (security) | To configure security using SSLContextParameters. An endpoint can use another instance with its own sslContextParameters option. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Enable usage of global SSL context parameters. | false | boolean |
| **x509HostnameVerifier** (security) | To use a custom X509HostnameVerifier such as DefaultHostnameVerifier or NoopHostnameVerifier. |  | HostnameVerifier |
| **connectionRequestTimeout** (timeout) | Returns the connection lease request timeout (in millis) used when requesting a connection from the connection manager. A timeout value of zero is interpreted as a disabled timeout. | 180000 | long |
| **connectTimeout** (timeout) | Determines the timeout (in millis) until a new connection is fully established. A timeout value of zero is interpreted as an infinite timeout. | 180000 | long |
| **responseTimeout** (timeout) | Determines the timeout (in millis) until arrival of a response from the opposite endpoint. A timeout value of zero is interpreted as an infinite timeout. Please note that response timeout may be unsupported by HTTP transports with message multiplexing. |  | long |
| **soTimeout** (timeout) | Determines the default socket timeout (in millis) value for blocking I/O operations. | 180000 | long |

## Endpoint Options

The HTTP endpoint is configured using URI syntax:

http://httpUri

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **httpUri** (common) | **Required** The url of the HTTP endpoint to call. |  | URI |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **disableStreamCache** (common) | Determines whether or not the raw input stream is cached or not. The Camel consumer (camel-servlet, camel-jetty etc.) will by default cache the input stream to support reading it multiple times to ensure it Camel can retrieve all data from the stream. However you can set this option to true when you for example need to access the raw stream, such as streaming it directly to a file or other persistent store. DefaultHttpBinding will copy the request input stream into a stream cache and put it into message body if this option is false to support reading the stream multiple times. If you use Servlet to bridge/proxy an endpoint then consider enabling this option to improve performance, in case you do not need to read the message payload multiple times. The producer (camel-http) will by default cache the response body stream. If setting this option to true, then the producers will not cache the response body stream but use the response stream as-is (the stream can only be read once) as the message body. | false | boolean |
| **headerFilterStrategy** (common (advanced)) | To use a custom HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **bridgeEndpoint** (producer) | If the option is true, HttpProducer will ignore the Exchange.HTTP\_URI header, and use the endpoint’s URI for request. You may also set the option throwExceptionOnFailure to be false to let the HttpProducer send all the fault response back. | false | boolean |
| **connectionClose** (producer) | Specifies whether a Connection Close header must be added to HTTP Request. By default connectionClose is false. | false | boolean |
| **httpMethod** (producer) | 
Configure the HTTP method to use. The HttpMethod header cannot override this option if set.

Enum values:

-   GET
    
-   POST
    
-   PUT
    
-   DELETE
    
-   HEAD
    
-   OPTIONS
    
-   TRACE
    
-   PATCH
    





 |  | HttpMethods |
| **logHttpActivity** (producer) | To enable logging HTTP request and response. You can use a custom LoggingHttpActivityListener as httpActivityListener to control logging options. | false | boolean |
| **multipartUpload** (producer) | Whether to force using multipart/form-data for easy file uploads. This is only to be used for uploading the message body as a single entity form-data. For uploading multiple entries then use org.apache.hc.client5.http.entity.mime.MultipartEntityBuilder to build the form. | false | boolean |
| **multipartUploadName** (producer) | The name of the multipart/form-data when multipartUpload is enabled. | data | String |
| **skipControlHeaders** (producer) | Whether to skip Camel control headers (CamelHttp…​ headers) to influence this endpoint. Control headers from previous HTTP components can influence how this Camel component behaves such as CamelHttpPath, CamelHttpQuery, etc. | false | boolean |
| **skipRequestHeaders** (producer) | Whether to skip mapping the Camel headers as HTTP request headers. This is useful when you know that calling the HTTP service should not include any custom headers. | false | boolean |
| **skipResponseHeaders** (producer) | Whether to skip mapping all the HTTP response headers to Camel headers. | false | boolean |
| **throwExceptionOnFailure** (producer) | Option to disable throwing the HttpOperationFailedException in case of failed responses from the remote server. This allows you to get all responses regardless of the HTTP status code. | true | boolean |
| **clearExpiredCookies** (producer (advanced)) | Whether to clear expired cookies before sending the HTTP request. This ensures the cookies store does not keep growing by adding new cookies which is newer removed when they are expired. If the component has disabled cookie management then this option is disabled too. | true | boolean |
| **contentTypeCharsetEnabled** (producer (advanced)) | Whether the Content-Type header should automatic include charset for string based content. | true | boolean |
| **cookieHandler** (producer (advanced)) | Configure a cookie handler to maintain a HTTP session. |  | CookieHandler |
| **cookieStore** (producer (advanced)) | To use a custom CookieStore. By default the BasicCookieStore is used which is an in-memory only cookie store. Notice if bridgeEndpoint=true then the cookie store is forced to be a noop cookie store as cookie shouldn’t be stored as we are just bridging (eg acting as a proxy). If a cookieHandler is set then the cookie store is also forced to be a noop cookie store as cookie handling is then performed by the cookieHandler. |  | CookieStore |
| **copyHeaders** (producer (advanced)) | If this option is true then IN exchange headers will be copied to OUT exchange headers according to copy strategy. Setting this to false, allows to only include the headers from the HTTP response (not propagating IN headers). | true | boolean |
| **customHostHeader** (producer (advanced)) | To use custom host header for producer. When not set in query will be ignored. When set will override host header derived from url. |  | String |
| **deleteWithBody** (producer (advanced)) | Whether the HTTP DELETE should include the message body or not. By default HTTP DELETE do not include any HTTP body. However in some rare cases users may need to be able to include the message body. | false | boolean |
| **followRedirects** (producer (advanced)) | Whether to the HTTP request should follow redirects. By default the HTTP request does not follow redirects. | false | boolean |
| **getWithBody** (producer (advanced)) | Whether the HTTP GET should include the message body or not. By default HTTP GET do not include any HTTP body. However in some rare cases users may need to be able to include the message body. | false | boolean |
| **httpActivityListener** (producer (advanced)) | To use a custom activity listener. |  | HttpActivityListener |
| **ignoreResponseBody** (producer (advanced)) | If this option is true, The http producer won’t read response body and cache the input stream. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **okStatusCodeRange** (producer (advanced)) | The status codes which are considered a success response. The values are inclusive. Multiple ranges can be defined, separated by comma, e.g. 200-204,209,301-304. Each range must be a single number or from-to with the dash included. | 200-299 | String |
| **preserveHostHeader** (producer (advanced)) | If the option is true, HttpProducer will set the Host header to the value contained in the current exchange Host header, useful in reverse proxy applications where you want the Host header received by the downstream server to reflect the URL called by the upstream client, this allows applications which use the Host header to generate accurate URL’s for a proxied service. | false | boolean |
| **userAgent** (producer (advanced)) | To set a custom HTTP User-Agent request header. |  | String |
| **clientBuilder** (advanced) | Provide access to the http client request parameters used on new RequestConfig instances used by producers or consumers of this endpoint. |  | HttpClientBuilder |
| **clientConnectionManager** (advanced) | To use a custom HttpClientConnectionManager to manage connections. |  | HttpClientConnectionManager |
| **connectionsPerRoute** (advanced) | The maximum number of connections per route. | 20 | int |
| **httpClient** (advanced) | Sets a custom HttpClient to be used by the producer. |  | HttpClient |
| **httpClientConfigurer** (advanced) | Register a custom configuration strategy for new HttpClient instances created by producers or consumers such as to configure authentication mechanisms etc. |  | HttpClientConfigurer |
| **httpClientOptions** (advanced) | To configure the HttpClient using the key/values from the Map. This is a multi-value option with prefix: httpClient. |  | Map |
| **httpConnectionOptions** (advanced) | To configure the connection and the socket using the key/values from the Map. This is a multi-value option with prefix: httpConnection. |  | Map |
| **httpContext** (advanced) | To use a custom HttpContext instance. |  | HttpContext |
| **maxTotalConnections** (advanced) | The maximum number of connections. | 200 | int |
| **useSystemProperties** (advanced) | To use System Properties as fallback for configuration for configuring HTTP Client. | false | boolean |
| **nonProxyHosts** (proxy) | Comma-separated list of hosts that should bypass the proxy. Supports wildcards, e.g., localhost,**.example.com,192.168.**. |  | String |
| **proxyAuthDomain** (proxy) | **Deprecated** Proxy authentication domain to use with NTLM. |  | String |
| **proxyAuthHost** (proxy) | **Deprecated** Proxy server host. |  | String |
| **proxyAuthMethod** (proxy) | 

Proxy authentication method to use (NTLM is deprecated).

Enum values:

-   Basic
    
-   Bearer
    
-   NTLM
    





 |  | String |
| **proxyAuthNtHost** (proxy) | **Deprecated** Proxy authentication domain (workstation name) to use with NTLM. |  | String |
| **proxyAuthPassword** (proxy) | Proxy server password. |  | String |
| **proxyAuthPort** (proxy) | **Deprecated** Proxy server port. |  | int |
| **proxyAuthScheme** (proxy) | 

Proxy server connection protocol scheme. Defaults to http regardless of the target endpoint scheme, because most corporate HTTP proxies expect a plain HTTP connection on their listener port.

Enum values:

-   http
    
-   https
    





 | http | String |
| **proxyAuthUsername** (proxy) | Proxy server username. |  | String |
| **proxyHost** (proxy) | Proxy server host. |  | String |
| **proxyPort** (proxy) | Proxy server port. |  | int |
| **authBearerToken** (security) | Authentication bearer token. |  | String |
| **authDomain** (security) | **Deprecated** Authentication domain to use with NTLM. |  | String |
| **authenticationPreemptive** (security) | If this option is true, camel-http sends the Basic credentials or the Bearer token with the first request, without waiting for the server to ask for them with a 401 response. | false | boolean |
| **authHost** (security) | **Deprecated** Authentication host to use with NTLM. |  | String |
| **authMethod** (security) | 

The authentication method to use: Basic, Bearer or NTLM. (NTLM is deprecated).

Enum values:

-   Basic
    
-   Bearer
    
-   NTLM
    





 |  | String |
| **authPassword** (security) | Authentication password. |  | String |
| **authUsername** (security) | Authentication username. |  | String |
| **hostnameVerificationPolicy** (security) | 

Controls how hostname verification is performed during the TLS handshake. CLIENT (default) delegates entirely to the configured x509HostnameVerifier, preserving the behaviour of httpclient 5.5 and earlier a NoopHostnameVerifier will disable verification. BUILTIN uses the JDK SSLParameters hostname check only, ignoring the configured verifier. BOTH runs the JDK built-in check first and then the configured verifier; a NoopHostnameVerifier cannot bypass the built-in check under BUILTIN or BOTH. Prefer BOTH when no custom verifier semantics are needed for stronger out-of-the-box security.

Enum values:

-   CLIENT
    
-   BUILTIN
    
-   BOTH
    





 | CLIENT | HostnameVerificationPolicy |
| **oauth2BodyAuthentication** (security) | Whether to use OAuth2 body authentication. | false | boolean |
| **oauth2CachedTokensDefaultExpirySeconds** (security) | Default expiration time for cached OAuth2 tokens, in seconds. Used if token response does not contain 'expires\_in' field. | 3600 | long |
| **oauth2CachedTokensExpirationMarginSeconds** (security) | Amount of time which is deducted from OAuth2 tokens expiry time to compensate for the time it takes OAuth2 Token Endpoint to send the token over http, in seconds. Set this parameter to high value if you OAuth2 Token Endpoint answers slowly or you tokens expire quickly. If you set this parameter to too small value, you can get 4xx http errors because camel will think that the received token is still valid, while in reality the token is expired for the Authentication server. | 5 | long |
| **oauth2CachedTokensKey** (security) | 

How cached OAuth2 tokens are shared between requests when oauth2CacheTokens is enabled. FULL\_URI uses one token per request URI including the query, HOST\_AND\_PATH one per path, and HOST\_ONLY one per scheme, host and port. The token request does not depend on the request URI, so HOST\_AND\_PATH and HOST\_ONLY request fewer tokens.

Enum values:

-   HOST\_ONLY
    
-   HOST\_AND\_PATH
    
-   FULL\_URI
    





 | HOST\_ONLY | OAuth2CachedTokensKey |
| **oauth2CacheTokens** (security) | Whether to cache OAuth2 client tokens. | false | boolean |
| **oauth2ClientId** (security) | OAuth2 client id. |  | String |
| **oauth2ClientSecret** (security) | OAuth2 client secret. |  | String |
| **oauth2ResourceIndicator** (security) | OAuth2 Token endpoint. |  | String |
| **oauth2Scope** (security) | OAuth2 scope. |  | String |
| **oauth2TokenEndpoint** (security) | OAuth2 Resource Indicator. |  | String |
| **sslContextParameters** (security) | To configure security using SSLContextParameters. This takes precedence over the sslContextParameters of the component, so endpoints of the same component can use different instances. |  | SSLContextParameters |
| **x509HostnameVerifier** (security) | To use a custom X509HostnameVerifier such as DefaultHostnameVerifier or NoopHostnameVerifier. |  | HostnameVerifier |
| **oauth2CachedTokensKeyResolver** (security (advanced)) | To use a custom strategy to compute the key of cached OAuth2 tokens when oauth2CacheTokens is enabled. When set, oauth2CachedTokensKey is not used. |  | OAuth2CachedTokensKeyResolver |

## Message Headers

The HTTP component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **Content-Encoding** (producer) Constant: [`CONTENT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#CONTENT_ENCODING) | The HTTP content encoding. Is set on both the IN and OUT message to provide a content encoding, such as gzip. |  | String |
| **CamelHttpResponseCode** (producer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_RESPONSE_CODE) | The HTTP response code from the external server. Is 200 for OK. |  | int |
| **CamelHttpResponseText** (producer) Constant: [`HTTP_RESPONSE_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_RESPONSE_TEXT) | The HTTP response text from the external server. |  | String |
| **CamelHttpQuery** (producer) Constant: [`HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_QUERY) | URI parameters. Will override existing URI parameters set directly on the endpoint. |  | String |
| **CamelHttpProtocolVersion** (producer) Constant: [`HTTP_PROTOCOL_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_PROTOCOL_VERSION) | The version of the http protocol used. |  | String |
| **Host** (producer) Constant: [`HTTP_HEADER_HOST`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_HEADER_HOST) | The target host. |  | String |
| **CamelRestHttpUri** (producer) Constant: [`REST_HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#REST_HTTP_URI) | The rest http URI. |  | String |
| **CamelHttpUri** (producer) Constant: [`HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_URI) | URI to call. Will override existing URI set directly on the endpoint. This uri is the uri of the http server to call. Its not the same as the Camel endpoint uri, where you can configure endpoint options such as security etc. This header does not support that, its only the uri of the http server. |  | String |
| **CamelHttpPath** (producer) Constant: [`HTTP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_PATH) | Request URI’s path, the header will be used to build the request URI with the HTTP\_URI. |  | String |
| **CamelRestHttpQuery** (producer) Constant: [`REST_HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#REST_HTTP_QUERY) | The rest http query. |  | String |
| **CamelHttpRawQuery** (producer) Constant: [`HTTP_RAW_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_RAW_QUERY) | The http raw query. |  | String |
| **CamelHttpMethod** (producer) Constant: [`HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_METHOD) | 
The http method to use.

Enum values:

-   GET
    
-   PATCH
    
-   POST
    
-   PUT
    
-   DELETE
    
-   HEAD
    
-   OPTIONS
    
-   TRACE
    





 |  | HttpMethods |
| **CamelHttpCharacterEncoding** (producer) Constant: [`HTTP_CHARACTER_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_CHARACTER_ENCODING) | The character encoding. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#CONTENT_TYPE) | The HTTP content type. Is set on both the IN and OUT message to provide a content type, such as text/html. |  | String |

## Message Body

The message body at each side of the HTTP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `null`, `text`, `bytes`, `stream` or `file` | The request body: text, bytes, a stream or a file. A Map or a List fails: marshal it first. Without httpMethod, no body sends a GET and a body a POST. |
| **Producer output** | `bytes`, `stream` or `null` | The response body: a byte array when its Content-Length is at most responsePayloadStreamingThreshold (8192), otherwise the stream cache (the stream itself with disableStreamCache); null for a response without a body. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Which HTTP method will be used

> **Important**
> Without the `httpMethod` option, the message body decides the method: a message with a body is sent as a `POST`, and a message without a body as a `GET`. After `unmarshal`, `split` or `setBody` the message has a body, so a call meant as a GET is sent as a POST. Set `httpMethod: GET` on the endpoint when you mean a GET; a GET sends no body (unless `getWithBody` is true).

The method is chosen in this order:

1.  The `httpMethod` option of the endpoint.
    
2.  The `CamelHttpMethod` header.
    
3.  `GET` when the `CamelHttpQuery` header, or the `CamelHttpUri` header, has a query string.
    
4.  `GET` when the endpoint URI has a query string.
    
5.  `POST` when the message has a body.
    
6.  `GET` otherwise.
    

For example, a stock lookup for each line of an order is a GET, whatever the line in the body is:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:checkStock")
    .split(simple("${body[lines]}"))
        .toD("http://localhost:8080/stock/${body[sku]}?httpMethod=GET")
        .log("Stock answer: ${body}")
    .end();
```

```xml
<route>
    <from uri="direct:checkStock"/>
    <split>
        <simple>${body[lines]}</simple>
        <toD uri="http://localhost:8080/stock/${body[sku]}?httpMethod=GET"/>
        <log message="Stock answer: ${body}"/>
    </split>
</route>
```

```yaml
- route:
    from:
      uri: direct:checkStock
      steps:
        - split:
            expression:
              simple:
                expression: "${body[lines]}"
            steps:
              - toD:
                  uri: "http://localhost:8080/stock/${body[sku]}"
                  parameters:
                    httpMethod: GET
              - log:
                  message: "Stock answer: ${body}"
```

To send the order as JSON, marshal the body first, and say that it is a POST:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:createOrder")
    .marshal().json()
    .to("http://localhost:8080/orders?httpMethod=POST");
```

```xml
<route>
    <from uri="direct:createOrder"/>
    <marshal>
        <json/>
    </marshal>
    <to uri="http://localhost:8080/orders?httpMethod=POST"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:createOrder
      steps:
        - marshal:
            json: {}
        - to:
            uri: http://localhost:8080/orders
            parameters:
              httpMethod: POST
```

### Message Body

Camel will store the HTTP response from the external server on the _OUT_ body. All headers from the _IN_ message will be copied to the _OUT_ message, so headers are preserved during routing. Additionally, Camel will add the HTTP response headers as well to the _OUT_ message headers.

### Using System Properties

When setting `useSystemProperties` to `true`, the HTTP Client will look for the following System Properties, and it will use it:

-   `ssl.TrustManagerFactory.algorithm`
    
-   `javax.net.ssl.trustStoreType`
    
-   `javax.net.ssl.trustStore`
    
-   `javax.net.ssl.trustStoreProvider`
    
-   `javax.net.ssl.trustStorePassword`
    
-   `java.home`
    
-   `ssl.KeyManagerFactory.algorithm`
    
-   `javax.net.ssl.keyStoreType`
    
-   `javax.net.ssl.keyStore`
    
-   `javax.net.ssl.keyStoreProvider`
    
-   `javax.net.ssl.keyStorePassword`
    
-   `http.proxyHost`
    
-   `http.proxyPort`
    
-   `https.proxyHost`
    
-   `https.proxyPort`
    
-   `http.nonProxyHosts`
    
-   `http.keepAlive`
    

The `http.proxyHost` and `http.proxyPort` properties apply to `http` targets only. For `https` targets, set `https.proxyHost` and `https.proxyPort`.

Without `useSystemProperties`, the HTTP Client does not read these properties, with one exception: it uses the default trust store of the JVM, so the `javax.net.ssl.trustStore` properties apply unless `sslContextParameters` is set.

You can set `useSystemProperties` on the endpoint, or on the component for all its endpoints, such as with `camel.component.http.use-system-properties=true`. The `https` component is configured on its own, such as with `camel.component.https.use-system-properties=true`.

### Response code

Camel will handle, according to the HTTP response code:

-   Response code is in the range 100..299, Camel regards it as a success response.
    
-   Response code is in the range 300..399, Camel regards it as a redirection response and will throw a `HttpOperationFailedException` with the information.
    
-   Response code is 400+, Camel regards it as an external server failure and will throw a `HttpOperationFailedException` with the information.
    

**throwExceptionOnFailure**

The option, `throwExceptionOnFailure`, can be set to `false` to prevent the `HttpOperationFailedException` from being thrown for failed response codes. This allows you to get any response from the remote server.

### Handling HTTP 429 Too Many Requests

When a server responds with HTTP 429 (Too Many Requests) and includes a `Retry-After` header, the underlying Apache HttpClient 5 will automatically wait for the specified duration before retrying the request. If the server returns a long retry delay (for example, `Retry-After: 3600` for one hour), the HTTP component will appear to hang for that duration.

To avoid this, you can disable automatic retries on the component:

_Java-only: programmatic `HttpComponent` configuration_

```java
HttpComponent httpComponent = context.getComponent("https", HttpComponent.class);
httpComponent.setAutomaticRetriesDisabled(true);
```

Or as a URI option on the endpoint:

```text
https://myhost/mypath?automaticRetriesDisabled=true
```

With automatic retries disabled, a 429 response is treated as an error and a `HttpOperationFailedException` is thrown immediately (unless `throwExceptionOnFailure=false`).

### Exceptions

`HttpOperationFailedException` exception contains the following information:

-   The HTTP status code
    
-   The HTTP status line (text of the status code)
    
-   Redirect location if server returned a redirect
    
-   Response body as a `java.lang.String`, if server provided a body as response
    

### Configuring URI to call

You can set the HTTP producer’s URI directly from the endpoint URI. In the route below, Camel will call out to the external server, `oldhost`, using HTTP.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("http://oldhost");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="http://oldhost"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: http://oldhost
```

You can override the HTTP endpoint URI by adding a header with the key `Exchange.HTTP_URI` on the message.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .setHeader("CamelHttpUri", constant("http://newhost"))
  .to("http://oldhost");
```

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelHttpUri">
    <constant>http://newhost</constant>
  </setHeader>
  <to uri="http://oldhost"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelHttpUri
            constant: "http://newhost"
        - to:
            uri: http://oldhost
```

In the sample above, Camel will call the [http://newhost](http://newhost) despite the endpoint is configured with [http://oldhost](http://oldhost).  
If the http endpoint is working in bridge mode, it will ignore the message header of `Exchange.HTTP_URI`.

### Configuring URI Parameters

The **http** producer supports URI parameters to be sent to the HTTP server. The URI parameters can either be set directly on the endpoint URI or as a header with the key `Exchange.HTTP_QUERY` on the message.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .to("http://oldhost?order=123&detail=short");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="http://oldhost?order=123&amp;detail=short"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: http://oldhost
            parameters:
              order: 123
              detail: short
```

Or options provided in a header:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .setHeader("CamelHttpQuery", constant("order=123&detail=short"))
  .to("http://oldhost");
```

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelHttpQuery">
    <constant>order=123&amp;detail=short</constant>
  </setHeader>
  <to uri="http://oldhost"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelHttpQuery
            constant: "order=123&detail=short"
        - to:
            uri: http://oldhost
```

### How to set the http method (GET/PATCH/POST/PUT/DELETE/HEAD/OPTIONS/TRACE) to the HTTP producer

Set the `httpMethod` option of the endpoint, as in [Which HTTP method will be used](#_which_http_method_will_be_used). The `CamelHttpMethod` header sets the method for each message, when the endpoint has no `httpMethod` option. Here is an example with the header:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .setHeader("CamelHttpMethod", constant("POST"))
  .to("http://www.google.com")
  .to("mock:results");
```

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelHttpMethod">
      <constant>POST</constant>
  </setHeader>
  <to uri="http://www.google.com"/>
  <to uri="mock:results"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelHttpMethod
            constant: POST
        - to:
            uri: http://www.google.com
        - to:
            uri: mock:results
```

### Timeouts and dead or silent servers

The component passes to Apache HttpClient only the timeouts that you set to another value than their default, so the defaults below are those of HttpClient 5. They describe how the client library behaves, approximately, not guarantees of Camel. All values are in milliseconds, and can be set on the component or on the endpoint (the endpoint wins).

  
| Option | Default | What it bounds |
| --- | --- | --- |
| `connectTimeout` | 3 minutes | Opening a new connection, including the TLS handshake. |
| `soTimeout` | 3 minutes | Each read on a connection of the endpoint’s connection pool: a server that stops sending fails the request after this time. |
| `responseTimeout` | not set | When set, it replaces `soTimeout` as the read timeout while the request runs. |
| `connectionRequestTimeout` | 3 minutes | Waiting for a free connection of the pool (`maxTotalConnections`, `connectionsPerRoute`). |

A server that stops answering without closing the connection (the host is gone, or a firewall or NAT drops the packets) blocks the request for the read timeout: with the defaults the exchange fails after about 3 minutes with a `SocketTimeoutException`. HttpClient does not retry a request that timed out, whatever its method; a redelivery of the Camel error handler sends it again. Set the timeouts to what your service needs:

```text
https://api.example.com/orders?connectTimeout=5000&soTimeout=30000&connectionRequestTimeout=5000
```

> **Note**
> `soTimeout`, `connectionTimeToLive`, `connectionIdleTimeout` and `validateAfterInactivity` are settings of the connection pool that the component creates for the endpoint: they do not apply when you set your own `clientConnectionManager` on the component.

#### Pooled connections closed by the server or by a NAT

The endpoint keeps connections open for reuse. Before reusing a connection that has been idle for more than `validateAfterInactivity` (component option, milliseconds, 2 seconds by default), HttpClient checks that the server has not closed it. A request sent sooner on a connection that the server closed fails with `NoHttpResponseException`. HttpClient retries it once only when the method is idempotent (`GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`, `TRACE`), so a `POST` or a `PATCH` fails and needs a redelivery of the Camel error handler. With `validateAfterInactivity=0`, HttpClient checks the connection before each reuse, which costs a read of up to 1 millisecond per request; a negative value turns the check off.

A NAT, firewall or load balancer that drops an idle connection silently does not close it, so neither the pool nor the check above can see it: the next request on it waits for the read timeout and fails, without a retry by HttpClient. To keep the pool from reusing such a connection:

-   `connectionIdleTimeout` (component option, milliseconds): the maximum time a connection can stay idle in the pool and still be reused; a connection idle for longer is closed when it would be reused, and the request opens a new one. It applies whatever `Keep-Alive` timeout the server announces. Not set by default. Set it below the idle timeout of the NAT, firewall or load balancer.
    
-   `httpClient.connectionKeepAlive` (milliseconds): how long an idle connection is kept for reuse when the response of the server has no `Keep-Alive` header with a timeout; 3 minutes by default. Set it below the idle timeout of the NAT or firewall: it does not help when the server announces a longer timeout.
    
-   `connectionTimeToLive` (component option, milliseconds): the maximum age of a connection, counted from its creation, whether it was busy or idle. Below the idle timeout of the NAT or firewall it works too, at the cost of reconnecting busy connections as well.
    

For example, in `application.properties`, for a NAT that drops connections idle for 5 minutes:

```properties
camel.component.https.connection-idle-timeout=240000
```

### Configuring a Proxy

The HTTP component provides a way to configure a proxy.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .to("http://oldhost?proxyAuthHost=www.myproxy.com&proxyAuthPort=80");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="http://oldhost?proxyAuthHost=www.myproxy.com&amp;proxyAuthPort=80"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: http://oldhost
            parameters:
              proxyAuthHost: www.myproxy.com
              proxyAuthPort: 80
```

There is also support for proxy authentication via the `proxyAuthUsername` and `proxyAuthPassword` options.

#### Using proxy settings outside of URI

**Deprecated**

To avoid System properties conflicts, you can set proxy configuration only from the CamelContext or URI.  
Java DSL :

_Java-only: programmatic `CamelContext` global options configuration (deprecated)_

```java
context.getGlobalOptions().put("http.proxyHost", "172.168.18.9");
context.getGlobalOptions().put("http.proxyPort", "8080");
```

Spring XML

_XML-only: Spring XML global options configuration (deprecated)_

```xml
<camelContext>
    <globalOptions>
        <globalOption key="http.proxyHost" value="172.168.18.9"/>
        <globalOption key="http.proxyPort" value="8080"/>
    </globalOptions>
</camelContext>
```

Camel uses these global options only when `useSystemProperties` is `false`, the default. The JVM system properties, such as `http.proxyHost`, are only used with `useSystemProperties=true`, see [Using System Properties](#_using_system_properties). The proxy options of the endpoint or the component, such as `proxyAuthHost` and `proxyAuthPort`, take precedence over both.

There is also a `http.proxyScheme` property you can set to explicitly configure the scheme to use.

> **Important**
> Using GlobalOptions (as shown above) is deprecated. Instead, configure proxy settings on the HTTP component level.

### Configuring charset

If you are using `POST` to send data you can configure the `charset` using the `Exchange` property:

_Java-only: setting exchange property programmatically_

```java
exchange.setProperty(Exchange.CHARSET_NAME, "ISO-8859-1");
```

#### Example with scheduled poll

This sample polls the Google homepage every 10 seconds and write the page to the file `message.html`:

-   Java
    
-   XML
    
-   YAML
    

```java
from("timer://foo?fixedRate=true&delay=0&period=10000")
  .to("http://www.google.com")
  .setHeader("CamelFileName", constant("message.html"))
  .to("file:target/google");
```

```xml
<route>
  <from uri="timer://foo?fixedRate=true&amp;delay=0&amp;period=10000"/>
  <to uri="http://www.google.com"/>
  <setHeader name="CamelFileName">
    <constant>message.html</constant>
  </setHeader>
  <to uri="file:target/google"/>
</route>
```

```yaml
- route:
    from:
      uri: timer://foo
      parameters:
        fixedRate: true
        delay: 0
        period: 10000
      steps:
        - to:
            uri: http://www.google.com
        - setHeader:
            name: CamelFileName
            constant: message.html
        - to:
            uri: file:target/google
```

#### URI Parameters from the endpoint URI

In this sample, we have the complete URI endpoint that is just what you would have typed in a web browser. Multiple URI parameters can of course be set using the `&` character as separator, just as you would in the web browser. Camel does no tricks here.

_Java-only: uses `ProducerTemplate` test API_

```java
// we query for Camel at the Google page
template.sendBody("http://www.google.com/search?q=Camel", null);
```

#### URI Parameters from the Message

_Java-only: uses `ProducerTemplate` test API with headers_

```java
Map headers = new HashMap();
headers.put(Exchange.HTTP_QUERY, "q=Camel&lr=lang_en");
// we query for Camel and English language at Google
template.sendBody("http://www.google.com/search", null, headers);
```

In the header value above notice that it should **not** be prefixed with `?` and you can separate parameters as usual with the `&` char.

#### Getting the Response Code

You can get the HTTP response code from the HTTP component by getting the value from the Out message header with `Exchange.HTTP_RESPONSE_CODE`.

_Java-only: uses `ProducerTemplate` and `Processor` to inspect response code_

```java
Exchange exchange = template.send("http://www.google.com/search", e -> {
    e.getIn().setHeader("CamelHttpQuery", "hl=en&q=activemq");
});
Message out = exchange.getMessage();
int responseCode = out.getHeader("CamelHttpResponseCode", Integer.class);
```

### Defining specific properties of Apache HTTP client via Camel parameters

There are different parameters you could set in a route, that will influence the behavior of the Apache HTTP Client.

Most of the option are available here: [Apache HttpClient Request Config Builder](https://hc.apache.org/httpcomponents-client-5.4.x/current/httpclient5/apidocs/org/apache/hc/client5/http/config/RequestConfig.Builder.md).

-   httpClient.authenticationEnabled - Determines whether authentication should be handled automatically.
    
-   httpClient.circularRedirectsAllowed - Determines whether circular redirects (redirects to the same location) should be allowed.
    
-   httpClient.connectionKeepAlive - Determines the default of value of connection keep-alive time period when not explicitly communicated by the origin server with a Keep-Alive response header.
    
-   httpClient.connectionRequestTimeout - Determines the connection lease request timeout used when requesting a connection from the connection manager.
    
-   httpClient.contentCompressionEnabled - Determines whether the target server is requested to compress content.
    
-   httpClient.cookieSpec - Determines the name of the cookie specification to be used for HTTP state management.
    
-   httpClient.defaultKeepAlive - Determines the default keep-alive
    
-   httpClient.expectContinueEnabled - Determines whether the 'Expect: 100-Continue' handshake is enabled for entity enclosing methods.
    
-   httpClient.hardCancellationEnabled - Determines whether request cancellation should kill the underlying connection.
    
-   httpClient.maxRedirects - Determines the maximum number of redirects to be followed.
    
-   httpClient.protocolUpgradeEnabled - Determines whether the client server should automatically attempt to upgrade to a safer or a newer version of the protocol, whenever possible.
    
-   httpClient.redirectsEnabled - Determines whether redirects should be handled automatically.
    
-   httpClient.responseTimeout - Determines the timeout until arrival of a response from the opposite endpoint.
    

### Disabling Cookies

To disable cookies in the CookieStore, you can set the HTTP Client to ignore cookies by adding this URI option: `httpClient.cookieSpec=ignore`. This doesn’t affect cookies manually set in the `Cookie` header

### Authentication

The HTTP producer authenticates with the options of the endpoint. To use the same settings for all the endpoints of a component, set them in an `HttpConfiguration` given to the `httpConfiguration` option of the component.

 
| Method | Options |
| --- | --- |
| Basic | `authUsername` and `authPassword`. `authMethod=Basic` is optional. |
| Bearer | `authMethod=Bearer` and `authBearerToken`. |
| NTLM (deprecated) | `authMethod=NTLM`, `authUsername`, `authPassword`, and `authDomain` if the account is in a domain. |

By default, the credentials are sent only when the server answers with `401 Unauthorized` and a `WWW-Authenticate` header that asks for them. With `authenticationPreemptive=true`, the Basic credentials or the Bearer token are sent with the first request. Use it when the server does not send a challenge, or when the message body is a stream that can be sent only once: otherwise the request fails with `NonRepeatableRequestException` when the server asks for the credentials.

When `followRedirects=true`, a redirect to another host does not receive the credentials.

The following example sends a bearer token, read from a property, with each request:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .to("https://api.example.com/orders?authMethod=Bearer&authBearerToken={{orders.token}}&authenticationPreemptive=true");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="https://api.example.com/orders?authMethod=Bearer&amp;authBearerToken={{orders.token}}&amp;authenticationPreemptive=true"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "https://api.example.com/orders"
            parameters:
              authMethod: Bearer
              authBearerToken: "{{orders.token}}"
              authenticationPreemptive: true
```

To get the token from an authorization server, use the OAuth2 options described in the next section.

### OAuth2 Support

To get an access token from an Authorization Server and fill that in Authorization header to do requests to protected services, you will need to use `oauth2ClientId`, `oauth2ClientSecret` and `oauth2TokenEndpoint` properties, and those should be defined as specified at RFC 6749 and provided by your Authorization Server.

In below example camel will do an underlying request to `[https://localhost:8080/realms/master/protocol/openid-connect/token](https://localhost:8080/realms/master/protocol/openid-connect/token)` using provided credentials (client id and client secret), then will get `access_token` from response and lastly will fill it at `Authorization` header of request which will be done to `[https://localhost:9090](https://localhost:9090)`.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .to("https://localhost:9090/?oauth2ClientId=my-client-id&oauth2ClientSecret=my-client-secret&oauth2TokenEndpoint=https://localhost:8080/realms/master/protocol/openid-connect/token&oauth2Scope=my-scope");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="https://localhost:9090/?oauth2ClientId=my-client-id&amp;oauth2ClientSecret=my-client-secret&amp;oauth2TokenEndpoint=https://localhost:8080/realms/master/protocol/openid-connect/token&amp;oauth2Scope=my-scope"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "https://localhost:9090/"
            parameters:
              oauth2ClientId: my-client-id
              oauth2ClientSecret: my-client-secret
              oauth2TokenEndpoint: "https://localhost:8080/realms/master/protocol/openid-connect/token"
              oauth2Scope: my-scope
```

Additional support for OAuth2 is for RFC 8707 where a _Resource Indicator_ must be provided in the body:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .to("https://localhost:9090/?oauth2ClientId=my-client-id&oauth2ClientSecret=my-client-secret&oauth2TokenEndpoint=https://localhost:8080/realms/master/protocol/openid-connect/token&oauth2Scope=my-scope&oauth2ResourceIndicator=https://localhost:9090");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="https://localhost:9090/?oauth2ClientId=my-client-id&amp;oauth2ClientSecret=my-client-secret&amp;oauth2TokenEndpoint=https://localhost:8080/realms/master/protocol/openid-connect/token&amp;oauth2Scope=my-scope&amp;oauth2ResourceIndicator=https://localhost:9090"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "https://localhost:9090/"
            parameters:
              oauth2ClientId: my-client-id
              oauth2ClientSecret: my-client-secret
              oauth2TokenEndpoint: "https://localhost:8080/realms/master/protocol/openid-connect/token"
              oauth2Scope: my-scope
              oauth2ResourceIndicator: "https://localhost:9090"
```

> **Note**
> Resource Indicator is the URL to the actual endpoint as defined in the component URI.

> **Note**
> Camel only provides support for OAuth2 client credentials flow

> **Important**
> Camel does not perform any validation in access token. It’s up to the underlying service to validate it.

#### Caching tokens

With `oauth2CacheTokens=true`, Camel caches the token until it expires (see `oauth2CachedTokensDefaultExpirySeconds` and `oauth2CachedTokensExpirationMarginSeconds`). The option `oauth2CachedTokensKey` decides which requests share a cached token:

-   `HOST_ONLY` (default): one token shared by all requests to the same scheme, host and port.
    
-   `HOST_AND_PATH`: one token per path. The query is not taken into account.
    
-   `FULL_URI`: one token per request URI, including the query (the behaviour before Camel 4.23).
    

The client id, client secret, token endpoint, scope and resource indicator are always part of the key. The token request itself does not depend on the request URI, so the default `HOST_ONLY` does not request a new token for every new URI, for example with dynamic paths or queries in `toD`.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .toD("https://localhost:9090/event/${header.eventId}?oauth2ClientId=my-client-id&oauth2ClientSecret=my-client-secret&oauth2TokenEndpoint=https://localhost:8080/realms/master/protocol/openid-connect/token&oauth2CacheTokens=true&oauth2CachedTokensKey=HOST_ONLY");
```

```xml
<route>
  <from uri="direct:start"/>
  <toD uri="https://localhost:9090/event/${header.eventId}?oauth2ClientId=my-client-id&amp;oauth2ClientSecret=my-client-secret&amp;oauth2TokenEndpoint=https://localhost:8080/realms/master/protocol/openid-connect/token&amp;oauth2CacheTokens=true&amp;oauth2CachedTokensKey=HOST_ONLY"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - toD:
            uri: "https://localhost:9090/event/${header.eventId}"
            parameters:
              oauth2ClientId: my-client-id
              oauth2ClientSecret: my-client-secret
              oauth2TokenEndpoint: "https://localhost:8080/realms/master/protocol/openid-connect/token"
              oauth2CacheTokens: true
              oauth2CachedTokensKey: HOST_ONLY
```

For other rules, implement `org.apache.camel.component.http.OAuth2CachedTokensKeyResolver` and refer to it with `oauth2CachedTokensKeyResolver=#myResolver`. It takes precedence over `oauth2CachedTokensKey`. When it returns `null`, the token for that request is not cached.

### Vault-backed credential rotation

When using vault-backed property placeholders (e.g. `{{aws:mySecret/password}}`) with `DefaultContextReloadStrategy`, rotated credentials are picked up automatically because Camel rebuilds all routes and their endpoints from the updated component configuration after each reload event. No special configuration is needed for `camel-http`: the fresh endpoints created during the route restart carry the newly resolved credentials.

### Logging HTTP activity

With `logHttpActivity=true` (on the component or the endpoint), the HTTP requests that are sent and the HTTP responses that are received are logged, with their headers and body. To control what is logged, configure a `LoggingHttpActivityListener` bean with the options you need and set it as `httpActivityListener`.

The value of a header that carries a credential is always masked, also when `logMask` is not enabled. Which headers those are is decided by `SensitiveUtils.isSensitiveHeader` in camel-util: a header whose name matches a sensitive key (such as `Authorization`), whose name ends in `token`, `key`, `secret`, `password`, `auth`, `authorization`, `credential` or `credentials` (such as `X-Amz-Security-Token` or `Ocp-Apim-Subscription-Key`), or that is a well-known credential header such as `Proxy-Authorization`, `Cookie` or `Set-Cookie`, and any header that the HTTP client flags as sensitive. A header such as `Idempotency-Key`, whose name ends in `key` but that carries no secret, is not masked. The header name is kept, so the log shows `Authorization: xxxxx`.

With `logMask=true`, the values of the other headers and the body are also masked with the masking formatter of Camel, which masks values of sensitive keys such as `password=secret`.

### Advanced Usage

If you need more control over the HTTP producer, you should use the `HttpComponent` where you can set various classes to give you custom behavior.

#### Setting up SSL for HTTP Client

Using the JSSE Configuration Utility

The HTTP component supports SSL/TLS configuration through the [Camel JSSE Configuration Utility](../../manual/camel-configuration-utilities.md). This utility greatly decreases the amount of component-specific code you need to write and is configurable at the endpoint and component levels. The following examples demonstrate how to use the utility with the HTTP component.

Programmatic configuration of the component

_Java-only: programmatic `SSLContextParameters` setup_

```java
KeyStoreParameters ksp = new KeyStoreParameters();
ksp.setResource("file:/users/home/server/keystore.jks");
ksp.setPassword("keystorePassword");

KeyManagersParameters kmp = new KeyManagersParameters();
kmp.setKeyStore(ksp);
kmp.setKeyPassword("keyPassword");

SSLContextParameters scp = new SSLContextParameters();
scp.setKeyManagers(kmp);

HttpComponent httpComponent = getContext().getComponent("https", HttpComponent.class);
httpComponent.setSslContextParameters(scp);
```

Spring DSL based configuration of endpoint

_XML-only: Spring XML SSL context parameters and endpoint reference_

```xml
  <camel:sslContextParameters
      id="sslContextParameters">
    <camel:keyManagers
        keyPassword="keyPassword">
      <camel:keyStore
          resource="file:/users/home/server/keystore.jks"
          password="keystorePassword"/>
    </camel:keyManagers>
  </camel:sslContextParameters>

  <to uri="https://127.0.0.1/mail/?sslContextParameters=#sslContextParameters"/>
```

Configuring Apache HTTP Client Directly

Basically, a camel-http component is built on the top of [Apache HttpClient](https://hc.apache.org/httpcomponents-client-5.1.x/). Please refer to [SSL/TLS customization](https://hc.apache.org/httpcomponents-client-4.5.x/current/tutorial/html/connmgmt.md) (even if the link is referring to an article about version 4, it is still more or less relevant moreover there is no equivalent for version 5) for details or have a look into the `org.apache.camel.component.http.HttpsServerTestSupport` unit test base class.  
You can also implement a custom `org.apache.camel.component.http.HttpClientConfigurer` to do some configuration on the http client if you need full control of it.

However, if you _just_ want to specify the keystore and truststore, use `sslContextParameters` as shown above. If you implement an `HttpClientConfigurer`, you can hook it up from your camel route builder class like so:

_Java-only: programmatic `HttpClientConfigurer` setup_

```java
HttpComponent httpComponent = getContext().getComponent("http", HttpComponent.class);
httpComponent.setHttpClientConfigurer(new MyHttpClientConfigurer());
```

If you are doing this using the Spring DSL, you can specify your `HttpClientConfigurer` using the URI. For example:

_XML-only: Spring bean and endpoint reference for \`HttpClientConfigurer\`_

```xml
<bean id="myHttpClientConfigurer"
 class="my.https.HttpClientConfigurer">
</bean>

<to uri="https://myhostname.com:443/myURL?httpClientConfigurer=#myHttpClientConfigurer"/>
```

Using HTTPS to authenticate gotchas

An end user reported that he had a problem with authenticating with HTTPS. The problem was eventually resolved by providing a custom configured `org.apache.hc.core5.http.protocol.HttpContext`:

-   1\. Create a (Spring) factory for HttpContexts:
    

_Java-only: custom `HttpContext` factory for preemptive basic authentication_

```java
public class HttpContextFactory {

  private String httpHost = "localhost";
  private String httpPort = 9001;
  private String user = "some-user";
  private String password = "my-secret";

  private HttpClientContext context = HttpClientContext.create();
  private BasicAuthCache authCache = new BasicAuthCache();
  private BasicScheme basicAuth = new BasicScheme();

  public HttpContext getObject() {
    UsernamePasswordCredentials credentials = new UsernamePasswordCredentials(user, password.toCharArray());
    BasicCredentialsProvider provider = new BasicCredentialsProvider();
    HttpHost host = new HttpHost(httpHost, httpPort);
    provider.setCredentials(host, credentials);

    authCache.put(host, basicAuth);

    httpContext.setAuthCache(authCache);
    httpContext.setCredentialsProvider(provider);

    return httpContext;
  }

  // getter and setter
}
```

-   2\. Declare an\` HttpContext\` in the Spring application context file:
    

_XML-only: Spring bean declaration for `HttpContext` factory_

```xml
<bean id="myHttpContext" factory-bean="httpContextFactory" factory-method="getObject"/>
```

-   3\. Reference the context in the http URL:
    

_XML-only: endpoint URI referencing the `HttpContext` bean_

```xml
<to uri="https://myhostname.com:443/myURL?httpContext=#myHttpContext"/>
```

Using different SSLContextParameters

The `sslContextParameters` option of an endpoint takes precedence over the one of the component. So endpoints of the same component can use different `SSLContextParameters` instances, and you do not need a component per instance. A dynamic endpoint can refer to one as well:

-   Java
    
-   YAML
    

```java
from("direct:start")
  .toD("https://${header.host}/orders?sslContextParameters=#mySSL");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - toD:
            uri: "https://${header.host}/orders?sslContextParameters=#mySSL"
```

To define `mySSL` in XML or YAML, see [JSSE Utility](../../manual/camel-configuration-utilities.html#_configuring_sslcontextparameters_in_xml_and_yaml_dsl).

With Camel Main, the `camel.ssl.*` properties set up global `SSLContextParameters` instead. An `https` endpoint uses them when the `https` component has `useGlobalSslContextParameters=true`, and neither the endpoint nor the component sets `sslContextParameters`:

```properties
camel.ssl.enabled=true
camel.ssl.trust-store=truststore.p12
camel.ssl.trust-store-password=changeit
camel.component.https.use-global-ssl-context-parameters=true
```

When the component or the endpoint has a `clientConnectionManager`, Camel uses that connection manager as it is, and `sslContextParameters` is not applied.

## Removing http protocol headers in the Camel Message

In camel there are a number of components that use the http protocol headers to do their business.

The components include camel-http, camel-jetty, camel-cxf, etc.

If you are using these component, you may pay attention to the HTTP protocol headers:

```text
  Exchange.CONTENT_ENCODING
  Exchange.CONTENT_TYPE
  Exchange.HTTP_BASE_URI
  Exchange.HTTP_CHARACTER_ENCODING
  Exchange.HTTP_METHOD
  Exchange.HTTP_PATH
  Exchange.HTTP_QUERY
  Exchange.HTTP_RESPONSE_CODE
```

If you don’t want these headers to bother your other endpoints, you can remove these headers using [Remove Headers](eips/removeHeaders-eip.md) EIP as follows:

-   Java
    
-   XML
    
-   YAML
    

```java
from("jetty://http://myhost:9000/myservice/")
  .removeHeaders("CamelHttp*")
  .to("otherEndpoint");
```

```xml
<route>
  <from uri="jetty://http://myhost:9000/myservice/"/>
  <removeHeaders pattern="CamelHttp*" />
  <to uri="otherEndpoint"/>
</route>
```

```yaml
- route:
    from:
      uri: jetty://http://myhost:9000/myservice/
      steps:
        - removeHeaders:
            pattern: "CamelHttp*"
        - to:
            uri: otherEndpoint
```