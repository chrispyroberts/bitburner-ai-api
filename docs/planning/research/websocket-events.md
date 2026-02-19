# WebSocket Event Streaming Research

## Overview

For real-time AI agent gameplay, we need bidirectional communication with push notifications. This document covers patterns for implementing event subscriptions over WebSocket using JSON-RPC 2.0.

---

## JSON-RPC 2.0 Notification Pattern

### Standard Notification Format

Per the [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification), a notification is a request without an `id`:

```json
{
  "jsonrpc": "2.0",
  "method": "event.playerMoneyChanged",
  "params": {
    "oldValue": 1000000,
    "newValue": 1500000,
    "source": "hack"
  }
}
```

The server MUST NOT reply to a notification. This makes them perfect for push events.

---

## Subscription Model (Ethereum-style)

Based on patterns from [Ethereum's pub/sub](https://geth.ethereum.org/docs/interacting-with-geth/rpc/pubsub):

### Subscribe Request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "subscribe",
  "params": {
    "event": "playerStateChange",
    "filter": {
      "fields": ["money", "skills.hacking"]
    }
  }
}
```

### Subscribe Response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "subscriptionId": "0x1a2b3c"
  }
}
```

### Event Notification (server pushes)

```json
{
  "jsonrpc": "2.0",
  "method": "subscription",
  "params": {
    "subscriptionId": "0x1a2b3c",
    "result": {
      "type": "playerStateChange",
      "data": {
        "money": 1500000,
        "skills": {
          "hacking": 50
        }
      }
    }
  }
}
```

### Unsubscribe

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "unsubscribe",
  "params": {
    "subscriptionId": "0x1a2b3c"
  }
}
```

---

## Event Types for Bitburner

### Critical Events (AI needs to react immediately)

| Event | Description | Payload |
|-------|-------------|---------|
| `hackComplete` | Hack operation finished | `{server, money, success}` |
| `growComplete` | Grow operation finished | `{server, threads, securityIncrease}` |
| `weakenComplete` | Weaken finished | `{server, securityDecrease}` |
| `scriptFinished` | Script terminated | `{pid, filename, server, exitCode}` |
| `scriptError` | Script threw error | `{pid, filename, error}` |
| `serverRooted` | Gained root access | `{server}` |
| `factionInvite` | Faction invitation | `{faction}` |
| `workComplete` | Work action finished | `{type, rewards}` |

### State Change Events (periodic sync)

| Event | Description | Payload |
|-------|-------------|---------|
| `playerStateChange` | Player stats changed | `{field, oldValue, newValue}` |
| `serverStateChange` | Server state changed | `{server, changes}` |
| `hacknetStateChange` | Hacknet updated | `{production, costs}` |
| `stockPriceUpdate` | Stock prices changed | `{symbol, price, forecast}` |
| `gangStateChange` | Gang state changed | `{power, territory, respect}` |
| `corpStateChange` | Corporation updated | `{revenue, expenses}` |

### Game Events

| Event | Description | Payload |
|-------|-------------|---------|
| `terminalOutput` | New terminal line | `{text, type}` |
| `toastMessage` | Toast notification | `{message, variant}` |
| `gameTick` | Game time advanced | `{timestamp, tickRate}` |
| `augmentInstalled` | Installed augmentations | `{augments}` |
| `bitnodeReset` | BitNode destroyed | `{bitnode, level}` |

---

## Implementation Pattern

### Server-Side (TypeScript)

```typescript
interface Subscription {
  id: string;
  event: string;
  filter?: Record<string, unknown>;
  clientId: string;
}

class EventManager {
  private subscriptions = new Map<string, Subscription>();
  private clientSockets = new Map<string, WebSocket>();

  subscribe(ws: WebSocket, event: string, filter?: object): string {
    const subId = crypto.randomUUID();
    this.subscriptions.set(subId, {
      id: subId,
      event,
      filter,
      clientId: this.getClientId(ws)
    });
    return subId;
  }

  emit(event: string, data: unknown): void {
    for (const [id, sub] of this.subscriptions) {
      if (sub.event === event && this.matchesFilter(data, sub.filter)) {
        const ws = this.clientSockets.get(sub.clientId);
        if (ws) {
          ws.send(JSON.stringify({
            jsonrpc: "2.0",
            method: "subscription",
            params: { subscriptionId: id, result: data }
          }));
        }
      }
    }
  }

  unsubscribe(subId: string): boolean {
    return this.subscriptions.delete(subId);
  }

  // Clean up when client disconnects
  onDisconnect(clientId: string): void {
    for (const [id, sub] of this.subscriptions) {
      if (sub.clientId === clientId) {
        this.subscriptions.delete(id);
      }
    }
  }
}
```

### Buffering and Backpressure

From [TrueNAS API](https://api.truenas.com/v26.04/jsonrpc.html) pattern:

```typescript
const MAX_BUFFER_SIZE = 10000;

class BufferedEventEmitter {
  private buffer: unknown[] = [];

  send(ws: WebSocket, data: unknown): void {
    if (ws.bufferedAmount > MAX_BUFFER_SIZE) {
      // Client can't keep up, close connection
      ws.close(1008, "Buffer overflow");
      return;
    }
    ws.send(JSON.stringify(data));
  }
}
```

---

## Polling vs Subscriptions Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Polling** | Simple, stateless, works over HTTP | Latency, wasted bandwidth, server load |
| **Subscriptions** | Real-time, efficient | Complex, connection state, reconnection logic |
| **Hybrid** | Best of both | More implementation effort |

### Recommended: Hybrid Approach

1. **Subscriptions** for time-critical events (hack complete, script error)
2. **Polling** for state snapshots (full player state every N seconds as backup)
3. **On-demand queries** for specific data (get server details)

---

## Connection Management

### Reconnection Strategy

```typescript
class ReconnectingClient {
  private subscriptions: string[] = [];

  async connect(): Promise<void> {
    this.ws = new WebSocket(this.url);
    this.ws.onopen = () => this.resubscribeAll();
    this.ws.onclose = () => this.scheduleReconnect();
  }

  private async resubscribeAll(): Promise<void> {
    for (const event of this.subscriptions) {
      await this.subscribe(event);
    }
  }

  private scheduleReconnect(): void {
    setTimeout(() => this.connect(), this.reconnectDelay);
    this.reconnectDelay = Math.min(this.reconnectDelay * 2, 30000);
  }
}
```

### Heartbeat/Ping

Keep connections alive and detect stale connections:

```json
// Client sends periodically
{"jsonrpc": "2.0", "method": "ping"}

// Server responds (notification, no id)
{"jsonrpc": "2.0", "method": "pong", "params": {"timestamp": 1234567890}}
```

---

## Integration with MCP

MCP has its own notification system. We can bridge WebSocket events to MCP:

```typescript
// When game event occurs
eventManager.on('hackComplete', (data) => {
  // Send as MCP resource update notification
  mcpServer.notify('notifications/resources/updated', {
    uri: `bitburner://servers/${data.server}`
  });

  // Also send as MCP message
  mcpServer.notify('notifications/message', {
    level: 'info',
    data: `Hacked ${data.server} for $${data.money}`
  });
});
```

---

## Sources

- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [rpc-websockets Library](https://github.com/elpheria/rpc-websockets)
- [Ethereum Pub/Sub](https://geth.ethereum.org/docs/interacting-with-geth/rpc/pubsub)
- [TrueNAS JSON-RPC over WebSocket](https://api.truenas.com/v26.04/jsonrpc.html)
