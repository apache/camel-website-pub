# Security

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel offers security at several levels: on the route, on the payload, on the endpoints and on the configuration. You can use each of them alone or combine them.

> **Note**
> This page describes the security **features** that Camel offers to route authors and operators.
>
> -   For the project’s **security model** (who is trusted, where the trust boundaries are, what counts as a framework vulnerability and what is operator responsibility), see [Security Model](security-model.md).
>     
> -   Camel also checks the configuration at startup for insecure settings, such as plain-text secrets, disabled certificate validation, unsafe deserialization and development features in production. See [Security Policy Enforcement](security-policy.md).

![The four layers of Camel security around a route: route security with a policy around a segment of the route, payload security with a data format that decrypts and verifies the body, endpoint security with TLS on the consumer and the producer, and configuration security with a secret that a placeholder reads from a vault at startup](_images/security-layers.svg)

  
| Category | What it protects | Where to start |
| --- | --- | --- |
| [Route Security](#_route_security) | Who may run a route, or a segment of a route: authentication and authorization. | `AuthorizationPolicy` implementations, such as OPA, Keycloak or Shiro |
| [Payload Security](#_payload_security) | The message itself: encryption and signatures at the payload level. | Data formats such as Crypto, PGP, PQC and XML Security |
| [Endpoint Security](#_endpoint_security) | The connection: TLS for consumers and producers, and the security features of each component. | The [JSSE Utility](camel-configuration-utilities.md) (`SSLContextParameters`) |
| [Configuration Security](#_configuration_security) | Secrets in the configuration: passwords, tokens and keys. | Vaults, Jasypt and masking of sensitive values |

## Route Security

Camel secures routes with [policies](route-policy.md). A policy wraps a route, or a segment of it, and runs before the processors inside it. This is how cross-cutting concerns, such as security and transactions, are applied to a route.

The components below offer an `org.apache.camel.spi.AuthorizationPolicy` that you use with the `policy` EIP. Bind the policy as a bean and refer to it by its name:

**Java**

```java
from("platform-http:/orders")
    .policy("opaPolicy")
        .to("direct:handleOrder")
    .end();
```

**XML**

```xml
<route>
    <from uri="platform-http:/orders"/>
    <policy ref="opaPolicy">
        <to uri="direct:handleOrder"/>
    </policy>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      steps:
        - policy:
            ref: opaPolicy
            steps:
              - to:
                  uri: direct:handleOrder
```

When a policy denies the exchange, it fails with a `CamelAuthorizationException`, so the processors inside the policy do not run. Handle the exception with `onException` like any other error.

  
| Policy | Component | What it checks |
| --- | --- | --- |
| `ShiroSecurityPolicy` | [Shiro](../components/4.22.x/others/shiro.md) | Authenticates the subject with Apache Shiro, and checks its roles and permissions. |
| `SpringSecurityAuthorizationPolicy` | [Spring Security](../components/4.22.x/others/spring-security.md) | Checks the Spring Security `Authentication` of the exchange with an `AuthorizationManager`. |
| `KeycloakSecurityPolicy` | [Keycloak](../components/4.22.x/others/keycloak-security.md) | Validates the caller’s Keycloak access token, and checks its roles and permissions. |
| `OpaSecurityPolicy` | [OPA](../components/next/opa-component.md) | Asks Open Policy Agent (a server or an embedded WebAssembly policy) whether the exchange may proceed. |
| `OpenFgaSecurityPolicy` | [OpenFGA](../components/next/openfga-component.md) | Asks OpenFGA whether a subject has a relation to an object (relationship-based access control). |
| `CedarSecurityPolicy` | [Cedar](../components/next/cedar-component.md) | Evaluates embedded Cedar policies for the principal, action and resource of the exchange. An evaluation error also denies. |
| `SpiffeSecurityPolicy` | [SPIFFE](../components/next/spiffe-component.md) | Authorizes the peer SPIFFE ID, taken from the client certificate verified by mutual TLS. |
| `SpiffeJwtSecurityPolicy` | [SPIFFE](../components/next/spiffe-component.md) | Validates an incoming JWT-SVID for the configured audiences, and authorizes its SPIFFE identity. |
> **Tip**
> The policies compose. For example, `SpiffeSecurityPolicy` answers "is the peer who they claim to be", and an OPA or OpenFGA policy inside it answers "may they do this". OPA, OpenFGA and SPIFFE also report each decision as an event, see [Authorization observations](authorization-observability.md).

### Restricting dynamic endpoints

`toD` computes its endpoint URI at runtime. A route that puts message content in that URI, such as `toD("${header.target}")`, can end up calling any component on the classpath. The `allowedSchemes` option takes a comma-separated allow-list of component schemes, and rejects any other:

```java
from("direct:start")
    .toD().allowedSchemes("http,https").uri("${header.target}");
```

The other EIPs with a dynamic endpoint (`enrich`, `pollEnrich`, `wireTap`, `recipientList`, `routingSlip` and `dynamicRouter`) have the same option. See [Restricting the allowed component schemes](../components/4.22.x/eips/toD-eip.md#_restricting_the_allowed_component_schemes).

> **Warning**
> Do not build an endpoint URI from untrusted message content without such an allow-list. Also remove the `Camel*` headers of messages from untrusted senders with `removeHeaders("Camel*")`, see [Deployment hardening](security-model.md#_deployment_hardening).

### Verified TLS client certificates

With mutual TLS, an HTTP consumer can tell a route which client certificate the TLS handshake verified. The consumers of `netty-http`, `jetty`, `servlet`, `undertow` and `platform-http` (with the Vert.x engine) put an `org.apache.camel.spi.TlsPeerCertificateProvider` in the `CamelTlsPeerCertificates` exchange property (`TlsPeerCertificateProvider.EXCHANGE_PROPERTY`):

```java
TlsPeerCertificateProvider peer = exchange.getProperty(
        TlsPeerCertificateProvider.EXCHANGE_PROPERTY, TlsPeerCertificateProvider.class);
if (peer != null) {
    // the chain verified by the TLS handshake, leaf first
    X509Certificate client = peer.getPeerCertificates()[0];
}
```

The property is set only on an exchange that arrived over TLS. `getPeerCertificates()` throws an `SSLPeerUnverifiedException` when the client presented no certificate. On a plain connection the property is absent.

> **Note**
> The chain always comes from the TLS session of the server, never from a request header. Behind a reverse proxy that terminates TLS there is no verified client certificate: the connection then comes from the proxy, not from the client. A custom consumer that publishes this property must follow the same rule. The [SPIFFE](../components/next/spiffe-component.md) security policy uses this property to authorize the peer.

### OAuth bearer tokens

The [OAuth](../components/4.22.x/others/oauth.md) component configures identity providers as named profiles, with the `camel.oauth.<profile>.*` properties. Components refer to a profile with their `oauthProfile` option:

-   On an HTTP consumer, such as `platform-http`, `netty-http`, `servlet`, `jetty` or `undertow`, the profile validates the `Authorization: Bearer` token of each request before the route runs. A request without a valid token gets an HTTP 401 response. See [Incoming Bearer Token Validation](../components/4.22.x/others/oauth.md#_incoming_bearer_token_validation).
    
-   On a producer, such as `http`, `openai` or `docling`, the profile obtains a token from the identity provider and sends it with the request. See [Named Profiles](../components/4.22.x/others/oauth.md#_named_profiles_multiple_identity_providers).
    

## Payload Security

Camel can encrypt, decrypt and sign a whole payload, or only parts of it. The following data formats do so with [marshal](../components/4.22.x/eips/marshal-eip.md) and [unmarshal](../components/4.22.x/eips/unmarshal-eip.md):

-   [Crypto](../components/4.22.x/dataformats/crypto-dataformat.md)
    
-   [PGP](../components/4.22.x/dataformats/pgp-dataformat.md)
    
-   [Post Quantum Cryptography](../components/4.22.x/dataformats/pqc-dataformat.md)
    
-   [XML Security](../components/4.22.x/dataformats/xmlSecurity-dataformat.md)
    

## Endpoint Security

Many components secure their endpoints themselves: with TLS on the connection, and with the authentication and authorization features of the protocol. See [TLS](tls.md) for how to serve HTTPS, trust a private certificate authority and use mutual TLS. The [JSSE Utility](camel-configuration-utilities.md) configures TLS for most of them in the same way, with `SSLContextParameters`. With Camel Main, the `camel.ssl.*` options configure one global `SSLContextParameters`, which a component uses when its `useGlobalSslContextParameters` option is enabled.

### Post-Quantum Cryptography

Camel provides Post-Quantum Cryptography (PQC) protection at two layers that complement each other:

-   **Transport layer (TLS).** On a JDK that offers a hybrid post-quantum key exchange group such as `X25519MLKEM768`, the `SSLContext` that Camel creates from `SSLContextParameters` prefers it. This protects connections against harvest-now-decrypt-later attacks. It applies to the components that use that `SSLContext`; a few components hand the key and trust material to a TLS stack of their own, which applies only part of the settings. See [PQC TLS Configuration](tls-post-quantum.md) for the full configuration guide, and [Components with their own TLS stack](tls-post-quantum.md#_components_with_their_own_tls_stack) for what each of those components honors.
    
-   **Message layer.** The [PQC component](../components/4.22.x/pqc-component.md) and the [PQC data format](../components/4.22.x/dataformats/pqc-dataformat.md) encrypt and sign message payloads with post-quantum algorithms (ML-KEM, ML-DSA, SLH-DSA, and more). This protects the data independently of the transport.
    

## Configuration Security

The [Properties](../components/4.22.x/properties-component.md) component externalizes configuration values to property files. Those values often contain sensitive information, such as user names and passwords. Camel offers three ways to keep them safe:

-   Encrypt the values in the property files with [Jasypt](../components/next/others/jasypt.md). Camel decrypts each `ENC(...)` value when it reads it. With Camel Main and the Camel CLI, configure it with the `camel.security.jasypt.*` options.
    
-   Keep the secrets out of the files, and read them from a vault. See [Configuration Security using Vaults](#_configuration_security_using_vaults).
    
-   Read them from environment variables, with the `{{env:NAME}}` placeholder.
    

### Masking sensitive values

Camel masks the values of sensitive options, such as `password`, `secretKey` or `accessToken`, in logs, in the startup summary of the configuration and in the developer consoles. It recognizes them by a built-in list of keywords. When your configuration has other sensitive names, add them with `camel.main.additionalSensitiveKeywords`, separated by comma:

```properties
camel.main.additionalSensitiveKeywords = pin,licenseCode
```

> **Tip**
> The security policy uses the same keywords to find plain-text secrets, so an additional keyword is also checked by the `secret` category of [Security Policy Enforcement](security-policy.md).

### Configuration Security using Vaults

A vault keeps the secrets outside the application. Camel reads a secret when a property placeholder refers to it, such as `{{hashicorp:secret:orders#password}}`. See [Secrets and Vaults](vaults.md) for the vaults that Camel supports, how to log in to each, and what happens when a secret changes.