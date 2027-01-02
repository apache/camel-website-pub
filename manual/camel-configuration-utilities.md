# TLS Options (JSSE Utility)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This page has all the TLS options of Camel. To serve HTTPS, to trust a private certificate authority or to use mutual TLS, start with the [TLS](tls.md) guide.

## Example

Your own certificate is in a _key store_. The certificates that you trust are in a _trust store_. An `SSLContextParameters` has both, and an endpoint uses it by its name:

**Java**

```java
KeyStoreParameters keyStore = new KeyStoreParameters();
keyStore.setResource("file:/etc/myapp/server.p12");
keyStore.setPassword("{{keystore.password}}");
KeyManagersParameters keyManagers = new KeyManagersParameters();
keyManagers.setKeyStore(keyStore);

KeyStoreParameters trustStore = new KeyStoreParameters();
trustStore.setResource("file:/etc/myapp/truststore.p12");
trustStore.setPassword("{{truststore.password}}");
TrustManagersParameters trustManagers = new TrustManagersParameters();
trustManagers.setKeyStore(trustStore);

SSLContextParameters ssl = new SSLContextParameters();
ssl.setKeyManagers(keyManagers);
ssl.setTrustManagers(trustManagers);
getContext().getRegistry().bind("myTls", ssl);

from("direct:orders")
    .to("https://partner.example.com/orders?sslContextParameters=#myTls");
```

**XML**

```xml
<camel>
    <sslContextParameters id="myTls"
                          keyStore="file:/etc/myapp/server.p12"
                          keystorePassword="{{keystore.password}}"
                          trustStore="file:/etc/myapp/truststore.p12"
                          trustStorePassword="{{truststore.password}}"/>
    <route>
        <from uri="direct:orders"/>
        <to uri="https://partner.example.com/orders?sslContextParameters=#myTls"/>
    </route>
</camel>
```

**YAML**

```yaml
- sslContextParameters:
    id: myTls
    keyStore: file:/etc/myapp/server.p12
    keystorePassword: "{{keystore.password}}"
    trustStore: file:/etc/myapp/truststore.p12
    trustStorePassword: "{{truststore.password}}"
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: https://partner.example.com/orders
            parameters:
              sslContextParameters: "#myTls"
```

A client that only has to trust a private certificate authority needs no key store. A server without mutual TLS needs no trust store.

## One Setting for All Endpoints

With Camel Main, the `camel.ssl` options make one TLS setting for the application. A component uses it when you turn on its option `useGlobalSslContextParameters`:

```properties
camel.ssl.enabled = true
camel.ssl.keyStore = file:/etc/myapp/server.p12
camel.ssl.keystorePassword = {{keystore.password}}
camel.ssl.trustStore = file:/etc/myapp/client-ca.p12
camel.ssl.trustStorePassword = {{truststore.password}}

# a server then only accepts clients with a certificate (mutual TLS)
camel.ssl.clientAuthentication = REQUIRE

# the HTTPS component uses these settings
camel.component.https.useGlobalSslContextParameters = true
```

All of them are in [the options of Camel Main](../components/4.22.x/others/main.md).

> **Warning**
> `camel.ssl.selfSigned = true` makes a certificate for you, and `camel.ssl.trustAllCertificates = true` trusts every server. Use them for development only.

### Spring Boot

Spring Boot has other names for these options, and two groups of them:

 
| Options | What they do |
| --- | --- |
| `camel.ssl.config.*` | One setting for all components with `useGlobalSslContextParameters`, such as `camel.ssl.config.trust-managers.key-store.resource` |
| `camel.ssl.*` | A bean with the name `sslContextParameters`, such as `camel.ssl.trust-managers.key-store.resource`. No component uses it by itself: write `sslContextParameters=#sslContextParameters` on the endpoint, or `camel.component.http.ssl-context-parameters=#sslContextParameters`. |

The starter of the HTTP component has the prefix `camel.component.http`, also for `https`.

## Where the Certificates Come From

The `resource` of a `KeyStoreParameters` says where the store is. In XML, YAML and properties, this is the value of `keyStore` and `trustStore`.

 
| Resource | What it is |
| --- | --- |
| `file:/etc/myapp/server.p12` | A file |
| `classpath:server.p12` | A file in the application. Without a prefix, Camel looks here first, and then for a file. |
| `https://...` | A URL |
| `ref:myKeyStore` | A `java.security.KeyStore` bean of the registry |
| `base64:...` | The bytes of a key store as Base64 text |
| `pem:...` | Certificates and a private key as PEM text |
| `pem-base64:...` | The same, as Base64 text |

The other options of a `KeyStoreParameters` are `password`, `type` (such as `PKCS12` or `JKS`, by default the one of the JVM) and `provider`.

### From a Vault

With `base64:` and `pem:`, the store can come from a [vault](vaults.md). Camel reads it in memory, and writes no file:

```java
KeyStoreParameters keyStore = new KeyStoreParameters();
keyStore.setType("PKCS12");
keyStore.setResource("pem:{{aws:tls-client#pem}}");
keyStore.setPassword("{{aws:tls-client#password}}");
```

For a key store, the PEM text has one private key and then its certificates, the one of the server or client first. For a trust store, it has one or more certificates and no key.

 
| PEM block of the private key | Works |
| --- | --- |
| `BEGIN PRIVATE KEY` (PKCS#8) | Yes |
| `BEGIN ENCRYPTED PRIVATE KEY` (PKCS#8) | Yes |
| `BEGIN RSA PRIVATE KEY` (PKCS#1) | Yes |
| `BEGIN EC PRIVATE KEY` (SEC1), with named curve parameters | Yes |
| A key with the line `Proc-Type: 4,ENCRYPTED` | No |

-   The password of an encrypted key is `keyPassword`, and when this is not set, the `password` of the store.
    
-   The key gets the alias `camel`.
    
-   Camel does not check whether a certificate has expired when it loads the store. The TLS connection fails later.
    

## SSLContextParameters

 
| Option | What it does |
| --- | --- |
| `keyManagers` | Your own certificate and private key, see [KeyManagersParameters](#_keymanagersparameters). A client needs it for mutual TLS only. |
| `trustManagers` | The certificates that you trust, see [TrustManagersParameters](#_trustmanagersparameters). Without it, the JVM decides, which trusts the public certificate authorities. |
| `certAlias` | Which certificate to use when the key store has more than one |
| `secureSocketProtocols` | The TLS versions, such as `TLSv1.3`. By default TLS 1.2 and newer. |
| `cipherSuites` | The cipher suites. By default those of the JVM, without the weak ones. |
| `namedGroups` | The algorithms for the key exchange, see [Post-Quantum TLS](tls-post-quantum.md) |
| `signatureSchemes` | The algorithms for signatures, such as `ML-DSA` |
| `clientParameters` | Other values for clients, see [SSLContextClientParameters](#_sslcontextclientparameters) |
| `serverParameters` | Other values for servers, see [SSLContextServerParameters](#_sslcontextserverparameters) |
| `secureSocketProtocol` | The protocol of the `SSLContext`, by default `TLSv1.3`. To choose the versions, use `secureSocketProtocols`. |
| `sessionTimeout` | How long a TLS session can be used again, in seconds |
| `secureRandom` | Another source of random numbers, see [SecureRandomParameters](#_securerandomparameters) |
| `provider` | Another JSSE provider than the one of the JVM |

### Choose Protocols and Cipher Suites

`secureSocketProtocols`, `cipherSuites`, `namedGroups` and `signatureSchemes` can each be set in two ways:

-   As a list of names. Camel turns on exactly these. It does not check whether the JVM has them.
    
-   As a filter, with `Filter` at the end of the name, such as `cipherSuitesFilter`. A filter has regular expressions to `include` and `exclude`, and chooses from what the JVM has. `exclude` wins. A filter with only `exclude` takes all the others.
    

When both are set, the list wins. When none is set, Camel uses these filters:

  
| For | Include | Exclude |
| --- | --- | --- |
| Protocols | `.*` | `SSL.*`, `TLSv1`, `TLSv1\.1` |
| Cipher suites | `.*` | `.*_NULL_.*`, `.*_anon_.*`, `.*_EXPORT_.*`, `.*_DES_.*`, `.*_3DES_.*`, `.*MD5`, `.*RC4.*` |
| Named groups, signature schemes |  | No filter |

This turns off one more cipher suite:

```java
FilterParameters filter = new FilterParameters();
filter.getExclude().add(".*_CBC_.*");

SSLContextParameters ssl = new SSLContextParameters();
ssl.setCipherSuitesFilter(filter);
```

> **Note**
> Your own filter replaces the default one. The weak cipher suites of the default filter are off in a current JVM, too.

Some JVMs, such as Java 25 and older, do not tell which signature schemes they have. A `signatureSchemesFilter` then does nothing, and Camel logs a WARN. Use the list `signatureSchemes` there.

## KeyManagersParameters

 
| Option | What it does |
| --- | --- |
| `keyStore` | The key store with your private key and certificate |
| `keyPassword` | The password of the private key. When it is not set, Camel uses the password of the key store. |
| `keyManager` | A `KeyManager` bean to use instead of a key store. Components that load the key store themselves, such as CoAP over DTLS, fail at the start with it. |
| `algorithm`, `provider` | Of the `KeyManagerFactory`. You rarely need them. |

## TrustManagersParameters

 
| Option | What it does |
| --- | --- |
| `keyStore` | The trust store with the certificates that you trust |
| `trustManager` | A `TrustManager` bean to use instead of a trust store |
| `algorithm`, `provider` | Of the `TrustManagerFactory`. You rarely need them. |

## SSLContextServerParameters

These are for servers only, such as Platform HTTP or Jetty:

 
| Option | What it does |
| --- | --- |
| `clientAuthentication` | `REQUIRE`: only accept clients with a certificate that you trust. `WANT`: ask for one, but also accept clients without. `NONE`: do not ask. |

```java
SSLContextServerParameters server = new SSLContextServerParameters();
server.setClientAuthentication("REQUIRE");

SSLContextParameters ssl = new SSLContextParameters();
ssl.setKeyManagers(keyManagers);
ssl.setTrustManagers(trustManagers);
ssl.setServerParameters(server);
```

It also has `sessionTimeout`, and the options for protocols, cipher suites and named groups. They replace the values of the `SSLContextParameters` for sockets, but not for a component that uses an `SSLEngine`.

## SSLContextClientParameters

These are for clients only:

 
| Option | What it does |
| --- | --- |
| `endpointIdentificationAlgorithm` | With `HTTPS`, the certificate must be for the host that the client connects to. By default, the JVM does not check this for a plain socket. When you connect to an IP address, the certificate must have this address. |
| `sniHostNames` | The host names that the client tells the server at the start of the connection (SNI), for a server with several certificates |

It also has the options for protocols, cipher suites, named groups and signature schemes, and `sessionTimeout`. With Camel Main, `camel.ssl.endpointIdentificationAlgorithm` sets the host name check for the global setting.

## SecureRandomParameters

It has the `algorithm` and the `provider` of the `SecureRandom`. See the [Java names](https://docs.oracle.com/en/java/javase/21/docs/specs/security/standard-names.html). You rarely need it.

## Which Components Use It

Every component with an option `sslContextParameters`, such as [HTTP](../components/4.22.x/http-component.md), [Kafka](../components/4.22.x/kafka-component.md), [Netty](../components/4.22.x/netty-component.md), [Jetty](../components/4.22.x/jetty-component.md), [Mail](../components/4.22.x/mail-component.md) and [FTPS](../components/4.22.x/ftps-component.md). A few use a TLS implementation of their own, and ignore some of the options, see [Components with their own TLS stack](tls-post-quantum.md#_components_with_their_own_tls_stack).

## Post-Quantum TLS

Camel uses a key exchange that is safe against quantum computers when the JVM has one. See [Post-Quantum TLS](tls-post-quantum.md).