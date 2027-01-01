# HTTP - Authentication and TLS

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to the HTTP component](../http-component.md)

Send a user and password or a token, and call services with certificates of your own.

## User and Password, or a Token

This sends a token that is in `application.properties`:

**Java**

```java
from("direct:start")
    .to("https://api.example.com/orders?httpMethod=GET&authMethod=Bearer&authBearerToken={{orders.token}}&authenticationPreemptive=true");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="https://api.example.com/orders?httpMethod=GET&amp;authMethod=Bearer&amp;authBearerToken={{orders.token}}&amp;authenticationPreemptive=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: https://api.example.com/orders
            parameters:
              httpMethod: GET
              authMethod: Bearer
              authBearerToken: "{{orders.token}}"
              authenticationPreemptive: true
```

 
| Method | Options |
| --- | --- |
| Basic | `authUsername` and `authPassword` |
| Bearer | `authMethod=Bearer` and `authBearerToken` |
| NTLM (deprecated) | `authMethod=NTLM`, `authUsername`, `authPassword`, and `authDomain` if the account is in a domain |

**Set `authenticationPreemptive=true`.** Without it, Camel first sends the request without the password. Only when the server answers `401` with a `WWW-Authenticate` header, it sends it again with the password. Not every server does this. And when the body is a stream, it cannot be sent twice, so the call fails with `NonRepeatableRequestException`.

**Put special characters in `RAW()`**, such as `authPassword=RAW({{password}})`.

**The password goes only to the host of the address**, or to `authHost`. When the header `CamelHttpUri` or a redirect sends the request to another host or port, it goes without the password. For a host that is different for each message, use [To D](../eips/toD-eip.md): `toD("https://${header.host}/orders?authUsername={{user}}&authPassword=RAW({{password}})")`.

To use the same settings for all endpoints, set them in an `HttpConfiguration`, and give this to the option `httpConfiguration` of the component.

## OAuth2

Camel gets the token from your authorization server, and sends it as `Authorization: Bearer`:

**Java**

```java
from("direct:start")
    .to("https://api.example.com/orders?httpMethod=GET&oauth2ClientId=my-client&oauth2ClientSecret={{orders.secret}}&oauth2TokenEndpoint=https://login.example.com/token&oauth2CacheTokens=true");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="https://api.example.com/orders?httpMethod=GET&amp;oauth2ClientId=my-client&amp;oauth2ClientSecret={{orders.secret}}&amp;oauth2TokenEndpoint=https://login.example.com/token&amp;oauth2CacheTokens=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: https://api.example.com/orders
            parameters:
              httpMethod: GET
              oauth2ClientId: my-client
              oauth2ClientSecret: "{{orders.secret}}"
              oauth2TokenEndpoint: "https://login.example.com/token"
              oauth2CacheTokens: true
```

Add `oauth2Scope` when the service needs a scope.

This is the client credentials flow, the only one that these options have. Camel does not check the token. The other service does this.

When the authorization server needs to know for which service the token is (RFC 8707), add `oauth2ResourceIndicator` with the URL of the service.

### Keep the Token

> **Warning**
> Without `oauth2CacheTokens=true`, Camel gets a new token for each call. With it, a token is used until it expires.

`oauth2CachedTokensKey` says which calls use the same token:

 
| Value | Calls with the same token |
| --- | --- |
| `HOST_ONLY` | All to the same host and port. This is the default |
| `HOST_AND_PATH` | All to the same path, whatever the query is |
| `FULL_URI` | All to the same address, with the query. This was the way before Camel 4.23 |

A token is never shared when the client, the token address, the scope or the resource indicator are different.

For other rules, implement `org.apache.camel.component.http.OAuth2CachedTokensKeyResolver` and refer to it with `oauth2CachedTokensKeyResolver=#myResolver`. It takes precedence over `oauth2CachedTokensKey`. When it returns `null`, the token for that request is not cached.

### OAuth2 Settings in One Place

When several endpoints use the same authorization server, put its settings in `application.properties`, and give them a name. This needs [camel-oauth](oauth.md).

```properties
camel.oauth.myProfile.client-id=my-client-id
camel.oauth.myProfile.client-secret=my-client-secret
camel.oauth.myProfile.token-endpoint=https://idp.example.com/token
```

**Java**

```java
from("direct:start")
    .to("https://api.example.com/orders?httpMethod=GET&oauthProfile=myProfile");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="https://api.example.com/orders?httpMethod=GET&amp;oauthProfile=myProfile"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: https://api.example.com/orders
            parameters:
              httpMethod: GET
              oauthProfile: myProfile
```

The token is resolved for the exchange being sent. With a profile that has `grant-type=token-exchange`, the request carries a token exchanged on behalf of the caller of the exchange, such as the user of a `platform-http` route or an MCP tool, instead of a token of the client itself. See [camel-oauth](oauth.md) for the token exchange.

Such an endpoint serves many callers, so it keeps no cookies: the cookies an API sets for one caller are neither stored nor sent with the request of the next, whatever `cookieStore` is set. To keep cookies for the calls of one exchange, set a `cookieHandler` with an `ExchangeCookieHandler`, not an `InstanceCookieHandler`, which is shared by all callers of the endpoint. A `Cookie` message header is still sent, so remove the headers of the caller before the call.

> **Note**
> The bearer token is only attached to requests directed at the endpoint’s own authority (scheme, host, and port). Redirects to a different host or port do not receive it, preventing accidental token leakage.

> **Note**
> `oauthProfile` requires `camel-oauth` on the classpath. It can be used alongside the `oauth2*` options: `oauth2*` options manage the full OAuth2 credential flow on the endpoint URI, while `oauthProfile` delegates token acquisition to a named camel-oauth profile. If both are set, the `oauth2*` token is used and a WARN is logged at startup.

## Passwords from a Vault

When a password comes from a [vault](../../../manual/vaults.md), such as `{{aws:mySecret/password}}`, and it changes there, Camel can load it again. It then starts the routes again with the new password. Nothing more is needed for HTTP.

## Certificates

For a service with a normal certificate, `https` works without any settings. You need your own settings when the certificate of the service is from your company, or when the service asks for a certificate of yours (mutual TLS).

**The same for all endpoints**, in `application.properties` with Camel Main:

```properties
# whom we trust
camel.ssl.enabled=true
camel.ssl.trust-store=truststore.p12
camel.ssl.trust-store-password=changeit
# our own certificate, only for mutual TLS
camel.ssl.key-store=keystore.p12
camel.ssl.keystore-password=changeit
camel.component.https.use-global-ssl-context-parameters=true
```

**For one endpoint**, define `SSLContextParameters`, and use them by name:

**Java**

```java
@BindToRegistry("mySSL")
public SSLContextParameters mySSL() {
    KeyStoreParameters store = new KeyStoreParameters();
    store.setResource("file:/etc/camel/truststore.p12");
    store.setPassword("changeit");

    TrustManagersParameters trust = new TrustManagersParameters();
    trust.setKeyStore(store);

    SSLContextParameters ssl = new SSLContextParameters();
    ssl.setTrustManagers(trust);
    return ssl;
}

@Override
public void configure() {
    from("direct:start")
        .to("https://localhost:8443/orders?httpMethod=GET&sslContextParameters=#mySSL");
}
```

**XML**

```xml
<camel>
  <sslContextParameters id="mySSL"
                        trustStore="file:/etc/camel/truststore.p12" trustStorePassword="changeit"/>

  <route>
    <from uri="direct:start"/>
    <to uri="https://localhost:8443/orders?httpMethod=GET&amp;sslContextParameters=#mySSL"/>
  </route>
</camel>
```

See [JSSE Utility](../../../manual/camel-configuration-utilities.md) for all settings, and for YAML.

-   The settings of an endpoint are used before the ones of the component, and these before the ones for all.
    
-   With your own `clientConnectionManager`, `sslContextParameters` is not used.
    
-   `http` and `https` are two components, and each has its settings. With Spring Boot, `camel.component.http` is for both of them.