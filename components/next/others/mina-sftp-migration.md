# MINA SFTP - Change from SFTP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to MINA SFTP Component](../mina-sftp-component.md)

What to look at when you change a route from `sftp:` to `mina-sftp:`. Often, it is only the name.

## Step by Step

1.  Use `camel-mina-sftp` in place of `camel-ftp`, if you have no other FTP endpoints.
    
2.  Write `mina-sftp:` in place of `sftp:` in your routes.
    
3.  Move options such as `camel.component.sftp.strict-host-key-checking` from `application.properties` to **each** endpoint. This component only has them there. Otherwise, the key of the server is no longer checked.
    
4.  Look at [What Is Different](#_behavioral_differences).
    
5.  Remove the options that do nothing any more: `jschLoggingLevel`, `serverMessageLoggingLevel` and `existDirCheckUsingLs`.
    
6.  Test the login, and the check of the server key.
    

Stay with `sftp:` when you need one of these:

-   a proxy (`proxy`)
    
-   a login with Kerberos (GSSAPI)
    

## What Is Different

  
|  | `mina-sftp` | `sftp` |
| --- | --- | --- |
| A line in `known_hosts` without a port | Only for port 22. For another port, write `[host]:2222`, as OpenSSH does | For all ports |
| `serverAliveCountMax=0` | Sends the messages, and never gives up | Sends no messages |
| `compression` | Works without another library. The number only turns it on | The number is the level, from 1 to 9 |
| Algorithms | The names are checked before the connection. The message has all names that work | An unknown name fails while connecting |
| Your own check of the server key | `serverKeyVerifier` | Not there |
| `jschLoggingLevel`, `serverMessageLoggingLevel`, `existDirCheckUsingLs` | Do nothing, and log a `WARN` | For the JSch library |

## The Log of the Library

Set the level in `application.properties`, with the Camel CLI or on Spring Boot:

```properties
logging.level.org.apache.sshd = DEBUG
```

This is a lot of text. Use a part of it when you know what you look for:

 
| Logger | What it logs |
| --- | --- |
| `org.apache.sshd.client` | The connection |
| `org.apache.sshd.client.auth` | The login |
| `org.apache.sshd.client.keyverifier` | The check of the server key |
| `org.apache.sshd.sftp` | The files |