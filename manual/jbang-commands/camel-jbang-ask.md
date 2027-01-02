# camel ask

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Ask a question about a running Camel application using AI

Guide: [Camel CLI - AI Tools](../camel-jbang-ai.md)

## Usage

```bash
camel ask [options] [<question>...]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<question>` | Question to ask (omit for interactive chat mode) |

## Examples

```bash
camel ask "what routes are running?"
camel ask "why is my route failing?" --name=myApp
camel ask "show me the route structure" --api-type=anthropic
camel ask "are there any blocked exchanges?" --model=gpt-6-luna
camel ask   # interactive chat
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--api-key` | API key. Also reads ANTHROPIC\_API\_KEY, OPENAI\_API\_KEY, WATSONX\_APIKEY, or LLM\_API\_KEY env vars |  | String |
| `--api-type` | API type: 'ollama', 'openai' (OpenAI-compatible), 'anthropic' (Anthropic/Vertex AI), 'gemini' (Google Gemini), or 'watsonx' (IBM watsonx.ai) |  | ApiType |
| `--max-iterations` | Maximum number of tool-calling rounds | 25 | int |
| `--model` | Model to use. Default: the provider’s default; with Ollama the installed model best at tool calling, such as qwen3.6 |  | String |
| `--name` | Name or PID of the Camel process. Auto-detected when exactly one process is running |  | String |
| `--show-stats` | Show token usage and elapsed time after response |  | boolean |
| `--show-tools` | Show tool calls and results as they happen |  | boolean |
| `--timeout` | Timeout in seconds for LLM response | 120 | int |
| `--tools` | The tools the model gets: core (a small set, for a local model), full, or auto (core for a local model, full for a hosted one) | auto | ToolSet |
| `--url` | LLM API endpoint URL. Auto-detected if not specified. Also reads AZURE\_OPENAI\_ENDPOINT or WATSONX\_URL env vars |  | String |
| `--verbose` | Print debug information: HTTP requests, responses, and parsed results |  | boolean |
| `--yes` | Run the calls that ask first without asking: file writes, messages to endpoints the integration does not have, SQL that changes data, code expressions, stopping the integration, and camel commands that change something. For scripts, where there is no terminal to ask on |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI