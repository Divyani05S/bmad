# Contribution Guide

Thank you for your interest in contributing to AutoGen!

## Getting Started

1. **Contributor License Agreement (CLA)**: Most contributions require you to agree to a Microsoft CLA. Visit [cla.opensource.microsoft.com](https://cla.opensource.microsoft.com) for details.
2. **Code of Conduct**: This project follows the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).

## Triage Process

We use GitHub labels to manage issues and PRs:
- **`proj-*`**: Project-specific labels.
- **`documentation`**: Documentation-related changes.
- **`x-lang`**: Cross-language functionality.
- **`dotnet`**: .NET-related changes.
- **`needs-triage`**: New issues requiring initial review.

## Pull Request Guidelines

- **Running Checks Locally**: Use `uv` and `poe check` in the `python/` directory to ensure all linting and tests pass before submitting.
- **Docstrings**: We use Google-style docstrings with Sphinx RST formatting. Ensure all new public APIs are documented.
- **Tests**: New features must include tests. We aim for high test coverage and use `pytest` for Python and `xUnit` for .NET.
- **Versioning**: 
  - Minor version bumps (0.X.0) for breaking changes.
  - Patch version bumps (0.0.X) for new features and bug fixes.

## Release Process

1. Update version numbers across the codebase in a single PR.
2. After merging, create and push a git tag (e.g., `v0.4.0.dev13`).
3. Release workflows in GitHub Actions generate and publish the packages.
