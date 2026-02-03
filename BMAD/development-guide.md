# Development Guide

This guide provides instructions for setting up the AutoGen development environment and performing common development tasks.

## Prerequisites

- **Python**: 3.10 or higher.
- **.NET**: .NET 8 SDK.
- **Package Manager (Python)**: [uv](https://docs.astral.sh/uv/getting-started/installation/) is mandatory for managing dependencies and environments.
- **Task Runner (Python)**: `poe` (Poe the Poet) is used via `uv` for common tasks.

## Python Development Setup

The Python part of the repository is managed as a single `uv` workspace.

1. **Install uv**:
   ```sh
   # Update uv if already installed
   uv self update
   ```

2. **Initialize Environment**:
   Run these commands from the `python/` directory:
   ```sh
   uv sync --all-extras
   # On Windows (PowerShell):
   . .venv\Scripts\Activate.ps1
   # On Unix/macOS:
   source .venv/bin/activate
   ```

3. **Common Development Tasks**:
   All tasks listed below should be run within the activated virtual environment using `poe`:
   - **All-in-one check**: `poe check`
   - **Format**: `poe format`
   - **Lint**: `poe lint`
   - **Test**: `poe test`
   - **Type Check (Mypy)**: `poe mypy`
   - **Type Check (Pyright)**: `poe pyright`
   - **Build Docs**: `poe docs-build`
   - **Check Samples**: `poe samples-code-check`

## .NET Development Setup

1. **Open Solution**:
   Open `dotnet/AutoGen.sln` in Visual Studio 2022 or JetBrains Rider.

2. **Core Packages**:
   - `Microsoft.AutoGen.*`: New event-driven model packages (experimental).
   - `AutoGen.*`: Legacy packages (being deprecated).

3. **Running Samples**:
   The `dotnet/samples/` directory contains various examples. Start with `dotnet/samples/Hello`.

## Cross-Language Development (gRPC)

If you modify the gRPC definitions in `protos/`, you need to regenerate the code for both Python and .NET.

### Python Regeneration
From the `python/` directory:
```sh
poe gen-proto
```

### .NET Regeneration
The .NET project uses MSBuild tasks to automatically regenerate gRPC code from `.proto` files during the build process.
