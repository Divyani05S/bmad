# API Contracts - .NET Runtime

## Core Orchestration

### `GrpcAgentRuntime`
The high-performance implementation of the agent runtime using gRPC.

| Method | Description |
| :--- | :--- |
| `SendMessageAsync(message, recipient, ...)` | Routes an RPC request to an agent. |
| `PublishMessageAsync(message, topic, ...)` | Broadcasts a CloudEvent to a topic. |
| `RegisterAgentFactoryAsync(type, factoryFunc)` | Registers an agent type for JIT instantiation. |
| `AddSubscriptionAsync(subscription)` | Subscribes the runtime to specific events (topics). |
| `SaveStateAsync()` | Serializes the state of all managed agents to JSON. |

### `GrpcMessageRouter`
Handles the underlying gRPC stream management.

- **`RouteMessageAsync(message)`**: Pushes a message into the outbox for transmission.
- **`IsChannelOpen`**: Heartbeat check for the gRPC connection.

## Infrastructure Integration

### Microsoft Orleans
The .NET runtime leverages Orleans for distributed state management.

- **Virtual Actors**: Agents are essentially actors that can migrate between silos.
- **Location Transparency**: Messaging works identically whether the target agent is local or remote.

## Messaging Architecture

- **`RpcRequest` / `RpcResponse`**: Request/reply pattern for direct agent-to-agent talk.
- **`CloudEvent`**: standardized pub/sub format used for broadcasting.
- **`Payload`**: Generic container for serialized data, with `data_type` and `data_content_type` markers.
