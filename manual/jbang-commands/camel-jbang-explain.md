# camel explain

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Explain what a Camel route does using AI/LLM

Guide: [Camel CLI - AI Tools](../camel-jbang-ai.md)

## Usage

```bash
camel explain [options] <files>...
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<files>` _(required)_ | Route file(s) to explain |

## Examples

```bash
camel explain hello.java
camel explain hello.yaml --format=markdown
camel explain hello.java --model=gpt-6-luna
camel explain hello.yaml --api-type=anthropic
```

The `camel explain` command uses AI/LLM to explain Camel routes in plain English. It supports multiple LLM providers including Ollama (local), OpenAI, Azure OpenAI, vLLM, LM Studio, and LocalAI.

### Prerequisites

Start Ollama locally using Camel infra:

```bash
camel infra run ollama
```

### Basic Usage

Explain a YAML route:

```bash
camel explain my-route.yaml
```

Explain a Java route:

```bash
camel explain OrderRoute.java
```

Explain multiple route files:

```bash
camel explain route1.yaml route2.xml MyRoute.java
```

### Output Options

Use verbose mode for detailed technical information:

```bash
camel explain my-route.yaml --verbose
```

Output as Markdown for documentation:

```bash
camel explain my-route.yaml --format=markdown
```

### Prompt Options

Include Camel Catalog descriptions for more accurate explanations:

```bash
camel explain my-route.yaml --catalog-context
```

Show the prompt sent to the LLM (useful for debugging):

```bash
camel explain my-route.yaml --show-prompt
```

Use a custom system prompt:

```bash
camel explain my-route.yaml --system-prompt="Focus on error handling and security aspects."
```

### LLM Configuration

Use OpenAI or compatible services:

```bash
camel explain my-route.yaml --url=https://api.openai.com --api-type=openai --api-key=sk-...
```

Use environment variables for the API key:

```bash
export OPENAI_API_KEY=sk-...
camel explain my-route.yaml --url=https://api.openai.com --api-type=openai
```

Use a specific model:

```bash
camel explain my-route.yaml --model=llama3.1:70b
```

### Advanced Options

Disable streaming (wait for complete response):

```bash
camel explain my-route.yaml --stream=false
```

Adjust temperature (0.0 = deterministic, 2.0 = creative):

```bash
camel explain my-route.yaml --temperature=0.3
```

Set a custom timeout (in seconds):

```bash
camel explain my-route.yaml --timeout=300
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--api-key` | API key for authentication. Also reads ANTHROPIC\_API\_KEY, OPENAI\_API\_KEY, WATSONX\_APIKEY, or LLM\_API\_KEY env vars |  | String |
| `--api-type` | API type: 'ollama', 'openai' (OpenAI-compatible), 'anthropic' (Anthropic/Vertex AI), 'gemini' (Google Gemini), or 'watsonx' (IBM watsonx.ai) |  | ApiType |
| `--catalog-context` | Include Camel Catalog descriptions in the prompt |  | boolean |
| `--format` | Output format (text, markdown) | text | String |
| `--model` | Model to use. Default: the provider’s default; with Ollama the installed model best at tool calling, such as qwen3.6 |  | String |
| `--show-prompt` | Show the prompt sent to the LLM |  | boolean |
| `--stream` | Stream the response as it’s generated (shows progress) | true | boolean |
| `--system-prompt` | Custom system prompt |  | String |
| `--temperature` | Temperature for response generation (0.0-2.0), for a model on this machine: a hosted model uses its own default | 0.7 | double |
| `--timeout` | Timeout in seconds for LLM response | 120 | int |
| `--url` | LLM API endpoint URL. Auto-detected from 'camel infra' for Ollama if not specified. Also reads AZURE\_OPENAI\_ENDPOINT or WATSONX\_URL env vars |  | String |
| `--verbose,-v` | Include detailed technical information |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI