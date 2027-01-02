# LDIF

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Add, change and delete entries in a directory server, such as OpenLDAP or Active Directory. LDIF is the text format of LDAP for this.

To search, use [LDAP](ldap-component.md).

-   **Category**: Database, Security
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.20
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ldif.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ldif.md) (JVM only)
-   **Run it locally**: `camel infra run openldap` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ldif</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ldif-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ldif</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ldif` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Put a file into the folder `ldif`, and its changes go to the server. The route writes what did not work:

**Java**

```java
from("file:ldif")
    .to("ldif:ldapServer")
    .split(simple("${body}"))
        .filter(simple("${body} != 'success'"))
            .log("Not done: ${body}")
        .end()
    .end();
```

**XML**

```xml
<route>
  <from uri="file:ldif"/>
  <to uri="ldif:ldapServer"/>
  <split>
    <simple>${body}</simple>
    <filter>
      <simple>${body} != 'success'</simple>
      <log message="Not done: ${body}"/>
    </filter>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:ldif
      steps:
        - to:
            uri: ldif:ldapServer
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - filter:
                  expression:
                    simple:
                      expression: "${body} != 'success'"
                  steps:
                    - log:
                        message: "Not done: ${body}"
```

```bash
camel infra run openldap --background
export LDAP_PASSWORD=admin
```

ldif/anna.ldif

```text
version: 1

dn: ou=people,dc=example,dc=org
objectClass: organizationalUnit
ou: people

dn: uid=anna,ou=people,dc=example,dc=org
objectClass: inetOrgPerson
uid: anna
cn: Anna Berg
sn: Berg
mail: anna@example.org
```

`ldapServer` is the connection. Put it into `application.properties`:

```properties
camel.beans.ldapConfig = #class:org.apache.directory.ldap.client.api.LdapConnectionConfig
camel.beans.ldapConfig.ldapHost = localhost
camel.beans.ldapConfig.ldapPort = 389
camel.beans.ldapConfig.name = cn=admin,dc=example,dc=org
camel.beans.ldapConfig.credentials = {{env:LDAP_PASSWORD}}
camel.beans.ldapServer = #class:org.apache.directory.ldap.client.api.LdapNetworkConnection(#bean:ldapConfig)
```

With the Camel CLI, add `--dep=camel:ldif`, as the properties use a class of the component.

> **Caution**
> An error of the server does not fail the route. The other changes of the file are still made. So always look at the result.

## Add, Change and Delete

The first line is always `version: 1`. An empty line stands between two entries. Without `changetype`, the entry is added. As soon as one entry of the file has a `changetype`, all of them need one. New entries then have `changetype: add`.

Change a value:

```text
dn: uid=anna,ou=people,dc=example,dc=org
changetype: modify
replace: mail
mail: a.berg@example.org
-
```

Add a member to a group:

```text
dn: cn=sales,ou=groups,dc=example,dc=org
changetype: modify
add: member
member: uid=anna,ou=people,dc=example,dc=org
-
```

Delete an entry:

```text
dn: uid=anna,ou=people,dc=example,dc=org
changetype: delete
```

The client is strict: a wrong line, or a space at the wrong place, fails the message. The full format is in [RFC 2849](https://www.rfc-editor.org/rfc/rfc2849).

## The Result

The body after it is a `List<String>`, with one text for each entry:

```text
success
entryAlreadyExists (68) on uid=anna,ou=people,dc=example,dc=org
noSuchObject (32) on uid=bob,ou=people,dc=example,dc=org: no such entry
```

An error has the LDAP code, the entry and the message of the server, when it sends one. An empty body is not sent, and the result is an empty text.

## TLS

```properties
camel.beans.ldapConfig.ldapPort = 636
camel.beans.ldapConfig.useSsl = true
```

For a certificate of your own company, see [TLS](ldap-component.md#_tls) of the LDAP component. It works the same way.

## The exact rules

The rest of the page is for looking up.

## A URL as the Body

With `allowUrlBody=true`, the body can be the URL of an LDIF file, which Camel then reads. A body that begins with `version: 1` is always LDIF. Use this only when the body does not come from outside: who sends the message decides what Camel reads. Without the option, such a body fails the message.

## Many Messages at a Time

Camel closes the connection after each message. A connection from `application.properties` is used again for the next message, so this works as long as the route does one message at a time, as in the example.

For more at a time, such as from HTTP, each message needs a connection of its own. With Spring Boot, this is the scope `prototype`:

_Java-only: a connection bean with the prototype scope_

```java
@Bean
@Scope("prototype")
public LdapConnection ldapConnection(
        @Value("${ldap.host}") String host, @Value("${ldap.port}") int port,
        @Value("${ldap.username}") String username, @Value("${ldap.password}") String password) {
    LdapConnectionConfig config = new LdapConnectionConfig();
    config.setLdapHost(host);
    config.setLdapPort(port);
    config.setName(username);
    config.setCredentials(password);
    return new DefaultLdapConnectionFactory(config).newLdapConnection();
}
```

In Quarkus, use `@Dependent`.

## URI format

```
ldif:ldapConnectionName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (3) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LDIF endpoint is configured using URI syntax:

```
ldif:ldapConnectionName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **ldapConnectionName** (producer) | **Required** The name of the org.apache.directory.ldap.client.api.LdapConnection bean in the registry. The producer looks it up for each message, binds it with its configured name and credentials when it is not authenticated, and closes it after the message. Use a bean of scope prototype, so that concurrent messages do not share a connection. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowUrlBody** (security) | Whether the producer reads a message body that does not start with version: 1 as the URL of an LDIF file, and applies the LDIF content that it fetches from that URL. If false, such a body fails with an IllegalArgumentException. Enable it only for a trusted body, as the producer fetches any URL that the body names (SSRF). | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ldif.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the LDIF component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The LDIF text, starting with version: 1, or bytes, a stream or a file of it. With allowUrlBody, a text that is not LDIF is read as the URL of the LDIF file; otherwise it fails, as does a Map or a POJO. |
| **Producer output** | `list` or `text` | A List of one status String per LDIF entry: success, or the LDAP result code, the DN and the message from the server, such as entryAlreadyExists (68) on uid=a,dc=example,dc=org. No body or an empty body gives an empty String. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).