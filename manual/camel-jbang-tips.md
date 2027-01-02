# Camel CLI - Tips and Recipes

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Shortcuts and techniques for `camel run` and `camel init` that save time once you know the basics.

 
| You want to | Use |
| --- | --- |
| Try code you just copied | [`camel run clipboard.yaml`](#_run_from_clipboard) |
| Run a one-line route | [`camel run --code='...'`](#_run_with_inline_code) |
| Type in missing configuration at startup | [`camel run --prompt`](#_interactive_prompt_for_placeholder_values) |
| Run a route whose systems you cannot reach | [`camel run --stub=remote`](#_stub_components) |
| Run an example from GitHub or a gist | [`camel run https://github.com/...`](#_run_from_github) |
| Copy an example from GitHub to edit it | [`camel init https://github.com/...`](#_download_from_github) |
| Change the source of a running integration over HTTP | [`curl -T` to `/q/upload`](#_upload_files_via_http) |
| Keep a long command line in a file | [`camel @run.txt`](#_arguments_from_a_file) |

## Run from clipboard

Run a route directly from the OS clipboard — copy some code, then run it:

```bash
camel run clipboard.yaml
```

The extension tells the CLI which DSL the clipboard content uses (`yaml`, `java`, `xml`).

You can also run from clipboard in dev mode for live reload:

```bash
camel run clipboard.yaml --dev
```

Edit your code, copy it again, and Camel reloads automatically.

> **Note**
> The clipboard is for `camel run` only. To export the route, save it to a file first, then export that file.

## Run with inline code

For quick one-liners, pass the route directly on the command line:

```bash
camel run --code='from("kamelet:beer-source").to("log:beer")'
```

Limitations:

-   Java DSL only
    
-   Wrap code in single quotes so you can use double quotes inside
    
-   All routes must fit in a single `--code` parameter
    
-   The default in-process runtime only (not with `--runtime`)
    

`--code` can also name a `.java` file that holds bare route definitions (no `public class` around them):

_Java-only: bare route definition for --code_

```java
from("timer:java?period=1000")
    .setBody()
        .simple("Hello from ${routeId}")
    .log("${body}");
```

```bash
camel run --code=quick.java
```

## Interactive prompt for placeholder values

Run with `--prompt` to have Camel ask for missing values at startup:

```bash
camel run foo.java --prompt
```

Camel asks for each unresolved \`{{placeholder}}\` in the terminal. Placeholders with default values (e.g. \`{{time:1000}}\`) can be accepted by pressing Enter.

This is useful for prototypes where you want users to enter custom values quickly. Values can also be pre-configured in `application.properties`. `--prompt` needs an interactive terminal: without one, `camel run --prompt` exits with code `2`.

## Stub components

When troubleshooting a route that uses components you cannot connect to (JMS brokers, databases, etc.), stub them out:

```bash
camel run myroute.java --stub=jms
```

Camel replaces the stubbed component with an in-memory substitute, keeping the original endpoint URIs. You can then send test messages with:

```bash
camel cmd send --body='Something here'
```

Other stub options:

```bash
camel run myroute.java --stub=jms:inbox    # stub a specific endpoint
camel run myroute.java --stub=jms,sql      # stub multiple components
camel run myroute.java --stub=remote       # stub all remote components
camel run myroute.java --stub=all          # stub everything
```

The `remote` flag uses the Camel catalog to determine which components connect to external systems.

A stub gives nothing back: a route that looks up a customer goes on without the customer. With `--stub-answers=<folder>` the stubs give the answers of a recording, see [Developing with recorded answers](camel-jbang-replay.md#_developing_with_recorded_answers).

Stubs need the default runtime, `--runtime=jbang`. With another runtime the real systems are called, and `camel run` warns about it.

Use `camel cmd stub` to list stubbed endpoints, and `camel cmd stub --browse` to browse their messages.

## Run from GitHub

Run a route directly from a GitHub repository:

```bash
camel run github:apache:camel-kamelets-examples:jbang/hello-java/Hey.java
```

Or use the full HTTPS URL — copy it from your browser:

```bash
camel run https://github.com/apache/camel-kamelets-examples/tree/main/jbang/hello-java
```

Wildcards work too:

```bash
camel run https://github.com/apache/camel-kamelets-examples/tree/main/jbang/languages/rou*
```

If you hit a GitHub rate limit on directory or wildcard URLs, set a `GITHUB_TOKEN` environment variable before running the command. The token is forwarded as an `Authorization: Bearer` header only to `api.github.com` (the directory-listing API) — it is never sent to other hosts:

```bash
export GITHUB_TOKEN=ghp_...
camel run https://github.com/myorg/my-org-examples/tree/main/jbang/hello-java
```

### Run from GitHub gists

Gists are a quick way to share small Camel routes:

```bash
camel run https://gist.github.com/davsclaus/477ddff5cdeb1ae03619aa544ce47e92
```

A gist can contain multiple files (routes, properties, Java beans) — the CLI gathers them all.

## Download from GitHub

Download examples from GitHub to local disk for editing:

```bash
camel init https://github.com/apache/camel-kamelets-examples/tree/main/jbang/dependency-injection
camel run *
```

Use `--directory` to download into a specific folder:

```bash
camel init https://github.com/apache/camel-kamelets-examples/tree/main/jbang/dependency-injection \
    --directory=myproject
```

Single files and gists work the same way:

```bash
camel init https://github.com/apache/camel-kamelets-examples/blob/main/jbang/hello-yaml/hello.camel.yaml
camel init https://gist.github.com/davsclaus/477ddff5cdeb1ae03619aa544ce47e92
```

## Upload files via HTTP

When running with `--source-dir` and `--console`, you can upload, change, or delete the source files of the integration over HTTP. With `--dev`, the routes reload when a file changes:

```bash
camel run --source-dir=mycode --console --dev
```

Upload or update a file:

```bash
curl -T bar.java http://localhost:8080/q/upload/bar.java
```

Delete files (wildcards supported):

```bash
curl -X DELETE http://localhost:8080/q/upload/bar.java
curl -X DELETE http://localhost:8080/q/upload/*.java
curl -X DELETE http://localhost:8080/q/upload/*
```

> **Warning**
> The upload has no authentication: anyone who reaches the port can change the routes. It is for development on your own machine only.

## Arguments from a file

A long command line can be kept in a file, and given as `@file`: the CLI replaces it with the arguments in that file.

For example, `run.txt` with:

```text
# the routes and the options to run them with
run orders.yaml payments.yaml
--dev
--property=app.name="My Shop"
```

```bash
camel @run.txt
camel run @routes.txt --dev
```

The arguments are separated by spaces or line breaks, quotes group words, a line that starts with `#` is a comment, and a file can name other files with `@`. Use `@@` for an argument that starts with `@` itself. A file that does not exist is a usage error (exit code `2`).