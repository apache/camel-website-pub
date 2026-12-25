# OPC UA Server

**Since Camel 2.19**

**Both producer and consumer are supported**

The Milo Server component provides an OPC UA server using the [Eclipse Milo™](http://eclipse.org/milo) implementation.

**Java 11+**: This component requires Java 11+ at runtime.

> **Note**
> This component uses Eclipse Milo 1.x. When migrating from earlier versions, be aware that the Milo API has undergone significant changes in the 1.0.x series.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-milo</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

Messages sent to the endpoint from Camel will be available from the OPC UA server to OPC UA Clients. Value write requests from OPC UA Client will trigger messages which are sent into Apache Camel.

## URI format

milo-server:itemId\[?options\]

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

The OPC UA Server component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (common) | The application name of the server. | Apache Camel Milo Server | String |
| **applicationUri** (common) | The application URI of the server. | urn:org:apache:camel:milo:server | String |
| **bindAddresses** (common) | A comma-separated list of the local addresses that the server binds to. If not set, it binds to localhost. For each address, the server has endpoints for the host name of the machine and for the host names of that address. | localhost | String |
| **buildInfo** (common) | The build information of the server, as an org.eclipse.milo.opcua.stack.core.types.structured.BuildInfo, which clients can read from the Server object. |  | BuildInfo |
| **namespaceUri** (common) | The URI of the namespace that holds the items of the milo-server endpoints. A client addresses an item with this URI and the item ID, for example nsu=urn:org:apache:camel;s=myItem. | urn:org:apache:camel | String |
| **path** (common) | The path of the endpoint URLs of the server, after the host and the port. It does not need to start with a slash. The discovery endpoint always has the path /discovery. |  | String |
| **port** (common) | The TCP port that the server listens on. |  | int |
| **productUri** (common) | The product URI of the server. | urn:org:apache:camel:milo | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **certificate** (security) | The certificate of the server, as a java.security.cert.X509Certificate, which the endpoints of the server announce. |  | X509Certificate |
| **certificateManager** (security) | To use a custom org.eclipse.milo.opcua.stack.core.security.CertificateManager that holds the certificate and the key pair of the server. Not used when defaultCertificateValidator is set. When certificateValidator is set, the certificate groups of this certificate manager validate the certificates of the clients with that validator. |  | CertificateManager |
| **certificateValidator** (security) | To use a custom org.eclipse.milo.opcua.stack.core.security.CertificateValidator that validates the certificates of the OPC UA clients, instead of the validators of the certificate groups of certificateManager. Requires certificateManager, which holds the certificate of the server. Cannot be used together with defaultCertificateValidator. |  | CertificateValidator |
| **defaultCertificateValidator** (security) | The directory of a file based trust list for the certificates of the OPC UA clients, in the layout used by Eclipse Milo: trusted certificates in trusted/certs, their CRLs in trusted/crl, certificates of issuing CAs in issuer/certs and their CRLs in issuer/crl. Rejected certificates are put in rejected/certs. The directories are created if they do not exist. |  | String |
| **enableAnonymousAuthentication** (security) | Whether the endpoints of the server offer the Anonymous user token policy, for clients that connect without a user name. | false | boolean |
| **securityPolicies** (security) | The security policies of the endpoints of the server, as a Set of org.eclipse.milo.opcua.stack.core.security.SecurityPolicy. Each policy other than None gets a TCP endpoint with the security mode SignAndEncrypt and an HTTPS endpoint with the security mode Sign. If neither this option nor securityPoliciesById is set, the endpoints use None. |  | Set |
| **securityPoliciesById** (security) | A comma-separated list of the security policies of the endpoints of the server, as URIs or as names of org.eclipse.milo.opcua.stack.core.security.SecurityPolicy. They are added to the securityPolicies option. |  | String |
| **userAuthenticationCredentials** (security) | The users that the server accepts, as comma-separated user:password pairs, for example user1:pwd1,user2:pwd2. The user names and passwords are URL decoded: URL encode a comma, a percent sign or a plus sign in them, and a colon in a user name. |  | String |
| **usernameSecurityPolicyUri** (security) | 
The security policy of the UserName user token policy, which the client uses to encrypt the password, as a name of org.eclipse.milo.opcua.stack.core.security.SecurityPolicy. If not set, Basic256Sha256 is used. Only used when userAuthenticationCredentials is set.

Enum values:

-   None
    
-   Basic128Rsa15
    
-   Basic256
    
-   Basic256Sha256
    
-   Aes128\_Sha256\_RsaOaep
    
-   Aes256\_Sha256\_RsaPss
    
-   ECC\_nistP256\_AesGcm
    
-   ECC\_nistP256\_ChaChaPoly
    
-   ECC\_nistP384\_AesGcm
    
-   ECC\_nistP384\_ChaChaPoly
    
-   ECC\_brainpoolP256r1\_AesGcm
    
-   ECC\_brainpoolP256r1\_ChaChaPoly
    
-   ECC\_curve25519\_AesGcm
    
-   ECC\_curve25519\_ChaChaPoly
    
-   ECC\_curve448\_AesGcm
    
-   ECC\_curve448\_ChaChaPoly
    
-   ECC\_brainpoolP384r1\_ChaChaPoly
    
-   ECC\_brainpoolP384r1\_AesGcm
    
-   RSA\_DH\_AesGcm
    
-   RSA\_DH\_ChaChaPoly
    





 | Basic256Sha256 | SecurityPolicy |

## Endpoint Options

The OPC UA Server endpoint is configured using URI syntax:

milo-server:itemId

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **itemId** (common) | **Required** The ID of the item: the string node ID of a variable node in the namespace of the namespaceUri option. A client addresses the item myItem in the default namespace as nsu=urn:org:apache:camel;s=myItem. The consumer receives the values that clients write to the node, and the producer sets its value. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Body

The message body at each side of the OPC UA Server component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.eclipse.milo.opcua.stack.core.types.builtin.DataValue`) | The Milo DataValue an OPC UA client wrote to the item: its getValue().getValue() is the value. |
| **Producer input** | `text`, `bytes`, `value`, `pojo` or `null` | The new value of the item: an OPC UA built-in value such as a String, a number, a boolean, a Variant or a DataValue. Another object, such as a Map or a stream, is accepted but clients cannot read it. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

A `milo-server` endpoint is an item of the OPC UA server that the component runs. A producer writes the value of the item, and a consumer receives the values that OPC UA clients write to it. The node ID of an item is its name in the namespace of the component (`urn:org:apache:camel` by default), such as `nsu=urn:org:apache:camel;s=temperature`.

The server is configured with component options, for example in `application.properties`. Clients log in with one of the users of `userAuthenticationCredentials`. The security policy `None` is for trying the server out; use a secure policy in production:

```properties
camel.component.milo-server.port = 12685
camel.component.milo-server.user-authentication-credentials = camel:secret
camel.component.milo-server.username-security-policy-uri = None
camel.component.milo-server.security-policies-by-id = None
```

The following routes write a temperature every five seconds, and log the setpoint that a client writes. The body of the consumer is a `DataValue`, and `${body.value.value}` is the value itself:

```yaml
- route:
    from:
      uri: timer:sample
      parameters:
        period: 5000
      steps:
        - setBody:
            expression:
              simple:
                expression: "${random(15,25)}"
        - to:
            uri: milo-server:temperature
- route:
    from:
      uri: milo-server:setpoint
      steps:
        - log:
            message: "A client wrote the setpoint: ${body.value.value}"
```

### Security Configuration

When configuring security for the OPC UA server, the following considerations apply:

-   Certificate validation uses `org.eclipse.milo.opcua.stack.core.security.CertificateValidator`
    
-   The component supports both certificate-based and username/password authentication
    
-   Security policies can be configured using the `securityPolicies` or `securityPoliciesById` options
    

#### Validating the certificates of the clients

On an endpoint with a security policy other than `None`, the server validates the certificate of each client. Use one of these options:

-   `defaultCertificateValidator`: the directory of a file based trust list. The server accepts the client certificates that are trusted in that directory (or issued by a trusted CA), and puts the rejected ones in `rejected/certs`.
    
-   `certificateValidator`: a custom `CertificateValidator`, for example from the registry (`#myCertificateValidator`). It needs `certificateManager`, which holds the certificate and the key pair of the server. The server validates the client certificates with this validator instead of the validators of the certificate groups of `certificateManager`.
    

The two options cannot be used together: when both are set, the server fails to start.

For example, with a certificate manager, the server certificate and a validator bound in the registry:

```properties
camel.component.milo-server.certificate-manager = #myCertificateManager
camel.component.milo-server.certificate = #myServerCertificate
camel.component.milo-server.certificate-validator = #myCertificateValidator
camel.component.milo-server.security-policies-by-id = Basic256Sha256
```

#### Anonymous clients for development

When neither `userAuthenticationCredentials` nor `enableAnonymousAuthentication` is set, the JVM system property `org.apache.camel.milo.server.default.enableAnonymous=true` makes the endpoints of the server offer the Anonymous user token policy (next to UserName and X509), and lets clients connect without a user name. The property is off by default. It is meant for development and testing only: do not set it in production.

#### Milo 1.0.5 Migration Notes

With Milo 1.0.5, several security-related API changes were introduced:

-   The `ServerCertificateValidator` class has been replaced with `CertificateValidator`
    
-   Certificate validation now uses `org.eclipse.milo.opcua.stack.core.security.CertificateValidator`
    
-   When configuring custom certificate validators programmatically, ensure you’re using the updated API