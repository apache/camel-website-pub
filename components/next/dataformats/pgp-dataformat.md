# PGP (Pretty Good Privacy Cryptographic)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The PGP Data Format integrates the Java Cryptographic Extension into Camel, allowing simple and flexible encryption and decryption of messages using Camel’s familiar marshal and unmarshal formatting mechanism. It assumes marshalling to mean encryption to ciphertext and unmarshalling to mean decryption back to the original plaintext.

PGP uses public-key encryption: the message is encrypted with a random session key and a symmetric cipher, and the session key is encrypted with the public key of each recipient, so only the holder of a matching private key can decrypt the message. Optionally the message is signed with the private key of the sender and the signature is verified with the public key of the sender.

When decrypting, the message must be integrity protected by default (`requireIntegrityProtection`). Both a symmetrically encrypted integrity protected data packet and an AEAD encrypted packet, such as the OCB encrypted data packet that GnuPG 2.4 and later writes, are integrity protected.

-   **Category**: Security
-   **Use it as**: `pgp` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.9
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/crypto-pgp.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/crypto-pgp.md) (JVM and native)
-   **Secrets**: [`password`](#_dataformat_option_password), [`signaturePassword`](#_dataformat_option_signaturePassword)  
    Keep them in [property placeholders](../../../manual/using-propertyplaceholder.md) or a [vault](../../../manual/security.md#_configuration_security_using_vaults)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-crypto-pgp</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-crypto-pgp-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-crypto-pgp</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-crypto-pgp` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (15) | [Message Body](#_generated_body)

## PGPDataFormat Options

The PGP (Pretty Good Privacy Cryptographic) dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **keyUserid** (common) |  | `String` | The user ID of the key in the PGP keyring used during encryption. Can also be only a part of a user ID. |
| **signatureKeyUserid** (common) |  | `String` | User ID of the key in the PGP keyring used for signing (during encryption) or signature verification (during decryption). If no User ID is set for the signature verification, then any public key of the public keyring can be used. |
| **password** (common) |  | `String` | Password used when opening the private key (not used for encryption). |
| **signaturePassword** (common) |  | `String` | Password used when opening the private key used for signing (during encryption). |
| **keyFileName** (common) |  | `String` | Filename of the keyring; must be accessible as a classpath resource (but you can specify a location in the file system by using the file: prefix). |
| **signatureKeyFileName** (common) |  | `String` | Filename of the keyring to use for signing (during encryption) or for signature verification (during decryption); must be accessible as a classpath resource (but you can specify a location in the file system by using the file: prefix). |
| **signatureKeyRing** (common) |  | `String` | Keyring used for signing/verifying as byte array. You cannot set the signatureKeyFileName and signatureKeyRing at the same time. |
| **armored** (common) | `false` | `Boolean` | This option will cause PGP to base64 encode the encrypted text, making it available for copy/paste, etc. |
| **integrity** (common) | `true` | `Boolean` | Adds an integrity check/sign into the encryption file. |
| **provider** (common) |  | `String` | Java Cryptography Extension (JCE) provider, default is Bouncy Castle (BC). Alternatively you can use, for example, the IAIK JCE provider. The Sun JCE provider does not work. |
| **algorithm** (common) | `9` | `Integer` | Symmetric key encryption algorithm; possible values are defined in org.bouncycastle.bcpg.SymmetricKeyAlgorithmTags; for example 9 (= AES\_256), 8 (= AES\_192), 7 (= AES\_128), 3 (= CAST5). Only relevant for encrypting. |
| **compressionAlgorithm** (common) |  | `Integer` | Compression algorithm; possible values are defined in org.bouncycastle.bcpg.CompressionAlgorithmTags. Only relevant for encrypting. |
| **hashAlgorithm** (common) | `8` | `Integer` | Signature hash algorithm; possible values are defined in org.bouncycastle.bcpg.HashAlgorithmTags; for example 8 (= SHA256), 9 (= SHA384), 10 (= SHA512), 11 (= SHA224), 2 (= SHA1). Only relevant for signing. |
| **signatureVerificationOption** (common) |  | `String` | Controls the behavior for verifying the signature during unmarshaling. Possible values: optional, required, ignore, no\_signature\_allowed. optional verifies the signatures when there are any, required fails without a signature, ignore skips the verification, and no\_signature\_allowed fails when the message is signed. |
| **requireIntegrityProtection** (common) | `true` | `Boolean` | Whether a message must be integrity protected in order to be decrypted. The legacy symmetrically encrypted data packet carries no modification detection code, and the packet type is chosen by whoever produced the message, so accepting it lets the sender decide whether the integrity check applies. Set to false only to interoperate with a sender that still emits the legacy packet. |

## Message Body

The message body at each side of the PGP (Pretty Good Privacy Cryptographic) data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream` or `file` | The data to encrypt: text in the charset of the exchange, bytes, a stream or a file. |
| **Marshal output** | `stream` | The PGP message in the stream cache, or a byte array when stream caching is off: binary, or ASCII armored text when armored is true. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file` | A PGP message, binary or ASCII armored: the armor is detected, whatever armored is set to. |
| **Unmarshal output** | `stream` | The decrypted data in the stream cache, or a byte array when stream caching is off. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## PGPDataFormat Message Headers

You can override the PGPDataFormat options by applying the below headers into messages dynamically.

  
| Name | Type | Description |
| --- | --- | --- |
| `CamelPGPDataFormatKeyFileName` | `String` | filename of the keyring; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatEncryptionKeyRing` | `byte[]` | the encryption keyring; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatKeyUserid` | `String` | the User ID of the key in the PGP keyring; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatKeyUserids` | `List<String>` | the User IDs of the key in the PGP keyring; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatKeyPassword` | `String` | password used when opening the private key; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatSignatureKeyFileName` | `String` | filename of the signature keyring; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatSignatureKeyRing` | `byte[]` | the signature keyring; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatSignatureKeyUserid` | `String` | the User ID of the signature key in the PGP keyring; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatSignatureKeyUserids` | `List<String>` | the User IDs of the signature keys in the PGP keyring; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatSignatureKeyPassword` | `String` | password used when opening the signature private key; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatEncryptionAlgorithm` | `int` | symmetric key encryption algorithm; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatSignatureHashAlgorithm` | `int` | signature hash algorithm; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatCompressionAlgorithm` | `int` | compression algorithm; will override existing setting directly on the PGPDataFormat. |
| `CamelPGPDataFormatNumberOfEncryptionKeys` | `Integer` | number of public keys used for encrypting the symmetric key, set by PGPDataFormat during the encryption process |
| `CamelPGPDataFormatNumberOfSigningKeys` | `Integer` | number of private keys used for creating signatures, set by PGPDataFormat during the signing process |

## Encrypting with PGPDataFormat

In this example Alice sends a file to Bob. She encrypts it, so that only Bob can read it, and signs it, so that Bob knows that it is from her. The data format uses the [Bouncy Castle](https://www.bouncycastle.org/) libraries.

  
|  | Alice: `marshal` | Bob: `unmarshal` |
| --- | --- | --- |
| Encryption | The public key of Bob: `keyFileName`, `keyUserid` | The private key of Bob: `keyFileName`, `password` |
| Signature | The private key of Alice: `signatureKeyFileName`, `signatureKeyUserid`, `signaturePassword` | The public key of Alice: `signatureKeyFileName`, `signatureKeyUserid` |

**Java**

```java
from("direct:pgp-encrypt")
    .marshal(dataFormat().pgp()
        .keyFileName("file:pubring.gpg").keyUserid("bob@example.com")
        .signatureKeyFileName("file:alice-secret.gpg").signatureKeyUserid("alice@example.com")
        .signaturePassword("{{alice.password}}")
        .end());

from("direct:pgp-decrypt")
    .unmarshal(dataFormat().pgp()
        .keyFileName("file:bob-secret.gpg").password("{{bob.password}}")
        .signatureKeyFileName("file:pubring.gpg").signatureKeyUserid("alice@example.com")
        .signatureVerificationOption("required")
        .end());
```

**XML**

```xml
<camel>
  <route>
    <from uri="direct:pgp-encrypt"/>
    <marshal>
      <pgp keyFileName="file:pubring.gpg" keyUserid="bob@example.com"
           signatureKeyFileName="file:alice-secret.gpg" signatureKeyUserid="alice@example.com"
           signaturePassword="{{alice.password}}"/>
    </marshal>
  </route>
  <route>
    <from uri="direct:pgp-decrypt"/>
    <unmarshal>
      <pgp keyFileName="file:bob-secret.gpg" password="{{bob.password}}"
           signatureKeyFileName="file:pubring.gpg" signatureKeyUserid="alice@example.com"
           signatureVerificationOption="required"/>
    </unmarshal>
  </route>
</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:pgp-encrypt
      steps:
        - marshal:
            pgp:
              keyFileName: "file:pubring.gpg"
              keyUserid: "bob@example.com"
              signatureKeyFileName: "file:alice-secret.gpg"
              signatureKeyUserid: "alice@example.com"
              signaturePassword: "{{alice.password}}"
- route:
    from:
      uri: direct:pgp-decrypt
      steps:
        - unmarshal:
            pgp:
              keyFileName: "file:bob-secret.gpg"
              password: "{{bob.password}}"
              signatureKeyFileName: "file:pubring.gpg"
              signatureKeyUserid: "alice@example.com"
              signatureVerificationOption: required
```

Without the `signature...` options on `marshal` the message is encrypted, but not signed. The header `CamelPGPDataFormatNumberOfSigningKeys` has the number of signatures that were made.

> **Warning**
> By default `unmarshal` accepts a message without a signature. Set `signatureVerificationOption` to `required` when the sender must be known. Everybody who has the public key can encrypt a message.

 
| `signatureVerificationOption` | What `unmarshal` does |
| --- | --- |
| `optional` (default) | Verifies the signature when there is one, and accepts a message without a signature |
| `required` | Fails when there is no signature, or when none of the signatures can be verified |
| `ignore` | Does not verify signatures |
| `no_signature_allowed` | Fails when the message has a signature |

### Working with the previous example

-   `pubring.gpg`, a keyring with the public keys of Alice and Bob
    
-   `alice-secret.gpg` and `bob-secret.gpg`, each with a private key. Only its owner has it.
    
-   The password of each private key, here as [property placeholders](../../../manual/using-propertyplaceholder.md)
    

The data format encrypts with public keys only. When decrypting, it accepts only messages encrypted for a public key. A message encrypted with a passphrase only (`gpg --symmetric`) fails with an `IllegalArgumentException` that says the message body has an invalid format.

### Managing your keyring

To manage the keyring, I use the command line tools, I find this to be the simplest approach to managing the keys. There are also Java libraries available from [http://www.bouncycastle.org/java.html](http://www.bouncycastle.org/java.html) if you would prefer to do it that way.

Install the command line utilities on linux

```bash
apt-get install gnupg
```

Create your keyring, entering a secure password

```bash
gpg --gen-key
```

If you need to import someone else’s public key so that you can encrypt a file for them.

```bash
gpg --import <filename.key
```

If you are using GnuPG versions prior to 2.1, the key formats are stored in different files that can be used, for example. You can check if the required files exist by running the following command:

```bash
ls -l ~/.gnupg/pubring.gpg ~/.gnupg/secring.gpg
```

However, starting from GnuPG 2.1, the key formats were changed to improve efficiency and flexibility. Unfortunately, these new formats cannot be directly used with the Bouncy Castle libraries, which are used to implement the PGP data format. For more details about the changes to the key formats, you can refer to the [GnuPG FAQ](https://gnupg.org/faq/whats-new-in-2.1.html).

In the newer GnuPG versions, the `pubring.gpg` file is replaced with a keybox file named `pubring.kbx`. Additionally, the `secring.gpg` file is replaced with several files with a `.key` extension located in the `~/.gnupg/private-keys-v1.d` directory.

To export the keys to the older format that can be used with PGP data format, you can execute the following commands:

```bash
gpg --export > pubring.gpg
gpg --export-secret-keys alice@example.com > alice-secret.gpg
```

## PGP Decrypting/Verifying of Messages Encrypted/Signed by Different Private/Public Keys

A PGP Data Formatter can decrypt/verify messages which have been encrypted by different public keys or signed by different private keys. Provide the corresponding private keys in the secret keyring, the corresponding public keys in the public keyring, and the passphrases in the passphrase accessor.

_Java-only: programmatic PGPDataFormat with passphrase accessor and multiple keyrings_

```java
Map<String, String> userId2Passphrase = new HashMap<String, String>(2);
// add passphrases of several private keys whose corresponding public keys have been used to encrypt the messages
userId2Passphrase.put("UserIdOfKey1","passphrase1"); // you must specify the exact User ID!
userId2Passphrase.put("UserIdOfKey2","passphrase2");
PGPPassphraseAccessor passphraseAccessor = new DefaultPGPPassphraseAccessor(userId2Passphrase);

PGPDataFormat pgpVerifyAndDecrypt = new PGPDataFormat();
pgpVerifyAndDecrypt.setPassphraseAccessor(passphraseAccessor);
// the method getSecKeyRing() provides the secret keyring as a byte array containing the private keys
pgpVerifyAndDecrypt.setEncryptionKeyRing(getSecKeyRing()); // alternatively, you can use setKeyFileName(keyfileName)
// the method getPublicKeyRing() provides the public keyring as a byte array containing the public keys
pgpVerifyAndDecrypt.setSignatureKeyRing(getPublicKeyRing());  // alternatively, you can use setSignatureKeyFileName(signatureKeyFileName)
// it is not necessary to specify the encryption or signer User Id

from("direct:start")
         ...
        .unmarshal(pgpVerifyAndDecrypt) // can decrypt/verify messages encrypted/signed by different private/public keys
        ...
```

-   The functionality is especially useful to support the key exchange. If you want to exchange the private key for decrypting, you can accept for a period of time messages which are either encrypted with the old or new corresponding public key. Or if the sender wants to exchange his signer private key, you can accept for a period of time, the old or new signer key.
    
-   Technical background: The PGP encrypted data contains a Key ID of the public key which was used to encrypt the data. This Key ID can be used to locate the private key in the secret keyring to decrypt the data. The same mechanism is also used to locate the public key for verifying a signature. Therefore, you no longer must specify User IDs for the unmarshalling.
    

## Restricting the Signer Identities during PGP Signature Verification

If you verify a signature, you not only want to verify the correctness of the signature, but you also want to check that the signature comes from a certain identity or a specific set of identities. Therefore, it is possible to restrict the number of public keys from the public keyring which can be used for the verification of a signature.

**Signature User IDs**

_Java-only: programmatic PGPDataFormat restricting signer identities for verification_

```java
// specify the User IDs of the expected signer identities
 List<String> expectedSigUserIds = new ArrayList<String>();
 expectedSigUserIds.add("Trusted company1");
 expectedSigUserIds.add("Trusted company2");

 PGPDataFormat pgpVerifyWithSpecificKeysAndDecrypt = new PGPDataFormat();
 pgpVerifyWithSpecificKeysAndDecrypt.setPassword("my password"); // for decrypting with private key
 pgpVerifyWithSpecificKeysAndDecrypt.setKeyFileName(keyfileName);
 pgpVerifyWithSpecificKeysAndDecrypt.setSignatureKeyFileName(signatureKeyFileName);
 pgpVerifyWithSpecificKeysAndDecrypt.setSignatureVerificationOption("required"); // otherwise a message without a signature is accepted
 pgpVerifyWithSpecificKeysAndDecrypt.setSignatureKeyUserids(expectedSigUserIds); // if you have only one signer identity, then you can also use setSignatureKeyUserid("expected Signer")

from("direct:start")
         ...
        .unmarshal(pgpVerifyWithSpecificKeysAndDecrypt)
        ...
```

-   Set `signatureVerificationOption` to `required`. The default also accepts a message without any signature.
    
-   If the PGP content has several signatures, the verification is successful as soon as one signature can be verified.
    
-   If you do not want to restrict the signer identities for verification, then do not specify the signature key User IDs. In this case, all public keys in the public keyring are taken into account.
    

## Several Signatures in One PGP Data Format

The PGP specification allows that one PGP data format can contain several signatures from different keys. To create such PGP content, give signature User IDs that relate to several private keys in the secret keyring.

**Several Signatures**

_Java-only: programmatic PGPDataFormat with multiple signer keys_

```java
 PGPDataFormat pgpSignAndEncryptSeveralSignerKeys = new PGPDataFormat();
 pgpSignAndEncryptSeveralSignerKeys.setKeyUserid(keyUserid); // for encrypting, you can also use setKeyUserids if you want to encrypt with several keys
 pgpSignAndEncryptSeveralSignerKeys.setKeyFileName(keyfileName);
 pgpSignAndEncryptSeveralSignerKeys.setSignatureKeyFileName(signatureKeyFileName);
 pgpSignAndEncryptSeveralSignerKeys.setSignaturePassword("sdude"); // here we assume that all private keys have the same password, if this is not the case, then you can use setPassphraseAccessor

 List<String> signerUserIds = new ArrayList<String>();
 signerUserIds.add("company old key");
 signerUserIds.add("company new key");
 pgpSignAndEncryptSeveralSignerKeys.setSignatureKeyUserids(signerUserIds);

from("direct:start")
         ...
        .marshal(pgpSignAndEncryptSeveralSignerKeys)
        ...
```

## Support for Sub-Keys and Key Flags in PGP Data Format Marshaller

An [OpenPGP V4 key](https://tools.ietf.org/html/rfc4880#section-12.1) can have a primary key and sub-keys. The usage of the keys is indicated by the so-called [Key Flags](https://tools.ietf.org/html/rfc4880#section-5.2.3.21). For example, you can have a primary key with two sub-keys; the primary key shall only be used for certifying other keys (Key Flag 0x01), the first sub-key shall only be used for signing (Key Flag 0x02), and the second sub-key shall only be used for encryption (Key Flag 0x04 or 0x08). The PGP Data Format marshaler takes into account these Key Flags of the primary key and sub-keys in order to determine the right key for signing and encryption. This is necessary because the primary key and its sub-keys have the same User IDs.

## Support for Custom Key Accessors

You can implement custom key accessors for encryption/signing. The above PGPDataFormat class selects in a certain predefined way the keys which should be used for signing/encryption or verifying/decryption. If you have special requirements for how your keys should be selected, you should use the [PGPKeyAccessDataFormat](https://github.com/apache/camel/blob/main/components/camel-crypto-pgp/src/main/java/org/apache/camel/converter/crypto/PGPKeyAccessDataFormat.java) class instead and implement the interfaces [PGPPublicKeyAccessor](https://github.com/apache/camel/blob/main/components/camel-crypto-pgp/src/main/java/org/apache/camel/converter/crypto/PGPPublicKeyAccessor.java) and [PGPSecretKeyAccessor](https://github.com/apache/camel/blob/main/components/camel-crypto-pgp/src/main/java/org/apache/camel/converter/crypto/PGPSecretKeyAccessor.java) as beans. There are default implementations [DefaultPGPPublicKeyAccessor](https://github.com/apache/camel/blob/main/components/camel-crypto-pgp/src/main/java/org/apache/camel/converter/crypto/DefaultPGPPublicKeyAccessor.java) and [DefaultPGPSecretKeyAccessor](https://github.com/apache/camel/blob/main/components/camel-crypto-pgp/src/main/java/org/apache/camel/converter/crypto/DefaultPGPSecretKeyAccessor.java) which cache the keys, so that not every time the keyring is parsed when the processor is called.

PGPKeyAccessDataFormat has the same options as PGPDataFormat except password, keyFileName, encryptionKeyRing, signaturePassword, signatureKeyFileName, and signatureKeyRing.