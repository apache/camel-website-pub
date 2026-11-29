# DNS

**Since Camel 2.7**

**Only producer is supported**

This is an additional component for Camel to run DNS queries, using DNSJava. The component is a thin layer on top of [DNSJava](http://www.xbill.org/dnsjava/). The component offers the following operations:

-   `ip`: to resolve a domain to its ip
    
-   `lookup`: to lookup information about the domain
    
-   `dig`: to run DNS queries
    
-   `wikipedia` (deprecated): to query the Wikipedia over DNS service, which is no longer available
    

> **Note**
> **Requires SUN JVM**
>
> The DNSJava library requires running on the SUN JVM.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-dns</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

The URI scheme for a DNS component is as follows

dns://operation\[?options\]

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

The DNS component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The DNS endpoint is configured using URI syntax:

dns:dnsType

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dnsType** (producer) | 
**Required** The operation to run: ip resolves the host name in the CamelDnsDomain header to an IP address with the resolver of the JVM; lookup runs a dnsjava lookup of the CamelDnsName header and returns the records of the answer; dig sends one query for the CamelDnsName header to a DNS server and returns the whole response. The wikipedia type is deprecated, as the Wikipedia over DNS service it queries is no longer available.

Enum values:

-   dig
    
-   ip
    
-   lookup
    
-   wikipedia
    





 |  | DnsType |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The DNS component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDnsClass** (lookup dig) Constant: [`DNS_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-dns/latest/org/apache/camel/component/dns/DnsConstants.html#DNS_CLASS) | The DNS class to query, as a dnsjava DClass mnemonic such as IN (the default), CH or HS. The lookup operation fails on an unknown class, while dig uses IN instead. |  | String |
| **CamelDnsName** (lookup dig) Constant: [`DNS_NAME`](https://javadoc.io/doc/org.apache.camel/camel-dns/latest/org/apache/camel/component/dns/DnsConstants.html#DNS_NAME) | **Required** The domain name to query. For lookup, a name without a trailing dot can also be tried with the search domains of the system, while dig always queries the name as an absolute name. |  | String |
| **CamelDnsDomain** (ip) Constant: [`DNS_DOMAIN`](https://javadoc.io/doc/org.apache.camel/camel-dns/latest/org/apache/camel/component/dns/DnsConstants.html#DNS_DOMAIN) | **Required** The host name to resolve to an IP address, with the resolver of the JVM (InetAddress.getByName). An IP address literal is returned as is. |  | String |
| **CamelDnsServer** (dig) Constant: [`DNS_SERVER`](https://javadoc.io/doc/org.apache.camel/camel-dns/latest/org/apache/camel/component/dns/DnsConstants.html#DNS_SERVER) | The host name or IP address of the DNS server to send the query to, on port 53. If not set, the first DNS server configured in the operating system is used. |  | String |
| **CamelDnsType** (lookup dig) Constant: [`DNS_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-dns/latest/org/apache/camel/component/dns/DnsConstants.html#DNS_TYPE) | The record type to query, as a dnsjava Type mnemonic such as A (the default), AAAA, MX or TXT. The lookup operation fails on an unknown type, while dig uses A instead. |  | String |
| **CamelDnsTerm** (wikipedia) Constant: [`TERM`](https://javadoc.io/doc/org.apache.camel/camel-dns/latest/org/apache/camel/component/dns/DnsConstants.html#TERM) | **Required** **Deprecated** The search term, sent as a TXT query for the term followed by .wp.dg.cx. Deprecation note: The Wikipedia over DNS service is no longer available. |  |  |

## Message Body

The message body at each side of the DNS component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body is not used: the name to query is in a header, CamelDnsDomain for ip, CamelDnsName for lookup and dig, and CamelDnsTerm for wikipedia. |
| **Producer output** | `unknown` | 
By the type: for ip the InetAddress of the domain, which converts to the address as text; for lookup the records of the answer as an array of Record, and the lookup fails when there are none; for dig the response Message; for wikipedia the text of the first TXT record, or no body.

-   With `dnsType=ip`: `pojo` (`java.net.InetAddress`)
    
-   With `dnsType=lookup`: `list` (`org.xbill.DNS.Record[]`)
    
-   With `dnsType=dig`: `pojo` (`org.xbill.DNS.Message`)
    
-   With `dnsType=wikipedia`: `text` or `null`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Examples

### IP lookup

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("dns:ip");
```

```xml
<route id="IPCheck">
    <from uri="direct:start"/>
    <to uri="dns:ip"/>
</route>
```

```yaml
- route:
    id: IPCheck
    from:
      uri: direct:start
      steps:
        - to:
            uri: dns:ip
```

This looks up a domain’s IP. For example, _www.example.com_ resolves to 192.0.32.10.

The domain to resolve must be provided in the header with key `"CamelDnsDomain"`.

### DNS lookup

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("dns:lookup");
```

```xml
<route id="IPCheck">
    <from uri="direct:start"/>
    <to uri="dns:lookup"/>
</route>
```

```yaml
- route:
    id: IPCheck
    from:
      uri: direct:start
      steps:
        - to:
            uri: dns:lookup
```

This returns the DNS records associated with a domain, as an array of `org.xbill.DNS.Record`.  
The name to lookup must be provided in the header with key `"CamelDnsName"`.

### DNS Dig

Dig is a Unix command-line utility to run DNS queries.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("dns:dig");
```

```xml
<route id="IPCheck">
    <from uri="direct:start"/>
    <to uri="dns:dig"/>
</route>
```

```yaml
- route:
    id: IPCheck
    from:
      uri: direct:start
      steps:
        - to:
            uri: dns:dig
```

The query must be provided in the header with key `"CamelDnsName"`; without it the exchange fails with an `IllegalArgumentException`. The `"CamelDnsType"` header sets the type of the query, such as `MX`, and defaults to `A` when it is not set or not a known type. The `"CamelDnsClass"` header sets the DNS class, and defaults to `IN`.

### Dns Activation Policy

The `DnsActivationPolicy` can be used to dynamically start and stop routes based on dns state.

If you have instances of the same component running in different regions, you can configure a route in each region to activate only if dns is pointing to its region.

For example, you may have an instance in NYC and an instance in SFO. You would configure a service CNAME service.example.com to point to nyc-service.example.com to bring NYC instance up and SFO instance down. When you change the CNAME service.example.com to point to sfo-service.example.com — nyc instance would stop its routes and sfo will bring its routes up. This allows you to switch regions without restarting actual components.

-   Java
    
-   XML
    
-   YAML
    

```java
DnsActivationPolicy policy = new DnsActivationPolicy();
policy.setHostname("service.example.com");
policy.setResolvesTo("nyc-service.example.com");
policy.setTtl(60000);
policy.setStopRoutesOnException(false);

from("direct:start")
    .routeId("routeId")
    .autoStartup(false)
    .routePolicy(policy)
    .to("...");
```

```xml
<bean id="dnsActivationPolicy" class="org.apache.camel.component.dns.policy.DnsActivationPolicy">
    <property name="hostname" value="service.example.com" />
    <property name="resolvesTo" value="nyc-service.example.com" />
    <property name="ttl" value="60000" />
    <property name="stopRoutesOnException" value="false" />
</bean>

<route id="routeId" autoStartup="false" routePolicyRef="dnsActivationPolicy">
</route>
```

```yaml
- route:
    id: routeId
    autoStartup: false
    routePolicyRef: dnsActivationPolicy
    from:
      uri: direct:start
      steps:
        - to:
            uri: "..."
```