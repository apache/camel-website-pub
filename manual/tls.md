# TLS

TLS has two kinds of files. A **key store** says who you are: your certificate and its private key. A **trust store** says whom you believe: the certificates of the authorities (CA) that sign the certificates of others.

![Who holds which store. The server has a key store with its certificate and private key, and the client has a trust store with the CA of the server. With mutual TLS, the client also has a key store, and the server a trust store with the CA of the clients.](_images/tls-stores.svg)

 
| You want to | You need |
| --- | --- |
| Call a server with a public certificate, such as most websites | Nothing. Java knows the public CAs. |
| [Call a server with a certificate of your company](#_trust_a_private_certificate_authority) | A trust store |
| [Serve HTTPS](#_serve_https) | A key store |
| [Let only known clients in](#_mutual_tls) | Both, on both sides |

The settings on this page are for Camel Main and the Camel CLI. On Spring Boot, the names are longer, such as `camel.ssl.key-managers.key-store.resource` and `camel.ssl.trust-managers.key-store.resource`. HTTPS for the web server itself belongs to Spring Boot and Quarkus there, with their own settings.

## Serve HTTPS

For the embedded HTTP server, which serves `platform-http` and the REST DSL:

```properties
camel.server.port = 8443
camel.server.useGlobalSslContextParameters = true

camel.ssl.enabled = true
camel.ssl.keyStore = file:/etc/tls/server.p12
camel.ssl.keystorePassword = {{env:KEYSTORE_PASSWORD}}
```

You often get a certificate as two text files, `server.crt` and `server.key`. Make a key store of them:

```bash
openssl pkcs12 -export -in server.crt -inkey server.key -out server.p12
```

On your own machine, you need no certificate. Camel makes one at each start, which no client trusts:

```properties
camel.ssl.selfSigned = true
```

```bash
curl --insecure https://localhost:8443/hello
```

## Trust a private certificate authority

Without this, a call to a server with a certificate of your company fails with `PKIX path building failed`. Put the certificate of the CA in a trust store:

```bash
keytool -importcert -alias company-ca -file ca.crt -keystore trust.p12
```

```properties
camel.ssl.enabled = true
camel.ssl.trustStore = file:/etc/tls/trust.p12
camel.ssl.trustStorePassword = {{env:TRUSTSTORE_PASSWORD}}

camel.component.https.useGlobalSslContextParameters = true
```

The last line is easy to forget. A component uses the `camel.ssl` settings only when you turn that on, for each component. More than 50 components have this option, such as `kafka`, `netty-http`, `mongodb`, `ftps`, `smtps` and `cxf`.

> **Warning**
> Your trust store _replaces_ the public CAs. An application that also calls public servers can no longer reach them with that component. Give only the private server its own settings, see [Different settings for one endpoint](#_different_settings_for_one_endpoint).

## Mutual TLS

The server asks each client for a certificate, and rejects a client that has none from a CA it trusts. On the server:

```properties
camel.server.port = 8443
camel.server.useGlobalSslContextParameters = true

camel.ssl.enabled = true
camel.ssl.keyStore = file:/etc/tls/server.p12
camel.ssl.keystorePassword = {{env:KEYSTORE_PASSWORD}}
camel.ssl.trustStore = file:/etc/tls/clients-ca.p12
camel.ssl.trustStorePassword = {{env:TRUSTSTORE_PASSWORD}}
camel.ssl.clientAuthentication = REQUIRE
```

On the client:

```properties
camel.ssl.enabled = true
camel.ssl.trustStore = file:/etc/tls/server-ca.p12
camel.ssl.trustStorePassword = {{env:TRUSTSTORE_PASSWORD}}
camel.ssl.keyStore = file:/etc/tls/client.p12
camel.ssl.keystorePassword = {{env:KEYSTORE_PASSWORD}}

camel.component.https.useGlobalSslContextParameters = true
```

## Certificates from Kubernetes

A TLS Secret in Kubernetes has the certificate and the key as text (PEM). Camel reads that directly, without a key store and a password. Give the text to the container:

```yaml
env:
  - name: TLS_CRT
    valueFrom:
      secretKeyRef:
        name: orders-tls
        key: tls.crt
  - name: TLS_KEY
    valueFrom:
      secretKeyRef:
        name: orders-tls
        key: tls.key
```

And use it, with `pem:` in front:

```properties
camel.ssl.keyStore = pem:{{env:TLS_CRT}}{{env:TLS_KEY}}
```

`camel.ssl.trustStore = pem:{{env:CA_CRT}}` works in the same way. The text can also come from a [vault](security.md#_configuration_security_using_vaults).

With the [production profile](security-policy.md), Camel takes a value that starts with `pem:` for a secret in plain text, also when the text comes from the environment, and does not start. Allow these properties by name:

```properties
camel.security.allowedProperties = camel.ssl.keyStore,camel.ssl.trustStore
```

> **Note**
> Camel reads the certificates at startup. After a renewal, restart the application, before the old certificate ends.

## Different settings for one endpoint

Make a bean with the settings, and name it on the endpoint. All other endpoints keep their settings, or the public CAs:

**Java DSL**

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.PropertyInject;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.support.jsse.KeyStoreParameters;
import org.apache.camel.support.jsse.SSLContextParameters;
import org.apache.camel.support.jsse.TrustManagersParameters;

public class Partner extends RouteBuilder {

    @BindToRegistry
    public SSLContextParameters partnerTls(
            @PropertyInject("trust.password") String password) {
        KeyStoreParameters trustStore = new KeyStoreParameters();
        trustStore.setResource("file:/etc/tls/partner-ca.p12");
        trustStore.setPassword(password);

        TrustManagersParameters trustManagers = new TrustManagersParameters();
        trustManagers.setKeyStore(trustStore);

        SSLContextParameters tls = new SSLContextParameters();
        tls.setTrustManagers(trustManagers);
        return tls;
    }

    @Override
    public void configure() {
        from("timer:orders?repeatCount=1")
            .to("https://partner.example.com/orders?sslContextParameters=#partnerTls")
            .log("${body}");
    }
}
```

**XML DSL**

```xml
<camel>
    <bean name="partnerTls" type="org.apache.camel.support.jsse.SSLContextParameters">
        <properties>
            <property key="trustManagers.keyStore.resource" value="file:/etc/tls/partner-ca.p12"/>
            <property key="trustManagers.keyStore.password" value="{{trust.password}}"/>
        </properties>
    </bean>
    <route>
        <from uri="timer:orders?repeatCount=1"/>
        <to uri="https://partner.example.com/orders?sslContextParameters=#partnerTls"/>
        <log message="${body}"/>
    </route>
</camel>
```

**YAML DSL**

```yaml
- beans:
    - name: partnerTls
      type: org.apache.camel.support.jsse.SSLContextParameters
      properties:
        trustManagers:
          keyStore:
            resource: file:/etc/tls/partner-ca.p12
            password: "{{trust.password}}"
- route:
    from:
      uri: timer:orders
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: https://partner.example.com/orders
            parameters:
              sslContextParameters: "#partnerTls"
        - log:
            message: "${body}"
```

For mutual TLS, add `keyManagers` in the same way.

## What the errors mean

  
| The text has | It means | What to do |
| --- | --- | --- |
| `PKIX path building failed`, `unable to find valid certification path` | The client does not know the CA of the server. | Set the trust store. If you did: is `useGlobalSslContextParameters` on for this component? |
| `certificate_required` | The server wants a certificate of the client. | Set the key store on the client. |
| `doesn’t match any of the subject alternative names` | The certificate is for another host name. | Call the server by a name in its certificate. Do not turn off the check. |
| `keystore password was incorrect` | The password, or the file, is the wrong one. | Try it: `keytool -list -keystore trust.p12` |
| `toDerInputStream rejects tag type` | The file is not a key store. Often it is a text file (PEM). | Make a key store of it, or give its text with `pem:`. |
| `Could not open file:` | The path is wrong, or the file is not in the container. | Without `file:`, Camel looks in the classpath first. |
| `failed to respond` | The URL says `http`, and the server speaks HTTPS. | Use `https`. |

To see the certificate that a server sends, and who signed it:

```bash
openssl s_client -connect partner.example.com:443 -showcerts
```

> **Caution**
> `trustAllCertificates=true` makes every error go away, and also the protection: anyone in between can read and change the messages. With the [production profile](security-policy.md), Camel does not start with it.

## More

-   The [JSSE Utility](camel-configuration-utilities.md) has all options, such as protocols and cipher suites. The defaults are safe: TLS 1.2 and 1.3, without weak cipher suites.
    
-   [Post-quantum key exchange](camel-configuration-utilities.md#_post_quantum_cryptography_pqc_tls_configuration)
    
-   All `camel.ssl` options are listed in [Camel Main](../components/4.22.x/others/main.md).