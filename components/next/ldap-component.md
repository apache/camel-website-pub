# LDAP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Search in a directory server, such as OpenLDAP or Active Directory: who is this user, and in which groups are they?

To add and change entries, use [LDIF](ldif-component.md).

-   **Category**: Database, Security
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 1.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ldap.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ldap.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ldap</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ldap-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ldap</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ldap` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Find people by their name, and give their name and mail address back as JSON:

**Java**

```java
from("platform-http:/people/{name}")
    .setBody().groovy("""
        import org.apache.camel.component.ldap.LdapHelper
        '(cn=*' + LdapHelper.escapeFilter(headers.name) + '*)'""")
    .to("ldap:directory?base=ou=people,dc=example,dc=org"
        + "&returnedAttributes=cn,mail")
    .transformDataType("ldap:application-json");
```

**XML**

```xml
<route>
  <from uri="platform-http:/people/{name}"/>
  <setBody>
    <groovy>
      import org.apache.camel.component.ldap.LdapHelper
      '(cn=*' + LdapHelper.escapeFilter(headers.name) + '*)'
    </groovy>
  </setBody>
  <to uri="ldap:directory?base=ou=people,dc=example,dc=org&amp;
           returnedAttributes=cn,mail"/>
  <transformDataType toType="ldap:application-json"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/people/{name}
      steps:
        - setBody:
            expression:
              groovy:
                expression: |-
                  import org.apache.camel.component.ldap.LdapHelper
                  '(cn=*' + LdapHelper.escapeFilter(headers.name) + '*)'
        - to:
            uri: ldap:directory
            parameters:
              base: ou=people,dc=example,dc=org
              returnedAttributes: cn,mail
        - transformDataType:
            toType: ldap:application-json
```

`directory` is the address of the server and the login. Put it into `application.properties`:

```properties
camel.beans.directory = #class:java.util.Hashtable
camel.beans.directory[java.naming.factory.initial] = com.sun.jndi.ldap.LdapCtxFactory
camel.beans.directory[java.naming.provider.url] = ldap://localhost:389
camel.beans.directory[java.naming.security.authentication] = simple
camel.beans.directory[java.naming.security.principal] = cn=admin,dc=example,dc=org
camel.beans.directory[java.naming.security.credentials] = {{env:LDAP_PASSWORD}}
```

For a first test, start a server, and put some people into it with the [example of LDIF](ldif-component.md#_example):

```bash
camel infra run openldap --background
export LDAP_PASSWORD=admin
```

```bash
curl http://localhost:8080/people/anna
```

```json
[{"dn":"uid=anna,ou=people,dc=example,dc=org","cn":"Anna Berg","mail":"anna@example.org"}]
```

-   The body of the message is the filter. This one finds all entries with the text in their `cn`, which is the full name
    
-   `base` is where the search starts. Always set it: the default `ou=system` is right only for ApacheDS
    
-   `returnedAttributes` are the values that you want. Without it, you get all, which can include `userPassword`
    
-   Nobody found is not an error. The result is then an empty list
    

## Filters

 
| Filter | It finds |
| --- | --- |
| `(uid=anna)` | The entry with this `uid` |
| `(cn=An*)` | All whose name begins with `An`. `(cn=*)` finds all that have a name |
| `(&(ou=sales)(mail=*))` | Both must be true: in sales, and with a mail address |
| `(|(uid=anna)(uid=bob))` | One of them must be true |
| `(!(ou=sales))` | All that are not in sales |
| `(member=uid=anna,ou=people,dc=example,dc=org)` | The groups of Anna |

## Text from Users Needs a Helper

> **Important**
> When a part of the filter comes from a user, always send it through `LdapHelper.escapeFilter`, as in the example. Without this, a user can change what the filter means, and find entries that they may not see. This is called [LDAP injection](https://cheatsheetseries.owasp.org/cheatsheets/LDAP_Injection_Prevention_Cheat_Sheet.html).

It changes the signs `*`, `(`, `)` and `\` to codes, so they are only text.

## Read the Result

The body is a list of `javax.naming.directory.SearchResult`. To take one value from it:

**Java**

```java
from("direct:mail")
    .setBody(constant("(uid=anna)"))
    .to("ldap:directory?base=ou=people,dc=example,dc=org")
    .filter(simple("${body.size} > 0"))
        .log("Mail: ${body[0].attributes.get('mail').get()}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:mail"/>
  <setBody>
    <constant>(uid=anna)</constant>
  </setBody>
  <to uri="ldap:directory?base=ou=people,dc=example,dc=org"/>
  <filter>
    <simple>${body.size} > 0</simple>
    <log message="Mail: ${body[0].attributes.get('mail').get()}"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:mail
      steps:
        - setBody:
            expression:
              constant:
                expression: "(uid=anna)"
        - to:
            uri: ldap:directory
            parameters:
              base: ou=people,dc=example,dc=org
        - filter:
            expression:
              simple:
                expression: "${body.size} > 0"
            steps:
              - log:
                  message: "Mail: ${body[0].attributes.get('mail').get()}"
```

When the entry has no such value, this fails. `ldap:application-json` is easier, as you can then look at it as JSON.

## Login, Large Results and Scope

 
| You want | What to do |
| --- | --- |
| No login | `java.naming.security.authentication = none`, without the two lines after it |
| Log in to Active Directory | As `java.naming.security.principal`, the name `anna@example.org` works too |
| More than 1,000 entries | Servers often give only the first 1,000. With `pageSize=500`, Camel asks again until it has all of them. They are all in the memory |
| Only the level below `base` | `scope=onelevel`. With `object`, only the entry `base` itself |

## TLS

Use `ldaps` and its port in the address:

```properties
camel.beans.directory[java.naming.provider.url] = ldaps://ldap.example.org:636
```

When the certificate is from your own company, tell Java about it. Put it into a trust store, and start Java with it:

```bash
keytool -importcert -alias ca -file ca.crt \
  -keystore trust.p12 -storetype PKCS12 -storepass changeit
export JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=trust.p12 \
  -Djavax.net.ssl.trustStorePassword=changeit"
```

The name in the address must be the one in the certificate. With `simple bind failed`, one of these two is not right.

When only LDAP should use this trust store, write a `javax.net.ssl.SSLSocketFactory` with a static method `getDefault`, and give its class name:

```properties
camel.beans.directory[java.naming.ldap.factory.socket] = com.example.MySocketFactory
```

## The exact rules

The rest of the page is for looking up.

## JSON

The `ldap:application-json` data type transformer converts LDAP search results to JSON strings. It accepts:

-   A `SearchResult` body: serializes it as a JSON object.
    
-   A `List` or `Iterable` of `SearchResult` (what the LDAP producer returns): serializes each entry and wraps them in a JSON array. A search without matches (or any empty list) gives `[]`.
    
-   A `String` or `byte[]` body, a list with an element that is not a `SearchResult`, or any other body: passes through unchanged, and the transformer does not set a `Content-Type` header.
    

Each entry is a JSON object with these fields:

-   `dn`: the full distinguished name of the entry (`SearchResult.getNameInNamespace()`, not the name relative to the search base). The JDK LDAP provider always sets it. If a JNDI provider does not, `dn` falls back to `SearchResult.getName()`, which is relative to the search base.
    
-   One field per attribute, named after the attribute ID. The shape depends on the number of values in the entry, not on the schema: an attribute with one value is a simple value, and an attribute with several values is a JSON array. A multi-valued attribute such as `memberOf` is therefore a simple value for an entry with one group, so consumers must accept both shapes. A binary value (a `byte[]`) is encoded as a Base64 string.
    

`dn` is always the first field. The order of the other fields, and of the values in an array, is not guaranteed.

Which attributes the JNDI provider returns as `byte[]` depends on the provider. The JDK LDAP provider returns a fixed set of attributes as binary (such as `userCertificate`, `jpegPhoto` and `userPassword`). Other binary attributes, such as `objectGUID` or `objectSid` of Active Directory, come back as garbled strings unless you list them (separated by spaces) in the `java.naming.ldap.attributes.binary` environment property of the `DirContext`.

> **Note**
> Without `returnedAttributes`, the LDAP server returns every attribute that the bind user may read, which can include `userPassword`. Set `returnedAttributes` to limit what ends up in the JSON, in particular before logging it.

The transformer sets the `Content-Type` header to `application/json` when it converts a body.

## A DirContext of Your Own

With a `Hashtable` or a `Map`, as in the example, Camel opens a new connection for each message, and closes it. This is right for most applications. The bean can also be in the route file:

**XML**

```xml
<camel>
  <bean name="directory" type="java.util.Hashtable">
    <properties>
      <property key="[java.naming.factory.initial]" value="com.sun.jndi.ldap.LdapCtxFactory"/>
      <property key="[java.naming.provider.url]" value="ldap://localhost:389"/>
      <property key="[java.naming.security.authentication]" value="none"/>
    </properties>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: directory
      type: java.util.Hashtable
      properties:
        "[java.naming.factory.initial]": com.sun.jndi.ldap.LdapCtxFactory
        "[java.naming.provider.url]": ldap://localhost:389
        "[java.naming.security.authentication]": none
```

You can also make the `DirContext` yourself, such as for Quarkus:

_Java-only: a DirContext for each message, in Quarkus_

```java
public class LdapServerProducer {

    @Produces
    @Dependent
    @Named("directory")
    public DirContext directory() throws Exception {
        Hashtable<String, String> env = new Hashtable<>();
        env.put(Context.INITIAL_CONTEXT_FACTORY, "com.sun.jndi.ldap.LdapCtxFactory");
        env.put(Context.PROVIDER_URL, "ldap://localhost:389");
        env.put(Context.SECURITY_AUTHENTICATION, "none");

        return new InitialDirContext(env);
    }
}
```

Camel closes the `DirContext` after each search. So the registry must give a new one for each message: use `@Dependent` in Quarkus, and `@Scope("prototype")` in Spring. With only one `DirContext`, the first message works, and the next one fails with an `IllegalStateException`, which says that the bean was closed.

Without a bean of this name, the message fails with a `NoSuchBeanException`.

## URI format

```
ldap:dirContextName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LDAP endpoint is configured using URI syntax:

```
ldap:dirContextName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dirContextName** (producer) | **Required** Name of either a javax.naming.directory.DirContext, or java.util.Hashtable, or Map bean to lookup in the registry. If the bean is either a Hashtable or Map then a new javax.naming.directory.DirContext instance is created for each use. If the bean is a javax.naming.directory.DirContext then the bean is used as given, and it is closed after each use, so the bean must be prototype scoped (a new instance for each lookup). A singleton javax.naming.directory.InitialDirContext bean works for one exchange only, so in those situations use java.util.Hashtable or Map instead. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **base** (producer) | The search base: the DN of the entry where the search starts, passed as the name to DirContext.search(). It is relative to the DN of the DirContext, so it is the full DN, such as ou=users,dc=example,dc=com, when the provider URL of the DirContext has no DN. The default ou=system is the system partition of Apache Directory Server. | ou=system | String |
| **pageSize** (producer) | The number of entries per page, to read the result in pages with the LDAP paged results control (PagedResultsControl, RFC 2696), for when the server limits the number of entries that one search returns (the size limit, such as 1000 entries in Active Directory). The producer reads all the pages and returns all the entries in one list. The control is sent as critical, so a server that does not support paging fails the search. With a Hashtable or Map bean, the component creates an InitialLdapContext; a DirContext bean must be an LdapContext, such as an InitialLdapContext, or the exchange fails with an IllegalArgumentException. When not set, the producer does one search without paging, which fails with a SizeLimitExceededException when the server size limit is reached. |  | Integer |
| **returnedAttributes** (producer) | Comma-separated list of the attribute names to return in each entry of the result, such as uid,cn (the returning attributes of the SearchControls). Spaces around the names are removed. When not set, the server returns all the user attributes of each entry. |  | String |
| **scope** (producer) | 
The search scope, which sets how deep the search goes from the search base: object searches the base entry only, onelevel searches the entries directly below the base entry (not the base entry itself), and subtree searches the base entry and all the entries below it.

Enum values:

-   object
    
-   onelevel
    
-   subtree
    





 | subtree | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ldap.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the LDAP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The LDAP search filter, such as (objectClass=person), as text, or bytes, a stream or a file of it. A Map or a POJO is read as its toString(), which is not a filter, and no body fails as an empty filter. |
| **Producer output** | `list` (`java.util.List<javax.naming.directory.SearchResult>`) | The entries found under the base DN: a List of SearchResult, empty when none match, all the pages of them with pageSize. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).