# Project Overview - microsoft/autogen

## Executive Summary
AutoGen is a multi-agent framework designed to enable the creation of sophisticated AI agent workflows with multiple languages and distributed execution. Version 0.4.x represents a significant architectural shift towards an event-driven, actor-based model that allows for seamless interoperability between Python and .NET.

## Technology Stack Summary

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Python SDK** | Python 3.10+, `uv`, `poe` | Developer-facing API for agent definition and chat. |
| **.NET Runtime** | .NET 8, Microsoft Orleans | High-performance distributed orchestration & state. |
| **Communication** | gRPC / Protobuf 3 | Cross-language interoperability layer. |
| **Testing** | `pytest`, `xUnit` | Automated quality assurance. |

## Repository Structure
This is a **Multi-part Polyglot Repository**:
- `/python`: Contains the Python packages (`core`, `agentchat`, `ext`, `studio`).
- `/dotnet`: Contains the .NET runtime and core contracts.
- `/protos`: Contains the shared gRPC service definitions.

## Key Sub-projects
1. **autogen-core**: The fundamental protocol for agents and runtimes.
2. **autogen-agentchat**: High-level abstractions for teams and group chats.
3. **Microsoft.AutoGen.Core**: The distributed runtime backbone.
4. **AutoGen Studio**: A web-based visual interface for agent design.
