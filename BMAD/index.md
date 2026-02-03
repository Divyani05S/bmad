# AutoGen Project Knowledge Base

Welcome to the comprehensive technical documentation for the **microsoft/autogen** repository (v0.4.x). This knowledge base is designed for both human developers and AI coding agents to navigate the codebase efficiently.

## Project Overview

- **Repository Type**: Multi-part Polyglot (Python, .NET, gRPC)
- **Primary Languages**: Python 3.10+, C# (.NET 8)
- **Architecture Style**: Event-Driven Distributed Actor System (via Microsoft Orleans)
- **Communication Protocol**: gRPC / Protobuf 3

---

## 📚 Documentation Index

### Core Architecture & API
- [**Project Overview**](./project-overview.md): High-level mission and tech stack summary.
- [**Architecture (Consolidated)**](./planning-artifacts/architecture.md): The master architectural decision document.
- [**Integration Architecture**](./integration-architecture.md): Deep dive into the Python <-> .NET interop.
- [**API Contracts - Python**](./api-contracts-python.md): Core protocols and base agent abstractions.
- [**API Contracts - .NET**](./api-contracts-dotnet.md): Distributed runtime and message routing details.
- [**Data Models**](./data-models.md): Universal Protobuf definitions and message envelopes.

### Reference & Analysis
- [**Source Tree Analysis**](./source-tree-analysis.md): Annotated maps of the repository structure.
- [**Component Inventory**](./component-inventory.md): Catalog of UI and backend components in AutoGen Studio.

### Guides & Operations
- [**Development Guide**](./development-guide.md): Environment setup, common tasks, and testing.
- [**Contribution Guide**](./contribution-guide.md): CLA info, triage process, and PR standards.
- [**Deployment Guide**](./deployment-guide.md): Containerization, CI/CD, and distributed deployment.

---

## 🛠️ Getting Started

### Python Developers
```bash
cd python
uv sync --all-extras
source .venv/bin/activate
poe check
```

### .NET Developers
1. Ensure you have .NET 8 SDK installed.
2. Open `dotnet/AutoGen.sln` in your IDE.
3. Explore the `dotnet/samples/Hello` project.

---
*Last updated: 2026-02-04*
