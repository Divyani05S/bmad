# Integration Architecture

This document describes the high-level communication architecture between the Python and .NET layers of AutoGen.

## gRPC Interop Handshake

The fundamental integration point is the gRPC service defined in `protos/agent_worker.proto`.

### 1. Connection Establishment
- **Python Client**: An agent or user process initiates a gRPC connection to the .NET Runtime Gateway.
- **Service**: `AgentRpc`
- **Streaming**: Two bi-directional streams are opened:
    - `OpenChannel`: For all standard agent-to-agent and pub/sub messages.
    - `OpenControlChannel`: For administrative actions (state management, health checks).

### 2. Handshake Sequence
1. **`RegisterAgent`**: The Python client announces its existence and agent type(s) to the .NET runtime.
2. **`AddSubscription`**: The Python client subscribes to specific topics or its own agent instance key.
3. **Session Active**: Once registered, the .NET runtime manages the routing of all messages to/from this client.

## Data Flow & Routing

### Direct RPC (Request/Response)
- Uses `RpcRequest` and `RpcResponse` messages.
- The `.NET MessageRouter` looks up the `AgentId` and routes the message to the appropriate local silo or remote gRPC channel.

### Broadcast (Pub/Sub)
- Uses the `CloudEvent` format for broadcasting.
- A client publishes to a `TopicId`.
- The .NET runtime distributes the event to all matched subscriptions across the entire cluster.

## Serialization

- All messages are serialized using **Protobuf** at the wire level.
- Payloads are wrapped in a generic `bytes` field with accompanying metadata (`data_type`, `data_content_type`) to allow dynamic dispatch without full proto re-compilation for Every message type.
- Python uses `grpcio` and `mypy-protobuf` for strong typing.
- .NET uses `Grpc.AspNetCore` and `Microsoft.AutoGen.Protobuf` code generation.
