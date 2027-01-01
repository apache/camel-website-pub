# HTTP Management Server

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The HTTP management server is a small HTTP server that Camel Main embeds in the application to serve the management endpoints: health checks for Kubernetes probes, metrics for Prometheus, basic information, Jolokia, and a set of endpoints for development such as the developer console.

Use it when you run Camel standalone, with Camel Main or the Camel CLI, and a platform or a tool needs to ask the application how it is doing over HTTP. It is separate from the HTTP server that serves your own `platform-http` and REST DSL routes (`camel.server.*`), so the management endpoints can have their own port, address and authentication.

> **Note**
> The HTTP management server is for Camel Main only. With Camel Spring Boot and Camel Quarkus, the runtime serves health and metrics (Spring Boot Actuator, Quarkus extensions), and the `camel.management.*` options do not apply.

![The HTTP management server serves the production endpoints under /observe to Kubernetes probes, Prometheus and Jolokia clients, and the development-only endpoints under /q and /mcp to developers, and reads its data from the CamelContext](_images/management-http-server-endpoints.svg)

## Enabling the server

The server is off by default. It needs `camel-platform-http-main` on the classpath, and you turn it on and pick the endpoints in `application.properties`:

```properties
camel.management.enabled = true
camel.management.port = 9000
camel.management.healthCheckEnabled = true
camel.management.infoEnabled = true
```

Each endpoint has its own option, and they are all off by default, so `camel.management.enabled=true` alone starts a server that serves nothing. When the server starts, Camel logs the endpoints it serves:

```text
INFO  MainHttpServerUtil : HTTP Management endpoints summary
INFO  MainHttpServerUtil :     http://0.0.0.0:9000/observe/info      (GET)    (produce:application/json)
INFO  MainHttpServerUtil :     http://0.0.0.0:9000/observe/health    (GET)    (produce:application/json)
```

The defaults are port `8080`, host `0.0.0.0` (all network interfaces) and context path `/`. Port `0` picks a free port.

### The Camel CLI and camel-observability-services

With the Camel CLI you rarely set these options yourself:

-   `camel run --observe` adds [camel-observability-services](../components/4.22.x/others/observability-services.md), which turns the server on with health checks and metrics, on port `9876`.
    
-   `camel run --console` turns it on with the developer console, health checks, info and Jolokia, on port `8080`.
    
-   `--management-port` sets the port, for example `camel run orders.camel.yaml --observe --management-port=9000`.
    

The routes are served by the HTTP server, on the port of `camel.server.port` (default `8080`). With `--console` alone both servers have port `8080` by default, and share it.

`camel-observability-services` is also the quickest way to the production endpoints in a Camel Main application: the dependency alone presets these options (your own values win):

```properties
camel.management.enabled=true
camel.management.port=9876
camel.management.metricsEnabled=true
camel.management.healthCheckEnabled=true
camel.management.healthPath=/observe/health
camel.health.exposure-level=full
camel.metrics.enabled=true
camel.metrics.path=/observe/metrics
```

> **Tip**
> The default port of the management server is `8080`. Port `9876` is the preset of `camel-observability-services`, which is why many examples use it.

### Sharing the port with the HTTP server

When the HTTP server (`camel.server.enabled=true`) is on as well, and both servers have the same port (both default to `8080`), the management server does not start a server of its own: the HTTP server serves the management endpoints, with its own host, path, SSL and authentication. Camel then fails to start if you configured a host, path, SSL or authentication for the management server, as the HTTP server cannot apply them. Give the management server a port of its own to keep the two apart, see [Sharing the port with the management server](../components/4.22.x/others/platform-http-main.md#_sharing_the_port_with_the_management_server).

## Endpoints

   
| Path | Option | Also needs | What it serves |
| --- | --- | --- | --- |
| `/observe/health` `/observe/health/live` `/observe/health/ready` | `healthCheckEnabled` (path: `healthPath`) | `camel-health` | The status of the [health checks](health-check.md): all, liveness or readiness. HTTP status `503` when the application is DOWN. |
| `/observe/metrics` | `metricsEnabled` (path: `camel.metrics.path`) | `camel-micrometer-prometheus` and `camel.metrics.enabled=true` | Metrics in the Prometheus format, see [Micrometer Prometheus](../components/4.22.x/others/micrometer-prometheus.md). |
| `/observe/info` | `infoEnabled` (path: `infoPath`) |  | JSON with the OS, Java and Camel details: name, version, profile, status, routes and message counters. |
| `/observe/jolokia` | `jolokiaEnabled` (path: `jolokiaPath`) | `camel-platform-http-jolokia` | [JMX](jmx.md) over HTTP for Jolokia clients such as Hawtio, see [Platform HTTP Jolokia](../components/4.22.x/others/platform-http-jolokia.md). |
| `/q/dev` | `devConsoleEnabled` | `camel-console` and `camel.main.devConsoleEnabled=true` | The [developer console](camel-console.md), as text or JSON. |
| `/q/send` | `sendEnabled` |  | Sends the request body to an endpoint, given in the `endpoint` header (an endpoint URI or a route id). |
| `/q/upload/{name}` | `uploadEnabled` | `uploadSourceDir` | HTTP `PUT` writes a file to `uploadSourceDir`, and `DELETE` removes it, to change routes and code that are reloaded. |
| `/q/download` | `downloadEnabled` |  | Lists and downloads the route files and resources, see [Downloading files](../components/4.22.x/others/platform-http-main.md#_downloading_files). |
| `/q/openapi` | `openapiUiEnabled` |  | Swagger UI for the OpenAPI document of the REST DSL (at `openapiUiSpecPath`, by default `/q/openapi.json`). |
| `/mcp` | `mcpEnabled` (path: `mcpPath`) | `camel-mcp-server`, `camel run --mcp` | MCP tools for development and diagnostics. |

The options are under `camel.management.` unless the full name is given. The paths are relative to `camel.management.path`.

> **Warning**
> The endpoints under `/q` and `/mcp` let a caller read the route files, change them and send messages into the application. They are for development only: their options are flagged `insecure:dev`, so the [security policy](security-policy.md) reports them, and stops the startup with the `prod` [profile](profiles.md).

### Health endpoint

The health endpoint is what Kubernetes probes and load balancers call. `/observe/health` runs all the health checks, `/observe/health/live` the liveness checks and `/observe/health/ready` the readiness checks. The answer is HTTP `200` when the application is UP and `503` when it is DOWN.

How much the answer shows is the exposure level, `camel.health.exposureLevel`: `default` lists only the checks that are DOWN, `full` lists all of them, and `oneline` gives only the status. A request can ask for another level with the `exposureLevel` query parameter, and for more details with `data=true` and `stackTrace=true`.

A route run with `camel run hello.camel.yaml --observe --management-port=9000` (the exposure level is `full`; the answer is one line, shown formatted):

```bash
$ curl http://localhost:9000/observe/health
{
  "status": "UP",
  "checks": [
    { "name": "context", "status": "UP" },
    { "name": "route-controller", "status": "UP" },
    { "name": "security-policy", "status": "UP" },
    { "name": "route:hello", "status": "UP" },
    { "name": "consumer:hello", "status": "UP" }
  ]
}
```

With the `default` exposure level and everything UP, the answer is only the status:

```bash
$ curl http://localhost:9000/observe/health
{"status":"UP"}
```

## Authentication

By default the management server does not authenticate the requests. Turn on authentication with `authenticationEnabled=true` and one of two mechanisms:

-   HTTP Basic authentication, when `basicPropertiesFile` is set.
    
-   JWT bearer tokens, when `jwtKeystoreType` is set (and `basicPropertiesFile` is not).
    

`authenticationPath` limits authentication to some paths, such as `/q/*`. When it is not set, every request needs authentication (`/*`).

### HTTP Basic authentication

The users are in a properties file, in the format of the Vert.x `PropertyFileAuthentication` (`user.<name>=<password>,<role>`), as a file path or a classpath resource:

```properties
# management-users.properties
user.ops=changeit,admin
```

```properties
camel.management.enabled = true
camel.management.port = 9000
camel.management.healthCheckEnabled = true
camel.management.authenticationEnabled = true
camel.management.basicPropertiesFile = management-users.properties
```

```bash
$ curl -i http://localhost:9000/observe/health
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="vertx-web"

$ curl -u ops:changeit http://localhost:9000/observe/health
{"status":"UP"}
```

### JWT authentication

The server checks the signature of the token with the keys of a keystore. Vert.x only uses the keys whose alias is the name of a JWT algorithm, such as `RS256` or `HS256`, and Camel fails to start when the keystore has none.

```properties
camel.management.authenticationEnabled = true
camel.management.jwtKeystoreType = pkcs12
camel.management.jwtKeystorePath = management-jwt.p12
camel.management.jwtKeystorePassword = {{env:JWT_KEYSTORE_PASSWORD}}
camel.management.jwtIssuer = https://sso.example.com
camel.management.jwtAudience = camel-management
```

Set `jwtIssuer`, `jwtAudience` or both. Without them the server fails to start, as it would accept any token that has a valid signature and has not expired. To accept that anyway, set `jwtAllowMissingIssuerAndAudience=true` (an `insecure:dev` option).

### Authentication enabled without a mechanism

With `authenticationEnabled=true` but neither `basicPropertiesFile` nor `jwtKeystoreType`, the server logs a warning and starts **without** authentication. With the `prod` [profile](profiles.md) it refuses to start instead:

```text
java.lang.IllegalStateException: Authentication is enabled (authenticationEnabled=true) but no authentication
mechanism is configured: neither a basic-auth properties file (basicPropertiesFile) nor a JWT keystore
(jwtKeystoreType) is set. Refusing to start the HTTP management server in the prod profile without authentication.
```

The `prod` profile only checks this mistake: it does not require authentication. A server with `authenticationEnabled=false` starts open, in every profile.

> **Warning**
> The default host `0.0.0.0` binds the server to all the network interfaces of the machine. Without authentication, anyone who can reach the port can call every endpoint you enabled. Securing the server is the responsibility of the operator: bind it to a local or internal address (`camel.management.host=127.0.0.1`), keep the port behind a firewall or a Kubernetes network policy, turn on authentication, and never enable the endpoints under `/q` or `/mcp` in production.

## HTTPS

With `useGlobalSslContextParameters=true` the server serves HTTPS with the global SSL configuration (the `camel.ssl.*` options). When the global SSL configuration is enabled and you did not set this option, it is turned on automatically.

## Options

The options most often used. All 31 options, with their types, are listed in [Camel Main](../components/4.22.x/others/main.md), under `camel.management`.

  
| Option | Default | Description |
| --- | --- | --- |
| `camel.management.enabled` | `false` | Whether the server is enabled. |
| `camel.management.host` | `0.0.0.0` | The host name or IP address to bind to. `0.0.0.0` binds to all network interfaces. |
| `camel.management.port` | `8080` | The port. `0` picks a free port. |
| `camel.management.path` | `/` | The context path of all the endpoints, such as `/management`. |
| `camel.management.healthCheckEnabled` | `false` | Serve the health checks. |
| `camel.management.healthPath` | `/observe/health` | The path of the health endpoint. |
| `camel.management.metricsEnabled` | `false` | Serve the metrics, at `camel.metrics.path` (`/observe/metrics`). |
| `camel.management.infoEnabled` | `false` | Serve the info endpoint. |
| `camel.management.infoPath` | `/observe/info` | The path of the info endpoint. |
| `camel.management.jolokiaEnabled` | `false` | Serve Jolokia. |
| `camel.management.jolokiaPath` | `/observe/jolokia` | The path of the Jolokia endpoint. |
| `camel.management.devConsoleEnabled` | `false` | Serve the developer console at `/q/dev` (development only). |
| `camel.management.sendEnabled` | `false` | Serve `/q/send` (development only). |
| `camel.management.uploadEnabled` | `false` | Serve `/q/upload` (development only); needs `uploadSourceDir`. |
| `camel.management.uploadSourceDir` |  | The directory that uploaded files are written to. |
| `camel.management.downloadEnabled` | `false` | Serve `/q/download` (development only). |
| `camel.management.openapiUiEnabled` | `false` | Serve Swagger UI at `/q/openapi` (development only). |
| `camel.management.useGlobalSslContextParameters` | `false` | Serve HTTPS with the global SSL configuration. |
| `camel.management.authenticationEnabled` | `false` | Whether to authenticate the requests. |
| `camel.management.authenticationPath` |  | The paths that need authentication, such as `/q/*`. When not set, `/*`. |
| `camel.management.authenticationRealm` |  | The realm of the `WWW-Authenticate` header (`vertx-web` for Basic). |
| `camel.management.basicPropertiesFile` |  | The users file for HTTP Basic authentication. |
| `camel.management.jwtKeystoreType` |  | The keystore type (such as `jks` or `pkcs12`) for JWT authentication. |
| `camel.management.jwtKeystorePath` |  | The keystore with the keys that check the JWT signatures. |
| `camel.management.jwtKeystorePassword` |  | The password of the keystore. |
| `camel.management.jwtIssuer` |  | The expected issuer (`iss` claim) of the tokens. |
| `camel.management.jwtAudience` |  | The expected audience (`aud` claim), comma separated. |

## See also

-   [Health Checks](health-check.md)
    
-   [Observability Services](../components/4.22.x/others/observability-services.md)
    
-   [Platform HTTP Main](../components/4.22.x/others/platform-http-main.md), the embedded HTTP server for your own routes.
    
-   [Profiles](profiles.md)