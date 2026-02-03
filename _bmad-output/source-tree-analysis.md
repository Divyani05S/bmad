# Source Tree Analysis

## High-Level Repository Structure

```text
autogen/
├── dotnet/                # Layer 1: .NET Distributed Core
│   ├── src/
│   │   └── Microsoft.AutoGen/
│   │       ├── Contracts/ # Shared Interfaces
│   │       ├── Core/      # Runtime Engine
│   │       └── Core.Grpc/ # gRPC Worker Implementation
├── python/                # Layers 0 & 2: Python SDK
│   ├── packages/
│   │   ├── autogen-core/  # Fundamental Agent Abstractions (Layer 0)
│   │   ├── autogen-agentchat/ # High-Level Chat APIs (Layer 2)
│   │   └── autogen-ext/   # Extensions (MCP, Tools) (Layer 3)
├── protos/                # Universal Language Contracts
│   └── agent_worker.proto # gRPC & ID Definitions
└── docs/                  # Documentation
    └── design/            # Architecture & Specification Docs
```

## Critical Folders

### 🐍 Python Layers
- **`python/packages/autogen-core`**: The "Low-Level" core. Contains the `AgentRuntime` protocol and `BaseAgent` class. This is the minimum requirement for a Python agent to exist.
- **`python/packages/autogen-agentchat`**: The "User-Facing" layer. Implements Teams, GroupChat, and specialized agent personas.
- **`python/packages/autogen-ext`**: The "Integration" layer. Contains adapters for external systems like MCP servers and specific LLM providers.

### 🚀 .NET Layer
- **`dotnet/src/Microsoft.AutoGen.Core`**: The orchestration logic. This is where Orleans silos and virtual actors are managed.
- **`dotnet/src/Microsoft.AutoGen.Core.Grpc`**: The "Bridge". This folder contains the logic for hosting Python agents and routing messages between the local process and the distributed cluster.

### 📜 Shared Layer
- **`protos/`**: This is the "Babel Fish" of the project. It ensures that a Python agent and a .NET agent speak the exact same language at the wire level.
