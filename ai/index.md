# Camel and AI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Build Camel integrations with the coding assistant and model you already use, even a local model, with the Camel CLI as the agent's fast feedback loop. And give AI agents a safe way to reach real systems: through Camel routes.

## Why Camel for AI agents

An AI agent that connects systems on the spot, with code it writes while it runs, has no proven
way to handle errors, retries, ordering, security or audit. A Camel route has all of them: the
Enterprise Integration Patterns and 350+ connectors have run in production
since 2007. Give the agent a Camel route as its tool, and the integration work is done the way
your other integrations do it.

Camel is the engine under your tools, not another platform to run. Nothing Camel-specific has to
be installed: it uses what you already have, such as SPIFFE, OPA and OpenTelemetry.

## Build with AI

Your agent writes a route, and the Camel CLI checks, runs and tests it in seconds. The agent sees what went wrong and fixes it, again and again, until the route works. What changes with each release (versions, options) comes from Camel when the agent runs, not from the model's training. That is why a local model works too.

- **Any AI, any tool**: Keep the assistant, the harness and the model you know. llms.txt and a Markdown copy of every page tell any assistant how to write Camel routes. A local model on your own machine works too: one week of fixes in Camel took a new local model from 74 to 93 percent on our benchmark. [Read the benchmark](https://camel.apache.org/blog/2026/12/camel-local-model-benchmark-round-5/index.md)
- **The Camel CLI is all it needs**: Agents are good at the shell. With plain Camel CLI commands an agent looks up a component (`camel doc`, `camel catalog`), checks a route (`camel validate`), runs it and reads what happened (`camel run`, `camel status`, `camel trace`), and combines the commands in bash or Python as it likes. Nothing else to install: `camel doc --json` gives the same documentation as the MCP server. And they are the commands you use too: try Camel the same way, and let the agent show you what it ran, so you learn the CLI as it works. [The Camel CLI](https://camel.apache.org/manual/camel-jbang.md)
- **A fast feedback loop**: Since Camel 4.24 a CLI command takes about 100 ms, with JSON output and documented exit codes, so an agent can run it 50 times in a task without waiting. `camel test run` runs Citrus tests written in YAML next to your routes: no Java, Maven or JUnit. [Read more](https://camel.apache.org/blog/2026/12/camel-cli-424/index.md)
- **Or the Camel MCP server**: MCP is welcome, not required. If your tool works best with MCP, `camel mcp` gives it the same catalog: component schemas, EIPs, validated samples and YAML validation. It needs JBang for now. [Set it up](https://camel.apache.org/manual/camel-jbang-mcp.md)
- **Camel Kit**: Guides your coding assistant from requirements and design to tested routes, and migrates MuleSoft, BizTalk and older Camel projects to Camel 4. [Read the docs](https://camel.apache.org/camel-kit/next/index.md)
- **Your tools, side by side**: Kaoto, Camel Kit, the Camel CLI and the Camel TUI all build on the same Camel catalog. Use the one you like, or several. [See the tools](https://camel.apache.org/tooling/index.md)
- **Upgrade with AI**: Every release has a detailed upgrade guide, written for people and AI agents. Point an agent at the guides between your release and the new one: it does the work, and you review it. [The upgrade guides](https://camel.apache.org/manual/migration-and-upgrade.md)
- **Hardened with AI**: For Camel 4.22 a frontier AI model reviewed the code and found 165 bugs, and all of them were fixed. Since 4.24 an AI can run chaos experiments on your routes while you develop them (Preview). [Read the story](https://camel.apache.org/blog/2026/07/camel-not-afraid-of-ai/index.md)

## Connect AI agents to real systems

New in the latest Camel releases: each card says which version it arrived in.

- **One AI layer for every runtime** (since 4.22): Camel's AI layer works the same on Spring Boot, Quarkus and Camel Main. Define tools, resources and prompts once as Camel routes: they work with LangChain4j and with Spring AI, and the Camel MCP server serves them with each runtime's own MCP stack (Spring AI on Spring Boot, the Quarkus MCP server on Quarkus). Change the runtime or the AI framework, and your tools stay the same. [Read more](https://camel.apache.org/blog/2026/08/camel-ai-tools-mcp-422/index.md)
- **Routes as AI tools** (since 4.22): Define a tool once as a Camel route. It works with LangChain4j, Spring AI and OpenAI, and the MCP server exposes it to any MCP client. [Read more](https://camel.apache.org/blog/2026/08/camel-ai-tools-mcp-422/index.md)
- **Agent to agent (A2A)** (since 4.21): Expose a route as an agent, and call remote agents with the Agent2Agent protocol. Coordinate several agents with patterns you know: split, aggregate, retry. [Read more](https://camel.apache.org/components/next/a2a-component.md)
- **RAG ingestion** (since 4.23): Turn a folder, an S3 bucket or a Kafka topic into a knowledge base: parse, split, embed and store documents with the langchain4j-ingest component and four Kamelets. [Read more](https://camel.apache.org/blog/2026/11/camel-document-ingestion-rag/index.md)
- **Authorize each tool call** (since 4.23): The model is not a security boundary. SPIFFE says who is calling, and OPA or OpenFGA what they may do, checked on every tool call. [Read more](https://camel.apache.org/blog/2026/09/securing-ai-agent-tools/index.md)
- **See what the model did** (since 4.23): OpenTelemetry spans and Micrometer metrics for the LLM calls in your routes: which model, how many tokens, how long it took. [Read more](https://camel.apache.org/blog/2026/09/camel-genai-observability-jbang/index.md)
- **40+ AI components**: LLMs through OpenAI, LangChain4j and Spring AI, vector stores, and speech, vision and language services, most of them Stable. [See them all](https://camel.apache.org/components/latest/ai-summary.md)

