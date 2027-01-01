# MINA SFTP - Security

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to MINA SFTP Component](../mina-sftp-component.md)

How to be sure that you talk to the right server, and which algorithms to use.

## The Key of the Server

By default, `strictHostKeyChecking` is `no`, and Camel accepts every server. Set it to `yes`, and give Camel a file with the keys of your servers:

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&strictHostKeyChecking=yes"
        + "&knownHostsFile=/etc/camel/known_hosts")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;strictHostKeyChecking=yes&amp;knownHostsFile=/etc/camel/known_hosts"/>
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
        strictHostKeyChecking: yes
        knownHostsFile: /etc/camel/known_hosts
      steps:
        - to:
            uri: file:inbox
```

Camel takes the first of these that you have set:

1.  `knownHosts`, a bean with the bytes of the file
    
2.  `knownHostsUri`, such as `classpath:ssh/known_hosts`
    
3.  `knownHostsFile`
    
4.  The file `~/.ssh/known_hosts` of the user who runs the application. Turn this off with `useUserKnownHostsFile=false`
    

For a port other than 22, the line in the file must start with the host in brackets and the port, as `ssh-keyscan -p` writes it:

```
[sftp.example.com]:2222 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...
```

When the key is not the right one, the connection fails with `Server key did not validate`.

### While You Develop

With `autoCreateKnownHostsFile=true` and a `knownHostsFile`, Camel trusts a new server the first time, and saves its key. Do not use it in production.

### Servers With a Certificate

When your servers have certificates, put the key of your certificate authority into `known_hosts`, once for all servers:

```
@cert-authority *.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...
```

When the certificate is not valid, the connection fails, even if the file has a line with the key of this server too.

### Your Own Check

_Java-only: accept only the key with this fingerprint_

```java
import org.apache.camel.BindToRegistry;
import org.apache.sshd.client.keyverifier.ServerKeyVerifier;
import org.apache.sshd.common.config.keys.KeyUtils;

public class ServerCheck {

    @BindToRegistry
    public ServerKeyVerifier onlyOurServer() {
        return (session, address, key) -> KeyUtils
                .getFingerPrint(key)
                .equals("SHA256:tMNSf+WbUEgnOdgm7SX03yPH2l2lZfwo4eWnJQ1abEQ");
    }
}
```

Use it with `serverKeyVerifier=#onlyOurServer`. Camel then ignores all other options about the key of the server.

## Algorithms

You need to set nothing here: the two sides choose the best algorithm that both know. Set a list when your company has rules for it, or when the server is old. Your list **replaces** the one of the library:

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&ciphers=aes256-gcm@openssh.com,aes256-ctr"
        + "&keyExchangeProtocols=mlkem768x25519-sha256,ecdh-sha2-nistp256"
        + "&serverHostKeys=ssh-ed25519,rsa-sha2-512")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;ciphers=aes256-gcm@openssh.com,aes256-ctr&amp;keyExchangeProtocols=mlkem768x25519-sha256,ecdh-sha2-nistp256&amp;serverHostKeys=ssh-ed25519,rsa-sha2-512"/>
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
        ciphers: "aes256-gcm@openssh.com,aes256-ctr"
        keyExchangeProtocols: "mlkem768x25519-sha256,ecdh-sha2-nistp256"
        serverHostKeys: "ssh-ed25519,rsa-sha2-512"
      steps:
        - to:
            uri: file:inbox
```

The first one of the list that the server knows is used. With a wrong name, the connection fails, and the message has all names that work.

  
| Option | Good ones | Only for old servers |
| --- | --- | --- |
| `ciphers` | `aes256-gcm@openssh.com`, `aes128-gcm@openssh.com`, `chacha20-poly1305@openssh.com`, `aes256-ctr`, `aes128-ctr` | All that end with `-cbc` |
| `keyExchangeProtocols` | `mlkem768x25519-sha256`, `curve25519-sha256`, `ecdh-sha2-nistp256`, `diffie-hellman-group16-sha512` | All that end with `-sha1` |
| `serverHostKeys` | `ssh-ed25519`, `rsa-sha2-512`, `rsa-sha2-256`, `ecdsa-sha2-nistp256` | `ssh-rsa`, `ssh-dss` |

For FIPS, do not use the ones with `25519` or `chacha20`.

## Safe From Quantum Computers

You need to do nothing. Camel offers the server a key exchange that a quantum computer cannot break later (ML-KEM), and OpenSSH 9.9 and later takes it. OpenSSH 9.0 to 9.8 takes another one, `sntrup761x25519-sha512@openssh.com`.

But a list in `keyExchangeProtocols` replaces this. So look at a list that was made before Camel 4.24. To allow **only** these, and to fail with all other servers:

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&keyExchangeProtocols=mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;keyExchangeProtocols=mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com"/>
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
        keyExchangeProtocols: "mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com"
      steps:
        - to:
            uri: file:inbox
```

For this, `camel-mina-sftp` brings the library Bouncy Castle. Apache MINA SSHD then uses it for all its work with keys, and not the one of Java. When you have rules for this, such as FIPS, turn it off with the system property `org.apache.sshd.security.provider.BC.enabled=false`.