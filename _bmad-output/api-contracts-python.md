# API Contracts - Python SDK

## Core Abstractions

### `AgentRuntime` (Protocol)
The central interface for agent management and communication.

| Method | Description |
| :--- | :--- |
| `send_message(message, recipient, ...)` | Send a message to an agent and get a response. |
| `publish_message(message, topic_id, ...)` | Publish a message to a topic (no response). |
| `register_factory(type, agent_factory)` | Register an agent type with a factory function. |
| `register_agent_instance(agent_instance, agent_id)` | Register a specific agent instance. |
| `save_state()` | Save the state of the entire runtime. |
| `load_state(state)` | Restore the runtime state. |

### `BaseAgent` (ABC)
The foundation class for all Python agents.

| Property/Method | Description |
| :--- | :--- |
| `id` | Returns the `AgentId`. |
| `metadata` | Returns agent metadata (key, type, description). |
| `on_message(message, ctx)` | The entry point for receiving messages. |
| `on_message_impl(message, ctx)` | **Abstract** method to be implemented by subclasses. |
| `register(...)` | Class method to register the agent class to a runtime. |

## Tooling & Extensions

### `McpWorkbench`
A wrapper for Model Context Protocol (MCP) servers.

| Method | Description |
| :--- | :--- |
| `list_tools()` | Returns a list of `ToolSchema` from the MCP server. |
| `call_tool(name, arguments)` | Executes a tool on the remote MCP server. |
| `list_resources()` | Lists available data resources. |
| `get_prompt(name, arguments)` | Retrieves a template prompt from the server. |

## Message Types (`autogen_agentchat`)

-   **`TextMessage`**: Standard text communication.
-   **`ToolCallMessage`**: Request to execute a tool.
-   **`ToolReturnMessage`**: Result of a tool execution.
-   **`StopMessage`**: Signal to terminate a conversation.
