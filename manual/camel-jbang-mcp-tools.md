# Camel CLI MCP Server - Tools in Detail

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This page has the details of the tools of the [Camel CLI MCP Server](camel-jbang-mcp.md): what an argument changes, what an answer has, the limits, and what a tool sends, writes or refuses. You do not need it to connect an AI assistant, or to find the right tool. For that, see [All tools at a glance](camel-jbang-mcp.md#_all_tools_at_a_glance).

Only the tools with more to say are here, in the order of the tables of that page. An AI assistant gets the exact arguments of each tool from the MCP server itself.

## Arguments that many tools have

 
| Argument | What it does |
| --- | --- |
| `camelVersion` | Leave it out of a call to an authoring tool. Such a tool uses the version only when the Camel CLI, the project or a running integration has it, or another patch release of it. Otherwise the answer is for the version of the server, and a note says so. |
| `name`, `nameOrPid` | The running integration. See [Runtime introspection](camel-jbang-mcp.md#_runtime_introspection) for how it is chosen when you leave it out. |
| `headers` | A JSON object, or one `name=value` or `name: value` per line. The first `=` or `:` splits the line. It is the same on `camel_runtime_send`, `camel_runtime_http_request`, `camel_eval_expression` and `camel_runtime_chaos_experiment`. |
| `filter` of the runtime tools | Keeps what has the text anywhere, in any case. With a `*`, the text must match from the start, such as `kafka*`, or to the end, such as `*orders`. |
| `limit` of the runtime tools | Keeps the first ones. The answer says how many there are when the limit cuts it, and when nothing matches. |

The security and dependency tools are different: they check the `camelVersion` that you give.

A tool also takes some other names for its arguments, see [Argument names](camel-jbang-mcp.md#_argument_names).

## Authoring tools

### `camel_catalog_doc`

The tool answers from the Camel catalog. What you get depends on what you ask for:

 
| Call it with | To get |
| --- | --- |
| `name` of a component, data format, language, EIP or built-in bean | The description, the options and the Maven coordinates. For a component also the rules of its endpoint URI: which options are path parts, how to write it as `uri` plus `parameters` in YAML, placeholders, and `RAW()`. |
| `name=simple` | The syntax rules, and the names of the functions and operators by group. With `optionsFilter`, the matching ones with parameters and examples: a group such as `date`, a kind of operator such as `logical`, a name, or any other word. |
| `name` of a script language (`groovy`, `js`, `python`, `python3`, `quickjs`, `java`) or `template` | The variables that the script sees, and how to reach the Camel API from them. |
| `endpoint`, such as `kafka:orders?brokers=host:9092` | A check of the URI: unknown options with the closest real names, invalid values, missing path parts, and consumer options on a producer endpoint. |
| `name` of a full property key, such as `camel.server.port` or `camel.jbang.dependencies` | The group of `application.properties` keys that the key is in, the key first. |
| `kind=api`, or the name of a class such as `Exchange` | The Java API that a bean or a script calls, see [The Java API](#_the_java_api). |

The name does not have to be exact. The tool also finds:

-   an EIP by an alias (`fan-out`, `dedup`, `rate-limit`) or by its whole title. `matchedTerm` in the answer says what matched;
    
-   a page name of the catalog (`kafka-component`, `wireTap-eip`), and a name in another case;
    
-   the error handler, for a word about retries or redelivery.
    

An answer has at most 18 000 characters. When it is cut, a marker says what was left out.

#### Which options are listed

 
| Argument | What it does |
| --- | --- |
| `includeOptions` | `common` (the default) leaves out the deprecated and advanced options, and `omittedOptions` says how many. `required` lists the required ones, `all` lists everything, and `false` lists none. |
| `optionsFilter` | A word to find in the names, descriptions and groups of all options. Several words are separated by comma, such as `logStackTrace,logExhausted,maximumRedeliveries`, so one call checks all the options of a step. `unmatchedTerms` names each word that matches no option, and says what it is instead, such as a message header, or which options are close. |
| `limit` | How many options of a component are listed in full, the required ones first. The default is 20. The others are listed by name in `moreOptions`. |

These fields say where an option goes:

 
| Field | What it has |
| --- | --- |
| `configKey` | The `application.properties` key of a component option. |
| `scope` | `endpoint,component` for an option that both the endpoint and the component have. It is listed once. |
| `prefixOptions` | The options that take any parameter with a prefix, such as `mail.*` of `smtp`. |
| `nestedOptions` | For an EIP with `optionsFilter`: the options of its elements, each with the YAML key that it goes under. For example, `logStackTrace` of `onException` is an option of its `redeliveryPolicy`. |
| `oneOf` | The kinds of an element that is written as one of several. `yaml` shows how: the kind is the key, as in `errorHandler: {deadLetterChannel: ...}`, not `errorHandlerType:`. An option that several kinds have lists the others in `alsoUnder`. |

#### The text of the page, headers and body types

-   `sections` lists the sections of the page of a component, the ones that match the filter first. Each has its title, the section it is in (`parent`), its `size` in characters and what it has (`summary`). A long page lists the others by title in `moreSections`. The options come first when there is no room for the summaries; `includeOptions=false` returns them.
    
-   `docPage=<section title>` returns one section. It also finds a section of a sub-page (see `docPages`, such as `commits` of `kafka`). For `simple`, `docPage` is `functions`, `operators`, `ognl` or `advanced`.
    
-   `includeDoc=true` adds the whole page as AsciiDoc.
    
-   `includeHeaders=true` adds the message headers of a component: the `CamelXxx` names, their constants and types, and if they are for the consumer or the producer.
    
-   `bodyTypes` says what a `from:` gives the route (`consumerOut`), what a `to:` can send (`producerIn`), the body after it (`producerOut`), and so on. See [Message Body Types](body-types.md).
    
-   `dstWorlds` has the fake worlds of [camel-test-dst](../components/next/others/test-dst.md) for the consumer of the component: the class, what it covers, the faults it injects, what its tests check, and the issues it reproduces.
    

#### The Java API

`kind=api` gives a short reference of a class that a bean or a script calls: `Exchange`, `Message`, `CamelContext`, `Registry`, `ProducerTemplate`, `Processor`, `AggregationStrategy`, `Predicate`, `Expression` or `TypeConverter`. It has the methods with their signatures, examples, and the common mistakes:

-   The first call of an aggregation strategy has a `null` `oldExchange`.
    
-   A `Map` body has no `${body.type}`.
    
-   A bean name is not a Groovy variable.
    
-   `getOut()` is deprecated in Camel 4. Use `getMessage()`.
    

### `camel_catalog_sample`

The tool has recipes for a problem, and samples of one building block:

 
| Call it with | To get |
| --- | --- |
| No `name` | A compact Markdown index of problem-level recipes |
| `name=recipe:<id>`, for example `recipe:idempotent-consumer` | One complete recipe: the YAML route, the recommended options, the pitfalls, variants for other transports, the requirements and examples |
| The name of an EIP or component | A validated documentation sample, and where it belongs: a top-level entry, a route step, an endpoint URI, a marshal or unmarshal step, or an expression |

The name of a building block can be:

-   an EIP or a file entry, such as `aggregate`, `split`, `onException`, `rest` or `beans`, also in kebab-case;
    
-   a part of an EIP, such as `doCatch`, `when` or `onFallback`, or an alias, such as `fan-out` or `rate-limit`;
    
-   a component (`kafka`), a data format (`csv`) or a language (`jq`);
    
-   a task, such as `read file`, `call service`, `retry` or `batch`.
    

`kind` is needed only for a name that belongs to several kinds. `limit` is the number of samples, 2 by default and at most 5. Check the options with `camel_catalog_doc`, and the finished route with `camel_validate_source`.

### `camel_validate_source`

The tool checks the `content` it is given, or reads `file` from the project directory. It never writes. The extension of `file` picks the checks:

 
| File | What is checked |
| --- | --- |
| YAML route | The YAML DSL schema, such as the misspelled option `logLevel` instead of `loggingLevel`, endpoint URIs and simple expressions. |
| Java or XML route | The same. The routes are read without compiling them. Constants and the endpoint DSL are resolved, and a `to` that needs `toD` is found. What could not be read is listed in `notChecked`. |
| `.properties` | The names and values of `camel.*` options, see below. |
| Citrus test (`test/<name>.citrus.it.yaml`) | The test schema of Citrus, see [Citrus tests](#_citrus_tests). |

When the `content` is the same as the file on disk, the answer has `sameAsFile: true` and a `note`: the change you wanted to make may be missing in the content.

For a `.properties` file:

-   Misspelled option names and invalid values are `errors`, with suggestions.
    
-   `summary` counts the lines checked. `notChecked` names the lines that could not be checked, such as properties that are not Camel ones.
    
-   In a Spring Boot project, the options that a Camel Spring Boot starter adds are not checked, and are not errors. The tool reads from the `pom.xml` if it is such a project, or you set `runtime`.
    
-   No value of a property is repeated in `summary`, `notChecked` or the deprecation notes.
    

#### Citrus tests

A Citrus test is not a route. You run it with `camel test run` or `camel_test_run`, and it is checked against the test schema of the Citrus version of the Camel CLI. The check works offline. When the schema cannot be loaded, only the YAML syntax is checked, and the answer says so.

These are errors, with their line. `camel_write_file` and `camel_edit_file` refuse a test that has one:

-   an action that Citrus does not have, such as `log`, or a key that an action does not take;
    
-   an operator that a condition of `repeat`, `iterate` or `conditional` does not have: `==` for `=`, or `&&` for `and`;
    
-   an endpoint URI whose type Citrus does not have, such as `httpClient:`;
    
-   a `${CITRUS_TESTCONTAINERS_...}` variable that the started container does not set;
    
-   a value in `variables:` that names a variable set later in the test, as Citrus resolves `variables:` when the test starts;
    
-   `${a.b}` for a property of the integration. Citrus reads it as the key `b` of a variable `a`.
    

The answer also says when:

-   the test does not start the integration, with no `camel: cli: run:` action. It then gives the action to add, with the route file of the project and its `application.properties`. A file is named relative to the test, or relative to `src/test/resources` for a test in that folder;
    
-   the test checks nothing, because it only writes to the log, waits, starts or sends. Such a test always passes.
    

### Project directory and files

`camel_validate_source`, `camel_get_files`, `camel_write_file` and `camel_edit_file` work in the project `directory` that the call gives, as an absolute path. A call without `directory` uses the root of the MCP client, when the client declares exactly one `file:` root. Otherwise the call is refused, and the answer says to pass `directory`.

`file` is a path relative to that directory, or an absolute path inside it. The tools never read or write outside the directory. These are refused:

-   a path with `..` that leaves the directory;
    
-   an absolute path outside it;
    
-   a symbolic link in the project that leads out of it.
    

`camel_write_file` creates the subdirectories of `file`. It creates a missing `directory` only inside the root of the client. Without a root, the answer names the existing directory to pass, with the subdirectory in `file`: `{"directory":"/workspace","file":"camel/application.properties"}`.

When a file is not found, but a subdirectory has one of that name, the answer names it: `camel/order-intake.yaml exists: pass file camel/order-intake.yaml`.

### `camel_get_files`

Without `file`, the tool lists the source files, with those in subdirectories. Folders such as `target` and `.git` are left out. The list has:

-   if the directory is a Maven project or a flat folder;
    
-   the route files (`routeFiles`) and the configuration files (`configFiles`), named first;
    
-   for a running integration, the file and line that each route comes from;
    
-   `consumedFiles`: how many files the `.camel` folders hold. A file consumer moves each file it has read to `.camel`, unless `noop=true`.
    

With `file`, the tool returns the content of that file. A small file comes as it is. Of a larger one you get at most 2000 lines and 256 KB, from the line `offset` (the first is 1), and at most `limit` lines. The answer says which lines it has, and the `offset` to read on from.

### `camel_write_file`

The tool replaces the whole file, so it is marked destructive. To change a part of an existing file, use `camel_edit_file`.

The content is validated first:

-   Invalid content is not written, and the errors are returned.
    
-   A YAML mistake with only one possible meaning is repaired, such as `steps:` or an option at the same column as the EIP it belongs to. The file is written with the repairs, and `repaired` lists them.
    

When an integration runs in dev mode from the directory, as `camel_run` starts it, the answer says how it reloaded the file, and what its routes logged right after.

The server does not ask anybody before it writes. Your MCP client does that: Claude Code, Cursor and others ask before they run a tool that is not read-only. The [security layer](camel-jbang-mcp.md#_security_layer) can restrict writing:

-   The `read-only` and `read-write` access levels do not offer this tool. `read-write` offers `camel_edit_file`. So it cannot create a file, but it can change the whole content of an existing one, or empty it.
    
-   Content longer than `camel.mcp.security.max-argument-length` is rejected, never cut.
    
-   With `camel.mcp.security.redaction.enabled=true`, this tool and `camel_edit_file` refuse content with the `***REDACTED***` mask that `camel_get_files` shows in place of a secret. So the mask never overwrites the secret.
    

### `camel_edit_file`

The tool replaces the lines in `find` with the text in `replace`. The lines must name one place in the file, but the indentation can be different. The result is validated and reloaded as by `camel_write_file`, and the answer says at which line the file changed.

When the lines are not in the file as given, the tool looks for the closest lines:

-   It uses them when exactly one place matches well and the result is valid. `matchedLines` names them. Only the lines you changed are changed.
    
-   Otherwise nothing is written, and the answer has the lines that the file has there.
    

To change several places, give them as `edits` in one call: a list of `find` and `replace`, applied in order. The file is validated, written and reloaded once. When one of them does not match, the file is not changed, and the answer says which one.

The answer has a note when a route sends to a `direct:` endpoint that no route consumes yet. In dev mode, messages sent there wait for the route, and the reload that adds the route cuts them off. So add both in the same call.

### `camel_run`

The tool runs `camel run --source-dir` in a separate process, and returns the pid, the name and the log file when the integration is up. In dev mode, the default, a changed or added file (a route, a bean file, a Java class) is reloaded. The directory is scanned every 500 ms, not every 2 seconds as with `camel run --dev`.

 
| Argument | What it does |
| --- | --- |
| `files` | Runs only these files, for a directory that has several apps. |
| `stub` | The components that are stubbed and do not call the real system, such as `http,sql`, or `remote`, as `--stub` of `camel run`. |
| `stubAnswers` | The folder of a recording. The stubs give the answers in it, see [Recording and replaying messages](camel-jbang-mcp.md#_recording_and_replaying_messages). |

What happens in special cases:

 
| Case | What happens |
| --- | --- |
| An integration already runs from the directory, or is still starting | No second copy is started. The answer is the one that is there, with `status` `running` or `starting`, and says what dev mode and `camel_control restart` do for it. |
| The start fails | The answer has the cause from the console output: each log record with its exception lines, and the first line of your own code. A `camel_control restart` that fails answers the same way. |
| There are only Citrus tests to run | Nothing is started, and the error says to use `camel_test_run`. |
| Citrus tests are given together with routes | The routes start, and `skipped` lists the tests. |

### `camel_test_run`

The tool runs `camel test run --json` in a separate process in the project directory. See [Testing plugin](camel-jbang-test.md). The answer has:

-   `status`: `passed`, `failed`, `timeout`, or `error` when the test could not run;
    
-   the counts and the duration;
    
-   for a failed test, the action that failed, its error and the first cause of the error, and in `integrations` the last 20 log lines of each integration that the test started;
    
-   `log`: the file with the full output.
    

A test that runs longer than `timeout` (300 seconds by default) is stopped, with what it started.

A test often starts the integration itself, with the name and port of an app that already runs from the directory. That app is stopped for the test and started again after it, and `app` in the answer says so. An integration that the test left running is stopped, and `stopped` lists it.

### `camel_get_log`

The newest records come first. `level` and `filter` narrow them.

-   An error keeps its first line, which names the route, the source line and the exception. The stack trace is left out, and `detailLines` says how many lines it has.
    
-   `cause` names the exception, when the first line does not.
    
-   `at` is the first line of your own code (a bean, a processor, a script), searched from the root cause up. So you see where a `NullPointerException` without a message happened.
    
-   `details=true` returns the stack traces. `camel_get_errors` has them too, for every failed exchange.
    
-   Other text of several lines, such as a formatted body, is in `detail`.
    

An integration that is not running gets the log of its previous run, such as one that failed to start. `previous=true` asks for that log while the integration runs again.

### `camel_get_errors`

Each failed exchange has its route, its id, the exception with the stack trace, the body and the headers.

The errors are kept until the integration restarts. Those from before the last reload of the routes have `beforeLastReload`: they come from an earlier version of the routes.

For an integration that is not running, the tool says how its previous run ended: when, the exit code, and the failure.

### `camel_eval_expression`

Use the tool to check an expression before you write it into a route. It is evaluated in the integration that `name` gives, else in the only one that runs, else locally. `evaluatedIn` says where.

 
| Argument | What it does |
| --- | --- |
| `language` | `simple` by default. Any language works. One that the server does not have, such as `jsonpath`, `jq`, `xpath` or `groovy`, is downloaded on first use, and `downloaded` says so. Below the `admin` access level, only `simple`, `jsonpath`, `jq` and `xpath` are allowed, see [Security layer](camel-jbang-mcp.md#_security_layer). |
| `body` | The message body, as text. |
| `headers`, `variables` | What an earlier step of the route sets: a JSON object, or `key=value` lines. The values of a JSON object keep their type, such as the rows of a query for a groovy `headers.rows[0].total`. |
| `predicate` | `true` evaluates a predicate, in any language, and gives `true` or `false`. For `simple`, the tool guesses it from an operator in the expression. |
| `resultType` | The `resultType` of the language, as in a route. An XPath function such as `string()` or `local-name()` needs `java.lang.String`, as `xpath` gives nodes by default. Without it the error is `Can not convert #STRING to a NodeList`, with a hint that says what to pass. |
| `options` | Other options of the language, by their name in a route, as a JSON object. An option that the language does not have is an error that lists those it has. |

Examples of `options`:

-   `{"namespace": {"o": "urn:acme:order"}}` for an `xpath` with prefixes. The list of `key` and `value` of a route works too;
    
-   `{"suppressExceptions": true}` for `jsonpath`;
    
-   `{"trim": false}` for `simple`.
    

#### The value or the error

 
| Field | What it has |
| --- | --- |
| `result` | The value. A Map, List or array is shown as JSON (`[{"sku":"MUG","qty":2}]`), and a note says so. |
| `resultClass` | The Java class of the value. |
| `resultShape` | The shape of a Map, List or array, such as `a List of 1 element, a Map of 2 keys: sku, qty`. The next step of the route depends on it. |
| `nullResult` | `true` when the value is null, with a note about the reason. |
| `error` | Why the expression fails. A syntax error has the position where the expression breaks. |

The body is text. An expression in `simple` or Groovy that fails on a body of JSON text is evaluated again on the Map or List in that text, as a route has the body after `unmarshal: json`. The answer is then the value there, or the error there, with a note on what the expression gives on the text.

#### Notes that help to correct an expression

When an expression fails or finds nothing, a note says why and what to write.

 
| Case | What the note has |
| --- | --- |
| A path finds nothing in a JSON body, for `jsonpath`, `jq`, a path in `simple` (`${body.order.id}`) or Groovy (`body.order.id`) | The fields where the path stopped, where else that field is (`a field customer is at $.order.customer`), or a field with a similar name (`did you mean $.orderId?`). For a field of an array, the path that reads it from each element, such as `$.items[*].sku`. |
| An `xpath` finds nothing in an XML body | The child elements and attributes where the path stopped, and where else an element of that name is. |
| The elements of the XML are in a namespace | The XPath with prefixes and the `options` for them: `/o:order/o:id` with `{"namespace": {"o": "urn:acme:order"}}`. In a route this is `namespace: [{key: o, value: urn:acme:order}]`. The note also has the form without namespaces: `/*[local-name()='order']/*[local-name()='id']`. |
| The language cannot do it | `simple` and `jsonpath` cannot calculate over a list. The note gives the Groovy expression that can, such as `body.lines.sum { it.qty * it.price }`. |
| The syntax is from another language | `${...}` is `simple`, and `groovy` and `jsonpath` do not have it. `groovy` is not a function of `simple`, and the `jsonpath` function of `simple` takes the path alone. |
| The `resultType` is not one that `xquery` takes | The result types that it takes. |
| The body has a format that the language does not read, such as CSV text, or XML for `jsonpath` | The language that reads it, or how a route unmarshals it. A List printed by Groovy or Java (`[[id:1, amount:100]]`) is not JSON, and no data format reads it: pass it as JSON text. |
| `?:` in `simple` inside `${...}`, without a space on both sides | The expression written correctly. `${header.limit ?:10}` reads a header named `limit ?:10`. |
| The result is empty, and nothing else explains it | What the body has: the keys of a JSON object, the root element of XML and its namespace, or the lines and columns of CSV. |

#### Integrations on an older Camel version

 
| The integration runs | What is different |
| --- | --- |
| Camel before 4.24 | `resultType` is ignored, and a note says so. An elvis operator (`?:`) inside `${...}` gets a note with the expression written for that version. |
| Camel before 4.25 | With `options`, the expression is evaluated locally, and a note says so. The answer has no `resultClass` and `resultShape`, and a Map or List is shown as text, not as JSON. |

### `camel_eval_dataformat`

Use the tool when you write a mapping, to see what the next step of the route gets. It runs in the integration that `name` gives, else in the only one that runs, else locally. A running integration has the classes of the project, such as an `unmarshalType`. Locally, the data format is downloaded on first use.

 
| Argument | What it does |
| --- | --- |
| `dataFormat` | The name in a route. `json` is Jackson, or the data format of the `library` option. |
| `direction` | `unmarshal` (the default) or `marshal`. |
| `body` | Text to unmarshal. To marshal, the JSON of the data: it is marshalled as the Map or List that a route has after `unmarshal: json`. A body that starts with `file:` is text, not a file to read. |
| `options` | The options by their name in a route, as a JSON object, such as `{"useMaps": true}` for `csv` or `{"prettyPrint": true}` for `json`. An option that the data format does not have is an error that lists those it has. |

The answer has the output (data as JSON), its Java class in `outputClass` and the shape of a Map or List in `outputShape`, or the error of the data format. A note says when the body has another format than the data format reads, such as `json` on XML or CSV text.

An integration before Camel 4.25 can only unmarshal. A marshal, or a body that starts with `file:`, then runs locally, and a note says so.

### `camel_dependency_for_class`

The tool looks in this order:

1.  The known dependencies that `camel run` downloads by itself. There is nothing to declare for them with `camel run`.
    
2.  The artifact of a Camel component, for each runtime.
    
3.  Maven Central, only with `mavenCentral=true`. It searches by class name, takes the newest version of each artifact, and marks the answer as a guess. The search uses the proxy settings of the JVM.
    

The answer has the `camel.jbang.dependencies` property, the `--dep` option, and the `pom.xml` dependency for Camel Main, Spring Boot and Quarkus. With `runtime` it has one of them.

### `camel_project_overview`

The tool reads the route sources (YAML, XML, and Java by pattern). No integration has to run. The overview has:

-   the routes, and the entry points: schedules, HTTP, and consumers of external systems;
    
-   how the routes connect: `call` over direct, `async` over seda, `event` over a broker, and `shared` over the same folder or table;
    
-   the external systems, by category;
    
-   findings, such as a `direct` endpoint that no route consumes, a call cycle, or routes without a description;
    
-   `architecture`: the routes by their `group` in the source, the AI capabilities, the shared services and the utility routes, with the entry points, systems and links of each group;
    
-   the AI-assisted text of `camel-summary.md`, in fields that start with `ai`, and if it is still up to date with the sources.
    

The query of an endpoint is never included, as it may have credentials.

With `content`, the tool describes one route, see [Route understanding](camel-jbang-mcp.md#_route_understanding).

### `camel_save_project_summary`

The tool saves what the agent wrote: an overview, the business capabilities, the utility routes, and a short label and one sentence for routes that have none, as `route id: label | sentence`. They go into `camel-summary.md`, next to the facts from the sources. The AI-assisted sections are marked, so that people and tools can tell them from the facts. The route sources are not changed. See [Project overview](camel-jbang-ai.md#_project_overview).

## Example tools

`camel_catalog_examples` lists the examples by level, in reading order: `quick-start`, `run`, `transform`, `route`, `fail-well`, `connect`, `connect-service`, `contracts`, `ai`, `cloud` and `showcase`.

-   `filter` finds a text in the name, description or tags, in any case.
    
-   `level` keeps one level. An unknown level is answered with the levels that exist.
    
-   `limit` is the most examples to return.
    
-   Each example has its name, title, description, level, tags, what it teaches, the infra services it needs, if it is bundled, and its files.
    

`camel_catalog_example_file` takes the full name of the example, such as `quick-start/timer-log`, or the short name `timer-log`, and a file, such as `timer-log.camel.yaml`. It returns the content for a bundled example, and a GitHub URL for the others. The answer has the full name. An unknown name is answered with the closest names.

## Security and dependency tools

### `camel_security_advisories`

These are the advisories of [camel.apache.org/security](/security/). You can filter them by CVE id (`cves`), Camel version, component and severity. The version is always `x.y.z`, not a release line such as `4.18`.

Each advisory has the summary, the affected and the fixed versions, and the mitigation. With a version, it also says if that version is affected, as far as the tool can tell, and the release to upgrade to (`upgradeTo`). That is the fixed release of the same line when there is one, such as 4.18.3 for 4.18.1.

See [Security advisory data](camel-jbang-mcp.md#_security_advisory_data) for how fresh the data is.

### `camel_cve_check`

The tool finds the Camel release that fixes a CVE of Camel itself, or of a third-party library that its components bring, such as Kafka, Netty or Jackson.

> **Important**
> The names and versions of the libraries are sent to [OSV.dev](https://osv.dev).

What you give:

-   `cves`: the CVE ids. Without them, all CVEs are counted for each release, also by severity.
    
-   `directory`: the project, which has the components and the version. Or give `components` and `camelVersion`.
    
-   `targetVersion`: the release you want to upgrade to. The default is the newest release that the server knows.
    

A version has the form x.y.z. A release line, such as 4.18, is refused, with the releases it has. Without a version, only the published advisories of Camel are used, and the answer tells the AI model to ask for the version.

The tool checks the version in use, the newer releases of its line, the newest release of each later LTS line, and the target version. For a Spring Boot or Quarkus project, the libraries have the versions that go with each release.

With CVE ids, the answer has:

 
| Field | What it has |
| --- | --- |
| `answer` | In words: which releases fix each CVE, and which fix all of them. |
| `fixedIn`, `recommended` | The release with the fix, and the newest release of that line. |
| `alsoFixedIn` | The other later releases that have the fix. |
| `stillIn` | The releases after the first fixed one that do not have the fix, as they were released before it. |

See [Libraries and known vulnerabilities](camel-jbang-upgrade.md#_libraries_and_known_vulnerabilities_cves).

### `camel_security_scan`

The tool reads the route and does not run it. It finds:

-   secrets in URIs;
    
-   insecure options, such as `trustAllCertificates` and `allowJavaSerializedObject`;
    
-   consumers without a filter for `Camel*` headers. Only the `from` of a route is reported, not a `rest` block;
    
-   protocols without encryption, and other violations of the Camel security model.
    

The checks of the header filter, SQL and file paths also look at an `sql:` or `file:` URI that a step such as `setHeader` or `setBody` sets for a later `toD` or `recipientList`. The finding is on the line of that step. Each finding has a severity, a line number and how to fix it.

`includeContext=true` adds:

-   the security-sensitive components of the route, with their risk level, considerations and `securityOptions` (the options that the catalog marks as secret or insecure);
    
-   the published CVE advisories of every component of the route, for the given Camel version. `advisoriesNote` says which version was checked.
    

### `camel_dependency_check`

The tool takes the content of a `pom.xml`, and optionally the routes. The answer has the recommendations, with the corrected dependency snippets, and these parts:

 
| Part | What it has |
| --- | --- |
| `projectInfo` | The runtime (`main`, `spring-boot`, `quarkus`, `wildfly`, `karaf`), the Camel and Java versions, and the Camel dependencies (`camelComponents`). So this tool is also the first step of a migration. |
| Outdated version | The Camel version of the project, compared to the latest release. |
| Missing dependencies | The components that the routes use and the `pom.xml` does not declare, with the artifact for the runtime of the project. |
| Version conflicts | Dependencies with a version of their own that differs from the Camel BOM. |
| `security` | The published CVE advisories of the declared dependencies, see below. |

How the dependencies are read:

-   A WAR is `wildfly` only without Spring Boot or Quarkus.
    
-   A Spring Boot starter or a Camel Quarkus extension counts as its component.
    
-   A dependency that is only in `dependencyManagement` or in a plugin does not count as declared.
    
-   The core components, such as `camel-direct`, count as declared with `camel-core` or `camel-spring-boot-starter`.
    

In the `security` part:

-   Each advisory has the severity, the affected and fixed versions, and the release that fixes it for your version (`upgradeTo`). With routes, `reachable` says if they use the vulnerable component.
    
-   The recommendation names the one Camel release that fixes all of them.
    
-   When the `pom.xml` does not set the Camel version, as it comes from a parent, `security.warnings` says so. The tool then checks the version in `camelVersion`. Without it, every advisory of the declared components is listed.
    
-   An advisory that names no component is in `uncheckedAdvisories`. `security.clean` is `true` only when there are none.
    

## Transformation, diagram and contract tools

### `camel_properties_translate`

The keys that differ between the runtimes are those of the HTTP server and the management endpoints: `camel.server.*` and `camel.management.*` on Camel Main.

Old `camel.springboot.*` keys become `camel.main.*`. Options that only Spring Boot has keep their key, such as `camel.springboot.lenient-configuration-binding`, and have no equivalent on the other runtimes.

### `camel_render_route_diagram`

-   The image themes `dark`, `light`, `colorful` and `transparent` write a PNG file.
    
-   The text themes `ascii` and `unicode` return the diagram in the answer.
    
-   `zoom` draws a large route smaller: `compact`, `bare`, `overview`, or `fit`. `fit` takes `rows` for text and `height` for an image.
    

### `camel_render_route_topology`

The source is one or more files, or a folder.

-   Without a theme, the answer is JSON with the nodes and edges. This is the most reliable form for an agent.
    
-   The themes `ascii` and `unicode` return text, at a `zoom` level such as `fit` with `rows`. An image theme writes a PNG.
    
-   `errors` adds the routes that are reached only on error.
    

### `camel_openapi_validate`

The answer has errors, warnings and information about:

-   operations without `operationId`, with the `direct:GENOPID_...` id that Camel routes them to;
    
-   security schemes, as Camel does not enforce any of them;
    
-   webhooks, as Camel does not serve them;
    
-   OpenAPI 3.1, which is parsed and served like 3.0;
    
-   empty paths.
    

### `camel_openapi_scaffold`

The scaffold has a `rest:openApi` block that refers to the specification, and a `direct:<operationId>` route for each operation, with the `Content-Type` and `CamelHttpResponseCode` headers from the specification. An operation without `operationId` gets the id that the `rest-openapi` component generates.

`missingOperation` is what Camel does for an operation without a route: `fail`, `ignore` or `mock`. With `mock`, the answer also lists a `camel-mock/` file for each path:

-   The file is named after the request path, with a sample value for a path parameter. For example, `camel-mock/pets/1.json` is for `/pets/{petId}` and answers `/pets/1`. Each value needs its own file.
    
-   Without the file, Camel answers with the example of the `200` response in the specification, for the media type of the `Content-Type` or `Accept` header of the request. When there is no example, it answers HTTP 204 with an empty body.
    

### `camel_wsdl_inspect`

-   Each port has its SOAP version and address, and the [CXF](../components/4.22.x/cxf-component.md) endpoint options: `serviceName`, `portName`, `address` and `defaultOperationNamespace`.
    
-   Each operation has its SOAP action, and the request, response and fault elements.
    
-   `samples=true` adds a sample request, response and faults to each operation, as XML and as JSON in the form of the [XSD JSON](../components/next/dataformats/xsdJson-dataformat.md) data format. It also adds the request in a SOAP envelope, with a `curl` command that posts it.
    

### `camel_wsdl_scaffold`

The route uses the `PAYLOAD` mode, with no generated classes.

 
| Argument | What it does |
| --- | --- |
| `route=consumer` | A SOAP service: a `cxf:` consumer with schema validation, and a `when` for each operation that returns a placeholder response. The address is the path of the WSDL address, such as `cxf:/orders`. Camel Main, Spring Boot and Quarkus serve it under `/services`. |
| `route=producer` | A SOAP client: a `direct:<operation>` route for each operation. |
| `wsdlUrl` | Where the route finds the WSDL at runtime. The default is `classpath:service.wsdl`. |

## Migration tools

### `camel_migration_recipes`

The tool returns Maven commands. It does not run them, and the command is a dry run unless `dryRun` is `false`.

> **Important**
> The project must compile before you run the recipes, as OpenRewrite has to parse the code.

 
| Runtime | What the command runs |
| --- | --- |
| Camel Main | `CamelMigrationRecipe` of `camel-upgrade-recipes`. |
| Spring Boot | `CamelSpringBootMigrationRecipe` of `camel-spring-boot-upgrade-recipes`. |
| Quarkus | The `update` goal of the `quarkus-maven-plugin`, for the platform version in `quarkusPlatformVersion`. `camel_version_list` has the right one for the target Camel version. Without it, the latest recommended platform is used. |

For a patch release of an LTS line, such as 4.18.6, the tool gives the LTS recipe, such as `Camel418LTSMigrationRecipe`, of the recipes release that updates to exactly this release. It looks that up in the Maven repositories, as `camel update run` does. For any other target, or when the lookup fails (see `notes`), it gives the recipe of the minor version, and the Camel version is set afterwards.

With `javaVersion`, the tool also checks if the target release supports it: see `compatible` and `javaCompatibility`. Both are missing when this was not checked, and `warnings` says why. The answer also has the URLs of the migration guides.

### `camel_migration_check`

The tool tells you:

-   the end of life of the version in use, and the Java version that the target needs;
    
-   the security advisories that the upgrade fixes;
    
-   the components that are removed or deprecated;
    
-   the notes of the upgrade guides about what the project uses.
    

It reads the project and changes nothing.

 
| Argument | What it does |
| --- | --- |
| `directory` | The project. The default is the only root of the MCP client. |
| `currentVersion` | The Camel version in use. The tool finds it in the `pom.xml`, with its modules, parents and the BOMs it imports, also for Spring Boot and Quarkus. Give it when the `pom.xml` has the new version already. |
| `targetVersion` | The default is the newest release that the server knows. |
| `filter` | The first answer has only the titles of the notes. Call the tool again with `filter` for their text: a component such as `camel-kafka`, a word of a title, or a header, option or method that the project uses. |
| `libraries` | `true` also compares the third-party libraries that Camel brings, as `--libraries` of `camel update check` does. The names and versions of the libraries are then sent to [OSV.dev](https://osv.dev). |

See [Checking an update](camel-jbang-upgrade.md#_checking_an_update).

### `camel_migration_guide_search`

Each result is one topic of a release, such as `Upgrading Camel 4.20 to 4.21 / camel-cxf`, with the lines around the best match, the version and the URL. The best match comes first, and small typing mistakes are accepted. General words such as camel, migration or upgrade are ignored. When nothing is relevant, there are no results.

A topic of a 4.x upgrade guide also has:

-   `components`;
    
-   `kind`: `change`, `deprecation` or `removal`;
    
-   `impact`: `breaking`, `behavior`, `deprecation` or `info`;
    
-   `releases`: the minor release and the patch releases that have the change. A change that was backported is returned once.
    

`currentVersion` and `targetVersion`, such as `4.18.2` and `4.22.3`, keep only the changes that this upgrade brings. Changes that the current version already has from a backport are left out, and the 2.x to 3.0 and 3.x to 4.0 guides rank higher. A target without a patch number (`4.22`) is the newest patch release of its line.

## Runtime tools

### `camel_runtime_routes`

With the message history on (`camel run --dev`), each route also has:

-   `variedBodyTypes`: how many of its steps got more than one body type;
    
-   `mixedBodyKinds`: how many got bodies of more than one kind. These need attention, see [`camel_runtime_route_structure`](#_camel_runtime_route_structure).
    

### `camel_runtime_route_source`

Each route has the whole file that it was loaded from. So the code is cut at `maxChars` characters in all, 20,000 by default. A route that lost lines has `codeTruncated`, and the answer says what was cut. `filter` takes file names with wildcards. `limit` is the most routes to return, all by default.

### `camel_runtime_route_structure`

 
| Argument | What it does |
| --- | --- |
| `routeId` | A route id, or a pattern such as `orders*`. All routes when you leave it out. |
| `brief` | `true` leaves out the options and expressions. |
| `varied` | `true` keeps only the steps that got more than one body type or format. |
| `limit` | The most routes to return, all by default. It is counted before `varied`. |

With the message history on, each step also says what it got:

 
| Field | What it has |
| --- | --- |
| `bodyTypes` | The body types. |
| `bodyKinds` | `null`, `payload`, `data` or `collection`. |
| `bodyFormats` | The formats of the payloads, from their `Content-Type`: `json`, `xml`, `csv`, `yaml`, `text`, `binary` or the media type. Compare it with the format that the catalog says the step takes. |
| `kameletInput` | For a step that calls a Kamelet: the data type that the Kamelet turns the body into. `takesBody` is false when its transformer does not take the body. |

### `camel_runtime_route_control` and `camel_runtime_route_resume`

`camel_runtime_route_control` can start, stop, suspend and resume a route. It is marked destructive for all four, as stop and suspend take the consumer of the route offline.

`camel_runtime_route_resume` can only start a stopped route or resume a suspended one. It is not marked destructive, so a client at the `read-write` access level can bring a route back.

### Filters of endpoints, properties, services and threads

These tools take `filter` and `limit`, see [Arguments that many tools have](#_arguments_that_many_tools_have). The filter looks at:

 
| Tool | What `filter` looks at |
| --- | --- |
| `camel_runtime_endpoints` | The URI, which you can write as in the route (`kafka:orders`), and the route ID. The route ID is only known when the statistics of the runtime endpoints are on. |
| `camel_runtime_properties` | The key and the value. |
| `camel_runtime_services` | The component, the endpoint URI, the service URL and the route ID. |
| `camel_runtime_thread_dump` | The name of the thread, such as `Camel`. `stackTrace=false` leaves out the stack traces. |

### `camel_runtime_timeline`

The timeline has up to 5 minutes, per second:

-   for each route, the exchanges that completed, were recovered by a redelivery, were handled by the error handler, or failed, with the mean, p95 and max time, and the redelivery attempts;
    
-   the errors, by route and exception;
    
-   the seconds that a circuit breaker was open;
    
-   the failed, handled and recovered exchanges, and the 3 slowest, with the remote calls they made;
    
-   with camel-chaos, the faults of each rule, and the seconds that a rule had a route down.
    

It is recorded by the `timeline` dev console, which `camel run` (dev profile) turns on.

### `camel_runtime_heap`

`view` is required. An argument of the other view is refused.

`view=dump` writes a heap dump (`.hprof`), for tools such as Eclipse MAT, VisualVM or jhat. The file is in the working directory of the process. `file` is its name, and a name with a directory is refused. `live=true` (the default) dumps only live objects, and runs a garbage collection first.

`view=leak` looks for a memory leak with Java Flight Recorder (JFR). It needs a `command`:

 
| Command | What it does |
| --- | --- |
| `start` | Starts a recording of `duration` seconds (60 by default, 0 to stop it yourself), and returns at once. |
| `status` | Tells if the recording is ready. |
| `query`, `stop` | Returns the results. `stop` ends the recording early. |
| `compare` | Compares the last two recordings: growth and trend for each class. |

To see a trend, record X seconds, then 2X seconds, then compare. `mode=dual` does all of this in one call. That call takes about three times the duration, so 90 seconds with its default of 30. Many MCP clients do not wait that long.

`stacktrace=true` adds the stack traces of the allocations, and `minSize` leaves out what is smaller, in bytes.

### `camel_runtime_history`

The history is recorded when message history is on, and the tracer is enabled or on standby. That is the default of `camel run` (dev profile). Elsewhere, set `camel.main.message-history=true` and `camel.trace.standby=true`.

`summary=true` gives only the steps, each with the route, the node, the elapsed time, and the type and size of the body.

### `camel_runtime_sql` and `camel_runtime_sql_select`

`camel_runtime_sql` runs any statement, so it is marked destructive. It returns the columns and rows of a SELECT, and the update count of other statements. `maxRows` is 100 by default.

`camel_runtime_sql_select` runs a single SELECT, SHOW or DESCRIBE. It is not marked destructive, so a client at the `read-write` access level can look at the data. It refuses:

-   a statement with a `;` inside it, or with `INTO`;
    
-   a word that changes data or the session, such as `UPDATE`, `DROP`, `SET` or `BEGIN`, also in a comment or a literal;
    
-   a function that is not one of the common ones, such as `COUNT`, `COALESCE`, `LOWER` and `CAST`, or one with a schema or quotes;
    
-   a comment in a statement with parentheses;
    
-   a statement that starts with `WITH`, also when it only reads. Use `camel_runtime_sql` for it.
    

> **Warning**
> A SELECT can still change data, for example through a view that calls a function that writes. So `camel_runtime_sql_select` is not read-only. When the data must not change, use a database user with read access only for every DataSource of the application, as the client chooses the `datasource`.

### `camel_runtime_http_endpoints` and `camel_runtime_http_request`

`camel_runtime_http_endpoints` has the method, path, consumed and produced types, route and OpenAPI operation of each endpoint, the base URL of the server, and the contract. `includeSpec=true` adds the OpenAPI contract itself, cut at 12,000 characters.

`camel_runtime_http_request` sends a request (method, path, headers, body) to the server of the application, and returns the status, the headers and the body:

-   Only localhost and the port of the application are allowed. Any other host is refused, and redirects are not followed.
    
-   The body is cut at 6000 characters, and the answer says so.
    
-   `timeoutSeconds` is 30 by default, and at most 120.
    

### `camel_runtime_trace` and `camel_runtime_trace_dump`

`camel_runtime_trace` takes the action `enable`, `disable` or `dump`. `camel_runtime_trace_dump` does the same as `action=dump`, but is read-only, so a client at the `read-only` access level can read the traces.

On both tools:

-   `limit` keeps the latest traced steps. A message has one for each step it passed, and for its start and end.
    
-   `bodyMaxChars` cuts each message body, also those of the calls to external systems. The JSON of a body that is longer is left out.
    

### `camel_runtime_ai_trace`

The answer starts with the GenAI calls:

-   a summary line with the observability level, and the number of agent runs, model calls and tool calls;
    
-   the model calls of each model, with their tokens (input, output, cached), average time and failed calls;
    
-   the newest five agent runs, and how many more there are. Each has its model calls and tool calls in order, with their time and tokens, and the route and exchange id. At level `full` it also has the question, the answer, and the arguments and results of the tools, cut at 200 characters.
    

These come from the `genai` dev console (camel-ai-observability). `camel run` adds it when a `camel.aiObservability` option is set. It needs no tracer. Without the console, the summary says how to turn it on.

Then come the token usage, model ids, guardrail outcomes, completion reasons, streaming chunk counts and latency of the AI components: Bedrock, LangChain4j, Docling, Textract, OpenAI, KServe, DJL, TensorFlow Serving and HuggingFace.

`routeFilter` is a route id, or `*` for all (the default). `routeId` is accepted, too. A process that does not answer is reported as an error.

### `camel_runtime_ai_conversation`

`runId` comes from `camel_runtime_ai_trace`. The conversation has the system instructions, the user and assistant messages, and each tool call with its arguments and result, in order.

-   The messages are recorded only at `camel.aiObservability.level=full`. They may have data of your customers.
    
-   The newest 50 runs are kept.
    
-   Each text is cut at 1,000 characters and the answer at 6,000, and the answer says what was cut.
    

### Chaos tools

See [Chaos](camel-jbang-mcp.md#_chaos) for how to switch chaos on, and who asks before a rule is added. Most of these tools do the same as a `camel cmd` command, such as `chaos-add`, `chaos-suggest`, `chaos-load` and `chaos-experiment`.

 
| Tool | Details |
| --- | --- |
| `camel_runtime_chaos_list` | Each rule has its id, version, text and state, where it fires, the matches, the faults fired, the time left and the expectation. |
| `camel_runtime_chaos_suggest` | Each suggestion has the route, the kind of fault, the `rule` and `why`. `tried=true` says that a rule of that kind has already faulted the route. |
| `camel_runtime_chaos_check` | The same as `camel cmd chaos-add --dry-run`. For each rule: what it does in plain words, where it can fire, `warnings`, and what it would hit now (`hits`). |
| `camel_runtime_chaos_add` | Several rules are separated by `;`. All of them are added, or none. The answer has the ids (`r1`, `r2`, …​). |
| `camel_runtime_chaos_change` | The rule gets one more version. The report keeps the version that it replaces. |
| `camel_runtime_chaos_clear` | `reset=true` also starts a new report, without the rules, route counts and verdict of before. |
| `camel_runtime_chaos_load` | `scenario` is the text of a `.chaos` file, and `scenarioName` its name. All rules are added, or none. |

`camel_runtime_chaos_add`, `camel_runtime_chaos_change` and `camel_runtime_chaos_load` return `warnings` for a rule that matches nothing in the application now. Often this is a typing mistake.

The live state in the list and the report has the observed rate next to the rate of the rule, when it last fired, the faults per second over the last minute, and what its faults did to the exchanges. The application writes it every second.

An exploration is a time to try rules in:

1.  `camel_runtime_chaos_explore_start` starts it, for the time in `budget` (10 minutes by default, at most 2 hours), and with an optional `focus`. No rule lives longer than the exploration: at the deadline the rules are removed, whatever the client does.
    
2.  `camel_runtime_chaos_experiment` adds the rules in `rule` (one of them with `expect=`), sends the messages of `feed` (with `body`, `headers`, `repeat` and `interval`), and waits until the expectations are decided, at most `wait` (2 minutes by default). The answer has the `verdict` (`FAIL`, `PASS` or `INCONCLUSIVE`), the expectations, the faults of each rule, what the routes did, the `traffic` and `timeLeft`.
    
3.  `camel_runtime_chaos_explore_finish` ends it before the deadline, and returns its journal: the rules tried, and the experiments with their verdicts.