# Docling - Server

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Docling](../docling-component.md)

The [Docling server](https://github.com/docling-project/docling-serve) keeps the models in memory, so it is faster than the command line, and several applications can use it.

## Start It

For development:

```bash
camel infra run docling
```

Or run the container yourself:

```bash
docker run -p 5001:5001 quay.io/docling-project/docling-serve:v1.43.0
```

The page `[http://localhost:5001/docs](http://localhost:5001/docs)` then shows its API. Without a container, `pip install docling-serve` and `docling-serve run` do the same.

## Connect

Set this once for all endpoints, in `application.properties`:

```properties
camel.component.docling.use-docling-serve = true
camel.component.docling.docling-serve-url = http://docling.example.com:5001
camel.component.docling.process-timeout = 120000
```

`processTimeout` is how long Camel waits for an answer, in milliseconds. The default of 30 seconds is too short for many PDF files, and for scanned pages.

> **Note**
> The server answers after about two seconds, also for a small document, as it looks every two seconds if the work is done. Its own setting `DOCLING_SERVE_SYNC_POLL_INTERVAL` changes this.

## Log In

The server has no password until you set one, with its environment variable `DOCLING_SERVE_API_KEY`. Camel sends the key like this:

```properties
camel.component.docling.authentication-scheme = API_KEY
camel.component.docling.authentication-token = {{env:DOCLING_API_KEY}}
```

> **Caution**
> Set both options. Without `authentication-scheme`, Camel does not send the token, and you get `Unauthorized`.

When a gateway in front of the server wants a bearer token, use the scheme `BEARER`.

### Log In with OAuth

When an identity provider gives out the tokens, add the dependency `camel-oauth`, and name a profile:

```properties
camel.component.docling.oauth-profile = docling

camel.oauth.docling.client-id = camel
camel.oauth.docling.client-secret = {{env:OAUTH_SECRET}}
camel.oauth.docling.token-endpoint = https://id.example.com/token
```

Camel gets a token, and a new one before it ends. When the profile is wrong, the route still starts, and the first message fails.

## Convert a Page of the Web

The server can download the document itself:

**Java**

```java
from("timer:once?repeatCount=1")
    .setBody(constant("https://camel.apache.org/manual/architecture.md"))
    .to("docling:CONVERT_TO_MARKDOWN?allowUrlSource=true")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="timer:once?repeatCount=1"/>
  <setBody>
    <constant>https://camel.apache.org/manual/architecture.md</constant>
  </setBody>
  <to uri="docling:CONVERT_TO_MARKDOWN?allowUrlSource=true"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:once
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: "https://camel.apache.org/manual/architecture.md"
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
            parameters:
              allowUrlSource: true
        - log:
            message: "${body}"
```

> **Warning**
> Do not take the URL from a user without a check. The server would also call addresses in your own network.

For many documents, see [Many Documents at Once](docling-batch-processing.md).