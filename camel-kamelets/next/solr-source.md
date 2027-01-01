# ![solr source](_images/kamelets/solr-source.svg) Solr Source

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Provided by: "Apache Software Foundation"**

**Support Level for this Kamelet is: "Stable"**

Runs the same query on a collection or core of Apache Solr at a regular interval, and sends the result of each query as one message.

Use it to watch a Solr collection on a schedule, for example to send the documents that match a query to another system. To add documents to Solr, use `solr-sink`.

Output: the body is JSON text in bytes, the answer of Solr: `responseHeader`, and under `response` the list of the documents found, each with its fields. The `Content-Type` header is `application/json`, and the `CamelSolrOperation` (`SEARCH`), `CamelSolrQueryString` (the `query`) and `CamelSolrCollection` (the `collection`) headers are set.

Good to know: every query returns all the matching documents again, not only the new ones; filter on a date in the query to get only new documents. Each query returns only the first documents found: as many as `size`, or 10 with the usual Solr settings when `size` is not set. It connects with plain HTTP by default; set `enableSSL` to true for a Solr that is reached with HTTPS, and give the certificate in `certificate` when Solr uses a self-signed certificate. The query runs on the `/select` handler of the collection, or on the one in `requestHandler`. When Solr does not answer, the query fails only after 10 minutes; set `requestTimeout` to fail sooner. A query that fails is logged, and the next one runs at the next period.

## Configuration Options

The following table summarizes the configuration options available for the `solr-source` Kamelet:

     
| Property | Name | Description | Type | Default | Example |
| --- | --- | --- | --- | --- | --- |
| **collection** | Collection | **Required** The name of the Solr collection, or of the core on a Solr server that does not run in SolrCloud mode, to query. | string |  | products |
| **period** | Period between Polls | **Required** How long to wait between two queries, in milliseconds. For example, 60000 is one minute. | integer | 10000 | 60000 |
| **query** | Query | **Required** The query to run, in the Solr query syntax, as given in the `q` parameter of a Solr search, such as `*:*` for every document or `status_s:new`. | string |  | status\_s:new |
| **servers** | Servers | **Required** The address of the Solr server, as `host:port`, without `http://` and without the `/solr` path. The port of Solr is 8983 by default. | string |  | solr.example.com:8983 |
| **certificate** | Certificate | The certificate of Solr, or of the certificate authority (CA) that signed it, as a PEM or DER file encoded in base64 on one line, such as the output of `base64 -w0 solr.crt` (`base64 -i solr.crt` on macOS). Needed when Solr uses a self-signed certificate, or one that Java does not trust. When it is not set, the certificates that Java trusts are used. Only used when `enableSSL` is true. | string |  |  |
| **connectionTimeout** | Connection Timeout | How long to wait for the connection to Solr, in milliseconds. When it is not set, it is 60000, which is one minute. | integer |  | 5000 |
| **enableSSL** | Enable SSL | If true, it connects with HTTPS. Leave it false for a Solr that is reached with plain HTTP. | boolean | false |  |
| **password** | Password | The password of the Solr user in `username`. | string |  |  |
| **requestHandler** | Request Handler | The path of the search handler of the collection that runs the query, such as `/query` or `/newOrders`, a handler defined in the configuration of the collection, for example with its own defaults or filters. When it is not set, `/select` is used. | string |  | /query |
| **requestTimeout** | Request Timeout | How long to wait for the answer of Solr to each query, in milliseconds. When Solr has not answered in time, the query fails, the error is logged, and the next query runs at the next period. When it is not set, it is 600000, which is 10 minutes. | integer |  | 30000 |
| **size** | Maximum Documents | The most documents each query returns, as the `rows` parameter of a Solr search. When it is not set, Solr decides, which is 10 with the usual Solr settings. | integer |  | 100 |
| **username** | Username | The Solr user to log in as, with Basic authentication. Leave it out for a Solr without login. | string |  |  |

## Dependencies

At runtime, the `solr-source` Kamelet relies upon the presence of the following dependencies:

-   camel:solr
    
-   camel:timer
    
-   camel:jackson3
    
-   camel:kamelet
    

## Camel JBang usage

### **Prerequisites**

-   You’ve installed [JBang](https://www.jbang.dev/).
    
-   You have executed the following command:
    

```shell
jbang app install camel@apache/camel
```

Supposing you have a file named route.yaml with this content:

```yaml
- route:
    from:
      uri: "kamelet:solr-source"
      parameters:
        .
        .
        .
      steps:
        - to:
            uri: "kamelet:log-sink"
```

You can now run it directly through the following command

```shell
camel run route.yaml
```

## Solr Source Kamelet Description

### Connection and authentication

This Kamelet connects to Solr over plain HTTP by default. For a Solr that is reached with HTTPS, set `enableSSL` to true. When Solr uses a self-signed certificate, or one that Java does not trust, give the certificate of Solr, or of the certificate authority that signed it, in `certificate`, encoded in base64 on one line, for example with `base64 -w0 solr.crt`.

For a Solr with Basic authentication, set the `username` and `password` properties; leave them out for a Solr without login.

### Output format

The Kamelet runs the configured query at every `period`, and produces one message per query: the answer of Solr as JSON text, with the documents found under `response`. Every query returns all the matching documents again, not only the new ones, but at most `size` of them, or 10 with the usual Solr settings when `size` is not set.

### Configuration

The Kamelet requires the following properties:

-   `servers`: the Solr server, as `host:port`
    
-   `collection`: the collection, or the core, to query
    
-   `query`: the query, in the Solr query syntax, such as `status_s:new`
    
-   `period`: the time between two queries, in milliseconds
    

Optional properties include `size` (the most documents each query returns), `requestHandler` (the search handler that runs the query), `connectionTimeout` and `requestTimeout`, `enableSSL` and `certificate` (HTTPS), and `username` and `password` (Basic authentication).

### Request handler and timeouts

The query runs on the `/select` handler of the collection. To run it on another search handler, defined in the configuration of the collection, for example with its own defaults or filters, give its path in `requestHandler`, such as `/query`.

When Solr does not answer, the query fails only after 10 minutes. `requestTimeout` is how long to wait for the answer of Solr to each query, and `connectionTimeout` how long to wait for the connection, both in milliseconds. A query that fails is logged, and the next one runs at the next period.

### Usage example

```yaml
- route:
    from:
      uri: "kamelet:solr-source"
      parameters:
        servers: "solr.example.com:8983"
        collection: "products"
        query: "status_s:new"
        period: 60000
      steps:
        - to:
            uri: "kamelet:log-sink"
```

### Example with more than 10 documents and a timeout

```yaml
- route:
    from:
      uri: "kamelet:solr-source"
      parameters:
        servers: "solr.example.com:8983"
        collection: "orders"
        query: "status_s:new"
        period: 60000
        size: 500
        requestTimeout: 30000
      steps:
        - to:
            uri: "kamelet:log-sink"
```

## Kamelet source file

[https://github.com/apache/camel-kamelets/blob/main/kamelets/solr-source.kamelet.yaml](https://github.com/apache/camel-kamelets/blob/main/kamelets/solr-source.kamelet.yaml)