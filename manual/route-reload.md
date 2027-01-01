# Route Reload

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

While you write a route, Camel can watch your files: you save, and the new version of the route runs about two seconds later, without a restart.

> **Warning**
> This is for development, not for production.

## Example

With the Camel CLI, add `--dev`:

```bash
camel run * --dev
```

Change something in a route, and save the file. The log shows which routes Camel has loaded again:

```text
Routes reloaded summary (total:3 started:3 changed:2)
    Started orders (direct://orders) (source: orders.yaml:3) (changed)
    Started stock (direct://stock) (source: orders.yaml:9)
    Started audit (direct://audit) (source: orders.yaml:14) (new)
```

What is reloaded with `--dev`: routes in YAML, XML and Java, beans, and `application.properties`.

## Turning It On

 
| Application | How |
| --- | --- |
| Camel CLI | `camel run --dev` |
| Maven project with Camel Main | [`mvn camel:dev`](camel-maven-plugin.md#_cameldev), or the properties below |
| Spring Boot | The properties below |
| Quarkus | `mvn quarkus:dev`. Quarkus has its own reload, so do not use the one of Camel |
| Your own `CamelContext` | The Java code below |

**Properties**

```properties
camel.main.routes-reload-enabled = true
camel.main.routes-reload-directory = src/main/resources/camel
```

**Java**

```java
RouteWatcherReloadStrategy reload = new RouteWatcherReloadStrategy("src/main/resources/camel");
reload.setPattern("*.yaml");
context.addService(reload);
```

Camel watches files, and cannot watch the classpath. So set the directory of the **source** files, such as `src/main/resources/camel`. Set this only in the configuration for development, such as in `application-dev.properties`.

### Java Routes and Gradle

By default, a reload first removes all routes, and then loads the files again. With `camel run --dev`, this is no problem. In a Maven or Gradle project, it has two consequences:

-   **The routes of your `RouteBuilder` classes are gone after the first reload**, because there is no file to load them from.
    
-   In a Gradle project, the reload fails with `duplicate route id detected`. Camel knows that `src/main/resources` and `target/classes` of Maven have the same files, but does not know the folders of Gradle.
    

In both cases, let Camel replace only the routes of the file that you have saved:

```properties
camel.main.routes-reload-remove-all-routes = false
```

Then give each route an id of its own, because Camel finds the old version of a route by its id.

## What Happens When You Save

 
| You save | What Camel does |
| --- | --- |
| A route | Runs the new version. `(changed)` in the log means that the [checksum](routes.md#_route_checksum_and_revision) of the route is another one. The other routes start again, too, but are the same. |
| A file with a mistake | Logs the error, and goes on with the last version that worked. Fix the mistake and save again. |
| A new file with a mistake | Logs the error. The other routes run. |
| `application.properties` | Sets the options of the components again, and starts the routes with the new values. |
| Nothing, but delete a file | Removes its routes. |
| A template, such as for XSLT or Velocity | Uses it for the next message. For this, Camel turns off the option `contentCache` of these components. If you have set the option yourself, Camel does not change it. |

For the mistake, the log says that the old routes are back:

```text
Reload failed due to: Failed to create route: orders (source: file:orders.camel.yaml): [...]
Cannot auto create component: timmer. The previous routes were restored (1 route(s) running,
1 from the last loaded content of the changed file); the changed file loads on its next save
```

With `routes-reload-remove-all-routes = false`, a route whose new version has a mistake does not come back until you have fixed it.

## Options

With Camel Main, the Camel CLI and Spring Boot, each option starts with `camel.main.`:

  
| Option | Description | Default |
| --- | --- | --- |
| `routesReloadEnabled` | Turns the reload on | `false` |
| `routesReloadDirectory` | The folder to watch | `src/main/resources/camel` |
| `routesReloadDirectoryRecursive` | Watches the subfolders, too | `false` |
| `routesReloadPattern` | The files to watch, separated by commas. With `!`, you leave something out: `*,!inbox/**` is every file but those in the folder `inbox` | `*.yaml,*.xml` |
| `routesReloadInterval` | How often Camel looks for changes, in milliseconds. Files that you save within this time are one reload | `2000` |
| `routesReloadRemoveAllRoutes` | Removes all routes before it loads the files again. With `false`, only the routes of the saved file are replaced, see [above](#_must_use_route_ids) | `true` |
| `routesReloadRestartDuration` | Starts the time of `durationMaxSeconds` again after a reload | `false` |

If a route writes files into the folder that Camel watches, each message can start a reload. Leave the folder of these files out, with the pattern or with `camel run --dev --data-dir=inbox`.

## See Also

-   [Context Reload](context-reload.md), which starts the routes again when a password has changed, also in production
    
-   [An example with YAML](https://github.com/apache/camel-examples/tree/main/main-yaml) and [one with XML](https://github.com/apache/camel-examples/tree/main/main-xml)