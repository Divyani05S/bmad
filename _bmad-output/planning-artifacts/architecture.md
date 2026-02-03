stepsCompleted: ["step-01-init", "step-02-context", "step-03-starter", "step-04-decisions", "step-05-patterns", "step-06-structure", "step-07-validation"]
inputDocuments: ["_bmad-output/planning-artifacts/prd.md", "docs/design/01 - Programming Model.md", "docs/design/02 - Topics.md", "docs/design/03 - Agent Worker Protocol.md", "docs/design/04 - Agent and Topic ID Specs.md", "docs/design/05 - Services.md", "docs/design/readme.md"]
workflowType: 'architecture'
project_name: 'autogen'
user_name: 'Dee'
date: '2026-02-04'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements Analysis:**
Mapped 20 functional requirements from the PRD. Architecturally, these divide into:
*   **High-Level API (Python):** `Agent` base classes, `GroupChatManager` logic, and `initiate_chat` flows (FR1-FR9).
*   **Distributed Runtime (.NET):** Horizontal scaling, worker node deployment, and per-agent cost/token auditing (FR17-FR20).
*   **Safety & HITL:** Pause points and `UserProxyAgent` bridging (FR14-FR16).

**Non-Functional Requirements:**
*   **Protocol Latency:** <10ms interop requirement necessitates a highly efficient gRPC implementation and binary serialization.
*   **Resilience:** 5s state recovery targets require a robust persistence layer and state synchronization protocol.
*   **Scalability:** Support for moving from 100 local agents to 1,000 clustered agents.

**Scale & Complexity Assessment:**
*   **Primary Domain:** Distributed Multi-Agent Systems (MAS) / Polyglot SDK.
*   **Complexity Level:** Enterprise / Scientific.
*   **Estimated Architectural Components:** ~8-10 major components including Python Package, .NET Core API, gRPC Worker, Persistence Layer, and MCP Integration.

### Technical Constraints & Dependencies

*   **Polyglot Boundary:** Hard split between Python 3.10+ (Packages) and .NET 8 (Core Services).
*   **gRPC/Protobuf Contract:** `agent_worker.proto` is the single source of truth for all cross-language communication.
*   **Protocol:** Use of `stream Message` for the `OpenChannel` and `OpenControlChannel` RPCs indicates a full-duplex, asynchronous messaging system.
*   **MCP Integration:** Requirement to support Model Context Protocol (MCP) for tool discovery and execution.

### Cross-Cutting Concerns Identified

*   **Message Serialization:** Mapping complex Python objects to Protobuf `Payload` bytes without metadata loss.
*   **State Management:** Synchronizing agent history across distributed nodes.
*   **Security:** Enforcing zero-trust sandboxing and credential management across both language layers.

## Starter Template Evaluation

### Primary Technology Domain
Distributed Multi-Agent Systems / Polyglot SDK based on project requirements analysis.

### Starter Options Considered
*   **Python Layer:** Python 3.10+ (using `uv` for package management).
*   **dotnet Layer:** .NET 8 (using `Directory.Packages.props` for Central Package Management).
*   **Interop Layer:** gRPC / Protobuf 3.

### Selected Starter: Microsoft AutoGen v0.7.5 Foundation
**Rationale for Selection:**
As a Brownfield Audit, the "Starter" is the existing, locked-in foundation of the Microsoft AutoGen repository. This ensures the architecture audit is grounded in the current functional state of the framework.

**Initialization Command:**
```bash
# Python
uv sync
# .NET
dotnet restore AutoGen.sln
```

## Core Architectural Decisions

### Interop Sequence Diagram (The "Sita" Journey)
This diagram visualizes the **AgentRpc** handshake defined in `protos/agent_worker.proto`, showing the transition of a message across the language boundary.

```mermaid
sequenceDiagram
    participant P as Python AgentChat (Client)
    participant G as gRPC Channel (Protobuf)
    participant N as .NET Core Runtime (Worker)

    Note over P, N: Universal Interop Handshake
    P->>G: OpenChannel(stream Message)
    G->>N: Establish Full-Duplex Stream
    
    P->>G: RegisterAgent(RegisterAgentTypeRequest)
    G->>N: Map Agent Type/Key to Worker Registry
    N-->>P: RegisterAgentTypeResponse (ACK)

    Note over P, N: Message Flow
    N->>G: Message(RpcRequest)
    G->>P: Stream Message to Python Observer
    P->>P: Process in AgentChat Layer
    P->>G: Message(RpcResponse)
    G->>N: Return result to Core Distributed State
```

### Component Design (Layered Pattern)

*   **Layer 1: Core (Distributed Runtime)**
    *   **Tech:** .NET 8 / C#.
    *   **Responsibility:** Event-driven orchestration, distributed state management, and horizontal worker scaling.
*   **Layer 2: API (AgentChat)**
    *   **Tech:** Python 3.10+.
    *   **Responsibility:** High-level developer interface, agent definition, and chat lifecycle management.
*   **Layer 3: Extensions (Tooling & Interop)**
    *   **Tech:** Polyglot (Python/C#).
    *   **Responsibility:** **MCP Integration** (`McpWorkbench`) and **Tool Execution** (`AgentTool`). Provides the bridge for external ecosystem connectivity.

#### GroupChatManager Orchestration Loop (Layer 2)
```mermaid
graph TD
    A[Start: initiate_chat] --> B{State Check: max_rounds?}
    B -- Exceeded --> Z[Terminate]
    B -- Within Limit --> C[Selection: select_speaker]
    C --> D[Action: Selected Agent generate_reply]
    D --> E[Routing: Broadcast Message to Group]
    E --> B
```

### Tech Stack Table

| Component | Technology | Ecosystem Details |
| :--- | :--- | :--- |
| **Primary Languages** | Python 3.10+ / C# (dotnet 8) | Dual-stack execution environment. |
| **Package Management** | `uv` (Python) / `NuGet` (dotnet) | Centralized package props for C#; `uv.lock` for Python. |
| **Testing Frameworks** | `pytest` (Python) / `xUnit` (dotnet) | Cross-language test coverage. |
| **Communication** | gRPC / Protobuf 3 | `agent_worker.proto` as the universal contract. |
| **Tooling Protocol** | Model Context Protocol (MCP) | Support for external MCP tool discovery. |
| **Infrastructure** | Docker / .devcontainer | Reliable execution for distributed workers. |

## Implementation Patterns & Consistency Rules

### Naming Patterns
*   **Python (Packages):** Enforced **PEP 8**, CamelCase for classes, snake_case for functions/variables. Mandatory **Type Hints**.
*   **C# (Runtime):** Enforced **PascalCase** for all public members/methods. async/await naming suffix (`Async`) where applicable.
*   **API/gRPC:** Field names in `.proto` follow snake_case (Protobuf standard).

### Structure Patterns
*   **Testing:** Co-located `tests/` directories within each package.
*   **Docstrings:** **Google Style** (Python) and **XML Docs** (C#) for "Handover Readiness".

## Project Structure & Boundaries

### Complete Project Directory Structure (Physical Map)
```text
/ (Project Root)
├── protos/                          # Layer 0: Shared Contract (gRPC)
│   ├── agent_worker.proto           # Universal Handshake
│   └── cloudevent.proto
│
├── python/                          # Layer 2 & 3: Python Ecosystem
│   └── packages/
│       ├── autogen-agentchat/       # Layer 2: High-level API
│       │   └── src/autogen_agentchat/agents/
│       └── autogen-ext/             # Layer 3: Extensions
│           ├── src/autogen_ext/tools/mcp/ # MCP Integration (McpWorkbench)
│           └── src/autogen_ext/agents/    # AgentTool Abstractions
│
├── dotnet/src/                      # Layer 1: .NET Core Runtime
│   ├── Microsoft.AutoGen/           # Distributed Runtime Logic
│   └── Microsoft.AutoGen.Protobuf/  # gRPC Stub Implementation
│
└── docs/                            # Audit Documentation Baseline
```

## Architecture Validation Results

### Coherence Validation ✅
*   **Decision Compatibility:** Polyglot stack is successfully bridged by gRPC stream message protocol.
*   **Pattern Consistency:** ecosystem-specific standards (PEP 8 vs PascalCase) are enforced at the package level.

### Requirements Coverage Validation ✅
*   **Functional Coverage:** All 20 FRs mapped to physical layers (Core, API, Extensions).
*   **NFR Coverage:** Latency targets supported by binary Protobuf; Scaling supported by .NET 8 runtime.

### Readiness Assessment
*   **Overall Status:** **READY FOR IMPLEMENTATION**
*   **Confidence Level:** **HIGH**
