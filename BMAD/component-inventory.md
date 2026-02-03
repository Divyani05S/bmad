# Component Inventory - AutoGen Studio

AutoGen Studio provides a web-based interface for designing, testing, and managing agents and teams.

## UI Component Library (Frontend)

The frontend is built with **React** and **Tailwind CSS**.

### Core Layout Components
- **`Header` / `Footer`**: Global navigation and branding.
- **`Sidebar`**: Navigation between Build, Playground, and Gallery views.
- **`Layout`**: The main container component managing the page structure.

### Feature Views
- **Build View**: Components for defining Agents, Skills, and Teams.
- **Playground View**: Chat interface for interacting with deployed teams.
- **Gallery View**: Showcasing and sharing agent configurations.

### Shared Components
- **`icons.tsx`**: A centralized library of SVG icons used throughout the app.
- **`shared/`**: Reusable UI primitives (buttons, modals, inputs).

## Backend Components (Python)

The backend is a **FastAPI** application that connects the UI to the AutoGen runtime.

- **`SessionManager`**: Manages user sessions and chat history.
- **`DatabaseManager`**: Persistence layer for agent and team configurations.
- **`WorkflowManager`**: Orchestrates the execution of agent workflows.
