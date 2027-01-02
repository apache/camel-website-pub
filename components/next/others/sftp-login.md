# SFTP - Login and Encryption

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to SFTP Component](../sftp-component.md)

How Camel knows that it talks to the right server, how it logs in, and what to do with old servers.

## The Key of the Server

Each server has a key. With `strictHostKeyChecking=yes`, Camel only connects when it knows this key. It looks for it here:

 
| Option | Where the keys are |
| --- | --- |
| `knownHostsFile` | In this file |
| `knownHostsUri` | In this resource, such as `classpath:known_hosts` or `file:/etc/camel/known_hosts` |
| `knownHosts` | In a `byte[]`, such as `#bean:myHosts` |
| None of these | In the file `.ssh/known_hosts` of the user that runs your application. In a container, there is mostly none |

Set it once for all endpoints, as on the [first page](../sftp-component.md#_check_the_server_first), or on one endpoint:

**Java**

```java
from("sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&strictHostKeyChecking=yes"
        + "&knownHostsUri=classpath:known_hosts")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;strictHostKeyChecking=yes&amp;knownHostsUri=classpath:known_hosts"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: sftp:shop@sftp.example.com/orders
      parameters:
        privateKeyFile: /etc/camel/id_ed25519
        strictHostKeyChecking: yes
        knownHostsUri: classpath:known_hosts
      steps:
        - to:
            uri: file:inbox
```

-   In YAML, write `yes` in quotes. Without them, it is not text.
    
-   When the port is not 22, a line in the file starts with the port too, such as `[sftp.example.com]:2222`. The command `ssh-keyscan -p 2222 sftp.example.com` writes it in the right way.
    

With `strictHostKeyChecking=no`, which is the default, Camel accepts any key. It logs `Permanently added ... to the list of known hosts`, and also writes the key to the file `.ssh/known_hosts` of the user, when there is one. Set `useUserKnownHostsFile=false` to leave this file alone.

## Your Key

Set one of these options:

 
| Option | Where your key is |
| --- | --- |
| `privateKeyFile` | In this file |
| `privateKeyUri` | In this resource, such as `classpath:id_ed25519` or `file:/etc/camel/id_ed25519` |
| `privateKey` | In a `byte[]`, such as `#bean:myKey` |
| `keyPair` | In a `java.security.KeyPair`, such as `#bean:myKeyPair` |

When the key has a password of its own, set `privateKeyPassphrase`, such as `privateKeyPassphrase=RAW(secret)`.

A key has several lines, and it must keep them. In an environment variable or in one line of a properties file, the line breaks often get lost. Then the login fails with `invalid privatekey`. So keep the key in a file. With Kubernetes, mount the `Secret` as a file.

## Certificates

In larger companies, the server often does not know the key of each user. Instead, an authority such as HashiCorp Vault signs your key, and the server trusts all keys that are signed. Set the signed certificate next to your key:

**Java**

```java
from("sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/user_key"
        + "&certFile=/etc/camel/user_key-cert.pub")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/user_key&amp;certFile=/etc/camel/user_key-cert.pub"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: sftp:shop@sftp.example.com/orders
      parameters:
        privateKeyFile: /etc/camel/user_key
        certFile: /etc/camel/user_key-cert.pub
      steps:
        - to:
            uri: file:inbox
```

The certificate can also come from a resource (`certUri`) or from a `byte[]` (`certBytes`).

Camel allows the type of your certificate by itself, also an old one such as `ssh-rsa-cert-v01@openssh.com`. With `caSignatureAlgorithms`, you choose which signatures of the authority are fine.

## Key or Password

When you have both, `preferredAuthentications` says what Camel tries, and in which order:

**Java**

```java
from("sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&password=RAW({{sftp.password}})"
        + "&preferredAuthentications=publickey,password")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;password=RAW({{sftp.password}})&amp;preferredAuthentications=publickey,password"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: sftp:shop@sftp.example.com/orders
      parameters:
        privateKeyFile: /etc/camel/id_ed25519
        password: "RAW({{sftp.password}})"
        preferredAuthentications: "publickey,password"
      steps:
        - to:
            uri: file:inbox
```

The methods are `publickey`, `password`, `keyboard-interactive` and `gssapi-with-mic`. Camel does not try a method that is not in your list.

## Old Servers

Algorithms that are not safe any more are off, such as all that use SHA-1. An old server may have no others. Then you see `Algorithm negotiation fail` in the log, with the lists of both sides. Add what the server needs:

  
| Option | For | Name in the log |
| --- | --- | --- |
| `serverHostKeys` | The key of the server | `server_host_key` |
| `keyExchangeProtocols` | The key exchange | `kex` |
| `ciphers` | The encryption | `cipher.c2s`, `cipher.s2c` |
| `publicKeyAcceptedAlgorithms` | The signature of your key. Here, you see `Auth cancel` and not the message above |  |

Each option **replaces** the list of Camel, so write the good ones too, and put them first. This is for a server with an RSA key that only knows the old signatures:

```text
serverHostKeys=rsa-sha2-512,rsa-sha2-256,ssh-rsa
publicKeyAcceptedAlgorithms=rsa-sha2-512,rsa-sha2-256,ssh-rsa
```

These options are for one endpoint. In Java, `JSch.setConfig` changes the lists for the whole application. Better ask the owner of the server for an update, as these algorithms are off for a reason.

## Safe From Quantum Computers

Somebody can record your traffic today, and read it when there are quantum computers. Against this, Camel uses the key exchange `mlkem768x25519-sha256`, when the server has it too. There is nothing to set.

-   **An OpenSSH server before 9.9** does not have it, but it has `sntrup761x25519-sha512@openssh.com`. Camel does not use this one by default.
    
-   **To be sure**, allow only these two. Then the connection fails when the server has none of them:
    
    ```text
    keyExchangeProtocols=mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com
    ```
    
-   **When you have set `keyExchangeProtocols` before**, for an old server, add these two at the start. Your list replaces the one of Camel.
    

The [SSH](../ssh-component.md) component has the same with its option `kex`.