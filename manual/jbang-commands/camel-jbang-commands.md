# Camel CLI Command Reference

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

All commands of the Camel CLI, in the groups of `camel --help`. Each command has a page with its arguments, examples and options, which `camel <command> --help` prints in the terminal.

> **Tip**
> New to the Camel CLI? Start with [Camel CLI - Getting Started](../camel-jbang-getting-started.md).

## Commands

### Running

 
| Command | Description |
| --- | --- |
| [camel run](camel-jbang-run.md) | Run as local Camel integration |
| [camel dev](camel-jbang-dev.md) | Run in dev mode with live reload |
| [camel stop](camel-jbang-stop.md) | Shuts down running Camel integrations |
| [camel restart](camel-jbang-restart.md) | Restarts running Camel integrations (stop + re-launch) |
| [camel ps](camel-jbang-ps.md) | List running Camel integrations |
| [camel log](camel-jbang-log.md) | Tail logs from running Camel integrations |
| [camel shell](camel-jbang-shell.md) | Interactive Camel CLI shell. |
| [camel script](camel-jbang-script.md) | Run Camel integration as shell script for terminal scripting |

### Monitoring

 
| Command | Description |
| --- | --- |
| [camel status](camel-jbang-status.md) | The state of a running Camel integration in one call: where it runs and its files, its routes, health, last errors and last reload, its JVM, and the end of its log |
| [camel get](camel-jbang-get.md) | Get status of Camel integrations |
| [camel top](camel-jbang-top.md) | Top status of Camel integrations |
| [camel trace](camel-jbang-trace.md) | Tail message traces from running Camel integrations |
| [camel hawtio](camel-jbang-hawtio.md) | Launch Hawtio web console |
| [camel jolokia](camel-jbang-jolokia.md) | Attach Jolokia JVM Agent to a running Camel integration |

### Actions

 
| Command | Description |
| --- | --- |
| [camel cmd](camel-jbang-cmd.md) | Performs commands in the running Camel integrations, such as start/stop route, or change logging levels. |

### Development

 
| Command | Description |
| --- | --- |
| [camel init](camel-jbang-init.md) | Creates a new Camel integration |
| [camel export](camel-jbang-export.md) | Export to other runtimes (Camel Main, Spring Boot, or Quarkus) |
| [camel debug](camel-jbang-debug.md) | Debug local Camel integration |
| [camel eval](camel-jbang-eval.md) | Evaluate Camel expressions and scripts |
| [camel explain](camel-jbang-explain.md) | Explain what a Camel route does using AI/LLM |
| [camel transform](camel-jbang-transform.md) | Transform message or Camel routes |
| [camel dirty](camel-jbang-dirty.md) | Check if there are dirty files from previous Camel runs that did not terminate gracefully |
| [camel doctor](camel-jbang-doctor.md) | Checks the environment and reports potential issues |
| [camel sbom](camel-jbang-sbom.md) | Generate a CycloneDX or SPDX SBOM for a specific project |
| [camel nano](camel-jbang-nano.md) | Nano editor to edit file |

### Configuration

 
| Command | Description |
| --- | --- |
| [camel config](camel-jbang-config.md) | Get and set user configuration values |
| [camel dependency](camel-jbang-dependency.md) | Displays all Camel dependencies required to run |
| [camel version](camel-jbang-version.md) | Manage Camel versions |
| [camel update](camel-jbang-update.md) | Update Camel project |
| [camel wrapper](camel-jbang-wrapper.md) | Install Camel wrapper scripts for version pinning |
| [camel completion](camel-jbang-completion.md) | Generate completion script for bash/zsh |
| [camel plugin](camel-jbang-plugin.md) | Manage plugins that add sub-commands to this CLI |

### Catalog

 
| Command | Description |
| --- | --- |
| [camel catalog](camel-jbang-catalog.md) | List artifacts from Camel Catalog |
| [camel doc](camel-jbang-doc.md) | Shows documentation for kamelet, component, EIP, and other Camel resources |
| [camel infra](camel-jbang-infra.md) | List and Run external services for testing and prototyping |

### AI

 
| Command | Description |
| --- | --- |
| [camel ask](camel-jbang-ask.md) | Ask a question about a running Camel application using AI |
| [camel harden](camel-jbang-harden.md) | Suggest security hardening for Camel routes using AI/LLM |
| [camel overview](camel-jbang-overview.md) | High-level overview of the integrations in a project, optionally explained by AI/LLM |
| [camel semantic](camel-jbang-semantic.md) | List semantic definitions and expert contracts |

## Plugin commands

These commands are provided by plugins. Run a command, and the Camel CLI adds its plugin if it does not have it yet; `camel plugin add <plugin>` adds it ahead of time.

  
| Command | Plugin | Description |
| --- | --- | --- |
| [camel edit](camel-jbang-edit.md) | `edit` | Edit Camel with suggestions and diagnostics |
| [camel generate](camel-jbang-generate.md) | `generate` | Generate source code |
| [camel kubernetes](camel-jbang-kubernetes.md) | `kubernetes` | Manage Camel applications running on Kubernetes |
| [camel mcp](camel-jbang-mcp.md) | `mcp` | MCP server for AI coding assistants |
| [camel test](camel-jbang-test.md) | `test` | Manage tests for Camel applications |
| [camel tui](camel-jbang-tui.md) | `tui` | Terminal UI to monitor and manage running Camel integrations |
| [camel validate](camel-jbang-validate.md) | `validate` | Validate Camel source code |
| [camel verify](camel-jbang-verify.md) | `verify` | Check routes against crashes, graceful stops and failed calls, without running them (Preview) |