# Platform Http Main

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.0**

The camel-platform-http-main is an embedded HTTP server for `camel-main` standalone applications.

The embedded HTTP server is using VertX from the `camel-platform-http-vertx` dependency.

## Enabling

The HTTP server for `camel-main` is disabled by default, and you need to explicitly enable this by setting `camel.server.enabled=true` in application.properties.

## Auto-detection from classpath

To use this implementation all you need to do is to add the `camel-platform-http-main` dependency to the classpath. Then, the platform http component should auto-detect this.

## Uploading and downloading files

The embedded HTTP server comes with a set of features out of the box (management, development and user services), that can be enabled.

These features are as follows:

-   `/` - Serving static content such as html, javascript, css, and images to make it easy to embed very small web applications.
    
-   `/observe/info` - Report basic information about Camel
    
-   `/observe/health` - Health checks
    
-   `/observe/jolokia` - To use Jolokia to expose JMX over HTTP REST
    
-   `/observe/metrics` - Metrics in Prometheus format (needs `camel-micrometer-prometheus`)
    
-   `/q/dev` - Developer console that provides a lot of statistics and information (supports both GET and POST; POST accepts a JSON body)
    
-   `/q/upload` - Uploading source files, to allow hot reloading.
    
-   `/q/download` - Downloading source files, to allow inspecting
    
-   `/q/send` - Sending messages to the Camel application via HTTP
    

You configure these features in the `application.properties` file using the `camel.server.xxx` and `camel.management.xxx` options.

### Downloading files

File download is enabled with `camel.management.downloadEnabled=true`.

Calling `/q/download` without a file name returns a list of the files that can be downloaded. By default, the list only contains the source files of the routes (such as `*.camel.yaml` files). To also list the resources of the application, add the `classpath=true` query parameter. These are the resources from the classpath directories (such as `target/classes`) and from the application JAR when the application is packaged, and when using `camel run` the files from the project directory (such as `application.properties` and `openapi.json`). The content of the dependency JARs is not included.

```bash
# list route source files
curl http://localhost:8080/q/download

# list route source files and the resources of the application
curl http://localhost:8080/q/download?classpath=true
```

The list can be filtered with an Ant-style pattern as the file name, for example to list only the properties files:

```bash
curl http://localhost:8080/q/download/*.properties?classpath=true
```

When the `Accept` header includes `html` (such as from a web browser), the list is returned as HTML links.

To download a file, call `/q/download/` followed by the file name. The file is resolved from the classpath first, then from the route source files, and when using `camel run` from the project directory. A file on the classpath can be downloaded even if it is not listed (when not using `classpath=true`).

```bash
curl http://localhost:8080/q/download/application.properties
```

## Static files

The server can serve the files of a small web application, next to your routes:

```properties
camel.server.enabled=true
camel.server.staticEnabled=true
camel.server.staticSourceDir=web
camel.server.staticContextPath=/ui
```

 
| Request | File |
| --- | --- |
| `/ui/` | `web/index.html` |
| `/ui/page.html` | `web/page.html` |
| `/ui/css/main.css` | `web/css/main.css` |

The default of `staticContextPath` is `/`. A route with the same path goes first.

A file that is not in the directory is looked up on the classpath, in the root and in `META-INF/resources`. So you can also put the files in the JAR of the application.

> **Warning**
> Everything on the classpath can be fetched this way, such as `application.properties` in the JAR. Without `staticSourceDir`, so can all files of the directory where the application was started. Turn this on for development and demos only, or when there are no secrets in these places. For a public website, use a web server.

## File uploads

[Platform HTTP](../platform-http-component.md#_file_attachments_handling) explains how a route gets an uploaded file. The server has these options for it:

  
| Option | Default | Description |
| --- | --- | --- |
| `camel.server.maxBodySize` | 10 MB | A larger request is answered with status 413. `-1` is no limit. |
| `camel.server.fileUploadEnabled` | `true` | Whether to accept `multipart/form-data` with files. |
| `camel.server.fileUploadDirectory` | a new directory in `java.io.tmpdir` | Where the files are while the route runs. |
| `camel.server.deleteUploadedFilesOnEnd` | `true` | Whether to delete them after the response. To keep a file, let the route copy it. |
| `camel.server.mergeFormAttributes` | `true` | Whether the other fields of the form become headers of the message. |

## Sharing the port with the management server

The management features (`/observe/...` and `/q/...`) are served by the HTTP management server (`camel.management.enabled=true`). When the HTTP server is enabled as well and both have the same port (`camel.server.port` and `camel.management.port` both default to 8080), the management server does not start a server of its own. The HTTP server serves the management endpoints instead, with its own host, path, SSL and authentication. For example, authentication configured on the HTTP server for `/*` applies to the management endpoints too.

The HTTP server cannot apply the host, path, SSL (`useGlobalSslContextParameters`) or authentication options of the management server. Camel therefore fails to start when the management server shares the port and one of them is configured (a host or path equal to the one of the HTTP server is accepted). Give the management server a port of its own to apply them:

```properties
camel.server.enabled=true
camel.server.port=8080

camel.management.enabled=true
camel.management.port=8081
camel.management.host=127.0.0.1
camel.management.healthCheckEnabled=true
```

## CORS

The embedded HTTP server can handle CORS (Cross-Origin Resource Sharing), so a web application served from another origin can call the routes from a browser. When enabled, the server answers preflight requests (`OPTIONS` with an `Origin` header) itself, and adds the `Access-Control-*` headers to the responses of the other requests with an `Origin` header.

```properties
camel.server.enabled=true
camel.server.corsEnabled=true
camel.server.corsOrigins=https://app.example.com,https://admin.example.com
camel.server.corsMethods=GET,POST,PUT
camel.server.corsHeaders=Content-Type,X-Request-Id
camel.server.corsExposedHeaders=X-Total-Count
camel.server.corsAccessControlMaxAge=3600
```

A request from an origin in `corsOrigins` is answered with `Access-Control-Allow-Origin` set to that origin, and `Access-Control-Allow-Credentials=true`. A request from another origin gets no `Access-Control-Allow-Origin` header, so the browser blocks the response. When `corsOrigins` is not set, the origin of every request is allowed (sent back as `Access-Control-Allow-Origin`), but without credentials. Set `corsOrigins` for anything other than a public API.

When `corsMethods` or `corsHeaders` is not set, the methods and headers asked for in the preflight request are allowed. `corsAccessControlMaxAge` is in seconds; when not set, the `Access-Control-Max-Age` header is not sent.

## Sessions

The embedded HTTP server can keep a session for each client, identified by a session cookie (Vert.x `SessionHandler`):

```properties
camel.server.enabled=true
camel.server.sessionEnabled=true
camel.server.sessionCookieName=my-session
camel.server.sessionCookieSecure=true
camel.server.sessionCookieSameSite=lax
camel.server.sessionTimeout=600000
```

The session cookie is `HttpOnly` and `SameSite=Strict` by default. Set `sessionCookieSecure=true` when the server is served over HTTPS (or behind a proxy that terminates TLS), so the browser only sends the cookie over HTTPS. The sessions are stored in the memory of the application (`sessionStoreType=local`). Use `sessionStoreType=clustered` to store them in the cluster of a clustered Vert.x instance, which you must then bind in the registry.

All the `camel.server.*` options are listed in [Camel Main](../../4.22.x/others/main.md).

## JWT authentication

The embedded HTTP server can validate JWT bearer tokens on incoming requests. Token signatures are verified against a keystore, and the `exp` and `nbf` claims are checked.

`jwtIssuer` and/or `jwtAudience` must be set so that the `iss` and `aud` claims are validated as well. Without them a token is accepted on the strength of its signature and expiry alone, which means any unexpired token signed by a key the keystore trusts is accepted no matter which issuer minted it or which audience it was intended for. The server therefore fails to start when a JWT keystore is configured but neither value is set.

```properties
camel.server.enabled=true
camel.server.authenticationEnabled=true
camel.server.authenticationPath=/*

camel.server.jwtKeystoreType=jks
camel.server.jwtKeystorePath=keystore.jks
camel.server.jwtKeystorePassword=changeme

camel.server.jwtIssuer=https://issuer.example.com
camel.server.jwtAudience=api,internal-api
```

`jwtAudience` accepts a comma-separated list of values. A token is accepted if its `aud` claim contains any of the configured values.

If a deployment genuinely wants signature and expiry validation only, set `camel.server.jwtAllowMissingIssuerAndAudience=true` to allow the server to start without an issuer or an audience.

The same options are available on the management server as `camel.management.jwtIssuer`, `camel.management.jwtAudience` and `camel.management.jwtAllowMissingIssuerAndAudience`.

### Keystore aliases

Vert.x only uses the keys of the JWT keystore whose alias is the name of a JWT algorithm: `HS256`, `HS384`, `HS512`, `RS256`, `RS384`, `RS512`, `ES256K`, `ES256`, `ES384` or `ES512`. A key stored under another alias, such as the `keycloak` alias of a Keycloak realm export, is not used, and every signed token is then rejected with HTTP 401 (`JWT is in unsecured mode but token is signed`). The server therefore fails to start when the keystore has no such alias, or when the key under it cannot be read with the keystore password (`jwtKeystorePassword`). Rename the alias of the key to its algorithm, for example:

```bash
keytool -changealias -alias keycloak -destalias RS256 -keystore keycloak-realm.p12 -storetype PKCS12
```

## The Authorization header

When the server authenticates a request (`camel.server.authenticationEnabled=true`, with basic or JWT authentication), the `Authorization` header of the request is not passed on to the route: it is removed from the message once the credential has been checked. A request to a path that is not under `authenticationPath` keeps the header as sent.

## See More

-   [Platform HTTP Vert.x](platform-http-vertx.md)