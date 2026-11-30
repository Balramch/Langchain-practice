# LangChain Practice — LLM Applications & Agent Engineering

![Python](https://img.shields.io/badge/Python-3.14+-blue?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1.x-green)
![LangGraph](https://img.shields.io/badge/LangGraph-1.x-blue)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

A hands-on Python learning and implementation repository focused on the **LangChain ecosystem, LLM application development, context engineering, tool integration, and agentic AI architectures**.

The objective of this repository is to move beyond basic LLM interactions and understand how to design, implement, customize, and orchestrate intelligent agents using the LangChain ecosystem.

This repository follows the official LangChain documentation and contains practical experiments, implementation examples, and learning exercises.

**Repository:** [Balramch/Langchain-practice](https://github.com/Balramch/Langchain-practice)

---

## Learning Objectives

- Understand the architecture of LLM-powered applications.
- Work with chat models, messages, prompts, and structured outputs.
- Build reusable processing pipelines using LCEL.
- Develop agents capable of interacting with external tools.
- Implement context-aware agents with custom state and runtime context.
- Customize agent execution using middleware.
- Explore Model Context Protocol (MCP) integrations.
- Understand memory, persistence, and conversation management.
- Explore multi-agent architectures and delegation patterns.
- Build a foundation for stateful workflows using LangGraph.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.14+ | Primary development language |
| LangChain | LLM application and agent development |
| LangGraph | Stateful agent orchestration |
| DeepAgents | Advanced agent architecture exploration |
| FastMCP | MCP server and client experimentation |
| Google GenAI | Gemini model integration |
| Groq | LLM provider integration |
| OpenAI integration | Model provider experimentation |
| PostgreSQL | Persistent checkpointing experiments |
| python-dotenv | Environment variable management |
| uv | Python dependency and environment management |
| Jupyter / IPython | Interactive implementation and experimentation |

---

## Topics & Implementation Areas

The following sections organize the concepts being studied and implemented. Individual examples and their implementation status are maintained in the project source.

### 1. Models, Messages & Prompt Engineering

- Chat Models
- Model Initialization and Configuration
- Model Invocation
- Model Streaming
- System, Human, AI, and Tool Messages
- Message Content and Content Blocks
- Message Metadata
- Message History
- Prompt Templates
- Dynamic Prompt Construction

### 2. Chains & Runnable Architecture

- LangChain Expression Language (LCEL)
- Runnable Interface
- Runnable Composition
- Sequential Processing
- Chain Invocation
- Runnable Execution and Streaming

### 3. Structured Output

- Structured Output Generation
- Pydantic Models
- JSON Schema
- Schema Validation
- Provider-Native Structured Output
- Tool-Based Structured Output

### 4. Tools & Tool Calling

- Custom Tool Development using `@tool`
- Tool Schemas
- Type Hints and Docstrings
- Tool Calling
- Tool Execution
- Tool Runtime Context
- Runtime Dependency Injection
- Tool State Updates
- Tool Error Handling

### 5. Agent Development

- Agent Creation using `create_agent`
- Agent Execution Loop
- Model-Tool Interaction
- Agent Invocation
- Dynamic Tool Selection
- Agent State
- Custom State Schemas
- Agent Execution Control

### 6. Context Engineering

- Context Engineering Fundamentals
- Static Runtime Context
- Dynamic Runtime Context
- Context Schema
- Runtime Context Injection
- Context-Aware Prompt Construction
- Context Management
- Context Editing
- Conversation Summarization
- Short-Term Memory
- Long-Term Memory Concepts

### 7. Middleware & Runtime Customization

- Custom Agent Middleware
- `before_agent`
- `after_agent`
- `before_model`
- `after_model`
- `wrap_model_call`
- `wrap_tool_call`
- Dynamic Prompt Middleware
- `ModelRequest`
- `ModelResponse`
- `ToolRuntime`
- Custom Agent State using `AgentState`
- Runtime-Based Tool Configuration

### 8. Guardrails & Agent Reliability

- Input and Output Validation
- PII Detection and Handling
- Model Refusal Handling
- Tool Execution Interception
- Human-in-the-Loop Approval
- Model Call Limits
- Tool Call Limits
- Tool Error Handling
- Retry and Fallback Strategies
- Execution Control

### 9. Model Context Protocol (MCP)

- MCP Architecture
- MCP Clients and Servers
- MCP Tool Discovery
- MCP Tool Integration with Agents
- MCP Adapter
- Stdio Transport
- Streamable HTTP Transport
- Multiple MCP Server Connections
- MCP Authentication Concepts

### 10. Memory & Persistence

- Agent State Management
- Short-Term Memory
- Conversation History
- Checkpointing
- Thread-Based Persistence
- In-Memory Checkpointing
- PostgreSQL Checkpointing
- State Updates using `Command`

### 11. Multi-Agent Architecture

- Subagent Architecture
- Supervisor-Based Patterns
- Agent Delegation
- Specialized Agents
- Agent Coordination
- Task Routing
- Shared and Isolated Agent Context

### 12. RAG & Knowledge Integration

- Document Loading
- Text Splitting
- Embeddings
- Vector Stores
- Retrievers
- Semantic Search
- Retrieval-Augmented Generation

### 13. Production Engineering & Evaluation

- Agent Tracing
- Debugging
- Evaluation Concepts
- Error Handling
- Observability
- Reliability
- Security Considerations

---

## Project Structure

The current repository contains the following root-level structure:

```text
Langchain-practice/
│
├── .vscode/
│
├── lanchain-agent/
│   └── # Agent implementation examples
│
├── .gitignore
├── .python-version
├── main.py
├── pyproject.toml
├── requirements.txt
├── uv.lock
└── README.md
```

Additional implementation modules and experiments will be organized under the relevant directories as the project evolves.

---

## Getting Started

### Prerequisites

- Python 3.14 or compatible version
- Git
- uv package manager
- API key for the model provider you want to use

### 1. Clone the repository

```bash
git clone https://github.com/Balramch/Langchain-practice.git

cd Langchain-practice
```

### 2. Install uv

```bash
brew install uv
```

Alternatively:

```bash
pip install uv
```

### 3. Create the virtual environment

```bash
uv venv
```

Activate it:

```bash
source .venv/bin/activate
```

### 4. Install project dependencies

```bash
uv sync
```

### 5. Configure environment variables

Create a `.env` file in the project root.

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
```

Only configure the credentials required by the example you are running.

**Security:** Never commit `.env` files, API keys, or other credentials to GitHub.

### 6. Run the application

```bash
uv run python main.py
```

For interactive experiments, launch Jupyter:

```bash
uv run jupyter lab
```

---

## Learning Approach

This repository follows a documentation-first, implementation-driven approach.

1. Read the relevant official documentation.
2. Understand the underlying architecture and APIs.
3. Implement the concept using Python.
4. Experiment with different configurations.
5. Debug errors and understand execution behavior.
6. Document observations and practical examples.

The goal is to understand not only how to use an API, but also why and when to use it when designing agentic systems.

---

## Official Documentation

| Resource | Documentation |
|---|---|
| LangChain | https://docs.langchain.com/oss/python/langchain/overview |
| Models | https://docs.langchain.com/oss/python/langchain/models |
| Messages | https://docs.langchain.com/oss/python/langchain/messages |
| Agents | https://docs.langchain.com/oss/python/langchain/agents |
| Tools | https://docs.langchain.com/oss/python/langchain/tools |
| Structured Output | https://docs.langchain.com/oss/python/langchain/structured-output |
| Middleware | https://docs.langchain.com/oss/python/langchain/middleware/overview |
| Context Engineering | https://docs.langchain.com/oss/python/concepts/context |
| MCP | https://docs.langchain.com/oss/python/langchain/mcp |
| Short-Term Memory | https://docs.langchain.com/oss/python/langchain/short-term-memory |
| LangGraph | https://docs.langchain.com/oss/python/langgraph/overview |
| LangSmith | https://docs.langchain.com/langsmith/home |

---

## Future Direction

After establishing the LangChain foundations, the next stage of this learning journey is focused on LangGraph.

Planned areas include:

- Graph API and workflow orchestration
- State management and reducers
- Nodes, edges, and conditional routing
- Cyclic workflows
- Persistence and checkpointing
- Interrupts and human-in-the-loop workflows
- Parallel execution
- Subgraphs and multi-agent orchestration
- Production-ready agent architecture

### Long-Term Goal

Build production-oriented **Agentic AI systems** with a focus on:

- AI SRE and incident investigation
- Cloud infrastructure automation
- Kubernetes operations
- DevOps and DevSecOps workflows
- Intelligent monitoring and root-cause analysis
- Human-approved remediation workflows

---

## Author

**Balram Chaudhary**

Cloud & Platform Engineering | DevOps | SRE | Agentic AI

- GitHub: [@Balramch](https://github.com/Balramch)

---

⭐ If you find this repository useful, feel free to explore it, share feedback, or suggest improvements.

*Learning by reading documentation, implementing concepts, debugging, and building real-world AI systems.*

