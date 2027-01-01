# XML Security

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The XMLSecurity Data Format facilitates encryption and decryption of XML payloads at the Document, Element, and Element Content levels (including simultaneous multi-node encryption/decryption using XPath). To sign messages using the XML Signature specification, please see the Camel XML Security component.

The encryption capability is based on formats supported using the Apache XML Security (Santuario) project. Symmetric encryption/decryption is currently supported using Triple-DES and AES (128, 192, and 256) encryption formats. Additional formats can be easily added later as needed. This capability allows Camel users to encrypt/decrypt payloads while being dispatched or received along a route.

The XMLSecurity Data Format supports asymmetric key encryption. In this encryption model, a symmetric key is generated and used to perform XML content encryption or decryption. This "content encryption key" is then itself encrypted using an asymmetric encryption algorithm that leverages the recipient’s public key as the "key encryption key". Use of an asymmetric key encryption algorithm ensures that only the holder of the recipient’s private key can access the generated symmetric encryption key. Thus, only the private key holder can decode the message. The XMLSecurity Data Format handles all the logic required to encrypt and decrypt the message content and encryption key(s) using asymmetric key encryption.

The XMLSecurity Data Format also has improved support for namespaces when processing the XPath queries that select content for encryption. A namespace definition mapping can be included as part of the data format configuration. This enables true namespace matching, even if the prefix values in the XPath query and the target XML document are not equivalent strings.

-   **Category**: Security, XML
-   **Use it as**: `xmlSecurity` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.0
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/xmlsecurity.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/xmlsecurity.md) (JVM and native)
-   **Secrets**: [`keyPassword`](#_dataformat_option_keyPassword), [`passPhrase`](#_dataformat_option_passPhrase), [`passPhraseByte`](#_dataformat_option_passPhraseByte)  
    Keep them in [property placeholders](../../../manual/using-propertyplaceholder.md) or a [vault](../../../manual/security.md#_configuration_security_using_vaults)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-xmlsecurity</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-xmlsecurity-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-xmlsecurity</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-xmlsecurity` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (13) | [Message Body](#_generated_body)

## XMLSecurity Options

The XML Security dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **xmlCipherAlgorithm** (common) | `AES_256_GCM` | `Enum` | 
The cipher algorithm to be used for encryption/decryption of the XML message content.

Enum values:

-   TRIPLEDES
    
-   AES\_128
    
-   AES\_128\_GCM
    
-   AES\_192
    
-   AES\_192\_GCM
    
-   AES\_256
    
-   AES\_256\_GCM
    
-   SEED\_128
    
-   CAMELLIA\_128
    
-   CAMELLIA\_192
    
-   CAMELLIA\_256
    





 |
| **passPhrase** (common) |  | `String` | A String used as passPhrase to encrypt/decrypt content. |
| **passPhraseByte** (advanced) |  | `String` | A byte\[\] used as passPhrase to encrypt/decrypt content. |
| **secureTag** (common) |  | `String` | The XPath reference to the XML Element selected for encryption/decryption. If no tag is specified, the entire payload is encrypted/decrypted. |
| **secureTagContents** (common) | `true` | `Boolean` | A boolean value to specify whether the XML Element is to be encrypted or the contents of the XML Element. false = Element Level, true = Element Content Level. |
| **keyCipherAlgorithm** (common) |  | `Enum` | 

The cipher algorithm to be used for encryption/decryption of the asymmetric key. When not set, marshal uses RSA\_OAEP when the recipientKeyAlias is set, and unmarshal decrypts with the symmetric key of the passPhrase.

Enum values:

-   RSA\_v1dot5
    
-   RSA\_OAEP
    
-   RSA\_OAEP\_11
    





 |
| **recipientKeyAlias** (common) |  | `String` | The key alias to be used when retrieving the recipient’s public or private key from a KeyStore when performing asymmetric key encryption or decryption. |
| **keyOrTrustStoreParameters** (common) |  | `Object` | Refers to a KeyStore instance to lookup in the registry, which is used for configuration options for creating and loading a KeyStore instance that represents the sender’s trustStore or recipient’s keyStore. |
| **keyPassword** (common) |  | `String` | The password to be used for retrieving the private key from the KeyStore. This key is used for asymmetric decryption. |
| **digestAlgorithm** (common) | `SHA1` | `Enum` | 

The digest algorithm to use with the RSA OAEP algorithm.

Enum values:

-   SHA1
    
-   SHA256
    
-   SHA512
    





 |
| **mgfAlgorithm** (common) | `MGF1_SHA1` | `Enum` | 

The MGF Algorithm to use with the RSA OAEP algorithm.

Enum values:

-   MGF1\_SHA1
    
-   MGF1\_SHA256
    
-   MGF1\_SHA512
    





 |
| **addKeyValueForEncryptedKey** (common) | `true` | `Boolean` | Whether to add the public key used to encrypt the session key as a KeyValue in the EncryptedKey structure or not. |
| **namespace** (common) |  | `Object` | Refers to a Map of XML Namespaces of prefix to uri mappings. |

## Message Body

The message body at each side of the XML Security data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | The XML: text, bytes, a stream, a file, a DOM Document, a DOMSource or a StreamSource. |
| **Marshal output** | `stream`, as xml | The XML with EncryptedData elements, in the stream cache, or a byte array when stream caching is off. Without secureTag the whole document is encrypted; with it the elements it selects, or their content when secureTagContents is true. |
| **Unmarshal input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | The XML with EncryptedData elements: text, bytes, a stream, a file, a DOM Document, a DOMSource or a StreamSource. |
| **Unmarshal output** | `bytes` (`byte[]`), as xml | The decrypted XML document, as a byte array. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

### Key Cipher Algorithm

To decrypt with a private key, `unmarshal` needs the `keyCipherAlgorithm`. Set it on both sides, to `RSA_OAEP`.

When it is not set, `marshal` uses `RSA_OAEP` if there is a `recipientKeyAlias`, but `unmarshal` expects a `passPhrase` and fails with _A passphrase must be specified for encryption_.

Do not use `RSA_v1dot5`, as there are known attacks on it. A message that uses it is rejected, unless it is set as the `keyCipherAlgorithm`.

### Data Cipher Algorithm

The default data (payload) Cipher Algorithm is `XMLCipher.AES_256_GCM`. Usage of `XMLCipher.TRIPLEDES` (3DES) is discouraged as it is a legacy cipher; prefer an AES-GCM algorithm such as `XMLCipher.AES_256_GCM` (the default) or `XMLCipher.AES_128_GCM`. When an AES-GCM algorithm is configured (including the default `XMLCipher.AES_256_GCM`), unmarshalling rejects payloads encrypted with non-GCM algorithms unless a non-GCM `xmlCipherAlgorithm` is explicitly configured.

### Pass Phrase

The `passPhrase` is the key itself, and not a password that a key is made from. Its length must fit the `xmlCipherAlgorithm`: 32 bytes for `AES_256_GCM` (the default), 24 for `AES_192_GCM` and 16 for `AES_128_GCM`.

The examples on this page use a readable text of 32 characters. For real data use random bytes, with `passPhraseByte` or as in [Full Payload encryption/decryption](#_full_payload_encryptiondecryption), or the key pair of [Asymmetric Key Encryption](#_asymmetric_key_encryption).

## Marshal

To encrypt the payload, the `marshal` processor needs to be applied on the route followed by the **`xmlSecurity()`** tag.

## Unmarshal

To decrypt the payload, the `unmarshal` processor needs to be applied on the route followed by the **`xmlSecurity()`** tag.

## Examples

Given below are several examples of how marshalling could be performed at the Document, Element, and Content levels.

### Full Payload encryption/decryption

_Java-only: full payload encryption using generated AES key_

```java
KeyGenerator keyGenerator = KeyGenerator.getInstance("AES");
keyGenerator.init(256);
Key key = keyGenerator.generateKey();

from("direct:start")
    .marshal().xmlSecurity(key.getEncoded())
    .unmarshal().xmlSecurity(key.getEncoded())
    .to("direct:end");
```

### Partial Payload Content Only encryption/decryption with choice of passPhrase(password)

_Java-only: partial payload encryption with passPhrase_

```java
String tagXPATH = "//cheesesites/italy/cheese";
boolean secureTagContent = true;
...
String passPhrase = "Just another 32 Byte key for AES";
from("direct:start")
    .marshal().xmlSecurity(tagXPATH, secureTagContent, passPhrase)
    .unmarshal().xmlSecurity(tagXPATH, secureTagContent, passPhrase)
    .to("direct:end");
```

### Partial Payload Content Only encryption/decryption with passPhrase(password) and Algorithm

_Java-only: partial payload encryption with passPhrase and algorithm_

```java
import org.apache.xml.security.encryption.XMLCipher;
....
String tagXPATH = "//cheesesites/italy/cheese";
boolean secureTagContent = true;
String passPhrase = "Just another 32 Byte key for AES";
String algorithm = XMLCipher.AES_256_GCM;
from("direct:start")
    .marshal().xmlSecurity(tagXPATH, secureTagContent, passPhrase, algorithm)
    .unmarshal().xmlSecurity(tagXPATH, secureTagContent, passPhrase, algorithm)
    .to("direct:end");
```

### Partial Payload Content with Namespace support

Java DSL

_Java-only: namespace-aware encryption with asymmetric key and KeyStore_

```java
final Map<String, String> namespaces = new HashMap<String, String>();
namespaces.put("cust", "http://cheese.xmlsecurity.camel.apache.org/");

final KeyStoreParameters tsParameters = new KeyStoreParameters();
tsParameters.setPassword("password");
tsParameters.setResource("sender.truststore");

from("direct:start")
    .marshal().xmlSecurity("//cust:cheesesites/italy", namespaces, true, "recipient",
                            XMLCipher.AES_256_GCM, XMLCipher.RSA_OAEP, tsParameters)
    .to("mock:encrypted");
```

In XML, a prefix that is declared on the root element can be used in `secureTag`. In YAML, `namespace` refers to a bean with the prefixes, here made with a Groovy script (this needs `camel-groovy`).

**Java**

```java
Map<String, String> namespaces = Map.of("cheese", "http://cheese.xmlsecurity.camel.apache.org/");

from("direct:start")
    .marshal().xmlSecurity("//cheese:cheesesites/italy", namespaces, true, "Just another 32 Byte key for AES")
    .to("mock:encrypted");
```

**XML**

```xml
<camel xmlns:cheese="http://cheese.xmlsecurity.camel.apache.org/">
  <route>
    <from uri="direct:start"/>
    <marshal>
      <xmlSecurity secureTag="//cheese:cheesesites/italy" secureTagContents="true"
                   passPhrase="Just another 32 Byte key for AES"/>
    </marshal>
    <to uri="mock:encrypted"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: cheeseNamespaces
      type: java.util.Map
      scriptLanguage: groovy
      script: "[cheese: 'http://cheese.xmlsecurity.camel.apache.org/']"
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            xmlSecurity:
              secureTag: "//cheese:cheesesites/italy"
              secureTagContents: true
              namespace: "#cheeseNamespaces"
              passPhrase: "Just another 32 Byte key for AES"
        - to:
            uri: mock:encrypted
```

### Asymmetric Key Encryption

The sender encrypts with the public key of the recipient, so only the recipient can decrypt the message.

**The sender** has the public key (the certificate) of the recipient in a truststore:

**Java**

```java
Map<String, String> namespaces = Map.of("cheese", "http://cheese.xmlsecurity.camel.apache.org/");
KeyStoreParameters trustStoreParams = new KeyStoreParameters();
trustStoreParams.setCamelContext(getContext());
trustStoreParams.setResource("file:sender-truststore.p12");
trustStoreParams.setType("PKCS12");
trustStoreParams.setPassword("{{keystore.password}}");

from("direct:start")
    .marshal().xmlSecurity("//cheese:cheesesites/italy", namespaces, true,
            "recipient", XMLCipher.AES_256_GCM, XMLCipher.RSA_OAEP, trustStoreParams)
    .to("mock:encrypted");
```

**XML**

```xml
<camel xmlns:cheese="http://cheese.xmlsecurity.camel.apache.org/">
  <bean name="trustStoreParams" type="org.apache.camel.support.jsse.KeyStoreParameters">
    <properties>
      <property key="resource" value="file:sender-truststore.p12"/>
      <property key="type" value="PKCS12"/>
      <property key="password" value="{{keystore.password}}"/>
    </properties>
  </bean>

  <route>
    <from uri="direct:start"/>
    <marshal>
      <xmlSecurity secureTag="//cheese:cheesesites/italy" secureTagContents="true"
                   keyCipherAlgorithm="RSA_OAEP" recipientKeyAlias="recipient"
                   keyOrTrustStoreParameters="#trustStoreParams"/>
    </marshal>
    <to uri="mock:encrypted"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: trustStoreParams
      type: org.apache.camel.support.jsse.KeyStoreParameters
      properties:
        resource: "file:sender-truststore.p12"
        type: PKCS12
        password: "{{keystore.password}}"
    - name: cheeseNamespaces
      type: java.util.Map
      scriptLanguage: groovy
      script: "[cheese: 'http://cheese.xmlsecurity.camel.apache.org/']"
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            xmlSecurity:
              secureTag: "//cheese:cheesesites/italy"
              secureTagContents: true
              namespace: "#cheeseNamespaces"
              keyCipherAlgorithm: RSA_OAEP
              recipientKeyAlias: recipient
              keyOrTrustStoreParameters: "#trustStoreParams"
        - to:
            uri: mock:encrypted
```

**The recipient** has its private key in a keystore. The `keyPassword` is the password of the private key:

**Java**

```java
Map<String, String> namespaces = Map.of("cheese", "http://cheese.xmlsecurity.camel.apache.org/");
KeyStoreParameters keyStoreParams = new KeyStoreParameters();
keyStoreParams.setCamelContext(getContext());
keyStoreParams.setResource("file:recipient-keystore.p12");
keyStoreParams.setType("PKCS12");
keyStoreParams.setPassword("{{keystore.password}}");

from("direct:encrypted")
    .unmarshal().xmlSecurity("//cheese:cheesesites/italy", namespaces, true,
            "recipient", XMLCipher.AES_256_GCM, XMLCipher.RSA_OAEP, keyStoreParams, "{{key.password}}")
    .to("mock:decrypted");
```

**XML**

```xml
<camel xmlns:cheese="http://cheese.xmlsecurity.camel.apache.org/">
  <bean name="keyStoreParams" type="org.apache.camel.support.jsse.KeyStoreParameters">
    <properties>
      <property key="resource" value="file:recipient-keystore.p12"/>
      <property key="type" value="PKCS12"/>
      <property key="password" value="{{keystore.password}}"/>
    </properties>
  </bean>

  <route>
    <from uri="direct:encrypted"/>
    <unmarshal>
      <xmlSecurity secureTag="//cheese:cheesesites/italy" secureTagContents="true"
                   keyCipherAlgorithm="RSA_OAEP" recipientKeyAlias="recipient"
                   keyOrTrustStoreParameters="#keyStoreParams" keyPassword="{{key.password}}"/>
    </unmarshal>
    <to uri="mock:decrypted"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: keyStoreParams
      type: org.apache.camel.support.jsse.KeyStoreParameters
      properties:
        resource: "file:recipient-keystore.p12"
        type: PKCS12
        password: "{{keystore.password}}"
    - name: cheeseNamespaces
      type: java.util.Map
      scriptLanguage: groovy
      script: "[cheese: 'http://cheese.xmlsecurity.camel.apache.org/']"
- route:
    from:
      uri: direct:encrypted
      steps:
        - unmarshal:
            xmlSecurity:
              secureTag: "//cheese:cheesesites/italy"
              secureTagContents: true
              namespace: "#cheeseNamespaces"
              keyCipherAlgorithm: RSA_OAEP
              recipientKeyAlias: recipient
              keyOrTrustStoreParameters: "#keyStoreParams"
              keyPassword: "{{key.password}}"
        - to:
            uri: mock:decrypted
```