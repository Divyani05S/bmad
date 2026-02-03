# Deployment Guide

This document outlines the deployment strategies and CI/CD pipelines for the AutoGen project.

## CI/CD Infrastructure

The project uses GitHub Actions for continuous integration and delivery. Key workflows include:

- **`checks.yml`**: Main Python CI including linting (`ruff`), typing (`mypy`, `pyright`), and testing (`pytest`).
- **`dotnet-build.yml`**: .NET build and test pipeline.
- **`docs.yml`**: Automates the building and publishing of the documentation site.
- **`dotnet-release.yml`**: Handles the publishing of NuGet packages.

## Containerization

The repository provides several Dockerfiles for different components:

| Component | Dockerfile Location | Purpose |
| :--- | :--- | :--- |
| **AgentHost** | `dotnet/src/Microsoft.AutoGen/AgentHost/Dockerfile` | The .NET runtime environment for hosting agents. |
| **AutoGen Studio** | `python/packages/autogen-studio/Dockerfile` | Web-based IDE for building agents. |
| **AgBench** | `python/packages/agbench/src/agbench/res/Dockerfile` | Benchmarking environment. |

## Distributed Runtime (Orleans)

For large-scale deployments, the .NET runtime host uses **Microsoft Orleans** and **gRPC**.

- **Silos**: The .NET host runs as an Orleans silo.
- **Clustering**: Multiple silos can join a cluster for high availability and horizontal scaling.
- **Gateways**: gRPC gateways allow Python agents to connect to the distributed actor fabric from any environment.

## Environment Configuration

Configuration is primarily handled through:
- **Environment Variables**: e.g., `OPENAI_API_KEY`, `AZURE_OPENAI_API_KEY`.
- **.env files**: Used in local development via `uv`.
- **appsettings.json**: Used for .NET runtime configuration.
