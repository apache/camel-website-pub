# AI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With these components, a route can ask a model, let a model call your routes, and search your own texts by their meaning. The [LLM Integration Guide](ai-llm-integration-guide.md) shows the steps with examples. This page helps you to choose.

## Ask a Model

 
| You have | Use |
| --- | --- |
| OpenAI, or a server with the same API, such as Ollama, vLLM or OpenRouter | [OpenAI](openai-component.md). It has streaming, JSON, tools, memory, pictures and audio |
| Another provider, such as Anthropic or Gemini | [LangChain4j Agent](langchain4j-agent-component.md) with tools and memory, or [LangChain4j Chat](langchain4j-chat-component.md) for single questions |
| A Spring Boot application with Spring AI | [Spring AI Chat](spring-ai-chat-component.md) |
| Amazon Bedrock | [AWS Bedrock](aws-bedrock-component.md) |
| Google Cloud | [Google Vertex AI](google-vertexai-component.md) |
| IBM watsonx.ai | [IBM watsonx.ai](ibm-watsonx-ai-component.md) |
| A model that runs inside your application | [Deep Java Library](djl-component.md), or [Hugging Face](huggingface-component.md) with Python |
> **Tip**
> When more than one fits, begin with OpenAI. Many providers have an address with the same API, so you can change the model later.

## Let a Model Use Camel

 
| You want | Use |
| --- | --- |
| The model calls your routes | [AI Tool](ai-tool-component.md), together with OpenAI, LangChain4j Agent or Spring AI Chat |
| Claude, an IDE or another AI application calls your routes | [MCP Server](others/mcp-server.md), also with [AI Resource](ai-resource-component.md) and [AI Prompt](ai-prompt-component.md) |
| Your route is an agent for other agents, or calls one | [A2A](a2a-component.md) |
| Check what goes to the model, and what comes back | [AI Guardrail](ai-guardrail-component.md) |
| See the calls, tokens and costs | [AI Observability](others/ai-observability.md) |

## Search Your Own Texts

 
| You want | Use |
| --- | --- |
| Get the text out of PDF and Word files | [Docling](docling-component.md) |
| Store texts, and search them by their meaning | With LangChain4j: [Ingest](langchain4j-ingest-component.md) and [Embedding Store](langchain4j-embeddingstore-component.md). With Spring AI: [Vector Store](spring-ai-vector-store-component.md) |
| Work with a vector database directly | [PgVector](pgvector-component.md), [Qdrant](qdrant-component.md), [Pinecone](pinecone-component.md), [Milvus](milvus-component.md), [Weaviate](weaviate-component.md), [Neo4j](neo4j-component.md) |
| Only compute the vectors | [OpenAI](openai-component.md), [LangChain4j Embeddings](langchain4j-embeddings-component.md) or [Spring AI Embeddings](spring-ai-embeddings-component.md) |
| Search the web | [LangChain4j Web Search](langchain4j-web-search-component.md) |

## Decide and Predict

 
| You want | Use |
| --- | --- |
| A condition in a route that asks for the meaning, such as "is this a complaint" | [Semantic](languages/semantic-language.md) |
| A yes or no, a choice or a score from a model | [TypeSafe AI](typesafe-ai-component.md) |
| Ask a model on a model server | [TensorFlow Serving](tensorflow-serving-component.md) or [KServe](kserve-component.md) |
| A chat bot with fixed rules | [ChatScript](chatscript-component.md) |

## AI components

See the following for usage of each component:

[A2A](a2a-component.md)

Expose a route as an agent and call remote agents with the Agent2Agent (A2A) protocol.

[AI Guardrail](ai-guardrail-component.md)

A Camel route that checks the user text before it reaches an AI model, or the answer of the model.

[AI Prompt](ai-prompt-component.md)

Expose a Camel route as a prompt that MCP clients list and get through the Camel MCP server.

[AI Resource](ai-resource-component.md)

Expose a Camel route as a read-only resource that MCP clients list and read through the Camel MCP server.

[AI Tool](ai-tool-component.md)

Expose a Camel route as a tool that a model calls through a Camel AI producer, or that MCP clients call through the Camel MCP server.

[ChatScript](chatscript-component.md)

Send a message to a bot on a ChatScript server and receive the reply of the bot.

[Deep Java Library](djl-component.md)

Run inference with a deep learning model on the message body using Deep Java Library (DJL).

[Docling](docling-component.md)

Convert documents such as PDF, Word or HTML files to Markdown, HTML, JSON or text, extract their metadata or chunk them, with the docling CLI or a docling-serve server.

[KServe](kserve-component.md)

Send inference requests to an AI model server over the KServe Open Inference Protocol v2 gRPC API, and check the readiness, liveness and metadata of the server and its models.

[LangChain4j Agent](langchain4j-agent-component.md)

Send a message to an AI agent of LangChain4j, which can call Camel routes and MCP servers as tools, and return its answer.

[LangChain4j Chat](langchain4j-chat-component.md)

Send a message, a prompt template filled with variables, or a conversation to a chat model of LangChain4j and return its answer as text.

[LangChain4j Embedding Store](langchain4j-embeddingstore-component.md)

Add, remove and search embeddings in a LangChain4j embedding store (a vector database).

[LangChain4j Embeddings](langchain4j-embeddings-component.md)

Compute the embedding of a text, or of a List of texts, with an embedding model of LangChain4j, to store in a vector database or to search one by similarity.

[LangChain4j Ingest](langchain4j-ingest-component.md)

Ingest documents into a LangChain4j EmbeddingStore: the message body is split into text segments, or taken whole as media, embedded with an EmbeddingModel and stored.

[LangChain4j Web Search](langchain4j-web-search-component.md)

Search the web with a LangChain4j web search engine, such as Tavily or Google Custom Search.

[LLM Integration Guide](ai-llm-integration-guide.md)

[Milvus](milvus-component.md)

Create collections and indexes, and insert, upsert, delete, search and query entities in the Milvus vector database.

[Neo4j](neo4j-component.md)

Create, find and delete nodes in a Neo4j graph database, run Cypher queries, and store and search vector embeddings in a Neo4j vector index.

[OpenAI](openai-component.md)

Send chat, Responses API, embeddings, audio, image, moderation and batch requests to OpenAI or an OpenAI-compatible server with the OpenAI Java SDK, and receive OpenAI webhook events.

[PGVector](pgvector-component.md)

Store, delete and search vector embeddings in a PostgreSQL table with the pgvector extension.

[Pinecone](pinecone-component.md)

Create and delete indexes and collections, and upsert, update, fetch, query and delete vectors in the Pinecone vector database.

[Qdrant](qdrant-component.md)

Create, inspect and delete collections, and upsert, retrieve, delete and search points in the Qdrant vector database.

[Spring AI Chat](spring-ai-chat-component.md)

Send prompts to a chat model through the Spring AI ChatClient and return the answer of the model.

[Spring AI Embeddings](spring-ai-embeddings-component.md)

Compute embedding vectors of text with a Spring AI EmbeddingModel.

[Spring AI Image](spring-ai-image-component.md)

Generate images from a text prompt with a Spring AI ImageModel.

[Spring AI Vector Store](spring-ai-vector-store-component.md)

Store, delete and search documents in a vector database with Spring AI.

[TensorFlow Serving](tensorflow-serving-component.md)

Run inference on the models of a TensorFlow Serving model server over gRPC, and get their status and metadata.

[TypeSafe AI](typesafe-ai-component.md)

Ask the TypeSafe AI decision API yes/no, choice and score questions about text or JSON data.

[Weaviate](weaviate-component.md)

Create and delete collections, and create, update, delete, fetch, search and count objects in a Weaviate vector database.