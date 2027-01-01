# Post-Quantum TLS

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Somebody can record encrypted traffic today, and read it later, when there is a quantum computer that can break the key exchange. A _post-quantum_ key exchange protects against this. With a current Java version, Camel uses it by itself.

## What You Have to Do

1.  Use Java 27, or Java 25 from 25.0.5 on.
    
2.  Use Camel 4.19 or later, or 4.24 or later for the algorithms with NIST curves.
    
3.  Check that it works, see below.
    

You do not have to configure anything. When the other side does not know the new algorithms, both use a classical one, as before.

## Which Java Version

PQC TLS support requires a JDK that implements post-quantum key exchange algorithms. JDK 27 includes them (JEP 527), and so does JDK 25 since the 25.0.5 update: `X25519MLKEM768`, a hybrid key exchange that combines the classical X25519 algorithm with the ML-KEM-768 post-quantum algorithm (NIST FIPS 203) and is enabled by default, and the NIST curve hybrids `SecP256r1MLKEM768` and `SecP384r1MLKEM1024`, which are enabled through the `jdk.tls.namedGroups` system property. OpenJDK has the same change merged for 21.0.14, planned for January 2027. Some vendor builds of earlier JDKs may backport `X25519MLKEM768`.

To verify whether your JDK enables PQC named groups, you can inspect the enabled groups:

```java
SSLContext ctx = SSLContext.getDefault();
SSLEngine engine = ctx.createSSLEngine();
String[] groups = engine.getSSLParameters().getNamedGroups();
System.out.println(Arrays.toString(groups));
// Look for X25519MLKEM768, SecP256r1MLKEM768 or SecP384r1MLKEM1024 in the output
```

## What Camel Does by Itself

When running on a JDK that enables a hybrid ML-KEM group (`X25519MLKEM768`, `SecP256r1MLKEM768` or `SecP384r1MLKEM1024`), Camel **automatically** prefers it in the `SSLContext` that it creates from `SSLContextParameters`, without any configuration. A few components do not use that `SSLContext`, see [Components with their own TLS stack](#_components_with_their_own_tls_stack).

The auto-configuration activates only when:

-   The user has **not** explicitly set `namedGroups` or `namedGroupsFilter`
    
-   The JVM’s TLS provider reports at least one of the hybrid groups among its enabled named groups
    
-   The enabled named groups do not already lead with a hybrid group
    

When activated, Camel sets the following named group ordering, keeping the groups the JVM offers and the spelling it uses:

```text
X25519MLKEM768, SecP256r1MLKEM768, SecP384r1MLKEM1024, x25519, secp256r1, secp384r1, [remaining JVM defaults...]
```

This ensures post-quantum key exchange is preferred while maintaining backward compatibility with servers that do not yet support PQC. A log message confirms that the groups were reordered. It lists the groups that JVM enables, hybrids first, so its content varies by JVM:

```text
INFO  o.a.c.s.j.SSLContextParameters - Auto-configured PQC named groups: [X25519MLKEM768, x25519, secp256r1, secp384r1, ...]
```

A JVM restricted to the NIST curves logs `[SecP256r1MLKEM768, SecP384r1MLKEM1024, secp256r1, secp384r1]`, for example.

An order that already leads with a hybrid group is kept as it is, and that message is not logged: this is the case for the default order of JDK 27 and 25.0.5, which starts with `X25519MLKEM768`, and for an order chosen through the `jdk.tls.namedGroups` system property, for example a CNSA 2.0 setup that puts `SecP384r1MLKEM1024` first. A `DEBUG` message of `org.apache.camel.support.jsse.SSLContextParameters` says so, as it does on a JDK that enables no hybrid group at all. To verify which key exchange is preferred, read the named groups of a created `SSLEngine` or `SSLSocket` as shown above.

## Components with their own TLS stack

The named groups, the signature schemes and the post-quantum preference are settings of the `SSLEngine` and the `SSLSocket`, which only the `SSLContext` created by `SSLContextParameters.createSSLContext()` applies. Most components use that `SSLContext`, and honour all the settings. A few hand the key and trust material to a TLS stack of their own instead, which applies only part of them:

  
| Component | Applied | Not applied |
| --- | --- | --- |
| camel-platform-http-vertx, camel-vertx-http, camel-vertx-websocket, camel-vertx-mqtt, camel-apicurio-registry | The key and trust managers, the client authentication, the cipher suites, the protocols, and the named groups, including the post-quantum preference, as the key exchange groups of Vert.x | The signature schemes: Vert.x has no such setting, and a `WARN` says so when they are configured |

For components that still cannot apply named groups or signature schemes from an `SSLContext`, set them for the whole JVM with the `jdk.tls.namedGroups`, `jdk.tls.client.SignatureSchemes` and `jdk.tls.server.SignatureSchemes` system properties of the JDK, which every TLS connection of the JVM uses.

## Choose the Algorithms

You can explicitly control PQC TLS settings in `application.properties`:

```properties
# Enable SSL
camel.ssl.enabled = true

# Explicit named groups ordering (PQC-first)
camel.ssl.namedGroups = X25519MLKEM768,x25519,secp256r1,secp384r1

# Explicit signature schemes (using the JSSE names of the signature schemes)
camel.ssl.signatureSchemes = ecdsa_secp256r1_sha256,rsa_pss_rsae_sha256,ed25519
```

You can also use include/exclude filters instead of explicit lists:

```properties
# Include only PQC and ECDH groups
camel.ssl.namedGroupsInclude = X25519MLKEM768,x25519,secp256r1

# Exclude specific groups
camel.ssl.namedGroupsExclude = ffdhe2048
```

> **Note**
> When `namedGroups` is set explicitly, include/exclude filters are ignored. When neither `namedGroups` nor filters are set, auto-configuration applies.

### In Java

You can also configure PQC TLS programmatically using `SSLContextParameters`:

```java
KeyStoreParameters ksp = new KeyStoreParameters();
ksp.setResource("file:/path/to/keystore.jks");
ksp.setPassword("keystorePassword");

KeyManagersParameters kmp = new KeyManagersParameters();
kmp.setKeyStore(ksp);
kmp.setKeyPassword("keyPassword");

// Configure named groups with PQC preference
NamedGroupsParameters ngp = new NamedGroupsParameters();
ngp.setNamedGroup(List.of("X25519MLKEM768", "x25519", "secp256r1", "secp384r1"));

SSLContextParameters scp = new SSLContextParameters();
scp.setKeyManagers(kmp);
scp.setNamedGroups(ngp);

SSLContext context = scp.createSSLContext(camelContext);
```

## Turn It Off

If you need to disable PQC auto-configuration (for example, for compatibility testing), set the named groups explicitly to classical-only values:

```properties
camel.ssl.namedGroups = x25519,secp256r1,secp384r1
```

Or use a named groups filter:

```properties
camel.ssl.namedGroupsExclude = X25519MLKEM768,SecP256r1MLKEM768,SecP384r1MLKEM1024
```

## Encrypt the Message Itself

Camel provides PQC protection at two distinct layers:

  
| Aspect | TLS-Layer PQC | Application-Layer PQC (camel-pqc) |
| --- | --- | --- |
| **Scope** | Transport security (TLS handshake) | Message payload encryption and signing |
| **Configuration** | `camel.ssl.*` properties or `SSLContextParameters` | `camel-pqc` component and `pqc` data format |
| **Protects** | Data in transit between endpoints | Data at rest and message payloads |
| **Algorithms** | X25519MLKEM768, SecP256r1MLKEM768, SecP384r1MLKEM1024 (hybrid KEM) | ML-KEM, ML-DSA, SLH-DSA, LMS, XMSS, Falcon, and more |
| **JDK requirement** | JDK 25.0.5+ or 27+ (for built-in PQC named groups) | JDK 21+ with Bouncy Castle provider |
| **User action** | Zero-config on JDK 25.0.5+ or 27+ | Requires explicit component configuration |

Both layers are complementary and can be used together for defense in depth:

-   **TLS-layer PQC** secures the connection between Camel and external services (brokers, APIs, databases)
    
-   **Application-layer PQC** (`camel-pqc`) secures the message content itself, independent of transport
    

For full application-layer PQC documentation, see [PQC Component](../components/4.22.x/pqc-component.md) and [PQC Data Format](../components/4.22.x/dataformats/pqc-dataformat.md).