# MINA SFTP - Login

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to MINA SFTP Component](../mina-sftp-component.md)

How to log in with a password, a key, or a key with a certificate.

## A Password

Put the password into a property, and not into the route. `RAW(...)` keeps characters such as a plus sign and `&`:

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders?password=RAW({{sftp.password}})")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?password=RAW({{sftp.password}})"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina-sftp:shop@sftp.example.com/orders
      parameters:
        password: "RAW({{sftp.password}})"
      steps:
        - to:
            uri: file:inbox
```

## A Key

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&privateKeyPassphrase=RAW({{key.password}})")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;privateKeyPassphrase=RAW({{key.password}})"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina-sftp:shop@sftp.example.com/orders
      parameters:
        privateKeyFile: /etc/camel/id_ed25519
        privateKeyPassphrase: "RAW({{key.password}})"
      steps:
        - to:
            uri: file:inbox
```

Leave out `privateKeyPassphrase` when the key has no password.

 
| Option | Where the key is |
| --- | --- |
| `privateKeyFile` | In a file |
| `privateKeyUri` | In a file, or in your application: `privateKeyUri=classpath:keys/id_ed25519` |
| `privateKey` | In a bean with the bytes of the key, such as from a vault: `privateKey=#sftpKey` |
| `keyPair` | In a bean of the type `java.security.KeyPair`: `keyPair=#sftpKeyPair` |

The key can be RSA, ECDSA or Ed25519, in the format of OpenSSH or as PEM.

## A Certificate

With a certificate of OpenSSH, the server does not need to know each key. It trusts all keys that your certificate authority (CA) has signed. You need the key **and** the certificate:

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/user_key"
        + "&certFile=/etc/camel/user_key-cert.pub")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/user_key&amp;certFile=/etc/camel/user_key-cert.pub"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina-sftp:shop@sftp.example.com/orders
      parameters:
        privateKeyFile: /etc/camel/user_key
        certFile: /etc/camel/user_key-cert.pub
      steps:
        - to:
            uri: file:inbox
```

As for the key, the certificate can be in your application (`certUri=classpath:keys/user_key-cert.pub`), or in a bean with its bytes (`certBytes=#sftpCert`).

Camel checks the certificate before it connects. It must be one for users and not for servers, it must be valid today, and it must belong to the key. You make one with `ssh-keygen -s`.

## Key or Password First

When an endpoint has both, Camel tries the key first, and then the password. Change this with `preferredAuthentications`:

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&password=RAW({{sftp.password}})"
        + "&preferredAuthentications=password,publickey")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;password=RAW({{sftp.password}})&amp;preferredAuthentications=password,publickey"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina-sftp:shop@sftp.example.com/orders
      parameters:
        privateKeyFile: /etc/camel/id_ed25519
        password: "RAW({{sftp.password}})"
        preferredAuthentications: "password,publickey"
      steps:
        - to:
            uri: file:inbox
```

For a server that asks for the password as a question, use `keyboard-interactive`.

With `publicKeyAcceptedAlgorithms`, you say which signatures may be used for the login, such as `ssh-ed25519,rsa-sha2-512`. Most applications do not need it.