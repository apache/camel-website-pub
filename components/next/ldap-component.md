# LDAP

**Since Camel 1.5**

**Only producer is supported**

The LDAP component allows you to perform searches in LDAP servers using filters as the message payload.

This component uses standard JNDI (`javax.naming` package) to access the server.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ldap</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

ldap:ldapServerBean\[?options\]

The _ldapServerBean_ portion of the URI refers to a [DirContext](https://docs.oracle.com/en/java/javase/21/docs/api/java.naming/javax/naming/directory/DirContext.md) bean in the registry. The LDAP component only supports producer endpoints, which means that an `ldap` URI cannot appear in the `from` at the start of a route.

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The LDAP component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The LDAP endpoint is configured using URI syntax:

ldap:dirContextName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dirContextName** (producer) | **Required** Name of either a javax.naming.directory.DirContext, or java.util.Hashtable, or Map bean to lookup in the registry. If the bean is either a Hashtable or Map then a new javax.naming.directory.DirContext instance is created for each use. If the bean is a javax.naming.directory.DirContext then the bean is used as given, and it is closed after each use, so the bean must be prototype scoped (a new instance for each lookup). A singleton javax.naming.directory.InitialDirContext bean works for one exchange only, so in those situations use java.util.Hashtable or Map instead. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **base** (producer) | The search base: the DN of the entry where the search starts, passed as the name to DirContext.search(). It is relative to the DN of the DirContext, so it is the full DN, such as ou=users,dc=example,dc=com, when the provider URL of the DirContext has no DN. The default ou=system is the system partition of Apache Directory Server. | ou=system | String |
| **pageSize** (producer) | The number of entries per page, to read the result in pages with the LDAP paged results control (PagedResultsControl, RFC 2696), for when the server limits the number of entries that one search returns (the size limit, such as 1000 entries in Active Directory). The producer reads all the pages and returns all the entries in one list. The control is sent as critical, so a server that does not support paging fails the search. Paging needs a DirContext bean that is an LdapContext, such as an InitialLdapContext; the DirContext that the component creates from a Hashtable or Map bean is not one, and the exchange fails with an IllegalArgumentException. When not set, the producer does one search without paging, which fails with a SizeLimitExceededException when the server size limit is reached. |  | Integer |
| **returnedAttributes** (producer) | Comma-separated list of the attribute names to return in each entry of the result, such as uid,cn (the returning attributes of the SearchControls). Do not put spaces around the commas, as each name is sent to the server as given, and the server ignores a name it does not know. When not set, the server returns all the user attributes of each entry. |  | String |
| **scope** (producer) | 
The search scope, which sets how deep the search goes from the search base: object searches the base entry only, onelevel searches the entries directly below the base entry (not the base entry itself), and subtree searches the base entry and all the entries below it.

Enum values:

-   object
    
-   onelevel
    
-   subtree
    





 | subtree | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Body

The message body at each side of the LDAP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The LDAP search filter, such as (objectClass=person), as text, or bytes, a stream or a file of it. A Map or a POJO is read as its toString(), which is not a filter, and no body fails as an empty filter. |
| **Producer output** | `list` (`java.util.List<javax.naming.directory.SearchResult>`) | The entries found under the base DN: a List of SearchResult, empty when none match, all the pages of them with pageSize. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Result

The result is returned to Out body as a `List<javax.naming.directory.SearchResult>` object.

### JSON data type transformer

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

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: ldap:ldapserver
            parameters:
              base: ou=system
              returnedAttributes: uid,cn,ou
        - transformDataType:
            toType: ldap:application-json
        - log:
            message: "JSON result: ${body}"
```

For example, with the LDAP filter `(uid=tcruise)` as the message body, the route produces:

```json
[{"dn":"uid=tcruise,ou=actors,ou=system","uid":"tcruise","cn":"Tom Cruise","ou":["drama","adventure"]}]
```

### DirContext

The URI, `ldap:ldapserver`, references a bean with the ID `ldapserver`. The `ldapserver` bean may be defined as follows:

-   Java (Quarkus)
    
-   XML (Spring)
    
-   YAML
    

```java
public class LdapServerProducer {

    @Produces
    @Dependent
    @Named("ldapserver")
    public DirContext createLdapServer() throws Exception {
        Hashtable<String, String> env = new Hashtable<>();
        env.put(Context.INITIAL_CONTEXT_FACTORY, "com.sun.jndi.ldap.LdapCtxFactory");
        env.put(Context.PROVIDER_URL, "ldap://localhost:10389");
        env.put(Context.SECURITY_AUTHENTICATION, "none");

        return new InitialDirContext(env);
    }
}
```

```xml
<bean id="ldapserver" class="javax.naming.directory.InitialDirContext" scope="prototype">
  <constructor-arg>
    <props>
      <prop key="java.naming.factory.initial">com.sun.jndi.ldap.LdapCtxFactory</prop>
      <prop key="java.naming.provider.url">ldap://localhost:10389</prop>
      <prop key="java.naming.security.authentication">none</prop>
    </props>
  </constructor-arg>
</bean>
```

In YAML, the bean is the environment of the context, as a `Hashtable`. The component then creates a new `DirContext` for each message, as the prototype scope does in Spring.

```yaml
- beans:
    - name: ldapserver
      type: java.util.Hashtable
      properties:
        "[java.naming.factory.initial]": com.sun.jndi.ldap.LdapCtxFactory
        "[java.naming.provider.url]": ldap://localhost:10389
        "[java.naming.security.authentication]": none
```

The preceding example declares a regular Sun-based LDAP `DirContext` that connects anonymously to a locally hosted LDAP server.

The producer closes the `DirContext` after each search. A `DirContext` bean must therefore be prototype scoped (`scope="prototype"` in Spring, `@Dependent` in Quarkus), so the registry gives a new instance for each message. A singleton `InitialDirContext` bean works for the first message only; the next message fails with an `IllegalStateException` that says the bean was closed. To share one bean, bind a `Hashtable` or `Map` with the environment of the `DirContext` instead, as in the YAML example, and the component creates and closes a new `DirContext` for each message.

If no bean is found in the registry for the name in the URI, the message fails with a `NoSuchBeanException`.

> **Note**
> `DirContext` objects are **not** required to support concurrency by contract. It is therefore important to manage the directory context’s lifecycle appropriately. In the Spring framework, `prototype` scoped objects are instantiated each time they are looked up to ensure concurrency and avoid sharing the same context between multiple threads.
>
> For Camel Quarkus applications, you can achieve similar behavior by using the `@Dependent` annotation. When you annotate a component or bean with `@Dependent`, a new instance of the component is created for each injection point or usage, which effectively provides the same concurrency guarantees as Spring’s `prototype` scope. This ensures that each part of your application interacts with a separate and isolated `DirContext` instance, preventing unintended thread interference.

### Security concerns related to LDAP injection

> **Important**
> The camel-ldap component uses the message body to filter the search results. Therefore, the message body should be protected from LDAP injection. To assist with this, you can use `org.apache.camel.component.ldap.LdapHelper` utility class that has method(s) to escape string values to be LDAP injection safe.

See the following link for information about [LDAP Injection](https://cheatsheetseries.owasp.org/cheatsheets/LDAP_Injection_Prevention_Cheat_Sheet.md).

## Examples

Following on from the configuration above, the code sample below sends an LDAP request to filter search a group for a member. The Common Name is then extracted from the response.

_Java-only: Java test API (ProducerTemplate)_

```java
ProducerTemplate template = exchange.getContext().createProducerTemplate();

Collection<SearchResult> results = template.requestBody(
    "ldap:ldapserver?base=ou=mygroup,ou=groups,ou=system",
    "(member=uid=huntc,ou=users,ou=system)", Collection.class);

if (results.size() > 0) {
  // Extract what we need from the device's profile

  Iterator<SearchResult> resultIter = results.iterator();
  SearchResult searchResult = (SearchResult) resultIter.next();
  Attributes attributes = searchResult.getAttributes();
  Attribute deviceCNAttr = attributes.get("cn");
  String deviceCN = (String) deviceCNAttr.get();
  // ...
}
```

In a YAML route, the filter is the message body, and the result is a list of `SearchResult`:

```yaml
- route:
    from:
      uri: direct:findGroups
      steps:
        - setBody:
            expression:
              constant:
                expression: "(member=uid=huntc,ou=users,ou=system)"
        - to:
            uri: ldap:ldapserver
            parameters:
              base: ou=mygroup,ou=groups,ou=system
              returnedAttributes: cn
        - filter:
            expression:
              simple:
                expression: "${body.size} > 0"
            steps:
              - log:
                  message: "Common Name: ${body[0].attributes.get('cn').get()}"
```

If no specific filter is required (for example, you need to look up a single entry), specify a wildcard filter expression. If the LDAP entry has a Common Name, use a filter expression like:

(cn=\*)

### Binding using credentials

A Camel end user donated this sample code he used to bind to the ldap server using credentials.

_Java-only: Java programmatic CamelContext and LDAP context setup_

```java
Properties props = new Properties();
props.setProperty(Context.INITIAL_CONTEXT_FACTORY, "com.sun.jndi.ldap.LdapCtxFactory");
props.setProperty(Context.PROVIDER_URL, "ldap://localhost:389");
props.setProperty(Context.URL_PKG_PREFIXES, "com.sun.jndi.url");
props.setProperty(Context.REFERRAL, "ignore");
props.setProperty(Context.SECURITY_AUTHENTICATION, "simple");
props.setProperty(Context.SECURITY_PRINCIPAL, "cn=Manager");
props.setProperty(Context.SECURITY_CREDENTIALS, "secret");

// bind the environment (a Properties is a Hashtable), so a new DirContext is created for each message
DefaultRegistry reg = new DefaultRegistry();
reg.bind("myldap", props);

from("direct:start").to("ldap:myldap?base=ou=test");
```

## Configuring SSL

All that is required is to create a custom socket factory and reference it in the `InitialDirContext` bean. See the sample below.

**SSL Configuration**

-   Java (Quarkus)
    
-   XML (Spring)
    

```java
public class LdapServerProducer {

    @Produces
    @Dependent
    @Named("ldapserver")
    public DirContext createLdapServer() throws Exception {
        Hashtable<String, String> env = new Hashtable<>();
        env.put(Context.INITIAL_CONTEXT_FACTORY, "com.sun.jndi.ldap.LdapCtxFactory");
        env.put(Context.PROVIDER_URL, "ldaps://" + InetAddress.getLocalHost().getCanonicalHostName() + ":10636");
        env.put(Context.SECURITY_AUTHENTICATION, "none");
        env.put("java.naming.ldap.factory.socket", CustomSSLSocketFactory.class.getName());

        return new InitialDirContext(env);
    }
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
    http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd">

    <sslContextParameters xmlns="http://camel.apache.org/schema/spring" id="sslContextParameters" >
        <keyManagers keyPassword="{{keystore.pwd}}">
            <keyStore resource="{{keystore.url}}" password="{{keystore.pwd}}"/>
        </keyManagers>
    </sslContextParameters>

    <bean id="customSocketFactory" class="com.example.ldap.CustomSocketFactory">
        <constructor-arg index="0" ref="sslContextParameters"/>
    </bean>

    <bean id="ldapserver" class="javax.naming.directory.InitialDirContext" scope="prototype">
        <constructor-arg>
            <props>
                <prop key="java.naming.factory.initial">com.sun.jndi.ldap.LdapCtxFactory</prop>
                <prop key="java.naming.provider.url">ldaps://127.0.0.1:10636</prop>
                <prop key="java.naming.security.protocol">ssl</prop>
                <prop key="java.naming.security.authentication">none</prop>
                <prop key="java.naming.ldap.factory.socket">com.example.ldap.CustomSocketFactory</prop>
            </props>
        </constructor-arg>
    </bean>
</beans>
```

**Custom Socket Factory**

-   Java (Quarkus)
    
-   XML (Spring)
    

```java
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.net.InetAddress;
import java.net.Socket;
import java.net.UnknownHostException;
import java.security.KeyStore;

import javax.net.SocketFactory;
import javax.net.ssl.SSLContext;
import javax.net.ssl.SSLSocketFactory;
import javax.net.ssl.TrustManagerFactory;

import org.eclipse.microprofile.config.ConfigProvider;

public class CustomSSLSocketFactory extends SSLSocketFactory {

    private SSLSocketFactory delegate;

    public CustomSSLSocketFactory() throws Exception {
        String trustStoreFilename = ConfigProvider.getConfig().getValue("ldap.trustStore", String.class);
        String trustStorePassword = ConfigProvider.getConfig().getValue("ldap.trustStorePassword", String.class);
        KeyStore keyStore = KeyStore.getInstance(KeyStore.getDefaultType());
        try (InputStream in = new FileInputStream(trustStoreFilename)) {
            keyStore.load(in, trustStorePassword.toCharArray());
        }
        TrustManagerFactory tmf = TrustManagerFactory.getInstance("SunX509");
        tmf.init(keyStore);
        SSLContext ctx = SSLContext.getInstance("TLS");
        ctx.init(null, tmf.getTrustManagers(), null);
        delegate = ctx.getSocketFactory();
    }

    public static SocketFactory getDefault() {
        try {
            return new CustomSSLSocketFactory();
        } catch (Exception ex) {
            ex.printStackTrace();
            return null;
        }
    }

    @Override
    public Socket createSocket(Socket s, String host, int port, boolean autoClose) throws IOException {
        return delegate.createSocket(s, host, port, autoClose);
    }

    @Override
    public String[] getDefaultCipherSuites() {
        return delegate.getDefaultCipherSuites();
    }

    @Override
    public String[] getSupportedCipherSuites() {
        return delegate.getSupportedCipherSuites();
    }

    @Override
    public Socket createSocket(String host, int port) throws IOException, UnknownHostException {
        return delegate.createSocket(host, port);
    }

    @Override
    public Socket createSocket(InetAddress address, int port) throws IOException {
        return delegate.createSocket(address, port);
    }

    @Override
    public Socket createSocket(String host, int port, InetAddress localAddress, int localPort)
            throws IOException, UnknownHostException {
        return delegate.createSocket(host, port, localAddress, localPort);
    }

    @Override
    public Socket createSocket(InetAddress address, int port, InetAddress localAddress, int localPort)
            throws IOException {
        return delegate.createSocket(address, port, localAddress, localPort);
    }
}
```

The constructor uses the `ConfigProvider` to read the `ldap.trustStore` and `ldap.trustStorePassword` configuration properties, which could be specified in the `application.properties` file as follows:

```properties
ldap.trustStore=/path/to/truststore.jks
ldap.trustStorePassword=secret
```

```java
package com.example.ldap;

import java.io.IOException;
import java.net.InetAddress;
import java.net.Socket;
import java.security.KeyStore;

import javax.net.SocketFactory;
import javax.net.ssl.SSLContext;
import javax.net.ssl.SSLSocketFactory;
import javax.net.ssl.TrustManagerFactory;

import org.apache.camel.support.jsse.SSLContextParameters;

/**
 * The CustomSocketFactory. Loads the KeyStore and creates an instance of SSLSocketFactory
 */
public class CustomSocketFactory extends SSLSocketFactory {

    private static SSLSocketFactory socketFactory;

    /**
     * Called by the getDefault() method.
     */
    public CustomSocketFactory() {
    }

    /**
     * Called by Spring Boot DI to initialize an instance of SocketFactory
     */
    public CustomSocketFactory(SSLContextParameters sslContextParameters) {
        try {
            KeyStore keyStore = sslContextParameters.getKeyManagers().getKeyStore().createKeyStore();
            TrustManagerFactory tmf = TrustManagerFactory.getInstance("SunX509");
            tmf.init(keyStore);
            SSLContext ctx = SSLContext.getInstance("TLS");
            ctx.init(null, tmf.getTrustManagers(), null);
            socketFactory = ctx.getSocketFactory();
        } catch (Exception ex) {
            ex.printStackTrace(System.err);
        }
    }

    /**
     * Getter for the SocketFactory
     */
    public static SocketFactory getDefault() {
        return new CustomSocketFactory();
    }

    @Override
    public String[] getDefaultCipherSuites() {
        return socketFactory.getDefaultCipherSuites();
    }

    @Override
    public String[] getSupportedCipherSuites() {
        return socketFactory.getSupportedCipherSuites();
    }

    @Override
    public Socket createSocket(Socket socket, String string, int i, boolean bln) throws IOException {
        return socketFactory.createSocket(socket, string, i, bln);
    }

    @Override
    public Socket createSocket(String string, int i) throws IOException {
        return socketFactory.createSocket(string, i);
    }

    @Override
    public Socket createSocket(String string, int i, InetAddress ia, int i1) throws IOException {
        return socketFactory.createSocket(string, i, ia, i1);
    }

    @Override
    public Socket createSocket(InetAddress ia, int i) throws IOException {
        return socketFactory.createSocket(ia, i);
    }

    @Override
    public Socket createSocket(InetAddress ia, int i, InetAddress ia1, int i1) throws IOException {
        return socketFactory.createSocket(ia, i, ia1, i1);
    }
}
```