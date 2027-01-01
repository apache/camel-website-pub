# Mail

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since0.2.0 Native since0.2.0

Send and receive emails using imap, pop3 and smtp protocols. Marshal Camel messages with attachments into MIME-Multipart messages and back.

## What’s inside

-   [IMAP component](../../../../components/4.18.x/mail-component.md), URI syntax: `imap:host:port`
    
-   [IMAPS (Secure) component](../../../../components/4.18.x/mail-component.md), URI syntax: `imaps:host:port`
    
-   [MIME Multipart data format](../../../../components/4.18.x/dataformats/mimeMultipart-dataformat.md)
    
-   [POP3 component](../../../../components/4.18.x/mail-component.md), URI syntax: `pop3:host:port`
    
-   [POP3S component](../../../../components/4.18.x/mail-component.md), URI syntax: `pop3s:host:port`
    
-   [SMTP component](../../../../components/4.18.x/mail-component.md), URI syntax: `smtp:host:port`
    
-   [SMTPS component](../../../../components/4.18.x/mail-component.md), URI syntax: `smtps:host:port`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-mail)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mail</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.