# WSS Messaging System

This system implements **WebSocket-based real-time messaging** with **three types of topics**:

1. **Fire-and-Forget:** Messages are sent to clients immediately, no persistence, no ack required.  
2. **Durable:** Messages are persisted per session, delivered to connected clients, and require client acknowledgment.  
3. **RPC:** Supports request-response semantics (0, 1, or many responses) between client ↔ WSS ↔ origin server.

Topics follow the format:

```
<namespace>.<topic_id>
```

The **namespace determines topic type**, so clients **do not specify type**.

---

## Architecture Overview

```
Client
  │
  │ WebSocket
  ▼
WSS Server (many)
  │
  ├─ Pub/Sub (Redis shard channels)
  │
  ├─ Durable storage per session (Redis ZSET or DynamoDB)
  │
  └─ RPC forwarding → Origin Server (gRPC or equivalent)
```

**Shard channels:**  
- `topicShard:<shard_id>`  
- Shared for **fire-and-forget** and **durable**  
- WSS servers push messages to **connected clients locally**

---

## Client → WSS Messages

### 1. Subscribe
```json
{
  "type": "subscribe",
  "topic": "chat.room1"
}
```
**WSS reply:**
```json
{
  "type": "subscribe_response",
  "topic": "chat.room1",
  "status": "ok",
  "durable": true
}
```

### 2. Unsubscribe
```json
{
  "type": "unsubscribe",
  "topic": "chat.room1"
}
```
**WSS reply:**
```json
{
  "type": "unsubscribe_response",
  "topic": "chat.room1",
  "status": "ok"
}
```

### 3. Ack (durable only)
```json
{
  "type": "ack",
  "topic": "chat.room1",
  "messageId": 1680979200
}
```
- WSS removes message from session storage.

### 4. RPC Request
```json
{
  "type": "rpc_request",
  "topic": "game.actions",
  "action": "move_piece",
  "params": { "x": 3, "y": 5 },
  "requestId": "req-123"
}
```
**RPC Response:**
```json
{
  "type": "rpc_response",
  "topic": "game.actions",
  "requestId": "req-123",
  "status": "ok",
  "result": { "new_position": {"x":3,"y":5} }
}
```
- RPC supports **0, 1, or many responses**.

### 5. Ping / Pong
**Server → Client**
```json
{
  "type": "ping",
  "timestamp": 1680979300
}
```
**Client → Server**
```json
{
  "type": "pong",
  "timestamp": 1680979300
}
```

### 6. GoingAway
```json
{
  "type": "going_away",
  "reason": "server_maintenance",
  "reconnectUrl": "wss://new-server.example.com/ws"
}
```

---

## Server → Client: Publish

```json
{
  "type": "publish",
  "topic": "chat.room1",
  "messageId": 1680979200,
  "durable": true,
  "payload": { "text": "Hello World" }
}
```
- **durable = true:** client must ack  
- **durable = false:** fire-and-forget, no ack

---

## Redis Pub/Sub Payloads

**Shard channel message (shared for fire-and-forget and durable):**
```json
{
  "topic": "chat.room1",
  "messageId": 1680979200,
  "durable": true,
  "payload": { "text": "Hello World" }
}
```

**Example Redis commands (publish side):**
```
# Lookup sessions
SMEMBERS topic:chat.room1:sessions

# Store durable messages per session (pipeline)
ZADD session:sessionA:messages 1680979200 '{"topic":"chat.room1","payload":{"text":"Hello World"},"messageId":1680979200,"durable":true}'
ZADD session:sessionB:messages 1680979200 '{"topic":"chat.room1","payload":{"text":"Hello World"},"messageId":1680979200,"durable":true}'

# Publish to shard channel
PUBLISH topicShard:1 '{"topic":"chat.room1","messageId":1680979200,"durable":true,"payload":{"text":"Hello World"}}'
```

**On WSS subscriber side:**
```
SUBSCRIBE topicShard:1
# On message received:
# - lookup local sessions
# - push WS message
# - if durable, wait for ack and ZREM from session ZSET
```

---

## RPC Forwarding: WSS → Origin Server

**Client RPC Request → WSS → Origin Server**
```json
{
  "topic": "game.actions",
  "action": "move_piece",
  "params": {"x":3,"y":5},
  "requestId": "req-123",
  "sessionId": "sessionA"
}
```

**Origin Server Response (0..N responses):**
```json
{
  "topic": "game.actions",
  "requestId": "req-123",
  "status": "ok",
  "result": {"new_position": {"x":3,"y":5}}
}
```
```json
{
  "topic": "game.actions",
  "requestId": "req-123",
  "status": "update",
  "result": {"score": 10}
}
```

- WSS forwards responses to the originating client session.

---

## Publish API (External → WSS)

**Fire-and-forget:**
```json
POST /publish
{
  "topic": "chat.room1",
  "payload": {"text":"Hello everyone"},
  "durable": false
}
```

**Durable:**
```json
POST /publish
{
  "topic": "chat.room1",
  "payload": {"text":"Important update"},
  "durable": true
}
```

- WSS handles:
  - Lookup subscribed sessions
  - Store per-session (if durable)
  - Publish on shard channel
  - WSS pushes to clients

---

## Summary Table

| Flow | Example Payload | Notes |
|------|----------------|-------|
| Fire-and-forget publish | `{"topic":"chat.room1","messageId":1680979200,"durable":false,"payload":{...}}` | No ack, ephemeral delivery |
| Durable publish | `{"topic":"chat.room1","messageId":1680979201,"durable":true,"payload":{...}}` | Ack required, stored per session |
| RPC request | `{"topic":"game.actions","action":"move_piece","params":{x:3,y:5},"requestId":"req-123"}` | Forwarded to origin server |
| RPC response | `{"topic":"game.actions","requestId":"req-123","status":"ok","result":{...}}` | Can be 0,1,N responses |
| Client → WSS subscribe | `{"type":"subscribe","topic":"chat.room1"}` | Returns `subscribe_response` with durable flag |
| Ping / Pong | `{"type":"ping"}` / `{"type":"pong"}` | Keep-alive |
| GoingAway | `{"type":"going_away","reconnectUrl":"..."}` | Suggest reconnect to another server |

---

This design supports:

- Multiple clients per session, multiple subscriptions  
- Durable storage for reliable delivery with ack  
- Fire-and-forget lightweight messages  
- RPC semantics equivalent to gRPC (0..N responses)  
- Shard/pubsub architecture for scaling WSS servers
