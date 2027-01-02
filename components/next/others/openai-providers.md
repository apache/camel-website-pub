# OpenAI - Compatible Providers

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to OpenAI Component](../openai-component.md)

## OpenAI-Compatible Providers

Because the component speaks the OpenAI API, you do not need a separate component to use third-party gateways or local model servers that expose an OpenAI-compatible API. Point `baseUrl` at the provider, set `apiKey` if it requires one, and use the same operations and options as with OpenAI.

> **Note**
> Ensure the provider supports the chat completions and/or embeddings endpoint format you use. Authentication requirements and minor API variations differ between providers.

  
| Provider | `baseUrl` | Notes |
| --- | --- | --- |
| OpenAI | `[https://api.openai.com/v1](https://api.openai.com/v1)` | Default; `baseUrl` can be omitted |
| Azure OpenAI | `[https://NAME.openai.azure.com/openai/v1](https://NAME.openai.azure.com/openai/v1)` | The model is the name of your deployment. Set `apiKey`, or `oauthProfile` for Entra ID, see [OAuth](../openai-component.md#_oauth_authentication) |
| OpenRouter | `[https://openrouter.ai/api/v1](https://openrouter.ai/api/v1)` | Multi-model gateway with provider routing and fallbacks |
| Ollama | `[http://127.0.0.1:11434/v1](http://127.0.0.1:11434/v1)` | Local LLM server |
| LM Studio | `[http://127.0.0.1:1234/v1](http://127.0.0.1:1234/v1)` | Local model runner |
| vLLM | `[http://127.0.0.1:8000/v1](http://127.0.0.1:8000/v1)` | High-throughput, self-hosted serving engine |
> **Note**
> For a local server, use `127.0.0.1` in `baseUrl` rather than `localhost`. The name `localhost` usually resolves to both `127.0.0.1` and `::1`, and many local servers, such as Ollama and LM Studio, listen on IPv4 only by default. Then a request that times out on a new connection can make the endpoint try `::1` first from then on, and as the OpenAI SDK turns off the connection retries of its HTTP client, it does not fall back to `127.0.0.1`: every later request can fail to connect until the application restarts.

### Ollama (local)

[Ollama](https://ollama.com) runs models locally and does not require an API key. Install Ollama and pull the model used in the example below:

```bash
ollama run llama3.2
```

**Java**

```java
from("direct:chat")
    .setBody(constant("What is Apache Camel?"))
    .to("openai:chat-completion?baseUrl=http://127.0.0.1:11434/v1&model=llama3.2");
```

**YAML**

```yaml
steps:
  - to:
      uri: openai:chat-completion
      parameters:
        baseUrl: http://127.0.0.1:11434/v1
        model: llama3.2
        userMessage: What is Apache Camel?
```

For local embeddings, use an embedding model such as `nomic-embed-text` (see the **Embedding Models by Provider** table below).

### LM Studio (local)

[LM Studio](https://lmstudio.ai) serves the model currently loaded in the app. Set `model` to the identifier shown in its UI.

**Java**

```java
from("direct:chat")
    .to("openai:chat-completion?baseUrl=http://127.0.0.1:1234/v1&model=local-model");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="openai:chat-completion?baseUrl=http://127.0.0.1:1234/v1&amp;model=local-model"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              baseUrl: http://127.0.0.1:1234/v1
              model: local-model
```

### vLLM (self-hosted)

[vLLM](https://docs.vllm.ai) is a high-throughput LLM serving engine. Install it with `pip install vllm` and start the model used in the example below:

```bash
vllm serve meta-llama/Llama-3.1-8B-Instruct --port 8000
```

**Java**

```java
from("direct:chat")
    .to("openai:chat-completion?baseUrl=http://127.0.0.1:8000/v1"
        + "&model=meta-llama/Llama-3.1-8B-Instruct");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="openai:chat-completion?baseUrl=http://127.0.0.1:8000/v1&amp;model=meta-llama/Llama-3.1-8B-Instruct"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              baseUrl: http://127.0.0.1:8000/v1
              model: meta-llama/Llama-3.1-8B-Instruct
```

If vLLM was started with `--api-key`, pass the same value via the `apiKey` option.

On Apple Silicon, the `vllm-mlx` variant uses Apple’s MLX framework and runs the same way:

```bash
vllm-mlx serve mlx-community/Qwen2.5-7B-Instruct-4bit --port 8000
```

### OpenRouter

[OpenRouter](https://openrouter.ai) is an OpenAI-compatible gateway that routes requests across many model providers. Set `baseUrl` to its endpoint and select a model with a cross-provider identifier:

**Java**

```java
from("direct:chat")
    .to("openai:chat-completion?baseUrl=https://openrouter.ai/api/v1"
        + "&apiKey={{openrouter.api.key}}"
        + "&model=anthropic/claude-sonnet-5.6");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="openai:chat-completion?baseUrl=https://openrouter.ai/api/v1&amp;apiKey={{openrouter.api.key}}&amp;model=anthropic/claude-sonnet-5.6"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              baseUrl: https://openrouter.ai/api/v1
              apiKey: "{{openrouter.api.key}}"
              model: anthropic/claude-sonnet-5.6
```

#### Provider Routing

OpenRouter accepts a `provider` object in the request body to control routing order and fallbacks. Pass it through the `additionalBodyProperty` option as a JSON value — the component parses JSON-valued properties and adds them to the request body:

```yaml
steps:
  - to:
      uri: openai:chat-completion
      parameters:
        baseUrl: https://openrouter.ai/api/v1
        apiKey: "{{openrouter.api.key}}"
        model: anthropic/claude-sonnet-5.6
        additionalBodyProperty.provider: '{"order":["anthropic","google"],"allow_fallbacks":false}'
```

To show the name of your application in the rankings of OpenRouter, send its optional HTTP headers with `additionalHeader.X-Title=My Application` and `additionalHeader.HTTP-Referer=https://example.com`.

### Limiting the Answer Length

The `maxTokens` option is sent as `max_completion_tokens` in a chat completion request, as OpenAI rejects the older `max_tokens` field for its reasoning models. vLLM, llama.cpp’s `llama-server` and LocalAI read both fields, but Ollama before version 0.40.23 reads only `max_tokens`: there `maxTokens` has no effect, and an answer can be longer than `maxTokens` (only the limits of the server apply). LM Studio documents only `max_tokens`. The `responses` operation sends `max_output_tokens`, which Ollama reads.

Upgrade Ollama to 0.40.23 or later, or, for a server that reads only `max_tokens`, also send `max_tokens` with the same value through `additionalBodyProperty`:

```yaml
steps:
  - to:
      uri: openai:chat-completion
      parameters:
        baseUrl: http://127.0.0.1:11434/v1
        model: llama3.2
        maxTokens: 2000
        additionalBodyProperty.max_tokens: 2000
```

The `CamelOpenAIMaxTokens` header changes `maxTokens` for one message, but not `additionalBodyProperty.max_tokens`, which keeps the value of the endpoint.

### Embedding Models by Provider

  
| Provider | Recommended Model | Dimensions |
| --- | --- | --- |
| OpenAI | `text-embedding-3-small` | 1536 (reducible to 256, 512, 1024) |
| OpenAI | `text-embedding-3-large` | 3072 (reducible) |
| Ollama | `nomic-embed-text` | 768 |
| Ollama | `mxbai-embed-large` | 1024 |
| Mistral | `mistral-embed` | 1024 |

Example using Ollama for local embeddings:

```yaml
steps:
  - to:
      uri: openai:embeddings
      parameters:
        baseUrl: http://127.0.0.1:11434/v1
        embeddingModel: nomic-embed-text
```