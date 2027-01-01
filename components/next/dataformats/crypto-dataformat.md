# Crypto (Java Cryptographic Extension)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Crypto Data Format integrates the Java Cryptographic Extension into Camel, allowing simple and flexible encryption and decryption of messages using Camel’s familiar marshall and unmarshal formatting mechanism. It assumes marshaling to mean encryption to ciphertext and unmarshalling to mean decryption back to the original plaintext. This data format implements only symmetric (shared-key) encryption and decryption.

-   **Category**: Security
-   **Use it as**: `crypto` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.3
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/crypto.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/crypto.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-crypto</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-crypto-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-crypto</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-crypto` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (9) | [Message Body](#_generated_body)

## CryptoDataFormat Options

The Crypto (Java Cryptographic Extension) dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **algorithm** (common) |  | `String` | The JCE algorithm name indicating the cryptographic algorithm that will be used. |
| **key** (common) |  | `Object` | Refers to the secret key to lookup from the register to use. |
| **cryptoProvider** (advanced) |  | `String` | The name of the JCE Security Provider that should be used. |
| **initVector** (advanced) |  | `String` | Refers to a byte array containing the Initialization Vector that will be used to initialize the Cipher. |
| **algorithmParameterSpec** (advanced) |  | `Object` | A JCE AlgorithmParameterSpec used to initialize the Cipher. |
| **bufferSize** (common) | `4096` | `Integer` | The size of the buffer used in the signature process. |
| **macAlgorithm** (common) | `HmacSHA1` | `String` | The JCE algorithm name indicating the Message Authentication algorithm. |
| **shouldAppendHMAC** (common) | `true` | `Boolean` | Flag indicating that a Message Authentication Code should be calculated and appended to the encrypted data. |
| **inline** (advanced) | `false` | `Boolean` | Flag indicating that the configured IV should be inlined into the encrypted data stream. Is by default false. |

## Message Body

The message body at each side of the Crypto (Java Cryptographic Extension) data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream` or `file` | The bytes to encrypt: text in the charset of the exchange, bytes, a stream or a file. |
| **Marshal output** | `stream`, as binary | The encrypted data in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `bytes`, `stream` or `file`, as binary | Encrypted data as marshal writes it, with the same inline and shouldAppendHMAC settings. |
| **Unmarshal output** | `stream` | The decrypted bytes in the stream cache, or a byte array when stream caching is off. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Basic Usage

Both sides need the same secret key. `marshal` encrypts the message body and `unmarshal` decrypts it.

Use AES in the CBC mode with these options, on both sides:

 
| Option | Why |
| --- | --- |
| `algorithm=AES/CBC/PKCS5Padding` | AES is the standard cipher today. Always give the mode too: `AES` alone means the ECB mode, in which the same text always gives the same encrypted data, so others can see which messages are equal. |
| `inline=true` | Camel makes a new random initialization vector for each message, and sends it with the message. |
| `macAlgorithm=HmacSHA256` | Changed messages are rejected when they are decrypted. The default is `HmacSHA1`. |
> **Warning**
> Do not use `DES` or `DESede` (Triple DES) for new data. A DES key is so short that it can be found by trying all of them. Use them only to read data from a system that cannot be changed.

**Java**

```java
byte[] bytes = Base64.getDecoder().decode(getContext().resolvePropertyPlaceholders("{{my.aes.key}}"));
SecretKey key = new SecretKeySpec(bytes, "AES");

CryptoDataFormat aes = new CryptoDataFormat("AES/CBC/PKCS5Padding", key);
aes.setInline(true);
aes.setMacAlgorithm("HmacSHA256");

from("direct:encrypt")
    .marshal(aes)
    .to("mock:encrypted")
    .unmarshal(aes)
    .to("mock:decrypted");
```

**XML**

```xml
<camel>
  <bean name="aesKey" type="javax.crypto.SecretKey" scriptLanguage="groovy">
    <script>new javax.crypto.spec.SecretKeySpec('{{my.aes.key}}'.decodeBase64(), 'AES')</script>
  </bean>

  <route>
    <from uri="direct:encrypt"/>
    <marshal>
      <crypto algorithm="AES/CBC/PKCS5Padding" key="aesKey" inline="true" macAlgorithm="HmacSHA256"/>
    </marshal>
    <to uri="mock:encrypted"/>
    <unmarshal>
      <crypto algorithm="AES/CBC/PKCS5Padding" key="aesKey" inline="true" macAlgorithm="HmacSHA256"/>
    </unmarshal>
    <to uri="mock:decrypted"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: aesKey
      type: javax.crypto.SecretKey
      scriptLanguage: groovy
      script: "new javax.crypto.spec.SecretKeySpec('{{my.aes.key}}'.decodeBase64(), 'AES')"
- route:
    from:
      uri: direct:encrypt
      steps:
        - marshal:
            crypto:
              algorithm: AES/CBC/PKCS5Padding
              key: aesKey
              inline: true
              macAlgorithm: HmacSHA256
        - to:
            uri: mock:encrypted
        - unmarshal:
            crypto:
              algorithm: AES/CBC/PKCS5Padding
              key: aesKey
              inline: true
              macAlgorithm: HmacSHA256
        - to:
            uri: mock:decrypted
```

In XML and YAML the key is a bean that the data format refers to by name. Here a Groovy script makes it (this needs `camel-groovy`) from the property `my.aes.key`, which is the key in Base64. Make a key of 256 bits with:

```bash
openssl rand -base64 32
```

Keep the key out of the source code, for example in a [vault](../../../manual/security.md).

## Specifying the Encryption Algorithm

The `algorithm` is the name of a cipher in the Java Cryptography Extension (JCE), and the key must be a key for that cipher. The names are in the [Java Security Standard Algorithm Names](https://docs.oracle.com/en/java/javase/21/docs/specs/security/standard-names.html).

The GCM mode (`AES/GCM/NoPadding`) cannot be used with a vector per message, as the data format makes a vector for the CBC mode. Use the CBC mode, and leave `shouldAppendHMAC` on, so a changed message is rejected.

## Specifying an Initialization Vector

The CBC mode needs some random bytes to start with, the initialization vector (IV), and needs the same bytes to decrypt. The vector is not a secret, but it must be new for each message.

 
| Configuration | What happens |
| --- | --- |
| `inline=true` | Camel makes a random vector for each message and writes it in front of the encrypted data. `unmarshal` with `inline=true` reads it from there. **Use this.** |
| `inline=true` and `initVector` | The vector you give is used for all messages. Messages that start with the same text then start with the same encrypted data. |
| `initVector` | As above, but the vector is not in the message. The receiver must have the same `initVector`. |
| None of the two | `marshal` works, but the vector is lost, and `unmarshal` fails with the message _Parameters missing_. **The data cannot be decrypted any more.** |

Set a fixed `initVector`, a bean of the type `byte[]`, only when the other system demands it.

The data of `inline=true` starts with the length of the vector (4 bytes) and the vector. Another system that decrypts the message must read these first.

## Hashed Message Authentication Codes (HMAC)

Encryption hides the text, but does not show that somebody changed the encrypted data. For that Camel adds a message authentication code (HMAC). This is on by default (`shouldAppendHMAC=true`).

-   `marshal` calculates the HMAC of the plain text with the same key, and encrypts it together with the text.
    
-   `unmarshal` calculates it again and compares. When they are not the same, the exchange fails.
    

Set `macAlgorithm=HmacSHA256` on both sides, as in [Basic Usage](#_basic_usage). The default is `HmacSHA1`, for compatibility with data that is already encrypted. `HmacMD5` should not be used.

`shouldAppendHMAC` and `macAlgorithm` must be the same on both sides. Turn it off only when the other system does not know the HMAC, as changed messages are not detected then.

## Supplying Keys Dynamically

When using a Recipient list or similar EIP, the recipient of an exchange can vary dynamically. Using the same key across all recipients may neither be feasible nor desirable. It would be useful to be able to specify keys dynamically on a per-exchange basis. The exchange could then be dynamically enriched with the key of its target recipient before being processed by the data format. To facilitate this, the DataFormat allows for keys to be supplied dynamically via the message headers below

-   CryptoDataFormat.KEY "CamelCryptoKey"
    

**Java**

```java
CryptoDataFormat aes = new CryptoDataFormat("AES/CBC/PKCS5Padding", null);
aes.setInline(true);
aes.setMacAlgorithm("HmacSHA256");

// remove the key after use, so it is not sent on with the message
from("direct:key-in-header-encrypt")
    .marshal(aes)
    .removeHeader(CryptoDataFormat.KEY)
    .to("mock:encrypted");

from("direct:key-in-header-decrypt")
    .unmarshal(aes)
    .removeHeader(CryptoDataFormat.KEY)
    .to("mock:decrypted");
```

**XML**

```xml
<camel>
  <route>
    <from uri="direct:key-in-header-encrypt"/>
    <marshal>
      <crypto algorithm="AES/CBC/PKCS5Padding" inline="true" macAlgorithm="HmacSHA256"/>
    </marshal>
    <!-- remove the key after use, so it is not sent on with the message -->
    <removeHeader name="CamelCryptoKey"/>
    <to uri="mock:encrypted"/>
  </route>
  <route>
    <from uri="direct:key-in-header-decrypt"/>
    <unmarshal>
      <crypto algorithm="AES/CBC/PKCS5Padding" inline="true" macAlgorithm="HmacSHA256"/>
    </unmarshal>
    <removeHeader name="CamelCryptoKey"/>
    <to uri="mock:decrypted"/>
  </route>
</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:key-in-header-encrypt
      steps:
        - marshal:
            crypto:
              algorithm: AES/CBC/PKCS5Padding
              inline: true
              macAlgorithm: HmacSHA256
        # remove the key after use, so it is not sent on with the message
        - removeHeader:
            name: CamelCryptoKey
        - to:
            uri: mock:encrypted
- route:
    from:
      uri: direct:key-in-header-decrypt
      steps:
        - unmarshal:
            crypto:
              algorithm: AES/CBC/PKCS5Padding
              inline: true
              macAlgorithm: HmacSHA256
        - removeHeader:
            name: CamelCryptoKey
        - to:
            uri: mock:decrypted
```