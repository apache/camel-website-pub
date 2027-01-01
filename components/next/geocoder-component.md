# Geocoder

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Geocoder component is used for looking up geocodes (latitude and longitude) for a given address, or reverse lookup.

The component uses either a hosted [Nominatim server](https://github.com/openstreetmap/Nominatim) or the [Java API for Google Geocoder](https://code.google.com/p/geocoder-java/) library.

-   **Category**: API, Search
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.12
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/geocoder.md), [Quarkus](../../camel-quarkus/next/reference/extensions/geocoder.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey), [`clientKey`](#_endpoint_query_option_clientKey), [`clientId`](#_endpoint_query_option_clientId), [`proxyAuthPassword`](#_endpoint_query_option_proxyAuthPassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-geocoder</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-geocoder-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-geocoder</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-geocoder` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
geocoder:address:name[?options]
geocoder:latlng:latitude,longitude[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

The path has two parts, the `operation` and the `value`, as in the syntax `geocoder:operation:value` in the tables below. The `operation` is `address` to look up the latitude and longitude of an address, or `latlng` to look up the address of a latitude and longitude. The `value` is the address, or the latitude and longitude. The `value` can be left out, such as in `geocoder:address` or `geocoder:latlng:`, when the `CamelGeoCoderAddress` or `CamelGeoCoderLatlng` header gives it.

You can write the path in the URI, or set `operation` and `value` as separate options, for example in the `parameters` of an endpoint in the YAML DSL. These two endpoints are the same:

```yaml
- route:
    from:
      uri: direct:path
      steps:
        - to:
            uri: geocoder:address:Paris
            parameters:
              type: NOMINATIM
              serverUrl: https://nominatim.openstreetmap.org
- route:
    from:
      uri: direct:options
      steps:
        - to:
            uri: geocoder
            parameters:
              operation: address
              value: Paris
              type: NOMINATIM
              serverUrl: https://nominatim.openstreetmap.org
```

## Exchange data format

Notice not all headers may be provided depending on available data and mode in use (`address` vs. `latlng`).

### Body using a Nominatim Server

Camel will deliver the body as a String with the JSON response of Nominatim (the `jsonv2` format): an array with one place for an address, and an object for a latitude and longitude. When Nominatim finds no place (an empty array for an address, or `{"error":"Unable to geocode"}` for a latitude and longitude), the `CamelGeoCoderStatus` header is `ZERO_RESULTS`, and when it answers with an error, the header is `ERROR`.

### Body using a Google Server

Camel will deliver the body as an array of `com.google.maps.model.GeocodingResult` (empty when there are no results).  
If the address is `"current"` then the current location is found by geolocation, and the body is the array of `GeocodingResult` of that location as well. When the reverse lookup finds no address for the geolocated location, the `CamelGeoCoderStatus` header is `ZERO_RESULTS`, but the `CamelGeoCoderLatlng` header still holds the geolocated location. When Google denies the request, the body is left as-is and the `CamelGeoCoderStatus` header has the status.

If the option `headersOnly` is set to `true` then the message body is left as-is, and only headers will be added to the Exchange.

## Using a proxy

The requests to Google can go through an HTTP proxy, set with `proxyHost` and `proxyPort`. The proxy is not used for Nominatim.

When the proxy needs authentication, set `proxyAuthMethod=Basic` with `proxyAuthUsername` and `proxyAuthPassword`. Only Basic authentication is supported: the user name and password are sent Base64 encoded in the `Proxy-Authorization` header, so use a proxy you reach over a network you trust. Another `proxyAuthMethod`, such as `Digest`, fails when the producer starts.

## Examples

In the example below, we get the latitude and longitude for Paris, France

**Java**

```java
from("direct:start")
    .to("geocoder:address:Paris, France?type=NOMINATIM&serverUrl=https://nominatim.openstreetmap.org");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="geocoder:address:Paris, France?type=NOMINATIM&amp;serverUrl=https://nominatim.openstreetmap.org"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "geocoder:address:Paris, France"
            parameters:
              type: NOMINATIM
              serverUrl: "https://nominatim.openstreetmap.org"
```

If you provide a header with the `CamelGeoCoderAddress` then that overrides the endpoint configuration, so to get the location of Copenhagen, Denmark we can send a message with a headers as shown:

_Java-only: overriding the address via a message header_

```java
template.sendBodyAndHeader("direct:start", "Hello", "CamelGeoCoderAddress", "Copenhagen, Denmark");
```

To get the address for a latitude and longitude we can do:

**Java**

```java
from("direct:start")
    .to("geocoder:latlng:40.714224,-73.961452")
    .log("Location ${header.CamelGeoCoderAddress} is at lat/lng: ${header.CamelGeoCoderLatlng} and in country ${header.CamelGeoCoderCountryShort}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="geocoder:latlng:40.714224,-73.961452"/>
  <log message="Location ${header.CamelGeoCoderAddress} is at lat/lng: ${header.CamelGeoCoderLatlng} and in country ${header.CamelGeoCoderCountryShort}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "geocoder:latlng:40.714224,-73.961452"
        - log:
            message: "Location ${header.CamelGeoCoderAddress} is at lat/lng: ${header.CamelGeoCoderLatlng} and in country ${header.CamelGeoCoderCountryShort}"
```

Which will log

```
Location 285 Bedford Avenue, Brooklyn, NY 11211, USA is at lat/lng: 40.71412890,-73.96140740 and in country US
```

To get the current location using the Google GeoCoder, you can use "current" as the address as shown:

**Java**

```java
from("direct:start")
    .to("geocoder:address:current");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="geocoder:address:current"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: geocoder:address:current
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Geocoder endpoint is configured using URI syntax:

```
geocoder:operation:value
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** What the value is: address to look up the latitude and longitude of an address (geocoding), or latlng to look up the address of a latitude and longitude (reverse geocoding). It is the first part of the path, such as address in geocoder:address:Paris.

Enum values:

-   address
    
-   latlng
    





 |  | String |
| **value** (producer) | The address, such as Paris, France, or the latitude and longitude as two decimal numbers separated by a comma, such as 48.8566,2.3522, after operation in the path. With Google, the address current looks up the location of the IP address that the request comes from. The CamelGeoCoderAddress and CamelGeoCoderLatlng headers replace this option, and a latitude and longitude, from the endpoint or the header, takes precedence over an address. It can be empty, such as in geocoder:address, when the header gives the value. When neither gives a value, the exchange fails with an IllegalArgumentException. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **headersOnly** (producer) | Whether to leave the message body as it is and only set the headers. If false, the producer sets the body to the result: an array of com.google.maps.model.GeocodingResult for Google, or the JSON response of Nominatim as a String. | false | boolean |
| **language** (producer) | The language of the answer (such as the address, the country and the city), as a language code such as en, de or fr. It is sent as the accept-language parameter to Nominatim and as the language parameter to Google. | en | String |
| **serverUrl** (producer) | The base URL of the Nominatim server, such as [https://nominatim.openstreetmap.org](https://nominatim.openstreetmap.org), to which the producer adds /search or /reverse. Required when type is NOMINATIM, and not used for Google. |  | String |
| **type** (producer) | 
The geocoding service: GOOGLE for the Google Geocoding API, or NOMINATIM for the Nominatim server at serverUrl. If not set, Google is used.

Enum values:

-   NOMINATIM
    
-   GOOGLE
    





 | GOOGLE | GeoCoderType |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **proxyAuthDomain** (proxy) | **Deprecated** The domain for NTLM proxy authentication. The component does not use this option, as proxyAuthMethod accepts only Basic. Deprecation note: NTLM proxy authentication is not supported: proxyAuthMethod accepts only Basic, and this option has no effect. |  | String |
| **proxyAuthHost** (proxy) | **Deprecated** The host for NTLM proxy authentication. The component does not use this option, as proxyAuthMethod accepts only Basic. Deprecation note: NTLM proxy authentication is not supported: proxyAuthMethod accepts only Basic, and this option has no effect. |  | String |
| **proxyAuthMethod** (proxy) | 

The authentication method for the proxy. Only Basic is supported: when it is set, the producer authenticates to the proxy with proxyAuthUsername and proxyAuthPassword, which are sent Base64 encoded in the Proxy-Authorization header. Another value, such as Digest, fails when the producer starts.

Enum values:

-   Basic
    





 |  | String |
| **proxyAuthPassword** (proxy) | The password for the proxy authentication, used when proxyAuthMethod is set. |  | String |
| **proxyAuthUsername** (proxy) | The user name for the proxy authentication, used when proxyAuthMethod is set. |  | String |
| **proxyHost** (proxy) | The host name of the HTTP proxy for the requests to Google or Nominatim. The proxy is used only when proxyPort is also set. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy for the requests to Google or Nominatim. The proxy is used only when proxyHost is also set. |  | Integer |
| **apiKey** (security) | The API key of the Google Maps Platform, which the producer uses when clientId is not set. Google needs either this key or clientId and clientKey. It is not used for Nominatim. |  | String |
| **clientId** (security) | The client ID of the Google Maps Platform Premium Plan. When it is set, the producer signs the requests to Google with it and clientKey instead of using apiKey. The geolocation of the address current does not accept a client ID. |  | String |
| **clientKey** (security) | The URL signing secret (cryptographic key) that belongs to clientId, with which the producer signs the requests to Google. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.geocoder.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **geoApiContext** (advanced) | To use a custom com.google.maps.GeoApiContext for the requests to Google. When it is set, the apiKey, clientId, clientKey and proxy options of the endpoints are not used. |  | GeoApiContext |

## Message Headers

The Geocoder component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGeoCoderAddress** (producer) Constant: [`ADDRESS`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#ADDRESS) | The address. The producer reads it as the address to look up, which replaces the address of the endpoint (the value when the operation is address), and sets it to the formatted address of the first result. A latitude and longitude, from the endpoint or the CamelGeoCoderLatlng header, takes precedence over it. |  | String |
| **CamelGeoCoderLatlng** (producer) Constant: [`LATLNG`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#LATLNG) | The latitude and longitude, separated by a comma. The producer reads it as the location to look up, which replaces the latitude and longitude of the endpoint (the value when the operation is latlng) and takes precedence over an address, and sets it to the location of the first result. For Nominatim, it sets a space after the comma. For the address current, it holds the geolocated location also when the reverse lookup of the address finds nothing (status ZERO\_RESULTS). |  | String |
| **CamelGeoCoderLat** (producer) Constant: [`LAT`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#LAT) | The latitude of the first result, with 8 decimals. |  | String |
| **CamelGeoCoderLng** (producer) Constant: [`LNG`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#LNG) | The longitude of the first result, with 8 decimals. |  | String |
| **CamelGeoCoderStatus** (producer) Constant: [`STATUS`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#STATUS) | 
The status of the lookup: OK, or ZERO\_RESULTS when no place is found. When Google rejects the request, it is REQUEST\_DENIED, OVER\_QUERY\_LIMIT, OVER\_DAILY\_LIMIT, INVALID\_REQUEST or UNKNOWN\_ERROR, and for an error answer of Nominatim it is ERROR. The producer sets the other headers only when the status is OK, except that for the address current it sets CamelGeoCoderLatlng to the geolocated location also when the status is ZERO\_RESULTS.

Enum values:

-   ERROR
    
-   INVALID\_REQUEST
    
-   ACCESS\_NOT\_CONFIGURED
    
-   OK
    
-   OVER\_QUERY\_LIMIT
    
-   OVER\_DAILY\_LIMIT
    
-   REQUEST\_DENIED
    
-   UNKNOWN\_ERROR
    
-   ZERO\_RESULTS
    





 |  | GeocoderStatus |
| **CamelGeoCoderRegionCode** (producer) Constant: [`REGION_CODE`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#REGION_CODE) | The code of the first-level administrative area, such as a state. With Google, the short name of the administrative\_area\_level\_1 address component, such as CA. With Nominatim, the ISO 3166-2 code (ISO3166-2-lvl4) of the address, which starts with the country code, such as ES-AN. |  | String |
| **CamelGeoCoderRegionName** (producer) Constant: [`REGION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#REGION_NAME) | The name of the first-level administrative area, such as a state. With Google, the long name of the administrative\_area\_level\_1 address component, and with Nominatim the state of the address. |  | String |
| **CamelGeoCoderCity** (producer) Constant: [`CITY`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#CITY) | The name of the city. With Google, the long name of the locality address component, and with Nominatim the city of the address. |  | String |
| **CamelGeoCoderCountryLong** (producer) Constant: [`COUNTRY_LONG`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#COUNTRY_LONG) | The name of the country, such as France. |  | String |
| **CamelGeoCoderCountryShort** (producer) Constant: [`COUNTRY_SHORT`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#COUNTRY_SHORT) | The two-letter country code (ISO 3166-1 alpha-2) in upper case, such as FR. |  | String |
| **CamelGeoCoderPostalCode** (producer) Constant: [`POSTAL_CODE`](https://javadoc.io/doc/org.apache.camel/camel-geocoder/latest/org/apache/camel/component/geocoder/GeoCoderConstants.html#POSTAL_CODE) | The postal code. |  | String |

## Message Body

The message body at each side of the Geocoder component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body is not read: the address or the latitude and longitude come from the CamelGeoCoderAddress or CamelGeoCoderLatlng header, or else from the endpoint. |
| **Producer output** | `list` or `unchanged` | 
With Google, the array of com.google.maps.model.GeocodingResult, empty for no results; unchanged when Google denies the request, with the status in the CamelGeoCoderStatus header. With Nominatim, its jsonv2 response as text: an array of one place for an address (empty for no results), an object for a latitude and longitude. The first result is also in the headers.

-   With `type=NOMINATIM`: `text` (`java.lang.String`)
    
-   With `headersOnly=true`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).