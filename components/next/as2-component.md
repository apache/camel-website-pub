# AS2

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The AS2 component provides transport of EDI messages using the HTTP transfer protocol as specified in [RFC4130](https://tools.ietf.org/html/rfc4130).

-   **Category**: File
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.22
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/as2.md), [Quarkus](../../camel-quarkus/next/reference/extensions/as2.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`keyPassword`](#_endpoint_query_option_keyPassword), [`mdnAccessToken`](#_endpoint_query_option_mdnAccessToken), [`mdnPassword`](#_endpoint_query_option_mdnPassword) and [7 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-as2</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-as2-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-as2</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-as2` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
as2://apiName/methodName
```

Jump to: [Endpoint Options](#_generated_endpoint) (72) | [Component Options](#_generated_component) (6) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

apiName can be one of:

-   client: `client/send` sends an EDI message to a trading partner
    
-   server: `server/listen` receives EDI messages
    
-   receipt: `receipt/receive` receives the asynchronous MDNs (receipts) that a `client/send` asked for with `receiptDeliveryOption`
    

> **Note**
> This is an API-based component, so per-call parameters can be supplied through `Camel`\-prefixed exchange headers in addition to the endpoint options. If the route consumes messages from untrusted producers, strip these internal headers at the trust boundary — for example with `removeHeaders("Camel*")` — before the message reaches this component, so that a sender cannot override the API call. See [the Camel security model](../../manual/security-model.md) for details.

## Usage

An `as2://server/listen` consumer receives AS2 messages on `serverPortNumber`, for the request URIs that match `requestUriPattern`. When its route fails, the partner gets an HTTP 500 that only says the message could not be processed; set `muteException=false` to send the message of the exception too. An `as2://client/send` producer sends the message body (`inBody: ediMessage`) to `targetHostname` and `targetPortNumber`. The following routes send a plain EDIFACT message from one to the other:

```yaml
- route:
    from:
      uri: as2://server/listen
      parameters:
        serverPortNumber: 8888
        requestUriPattern: /receiver
      steps:
        - log:
            message: "Received EDI message: ${body}"
- route:
    from:
      uri: timer:send
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: "UNB+UNOA:1+SENDER+RECEIVER+260101:1200+1'UNZ+1+1'"
        - to:
            uri: as2://client/send
            parameters:
              inBody: ediMessage
              targetHostname: localhost
              targetPortNumber: 8888
              requestUri: /receiver
              as2From: sender
              as2To: receiver
              from: sender@example.com
              subject: Order
              as2MessageStructure: PLAIN
              ediMessageContentType: application/edifact
```

A `SIGNED`, `ENCRYPTED` or `SIGNED_ENCRYPTED` message structure also needs keys and certificates, see the next section.

### Keys and certificates

An AS2 party signs with its own private key, and the partner decrypts with its own private key. Each party also needs the certificates of the partner: to encrypt to it, and to validate its signatures. These can be configured with text options, so that they work in YAML, XML and properties, and in tooling:

 
| Option | Sets |
| --- | --- |
| `keyStore`, `keyStoreType` (`PKCS12` by default), `keyStorePassword` and `keyPassword` | The keystore with the own keys. `keyPassword` is the password of the key entries; when it is not set, `keyStorePassword` is used. |
| `signingKeyAlias` | `signingPrivateKey` and `signingCertificateChain` from the key entry with this alias in the `keyStore`. |
| `decryptingKeyAlias` | `decryptingPrivateKey` from the key entry with this alias in the `keyStore`. When it is not set, the entry of `signingKeyAlias` is used, as the same key usually signs and decrypts. |
| `trustStore`, `trustStoreType` (`PKCS12` by default) and `trustStorePassword` | The keystore with the certificates of the partner. |
| `encryptingCertificateAlias` or `encryptingCertificateResource` | `encryptingCertificateChain`: the certificate with this alias in the `trustStore`, or the certificates of a PEM or DER file, the partner’s certificate first. |
| `validateSigningCertificateAlias` or `validateSigningCertificateResource` | `validateSigningCertificateChain`: the certificate with this alias in the `trustStore`, or the certificates of a PEM or DER file. |

The keystores and certificate files are resources, loaded from the classpath by default; use the `file:` prefix for a file. They are read once, when the endpoint is created: a wrong password, a missing alias or file fails the endpoint with a message that names the option, and lists the entries of the keystore for a missing alias. A message header cannot change them. The Java options (`signingPrivateKey`, `signingCertificateChain`, `decryptingPrivateKey`, `encryptingCertificateChain` and `validateSigningCertificateChain`) can still be set with a bean reference, and they take precedence.

The following routes exchange a signed and encrypted message, and the server returns a signed receipt (MDN). The client has its key in `client.p12` and the certificate of the server in `server.pem`; the server has its key in `server.p12` and the certificate of the client in `client.pem`:

```yaml
- route:
    from:
      uri: as2://server/listen
      parameters:
        serverPortNumber: 8888
        requestUriPattern: /receiver
        keyStore: file:server.p12
        keyStorePassword: "{{server.keystore.password}}"
        signingKeyAlias: server
        signingAlgorithm: SHA256WITHRSA
        validateSigningCertificateResource: file:client.pem
        signatureVerificationRequired: true
      steps:
        - log:
            message: "Received EDI message: ${body}"
- route:
    from:
      uri: direct:sendToPartner
      steps:
        - to:
            uri: as2://client/send
            parameters:
              inBody: ediMessage
              targetHostname: localhost
              targetPortNumber: 8888
              requestUri: /receiver
              as2From: sender
              as2To: receiver
              from: sender@example.com
              subject: Order
              ediMessageContentType: application/edifact
              as2MessageStructure: SIGNED_ENCRYPTED
              signingAlgorithm: SHA256WITHRSA
              encryptingAlgorithm: AES128_CBC
              keyStore: file:client.p12
              keyStorePassword: "{{client.keystore.password}}"
              signingKeyAlias: client
              encryptingCertificateResource: file:server.pem
              dispositionNotificationTo: sender@example.com
              signedReceiptMicAlgorithms: sha-256
```

For TLS, set `sslContextParameters` on the endpoint, or on the component (`camel.component.as2.ssl-context-parameters`), or use the global SSL configuration with `useGlobalSslContextParameters`. The `sslContextParameters` of the endpoint take precedence over those of the component, and an `sslContext` set on the endpoint takes precedence over both.

### Sending with client/send

The EDI message (`inBody: ediMessage`) can be text, a stream, a `byte[]` or a file, such as the `java.io.File` or the file of a `file` consumer, so a route can send the files of a folder without converting them first. Text is encoded with `ediMessageCharset` (US-ASCII when it is not set); the other types are sent as their bytes. Any other body that the type converters can turn into bytes is sent as those bytes, and a body that cannot be converted fails the exchange with a message that names its type.

`requestUri` defaults to `/`. The content type of the message is set with `ediMessageContentType`; the older `ediMessageType` option is deprecated, and it is used only when `ediMessageContentType` is not set.

`ediMessageTransferEncoding` can be `7bit`, `8bit`, `binary`, `base64` or `quoted-printable`.

When the trading partner answers with an HTTP status outside 2xx, such as a 500 when the route of an AS2 server fails, the exchange fails with an exception that names the status code and reason. The exchange property `CamelAs2.interchange` still holds the `HttpCoreContext` with the request and the response. A 2xx answer sets the body to the receipt (MDN) when the partner returned one, and to `null` when there is none, such as a send without `dispositionNotificationTo` or with an asynchronous receipt.

Several `as2://server/listen` consumers can share a `serverPortNumber`, each with its own `requestUriPattern`. Each consumer applies its own keys and certificates and its own asynchronous MDN settings (`mdnUserName`, `mdnPassword`, `mdnAccessToken` and `asyncMdnAllowedHosts`) to the messages received on its own pattern.

The settings of the shared server connection still come from the first endpoint created on the port: `sslContextParameters` and `sslContext` (used for the TLS listener and for the https delivery of asynchronous MDNs), `mdnMessageTemplate`, `server`, `serverFqdn` and `as2Version`. They are per port, not per consumer.

### Sending through an HTTP proxy

When outbound traffic must go through an HTTP forward proxy, set `proxyHost` and `proxyPort` on the `as2://client/send` endpoint. The client connects to the proxy over plain http:

-   without an `sslContext`, the AS2 message is sent to the proxy with an absolute request URI;
    
-   with an `sslContext`, the client asks the proxy to open a `CONNECT` tunnel to `targetHostname` and `targetPortNumber`, and the TLS handshake and hostname verification are made with the target through the tunnel.
    

If the proxy requires authentication, set `proxyAuthUsername` and `proxyAuthPassword`. They are sent to the proxy as a preemptive Basic `Proxy-Authorization` header, on the `CONNECT` request when tunnelling, and are not sent to the AS2 partner. Setting only one of them is a configuration error: the endpoint fails to start. If the proxy refuses the request, for example with `407 Proxy Authentication Required`, the send fails with an exception, as the message has not reached the partner. The proxy options apply to the AS2 client only: asynchronous MDNs are delivered directly.

```yaml
- route:
    from:
      uri: direct:sendToPartner
      steps:
        - to:
            uri: as2://client/send
            parameters:
              inBody: ediMessage
              targetHostname: partner.example.com
              targetPortNumber: 443
              sslContext: "#partnerSslContext"
              proxyHost: proxy.internal
              proxyPort: 3128
              proxyAuthUsername: "{{proxy.user}}"
              proxyAuthPassword: "{{proxy.password}}"
              # ... the AS2 message options
```

### Delivering asynchronous MDNs

When a received message asks for an asynchronous MDN, the `as2://server/listen` consumer delivers the MDN to the address that the sender gave in the `Receipt-Delivery-Option` header. When `asyncMdnAllowedHosts` is set, the MDN is delivered only to an address on the list, and the `mdnUserName`, `mdnPassword` and `mdnAccessToken` credentials are attached only for such an address. Each entry of the list is a host with an optional port:

-   a bare host, such as `partner.example`, matches only the default port for the scheme (80 for `http`, 443 for `https`);
    
-   a host and a port, such as `partner.example:8443`, match that port only;
    
-   an IPv6 literal is written in square brackets, as in a URL: `[::1]` matches the default port, and `[::1]:8443` matches port 8443. Without the brackets, `::1:8443` is read as another IPv6 address, not as `::1` with a port.
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AS2 endpoint is configured using URI syntax:

```
as2:apiName/methodName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiName** (common) | 
**Required** The API to use: client sends EDI messages, server receives them, and receipt receives the asynchronous receipts (MDNs) that a client asked for.

Enum values:

-   CLIENT
    
-   SERVER
    
-   RECEIPT
    





 |  | AS2ApiName |
| **methodName** (common) | **Required** The method of the API: send for client, listen for server and receive for receipt. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **as2From** (common) | The value of the AS2-From header of the message that client/send sends: the AS2 name of the sender. |  | String |
| **as2MessageStructure** (common) | 
The structure of the AS2 message that client/send sends: whether, and in which order, the EDI message is signed, compressed and encrypted. One of PLAIN, SIGNED, ENCRYPTED, SIGNED\_ENCRYPTED (signed, then encrypted), PLAIN\_COMPRESSED, COMPRESSED\_SIGNED (compressed, then signed), SIGNED\_COMPRESSED (signed, then compressed), ENCRYPTED\_COMPRESSED (compressed, then encrypted), ENCRYPTED\_COMPRESSED\_SIGNED (compressed, signed, then encrypted) or ENCRYPTED\_SIGNED\_COMPRESSED (signed, compressed, then encrypted).

Enum values:

-   PLAIN
    
-   SIGNED
    
-   ENCRYPTED
    
-   SIGNED\_ENCRYPTED
    
-   PLAIN\_COMPRESSED
    
-   COMPRESSED\_SIGNED
    
-   SIGNED\_COMPRESSED
    
-   ENCRYPTED\_COMPRESSED
    
-   ENCRYPTED\_COMPRESSED\_SIGNED
    
-   ENCRYPTED\_SIGNED\_COMPRESSED
    





 |  | AS2MessageStructure |
| **as2To** (common) | The value of the AS2-To header of the message that client/send sends: the AS2 name of the recipient. |  | String |
| **as2Version** (common) | 

The AS2 version that the endpoint sends in the AS2-Version header of its messages and receipts (MDNs).

Enum values:

-   1.0
    
-   1.1
    





 | 1.1 | String |
| **asyncMdnPortNumber** (common) | The port that the receipt/receive consumer listens on for asynchronous receipts (MDNs). |  | Integer |
| **attachedFileName** (common) | The file name that client/send puts in the Content-Disposition header (attachment; filename=…​) of the EDI message. When not set, no Content-Disposition header is sent. |  | String |
| **clientFqdn** (common) | The fully qualified domain name (FQDN) of the client, used as the domain part of the Message-ID of the messages that the client sends. | camel.apache.org | String |
| **compressionAlgorithm** (common) | 

The algorithm that client/send uses to compress the EDI message in a compressed as2MessageStructure.

Enum values:

-   ZLIB
    





 |  | AS2CompressionAlgorithm |
| **dispositionNotificationTo** (common) | The value of the Disposition-Notification-To header. Assigning a value to this parameter requests a message disposition notification (MDN) for the AS2 message. |  | String |
| **ediMessageCharset** (common) | The charset of the EDI message, added as the charset parameter of its content type and used to encode a text body. When not set, text is encoded as US-ASCII and the content type has no charset parameter. | us-ascii | String |
| **ediMessageTransferEncoding** (common) | The Content-Transfer-Encoding of the EDI message: 7bit, 8bit, binary, base64 or quoted-printable. When not set, the EDI message is not encoded. |  | String |
| **ediMessageType** (common) | 

**Deprecated** The content type of EDI message. One of application/edifact, application/edi-x12, application/edi-consent, application/xml. client/send uses this value only when ediMessageContentType is not set. Deprecation note: Use ediMessageContentType instead.

Enum values:

-   application/edifact
    
-   application/edi-x12
    
-   application/edi-consent
    
-   application/xml
    





 |  | String |
| **from** (common) | For client/send, the value of the From header of the message: the RFC 2822 address of the sender. For server/listen, the value of the From header of the receipt (MDN) returned in the response; when not set, the value of the server option is used. |  | String |
| **httpConnectionPoolSize** (common) | The maximum number of connections in the connection pool of the client. | 5 | Integer |
| **httpConnectionPoolTtl** (common) | How long the client keeps an idle connection in its pool for reuse. A Keep-Alive header with a timeout in the response of the partner takes precedence. | 15m | Duration |
| **httpConnectionTimeout** (common) | How long the client waits to open a connection to the partner, or to the HTTP proxy when one is set. | 5s | Duration |
| **httpSocketTimeout** (common) | The socket timeout (SO\_TIMEOUT) of the client connections: how long the client waits for data from the partner, such as the response. | 5s | Duration |
| **inBody** (common) | Sets the name of a parameter to be passed in the exchange In Body. |  | String |
| **mdnMessageTemplate** (common) | The Velocity template of the human-readable text of the receipts (MDNs) that server/listen sends. The template can use $requestHeaders and $responseHeaders (maps of the headers), $dispositionType and $dispositionModifier. When not set, a default template is used that lists the Message-ID, Subject, Date, AS2-From and AS2-To of the received message and the disposition. |  | String |
| **receiptDeliveryOption** (common) | The URL that client/send asks the partner to send the receipt (MDN) to asynchronously, sent in the Receipt-Delivery-Option header; a receipt/receive consumer can receive it there. When not set, the receipt comes back in the response. A receipt is requested only with dispositionNotificationTo. |  | String |
| **requestUri** (common) | The request URI (path) on the AS2 partner that the client posts the message to. | / | String |
| **server** (common) | The value of the Server header of the responses of the server/listen consumer. It is also the From header of the receipts (MDNs) returned in the response when from is not set. | Camel AS2 Server Endpoint | String |
| **serverFqdn** (common) | The fully qualified domain name (FQDN) of the server, used as the domain part of the Message-ID of the receipts (MDNs) that the server/listen consumer sends. | camel.apache.org | String |
| **serverPortNumber** (common) | The port that the server/listen consumer listens on. The consumers with the same port share one listener. |  | Integer |
| **subject** (common) | For client/send, the value of the Subject header of the message. For server/listen, a prefix put before the subject of the received message in the Subject header of the receipt (MDN) returned in the response, in place of the default prefix MDN Response To:. |  | String |
| **targetHostname** (common) | The host name or IP address of the AS2 partner that the client sends to. |  | String |
| **targetPortNumber** (common) | The port of the AS2 partner that the client sends to. The default 80 also applies when an sslContext makes the connection https. Set -1 to use the default port of the scheme: 80 for http, 443 for https. | 80 | Integer |
| **userAgent** (common) | The value of the User-Agent header of the messages that the client sends. | Camel AS2 Client Endpoint | String |
| **muteException** (consumer) | If enabled and an Exchange failed processing on the consumer side (server listen or receipt receive), the HTTP response only says that the message or the receipt could not be processed, and not the message of the exception. | true | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **expectContinue** (producer) | Whether the client sends the Expect: 100-continue header, so that it sends the headers first and waits for a 100 Continue response from the partner before it sends the body. A partner that does not answer with 100 Continue delays each message by up to 3 seconds. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **proxyAuthPassword** (proxy) | The password for basic authentication with the HTTP proxy. |  | String |
| **proxyAuthUsername** (proxy) | The user name for basic authentication with the HTTP proxy. The credentials are sent to the proxy only. |  | String |
| **proxyHost** (proxy) | The host name of an HTTP proxy the client sends its AS2 messages through. The connection to the proxy is plain http; when an SSL context is configured, the AS2 message goes through a CONNECT tunnel to the target. |  | String |
| **proxyPort** (proxy) | The port number of the HTTP proxy. |  | Integer |
| **accessToken** (security) | The access token for bearer authentication of the client. Used only when userName and password are not both set. |  | String |
| **asyncMdnAllowedHosts** (security) | Comma separated list of hosts an asynchronous MDN may be delivered to. The delivery address is chosen by the sender of the AS2 message, so this is the list of destinations the operator vouches for. Each entry is a host with an optional port in host:port form; an IPv6 literal is written in square brackets, as in a URL, optionally followed by :port. A bare-host entry (for example partner.example) matches only the default port for the scheme (80 or 443), so a non-default port is listed explicitly (for example partner.example:8443). When set, an asynchronous MDN whose delivery address is not on the list is refused, and the configured mdnUserName/mdnPassword/mdnAccessToken are attached only to an address on the list. When not set, the MDN is still delivered to the sender-supplied address but no credentials are attached. The option applies to the consumer endpoint it is set on: consumers sharing a serverPortNumber each apply their own list. |  | String |
| **asyncMdnRequireHttps** (security) | Whether an asynchronous MDN may only be delivered over https. The delivery address, including its scheme, is chosen by the sender of the AS2 message; by default both http and https are accepted. When set to true, an asynchronous MDN whose delivery address does not use https is refused, before the connection is opened and before the configured mdnUserName/mdnPassword/mdnAccessToken are attached, so the credentials are never sent in cleartext to a sender-chosen address. The option applies to the consumer endpoint it is set on: consumers sharing a serverPortNumber each apply their own value. | false | boolean |
| **decryptingKeyAlias** (security) | The alias of the private key entry in the keyStore that server/listen decrypts the received messages with: it sets decryptingPrivateKey. When not set, the entry of signingKeyAlias is used. |  | String |
| **decryptingPrivateKey** (security) | The private key that server/listen uses to decrypt the encrypted messages it receives. |  | PrivateKey |
| **encryptingAlgorithm** (security) | 

The algorithm that client/send uses to encrypt the EDI message in an encrypted as2MessageStructure.

Enum values:

-   AES128\_CBC
    
-   AES192\_CBC
    
-   AES256\_CBC
    
-   AES128\_CCM
    
-   AES192\_CCM
    
-   AES256\_CCM
    
-   AES128\_GCM
    
-   AES192\_GCM
    
-   AES256\_GCM
    
-   CAMELLIA128\_CBC
    
-   CAMELLIA192\_CBC
    
-   CAMELLIA256\_CBC
    
-   CAST5\_CBC
    
-   DES\_CBC
    
-   DES\_EDE3\_CBC
    
-   GOST28147\_GCFB
    
-   IDEA\_CBC
    
-   RC2\_CBC
    
-   RC4
    
-   SEED\_CBC
    





 |  | AS2EncryptionAlgorithm |
| **encryptingCertificateAlias** (security) | The alias of the certificate of the partner in the trustStore that client/send encrypts the EDI message with: it sets encryptingCertificateChain. |  | String |
| **encryptingCertificateChain** (security) | The certificate chain of the recipient, whose first certificate client/send uses to encrypt the EDI message in an encrypted as2MessageStructure. |  | Certificate\[\] |
| **encryptingCertificateResource** (security) | The certificate of the partner that client/send encrypts the EDI message with: a resource with one or more X.509 certificates in PEM or DER format, the partner’s certificate first. It sets encryptingCertificateChain. Loaded from the classpath by default; use the file: prefix for a file. |  | String |
| **hostnameVerifier** (security) | The hostname verifier that the client uses for the TLS connection to the partner, in place of the default hostname verification. Used only with sslContext. |  | HostnameVerifier |
| **keyPassword** (security) | The password of the private key entries in the keyStore. When not set, keyStorePassword is used. |  | String |
| **keyStore** (security) | The keystore with the own keys of the endpoint, from which signingKeyAlias and decryptingKeyAlias take the entries that sign and decrypt. A resource loaded from the classpath by default; use the file: prefix for a file. signingPrivateKey, signingCertificateChain and decryptingPrivateKey take precedence when they are set. |  | String |
| **keyStorePassword** (security) | The password of the keyStore. |  | String |
| **keyStoreType** (security) | The type of the keyStore, such as PKCS12 or JKS. | PKCS12 | String |
| **mdnAccessToken** (security) | The access token that is used by the server when it sends an async MDN. The option applies to the consumer endpoint it is set on, like mdnUserName. |  | String |
| **mdnPassword** (security) | The password that is used by the server for basic authentication when it sends an async MDN. The option applies to the consumer endpoint it is set on, like mdnUserName. |  | String |
| **mdnUserName** (security) | The user name that is used by the server for basic authentication when it sends an async MDN. If options for basic authentication and bearer authentication are both set then basic authentication takes precedence. The option applies to the consumer endpoint it is set on: consumers sharing a serverPortNumber each send their async MDNs with their own values. |  | String |
| **password** (security) | The password for basic authentication of the client. |  | String |
| **signatureVerificationRequired** (security) | Whether to reject an inbound signed AS2 message that cannot be verified because no validateSigningCertificateChain is configured (server only). When false (default), such a message is delivered after logging a warning. When true, the message is rejected instead of being delivered without verifying its signature. Has no effect when validateSigningCertificateChain is set (signatures are always validated then) or for unsigned messages. | false | boolean |
| **signedReceiptMicAlgorithms** (security) | The message integrity check (MIC) algorithms, in order of preference and separated by commas (for example sha1,md5), that client/send asks the partner to use for a signed receipt (MDN). Used only together with dispositionNotificationTo; when not set, an unsigned receipt is requested. |  | String |
| **signingAlgorithm** (security) | 

The signature algorithm. client/send signs the EDI message with it in a signed as2MessageStructure, and server/listen signs the receipt (MDN) with it when the sender asks for a signed receipt.

Enum values:

-   SHA3\_224WITHRSA
    
-   SHA3\_256WITHRSA
    
-   SHA3\_384withRSA
    
-   SHA3\_512WITHRSA
    
-   MD5WITHRSA
    
-   SHA1WITHRSA
    
-   MD2WITHRSA
    
-   SHA224WITHRSA
    
-   SHA256WITHRSA
    
-   SHA384WITHRSA
    
-   SHA512WITHRSA
    
-   RIPEMD128WITHRSA
    
-   RIPEMD160WITHRSA
    
-   RIPEMD256WITHRSA
    
-   SHA224WITHDSA
    
-   SHA256WITHDSA
    
-   SHA384WITHDSA
    
-   SHA512WITHDSA
    
-   SHA3\_224WITHDSA
    
-   SHA3\_256WITHDSA
    
-   SHA3\_384WITHDSA
    
-   SHA3\_512WITHDSA
    
-   SHA1WITHDSA
    
-   SHA3\_224WITHECDSA
    
-   SHA3\_256WITHECDSA
    
-   SHA3\_384WITHECDSA
    
-   SHA3\_512WITHECDSA
    
-   SHA1WITHECDSA
    
-   SHA224WITHECDSA
    
-   SHA256WITHECDSA
    
-   SHA384WITHECDSA
    
-   SHA512WITHECDSA
    
-   SHA1WITHPLAIN\_ECDSA
    
-   SHA224WITHPLAIN\_ECDSA
    
-   SHA256WITHPLAIN\_ECDSA
    
-   SHA384WITHPLAIN\_ECDSA
    
-   SHA512WITHPLAIN\_ECDSA
    
-   RIPEMD160WITHPLAIN\_ECDSA
    
-   SHA1WITHRSAANDMGF1
    
-   SHA224WITHRSAANDMGF1
    
-   SHA256WITHRSAANDMGF1
    
-   SHA384WITHRSAANDMGF1
    
-   SHA512WITHRSAANDMGF1
    
-   SHA3\_224WITHRSAANDMGF1
    
-   SHA3\_256WITHRSAANDMGF1
    
-   SHA3\_384WITHRSAANDMGF1
    
-   SHA3\_512WITHRSAANDMGF1
    





 |  | AS2SignatureAlgorithm |
| **signingCertificateChain** (security) | The certificate chain of the signer, whose first certificate belongs to signingPrivateKey. client/send uses it to sign the EDI message in a signed as2MessageStructure, and server/listen to sign the receipt (MDN) when the sender asks for a signed receipt. |  | Certificate\[\] |
| **signingKeyAlias** (security) | The alias of the private key entry in the keyStore that signs: it sets signingPrivateKey and signingCertificateChain. client/send signs the EDI message with it in a signed as2MessageStructure, and server/listen signs the receipt (MDN) with it when the sender asks for a signed receipt. |  | String |
| **signingPrivateKey** (security) | The private key used to sign. client/send signs the EDI message with it in a signed as2MessageStructure, and server/listen signs the receipt (MDN) with it when the sender asks for a signed receipt. |  | PrivateKey |
| **sslContext** (security) | The SSL context for TLS. With it, the client connects to the partner with https, and the server/listen and receipt/receive consumers accept TLS connections. server/listen also uses it to deliver asynchronous MDNs over https. |  | SSLContext |
| **sslContextParameters** (security) | The SSL context parameters that create the sslContext when sslContext is not set. They take precedence over the sslContextParameters of the component. |  | SSLContextParameters |
| **trustStore** (security) | The keystore with the certificates of the AS2 partner, from which encryptingCertificateAlias and validateSigningCertificateAlias take the certificates. A resource loaded from the classpath by default; use the file: prefix for a file. |  | String |
| **trustStorePassword** (security) | The password of the trustStore. |  | String |
| **trustStoreType** (security) | The type of the trustStore, such as PKCS12 or JKS. | PKCS12 | String |
| **userName** (security) | The user name for basic authentication of the client. When userName and password are both set, basic authentication is used instead of accessToken. |  | String |
| **validateSigningCertificateAlias** (security) | The alias of the certificate of the partner in the trustStore that server/listen validates the signature of the received messages with: it sets validateSigningCertificateChain. |  | String |
| **validateSigningCertificateChain** (security) | The certificates of the partner that server/listen validates the signature of the received messages with. When not set, the signature is not validated, and signatureVerificationRequired decides whether a signed message is delivered. |  | Certificate\[\] |
| **validateSigningCertificateResource** (security) | The certificate of the partner that server/listen validates the signature of the received messages with: a resource with one or more X.509 certificates in PEM or DER format. It sets validateSigningCertificateChain. Loaded from the classpath by default; use the file: prefix for a file. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.as2.`

All 6 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | Component configuration. |  | AS2Configuration |
| **sslContextParameters** (security) | To configure security using SSLContextParameters. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Enable usage of global SSL context parameters. | false | boolean |

## API Parameters (3 APIs)

The AS2 endpoint is an API-based component and has additional parameters based on which API name and API method is used. The API name and API method is located in the endpoint URI as the `apiName/methodName` path parameters:

```
as2:apiName/methodName
```

There are 3 API names as listed in the table below:

  
| API Name | Type | Description |
| --- | --- | --- |
| [**client**](#_api_client) | Producer | Sends EDI Messages over HTTP |
| [**receipt**](#_api_receipt) | Consumer | Receives the asynchronous AS2-MDN that is requested by the sender of an AS2 message |
| [**server**](#_api_server) | Consumer | Receives EDI Messages over HTTP |

Each API is documented in the following sections to come.

### API: client

**Only producer is supported**

The client API is defined in the syntax as follows:

```none
as2:client/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**send**](#_api_client_method_send) |  | Sends an EDI message to the trading partner as an AS2 message with HTTP POST, signed, compressed and encrypted as as2MessageStructure says; the body of the message becomes the receipt (MDN) of the response, if any, and an HTTP status outside 2xx fails the exchange |

#### Method send

Signatures:

-   org.apache.hc.core5.http.protocol.HttpCoreContext send(Object ediMessage, String requestUri, String subject, String from, String as2From, String as2To, org.apache.camel.component.as2.api.AS2MessageStructure as2MessageStructure, String ediMessageContentType, String ediMessageCharset, String ediMessageTransferEncoding, org.apache.camel.component.as2.api.AS2SignatureAlgorithm signingAlgorithm, java.security.cert.Certificate\[\] signingCertificateChain, java.security.PrivateKey signingPrivateKey, org.apache.camel.component.as2.api.AS2CompressionAlgorithm compressionAlgorithm, String dispositionNotificationTo, String signedReceiptMicAlgorithms, org.apache.camel.component.as2.api.AS2EncryptionAlgorithm encryptingAlgorithm, java.security.cert.Certificate\[\] encryptingCertificateChain, String attachedFileName, String receiptDeliveryOption, String userName, String password, String accessToken);
    

The as2/send API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **accessToken** | The access token for bearer authentication, used when userName and password are not both set | String |
| **as2From** | The AS2 name of the sender, sent in the AS2-From header: 1 to 128 printable US-ASCII characters, in double quotes when it has spaces | String |
| **as2MessageStructure** | The structure of the message: whether, and in which order, the EDI message is signed, compressed and encrypted | AS2MessageStructure |
| **as2To** | The AS2 name of the recipient, sent in the AS2-To header: 1 to 128 printable US-ASCII characters, in double quotes when it has spaces | String |
| **attachedFileName** | The file name put in the Content-Disposition header of the EDI message, or null to send no Content-Disposition header | String |
| **compressionAlgorithm** | The algorithm that compresses the EDI message; required when as2MessageStructure compresses it, and not used otherwise | AS2CompressionAlgorithm |
| **dispositionNotificationTo** | The value of the Disposition-Notification-To header, usually an RFC 2822 address, which requests a receipt (MDN), or null if no receipt is requested | String |
| **ediMessage** | The EDI message to send: a String, an InputStream or a byte array. The producer converts another body, such as a file, to bytes | Object |
| **ediMessageCharset** | The charset of the EDI message, added to its content type and used to encode a String message, or null to encode it as US-ASCII | String |
| **ediMessageContentType** | The content type of the EDI message, such as application/edifact, application/edi-x12, application/edi-consent or application/xml | String |
| **ediMessageTransferEncoding** | The Content-Transfer-Encoding of the EDI message: 7bit, 8bit, binary, base64 or quoted-printable, or null to not encode it | String |
| **encryptingAlgorithm** | The algorithm that encrypts the EDI message; required when as2MessageStructure encrypts it, and not used otherwise | AS2EncryptionAlgorithm |
| **encryptingCertificateChain** | The certificate chain of the recipient, whose first certificate encrypts the EDI message; required when as2MessageStructure encrypts it, and not used otherwise | Certificate\[\] |
| **from** | The value of the From header of the message: the RFC 2822 address of the sender | String |
| **password** | The password for basic authentication | String |
| **receiptDeliveryOption** | The URL that the partner is asked to send the receipt (MDN) to asynchronously, in the Receipt-Delivery-Option header, or null for a receipt in the response. A receipt is requested only when dispositionNotificationTo is set | String |
| **requestUri** | The request URI (path) on the partner that the message is posted to. The endpoint uses / when it is not set | String |
| **signedReceiptMicAlgorithms** | The MIC algorithms, in order of preference and separated by commas (for example sha256,sha1), that the partner is asked to use for a signed receipt, or null to request an unsigned receipt. Used only when dispositionNotificationTo is set | String |
| **signingAlgorithm** | The algorithm that signs the EDI message; required when as2MessageStructure signs it, and not used otherwise | AS2SignatureAlgorithm |
| **signingCertificateChain** | The certificate chain of the signer, whose first certificate belongs to signingPrivateKey; required when as2MessageStructure signs the EDI message, and not used otherwise | Certificate\[\] |
| **signingPrivateKey** | The private key that signs the EDI message; required when as2MessageStructure signs it, and not used otherwise | PrivateKey |
| **subject** | The value of the Subject header of the message | String |
| **userName** | The user name for basic authentication, used when the password is also set | String |

In addition to the parameters above, the as2 API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelAs2.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelAs2.myParameterNameHere` header.

### API: receipt

**Only consumer is supported**

The receipt API is defined in the syntax as follows:

```none
as2:receipt/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**receive**](#_api_receipt_method_receive) |  | Receives the asynchronous receipts (MDNs), on the asyncMdnPortNumber port, whose request URI matches requestUriPattern |

#### Method receive

Signatures:

-   void receive(String requestUriPattern, org.apache.hc.core5.http.io.HttpRequestHandler handler);
    

The as2/receive API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **requestUriPattern** | The request URI pattern of the receipts to receive: a path such as /receipts, or a pattern with \* at its start or end | String |

In addition to the parameters above, the as2 API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelAs2.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelAs2.myParameterNameHere` header.

### API: server

**Only consumer is supported**

The server API is defined in the syntax as follows:

```none
as2:server/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**listen**](#_api_server_method_listen) |  | Receives the AS2 messages, on the serverPortNumber port, whose request URI matches requestUriPattern, and sends a receipt (MDN) for each one whose sender asks for it |

#### Method listen

Signatures:

-   void listen(String requestUriPattern, org.apache.hc.core5.http.io.HttpRequestHandler handler);
    

The as2/listen API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **requestUriPattern** | The request URI pattern of the messages to receive: a path such as /receiver, or a pattern with \* at its start or end. The endpoint uses / when it is not set | String |

In addition to the parameters above, the as2 API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelAs2.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelAs2.myParameterNameHere` header.

## Message Headers

The AS2 component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAs2.** (producer) Constant: [`PROPERTY_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-as2/latest/org/apache/camel/component/as2/internal/AS2Constants.html#PROPERTY_PREFIX) | The prefix of the headers that carry the parameters of the API method: the header CamelAs2.requestUri holds the requestUri parameter. The name without the dot, such as CamelAs2RequestUri, works too. |  | Object |

## Message Body

The message body at each side of the AS2 component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `stream` | 
The EDI message that server/listen receives, decrypted, decompressed and without its signature: text in the charset of its Content-Type, or a stream when the sender used the base64 or binary transfer encoding. The component answers with its own receipt (MDN), never the body of the route. receipt/receive gives the receipt: a DispositionNotificationMultipartReportEntity, or a MultipartSignedEntity when it is signed. The CamelAs2.interchange exchange property holds the HttpCoreContext.

-   With `apiName=RECEIPT`: `pojo`
    





 |
| **Producer input** | `any` | The body is used only when inBody names the argument of the method it is: with inBody=ediMessage it is the EDI message of client/send: text, encoded in ediMessageCharset (us-ascii when not set), a stream, or bytes, a file or another body that converts to bytes, sent as those bytes; a body that does not convert fails. Without inBody the message comes from the ediMessage option or the CamelAs2.ediMessage header.

Not known when `inBody` is set.

 |
| **Producer output** | `pojo` or `null` | The receipt (MDN) in the response when dispositionNotificationTo asks for one: a DispositionNotificationMultipartReportEntity, or a MultipartSignedEntity when it is signed. null without a receipt, when receiptDeliveryOption sends it to a receipt/receive consumer, or when the response has none. An HTTP status outside 2xx fails the exchange. The CamelAs2.interchange exchange property holds the HttpCoreContext with the response. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).