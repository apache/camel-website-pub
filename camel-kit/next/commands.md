# Command reference

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel Kit has two command surfaces: the CLI, run in a terminal, and the skills, invoked inside the coding agent. The CLI is `camel-kit` when installed standalone and `camel kit` when installed as a Camel JBang plugin; both provide the same commands. `camel-kit --version` prints the version. The skill invocation form depends on the agent: `/camel-start` in Claude Code, Bob IDE, Antigravity, Qwen Code and OpenCode, `$camel-start` in Bob Shell and Codex CLI, "Use the `/camel-start` skill" in GitHub Copilot CLI, `/skill:camel-start` in Pi (see [Supported AI agents](agents.md)).

## CLI commands

Development builds use Aesh for one-shot execution. Use `-h`/`--help` on the root, `init`, `doctor`, `target`, `hook` or `ship`, and the `help` subcommand for `doc`, `graph` and `plan`. Use `-V`/`--version` at the CLI root for the Kit version. See [development host compatibility](getting-started.md#cli-host). `init -p one=1 two=2` accepts several property values; Ship’s `-p` consumes one value per occurrence. Commas in property values are preserved.

Argument files are supported by standalone commands except direct `camel-kit ship` invocations, where `@` values are literal. The Camel plugin host expands argument files before loading Kit: use `@@literal` to pass `@literal`, or an attached value such as `--text=@literal`. Shell quoting alone does not disable argument-file expansion. This is a plugin syntax change in the development version; see [Ship literal context](ship.md#literal-context).

### init

Creates a project, or adds Camel Kit to the current directory with `--here`. See [Create a project](getting-started.md#init) for what is generated.

```
camel-kit init <project-name> [options]
camel-kit init --here [options]
```

  
| Option | Default | Description |
| --- | --- | --- |
| `--ai`, `-a` | `bob2` | Coding agent to configure: `bob2`, `antigravity`, `claude`, `codex`, `copilot`, `pi`, `qwen` or `opencode` |
| `--here` | `false` | Initialize in the current directory |
| `--force` | `false` | Reinitialize a project that already has `.camel-kit/`. Preserves edits to shared files and catalog assets. See [Existing projects](getting-started.md#existing-project) |
| `--replace <path>` | none | Accept a shared file, a selected catalog file, or all selected files under a catalog directory. For hosts with generated tool lists, naming the selected MCP config restores the current Kit tool lists. The option is repeatable. An ineligible path is rejected before generation |
| `--dry-run` | `false` | List changed paths, previous proposal moves and the count of unchanged catalog files. Runs the same validation as `init`, so an existing MCP configuration that cannot be merged is rejected here too |
| `--replace-wrapper` | `false` | Replace the complete Maven wrapper; use `--replace <path>` to replace only one shared file |
| `--record-baseline` | `false` | Run the existing project’s build and tests once to record baseline results; never runs during `--dry-run` |
| `--source-platform` | `auto` | Source platform of a migration: `mulesoft`, `biztalk`, `camel` or `auto` |
| `--citrus-version` | the configured `citrus.version` (5.0.1) | Citrus version for the test schemas and the generated test dependencies |
| `--with-citrus-mcp` | `false` | _(development snapshot only)_ Include the Citrus MCP server in agent configuration. When omitted, no Citrus server is generated; use this flag if your project needs Citrus test integration. Released versions (0.4.1 and earlier) include Citrus by default. |
| `--camel-cli` | saved `camel.cli`, then detected backend | `jbang` or `launcher` |
| `--no-fetch` | `false` | Skip the external catalog fetch |
| `-p`, `--property` |  | Override a configuration property, repeatable: `-p "camel.main.version=4.18.4"` |
| `-c`, `--config` | `~/.camel-kit/config.properties` | Configuration properties file |
| `--silent` | `false` | No banner, TUI, progress or summary, for scripted use |

If a symbolic link lies on the path from the workspace to the skills directory, `init` and `init --dry-run` report the link and exit with code 1. If `init` reports `Cannot inspect`, restore read and search access on the directory named in the message.

When a distribution drops a skill, guide or command stub, `init --force` removes a copy matching its ledger record or a known pre-ledger release for that assistant. Local edits stay in place. Compare the `.proposed` copy under `.camel-kit/conflicts/catalog/` or accept the generated version with `--force --replace <path>`. For example, `--replace .claude/skills` accepts the selected Claude skills and guides. Git line-ending conversion is recognized for text resources. A retired entry point can remain discoverable until you move or remove it manually. See [reinitializing existing projects](getting-started.md#existing-project).

Configuration is read in three layers, the later overriding the earlier: the built-in `distribution.properties`, the user file given with `-c` or at its default path, and the `-p` flags. Any distribution property can be overridden; the common ones are `camel.main.version`, `camel.springboot.version`, `springboot.bom.version`, `camel.quarkus.version`, `quarkus.platform.version`, `maven.dependency.plugin.version`, `camel.mcp.version`, `knowledge.mcp.group-id`, `knowledge.mcp.version`, `citrus.version` and `citrus.mcp.version`. The selected runtime and versions are persisted in `.camel-kit/config.properties`.

The default Knowledge runner is the published 0.0.2 artifact under `io.github.luigidemasi`. To use a migrated source build, override both `knowledge.mcp.group-id=org.apache.camel` and `knowledge.mcp.version=0.0.3-SNAPSHOT`. Changing the group alone would request an artifact that was never published.

The explicit switch overrides the workspace’s `camel.cli`. Without either setting, Kit checks the invoking plugin’s backend or probes the actual Camel executable. An ambiguous wrapper requires an explicit choice. Select a distribution script with `CAMEL_KIT_LAUNCHER` when several installations are present. Standalone init and its dry run select JBang when neither a Camel executable nor a Launcher override is present. For bare command names, Kit searches absolute directories in PATH and skips malformed entries. JBang must answer its version probe. Generated JBang MCP commands use `jbang` on the agent’s PATH; `CAMEL_KIT_JBANG` selects a custom executable for init’s probe and Main run scripts.

To migrate, close the agent and run `camel kit init --here --ai qwen --force --camel-cli=launcher` using the desired agent and repeating `--with-citrus-mcp` if enabled. Use `--dry-run` to inspect the regeneration and review any preserved skill conflicts. Set `CAMEL_KIT_LAUNCHER` to the runtime script matching `project.camelVersion` for Main, run `camel kit doctor`, then reopen the agent from the workspace root. Inspect the generated MCP commands alongside the workspace bootstrap before trusting the project. To switch back, rerun the same command with `--camel-cli=jbang`. Kit removes its unedited Launcher assets once other installed agent configs have stopped using them.

A narrower MCP tool list survives regeneration. Init names each server whose list it kept. Doctor lists the omitted tools as a warning. To adopt Kit’s current defaults, including tools introduced by an upgrade, run e.g. `camel kit init --here --force --ai qwen --replace .qwen/settings.json`, repeating `--with-citrus-mcp` if enabled. This restores the managed servers' allowlists while preserving explicit deny lists, disabled settings and unrelated servers.

### target

Print the active runtime profile as JSON. Add `--migration` for the destination saved by [the migration workflow](migration.md#target-profile). Incomplete selections or evidence return exit code 1. Incompatible options return usage error 2.

```
camel-kit target [--project-dir <path>] [--migration] [--pom-template]
camel-kit target [--project-dir <path>] [--migration] [--check-effective-pom <xml> [--dependency-tree <json>]] [--check-catalog <json>]
```

`--pom-template` prints a runtime-specific Maven template ready for the four project identity fields. `--check-effective-pom` reads a leaf module’s `help:effective-pom` XML and checks the managed core, framework, starter or extension versions and the build plugin. For an existing application, add a JSON `--dependency-tree` from the same module to check its resolved transitive Camel core. See [recovering a BOM-only project’s versions](existing-project.md#resolved-maven-core). The two checks can run together. Evidence files must be inside the workspace. `--check-catalog` reads a JSON evidence file. It contains the captured profile under `profile` and the two MCP calls under `list` and `maven`. Each call contains its tool `name`, actual `arguments` and original `result`. A successful check prints the profile. Stale or mismatched evidence exits 1 with [an incomplete catalog diagnostic](mcp.md#binding).

### doctor

Validates a generated workspace and prints `PASS`, `WARN` and `FAIL` findings with remediation text. Missing external prerequisites are warnings; broken generated files are failures and return exit code 1.

```
camel-kit doctor [--project-dir <path>] [--json]
```

It checks `.camel-kit/config.properties`, the command stubs where the target uses them, the skill directories and manifests, the supporting files selected by the catalog, the registered workspace templates, the exposure of user-invocable commands, the MCP filtering and permission fields the runtime supports, graph availability, the command prefix, the prerequisites and common stale references in generated files. Target specifics: for Codex it parses `.codex/config.toml`, the exact MCP allowlists, the prompt approval modes and the required fields of every custom-agent file; for Bob 2 it fails each public skill hidden by `user-invocable: false`; for Claude Code it accepts the legacy `agent.folder=.claude/commands` of a workspace that has not been regenerated yet; for Qwen it checks `includeTools` and `trust`; for OpenCode it evaluates all configuration layers as one and names the file that defines each rule. Configurations that predate the current filter and permission fields produce upgrade warnings; malformed current ones fail. Internal skills must exist as skills but must not be exposed as command stubs. A missing catalog-selected file produces a `FAIL` finding that names its path and an exit code of 1. Doctor also fails if a symbolic link lies on the path from the workspace to the selected assistant’s skills directory. It reports the recovery directory of an interrupted catalog update and identifies retained, recorded skill entry points and legacy command stubs. See [recovery instructions](getting-started.md#existing-project).

In the development snapshot, Citrus MCP configuration is optional. When the project has not opted in, `doctor` accepts a missing `citrus` entry; when opted in, a missing entry is a failure. Any existing Citrus entry is validated, including the tool filtering and permission fields supported by the target. An invalid entry produces a `FAIL` finding and exit code 1 even when the project has not opted in. These checks inspect configuration without starting the Citrus server or testing its availability. For compatibility, projects with `citrus.mcp.version` but no `citrus.mcp.enabled` are treated as opted in.

### nextId

Creates the next numbered pipeline directory under `docs/camel-kit/` and prints its ID. The slug is lowercase letters, digits and single hyphens.

```
$ camel-kit nextId order-processing
001-order-processing
$ camel-kit nextId inventory-sync
002-inventory-sync
```

Exit code 1 means an invalid slug or a directory that could not be created.

### doc

Manages the provenance and staleness of pipeline artifacts through YAML front matter.

```
camel-kit doc init --by <skill> [--from <source>] <file>
camel-kit doc check <file> [--project <root>]
camel-kit doc publish-validation --project <root> --input <draft> [--pipeline <id>]
camel-kit doc snapshot --project <root> --source <path> [--source <path> ...]
camel-kit doc record <file> --project <root> --snapshot <json> --evidence <report> --result <complete|partial|failed>
camel-kit doc stale --reason "..." [--cascade] <file>
camel-kit doc unstale <file>
```

`doc publish-validation` moves a nonempty `docs/validation-report-draft-<name>.md` to the report path it prints. A project report gets a numeric suffix when the minute’s filename is taken. Only `--pipeline` selects an existing pipeline directory. See [camel-validate](camel-validate.md).

With `--project`, `doc check` also checks the source-bound review receipt and reports `unchanged`, `stale` or `unverified`, with `reconciliation.changedPaths` identifying changed inputs. Without it, the legacy behavior below is preserved. `snapshot` captures review inputs; `record` binds a review result to unchanged sources, document and evidence without editing the document. They do not perform semantic review. See [the lifecycle and worked example](documentation.md) for scope, limits and status semantics.

Each pipeline artifact carries two blocks: `generated` (when, by which skill, from which upstream artifact; written once by `doc init`, which is idempotent) and `staleness` (written by `doc stale` and `doc unstale`). `doc check` prints the state as JSON and exits 0 whether or not the file is stale; a file without front matter reports `stale: false`. Every subcommand exits 1 on a missing file, an I/O failure or invalid arguments such as a blank `--reason`. `doc stale` always marks its target; with `--cascade` it also walks the sibling files whose `generated.from` names the target and marks them stale, recursively. After amending a design, mark each direct child separately (the implementation plan, and the migration runbook for migration pipelines) rather than the fresh design itself.

```bash
camel-kit doc init --by camel-plan --from design-spec.md \
  docs/camel-kit/001-order-processing/implementation-plan.md
camel-kit doc init --by camel-brainstorm \
  docs/camel-kit/001-order-processing/design-spec.md
camel-kit doc check docs/camel-kit/001-order-processing/implementation-plan.md
camel-kit doc stale --reason "design spec was amended" --cascade \
  docs/camel-kit/001-order-processing/implementation-plan.md
camel-kit doc unstale docs/camel-kit/001-order-processing/implementation-plan.md
```

### hook

Run a required assistant workflow contribution from the project root.

```
camel-kit hook --id <step-contribution> --input <caller.json> [--resume <pending.json>] [--result <skill-result.json>]
```

The CLI prints a JSON request for an installed skill or invokes the bundled Java provider. Only a verified `passed` result exits zero. See [responding to a question or failed check](skills.md#workflow-hooks).

### graph

Builds and queries the project’s property graph, persisted at `.camel-kit/project-graph.json`.

```
camel-kit graph analyze mule                  # summarize the graph with the Mule adapter
camel-kit graph generate                      # build or rebuild the graph
camel-kit graph generate --require-parser mule-xml  # require the bundled Mule parser
camel-kit graph stats                         # availability, node and edge counts
camel-kit graph find --type CAMEL_ROUTE       # nodes by type, name or ID
camel-kit graph neighbors <node-id>           # connected nodes
camel-kit graph path <from> <to>              # shortest path
camel-kit graph subgraph <node-id>            # the subgraph around a node
camel-kit graph route-flow <route-id>         # ordered steps of a route
camel-kit graph impact <node-id>              # bounded transitive reachability
camel-kit graph route-topology                # route-to-route connections
camel-kit graph dead-code                     # structural retirement candidates
camel-kit graph project-norms                 # naming, error-handling and step norms
camel-kit graph project-context               # context for implementation
camel-kit graph route-context <route-id>      # context for testing
camel-kit graph migration-context <route-id> [--depth N]
camel-kit graph visualize                     # interactive HTML page
```

See [Graph intelligence](graph.md#commands) for what each command returns.

### plan analyze

Reads the `yaml plan-metadata` block of an implementation plan (falling back to the Markdown tasks for older plans) and prints the dependency waves and the task dependencies as JSON. `/camel-execute` runs it before dispatching tasks; see [Waves](camel-plan.md#waves).

```
camel-kit plan analyze docs/camel-kit/001-order-processing/implementation-plan.md
```

### ship

Starts, inspects, resumes or aborts a Ship run (Technology Preview). The full option table, the oversight policies, the state and recovery rules and the examples are on the [Ship page](ship.md#command).

```
camel-kit ship [--text TEXT]... [--document PATH]... [--ask always|smart|never]
               [--start-from STAGE]
camel-kit ship --resume RUN_ID | --status RUN_ID | --abort RUN_ID
camel-kit ship --submit RUN_ID --result PATH [--json]
```

## Skills

  
| Command | Purpose | Page |
| --- | --- | --- |
| `/camel-start` | Routes the request to the right stage or utility | [camel-start](camel-start.md) |
| `/camel-brainstorm` | Design interview and design specification; `/camel-brainstorm <pipeline-id>` runs standalone, or amends an existing design | [camel-brainstorm](camel-brainstorm.md) |
| `/camel-migrate` | Migration discovery, analysis, design and runbook; `--direct` implements concrete deliverables directly (development snapshot only) | [Migration workflow](migration.md) |
| `/camel-plan` | Implementation plan from the approved design; `/camel-plan <pipeline-id>` runs standalone | [camel-plan](camel-plan.md) |
| `/camel-execute` | Wave-based implementation with adversarial, spec and quality reviews and one runtime verification pass; `/camel-execute <pipeline-id>` runs standalone | [camel-execute](camel-execute.md) |
| `/camel-validate` | Check the selected project, or the pipeline explicitly named by you or Execute | [camel-validate](camel-validate.md) |
| `/camel-ship` | Forwards its options once to `camel-kit ship` (Technology Preview) | [Ship workflow (Technology Preview)](ship.md) |
| `/camel-knowledge` | Apache Camel documentation questions through the Knowledge MCP server | [Knowledge MCP](knowledge.md#skill) |
| `/camel-citrus` | Author or run Citrus tests for selected routes | [Direct tasks](skills.md#developer-tasks) |
| `/camel-prototype [continue]` | Create a runnable sample or take a saved sample into design | [Direct tasks](skills.md#developer-tasks) |
| `/camel-debug` | Diagnosis and repair of a broken route outside a pipeline | [camel-debug](camel-debug.md) |

In a chained run started with `/camel-start`, or with `/camel-brainstorm` or `/camel-migrate` without a pipeline ID, the stages hand off to each other after the single design approval. A stage invoked with a pipeline ID reads its input from disk, writes its artifact and stops. The internal skills (`camel-design`, `camel-implement`, `camel-test`, `camel-verify`) have no command; see [Internal skills](pipeline.md#internal-skills).

## Cheat sheet

```
# CLI
camel-kit init my-project --ai claude            # create a project
camel-kit init --here --ai claude --source-platform mulesoft
camel-kit doctor                                 # validate the workspace
camel-kit nextId order-processing                # next pipeline ID
camel-kit doc check docs/camel-kit/001-order-processing/design-spec.md
camel-kit graph stats                            # is the graph available?
camel-kit plan analyze docs/camel-kit/001-order-processing/implementation-plan.md
camel-kit ship --document requirements.md        # Technology Preview

# In the agent
/camel-start                                     # route the request
/camel-brainstorm   /camel-migrate               # design stage
/camel-plan         /camel-execute   /camel-validate <PIPELINE_ID>
/camel-knowledge    /camel-debug     /camel-ship
/camel-citrus       /camel-prototype
```