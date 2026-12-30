# LDIF

The LDIF component allows you to do updates on an LDAP server from an LDIF body content.

This component uses a basic URL syntax to access the server. It uses the Apache DS LDAP library to process the LDIF. After processing the LDIF, the response body will be a list of statuses for success/failure of each entry.

> **Note**
> The Apache LDAP API is very sensitive to LDIF syntax errors. If in doubt, refer to the unit tests to see an example of each change type.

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

## URI format

```
ldif:ldapConnectionName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (3) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

The _ldapConnectionName_ portion of the URI is the name of a [LdapConnection](https://directory.apache.org/api/gen-docs/latest/apidocs/org/apache/directory/ldap/client/api/LdapConnection.html) bean in the registry. This should be constructed from a factory at the point of use to avoid connection timeouts. The LDIF component only supports producer endpoints, which means that an `ldif` URI cannot appear in the `from` at the start of a route.

For SSL configuration, refer to the `camel-ldap` component where there is an example of setting up a custom SocketFactory instance.

## Usage

### Body types:

The body can be a URL to an LDIF file or an inline LDIF file. To signify the difference in body types, an inline LDIF must start with:

```
version: 1
```

If not, the component reads the body as a URL, but only when the `allowUrlBody` option is enabled. By default, such a body is rejected. With `allowUrlBody` enabled, a body that is not a valid absolute URL fails with an `InvalidPayloadException`.

### Result

The producer sets the result as the message body, a `List<String>`. This contains a status for each LDIF entry: either `success`, or for a failed change the LDAP result code, the DN of the entry and the message from the server, such as:

```
entryAlreadyExists (68) on uid=test1,ou=test,dc=example,dc=org
noSuchObject (32) on uid=test2,ou=test,dc=example,dc=org: no such entry
```

The message is left out when the server sends none (OpenLDAP sends none for an entry that already exists).

An empty or null body is not sent to the server, and the result is an empty String.

### LdapConnection

The URI, `ldif:ldapConnectionName`, references a bean with the ID, `ldapConnectionName`. The ldapConnection can be configured using a `LdapConnectionConfig` bean. Note that the scope must have a scope of `prototype` to avoid the connection being shared or picking up a stale connection.

The component closes the connection after each message. When the bean is not a prototype, the next message uses the same connection: the component then binds it again, with the name and credentials of its `LdapConnectionConfig`, before the changes are applied.

The `LdapConnection` bean may be defined as follows in Spring XML:

```xml
<bean id="ldapConnectionOptions" class="org.apache.directory.ldap.client.api.LdapConnectionConfig">
  <property name="ldapHost" value="${ldap.host}"/>
  <property name="ldapPort" value="${ldap.port}"/>
  <property name="name" value="${ldap.username}"/>
  <property name="credentials" value="${ldap.password}"/>
  <property name="useSsl" value="false"/>
  <property name="useTls" value="false"/>
</bean>

<bean id="ldapConnectionFactory" class="org.apache.directory.ldap.client.api.DefaultLdapConnectionFactory">
  <constructor-arg index="0" ref="ldapConnectionOptions"/>
</bean>

<bean id="ldapConnection" factory-bean="ldapConnectionFactory" factory-method="newLdapConnection" scope="prototype"/>
```

In YAML, a Groovy script can make the connection:

```yaml
- beans:
    - name: ldapConnection
      type: org.apache.directory.ldap.client.api.LdapConnection
      scriptLanguage: groovy
      script: |
        def config = new org.apache.directory.ldap.client.api.LdapConnectionConfig()
        config.ldapHost = '{{ldap.host}}'
        config.ldapPort = {{ldap.port}}
        config.name = '{{ldap.username}}'
        config.credentials = '{{ldap.password}}'
        new org.apache.directory.ldap.client.api.DefaultLdapConnectionFactory(config).newLdapConnection()
```

A YAML bean is created once, and the component closes the connection after each message, and binds it again for the next message. As the connection is shared, this works when the route processes one message at a time.

## Examples

Following on from the Spring configuration above, the code sample below sends LDIF content to the LDAP server, and checks the result of each entry.

_Java-only: sending LDIF content using the ProducerTemplate_

```java
ProducerTemplate template = exchange.getContext().createProducerTemplate();

List<String> results = template.requestBody("ldif:ldapConnection", "LDIF goes here", List.class);

for (String result : results) {
    if ("success".equals(result)) {
        // LDIF entry success
    } else {
        // LDIF entry failure
    }
}
```

The following YAML route applies each LDIF file of a folder to the server, with the connection of the YAML bean above, and logs the result:

```yaml
- route:
    from:
      uri: file:ldif
      steps:
        - to:
            uri: ldif:ldapConnection
        - log:
            message: "LDIF result: ${body}"
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/component-dsl.md).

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