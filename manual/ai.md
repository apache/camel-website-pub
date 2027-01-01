# AI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

AI and Camel meet in two places: in the integrations you run, and in the tools you build them with. This page helps you find the right one.

## AI in your integrations

 
| You want to | Read |
| --- | --- |
| Call a large language model from a route, create embeddings, or search a vector store | [AI Components](../components/4.22.x/ai-summary.md) for the list, and [LLM Integration Guide](../components/4.22.x/ai-llm-integration-guide.md) to choose between them |
| Use the LangChain4j starters of Spring Boot | [LangChain4j on Spring Boot](langchain4j-spring-boot-integration.md) |
| Build a known AI pattern, such as RAG or routing by content | [AI Patterns](../components/next/eips/ai-patterns.md), which maps them to EIPs and components |
| Let AI agents call your routes, over MCP or A2A | [Exposing Routes to AI Agents](exposing-routes-to-ai-agents.md) |
| Decide which agent may do what, and keep a record of it | [Governed AI Agents](governed-ai-agents.md) |

## AI to build and run integrations

 
| You want to | Read |
| --- | --- |
| Have an AI coding assistant write and test your routes | [Getting Started with an AI coding assistant](getting-started.md#_getting_started_with_an_ai_coding_assistant) |
| Give the assistant the Camel catalog and your running integrations as MCP tools | [Camel CLI MCP Server](camel-jbang-mcp.md) |
| Ask questions about a running integration, or have a route explained, on the command line | [Camel CLI AI Tools](camel-jbang-ai.md) |
| Work with a model or a coding agent inside the terminal UI | [Camel TUI Ways to Use AI](camel-jbang-tui-ai-ways.md) |
| Use a model that runs on your own machine | [AI Providers and Local Models](camel-jbang-ai-providers.md) |