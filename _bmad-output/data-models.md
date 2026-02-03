# Universal Data Models (Protobuf)

The following models define the cross-language communication layer (`/protos`).

## Core IDs

### `AgentId`
The unique identifier for an agent instance.
- `type`: The category/class of the agent (e.g., "assistant").
- `key`: The unique instance ID (e.g., "session-123").

## Messaging

### `Message` (OneOf)
The top-level envelope for all communication.
- `request`: An `RpcRequest` (Direct).
- `response`: An `RpcResponse` (Direct).
- `cloudEvent`: A `CloudEvent` (Broadcast).

### `RpcRequest`
- `request_id`: UUID for tracking.
- `source`: Optional `AgentId` of the sender.
- `target`: `AgentId` of the recipient.
- `method`: The specific action or handler to invoke.
- `payload`: The serialized message content.

### `RpcResponse`
- `request_id`: Matches the corresponding request.
- `payload`: The result of the operation.
- `error`: Error message if the operation failed.

## Control Plane

### `ControlMessage`
Used for administrative tasks like state synchronization.
- `rpc_id`: Unique ID.
- `destination`: target client or agent.
- `rpcMessage`: Encapsulated `google.protobuf.Any`.

## Services

### `AgentRpc` (gRPC Service)
- `OpenChannel`: Bi-directional stream for standard messages.
- `OpenControlChannel`: Bi-directional stream for control signals.
- `RegisterAgent`: Handshake to announce an agent's existence.
- `AddSubscription`: Logic for joining a pub/sub topic.
