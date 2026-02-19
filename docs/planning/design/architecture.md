# Bitburner AI Agent API - Architecture Design

## Executive Summary

This document describes the architecture for extending Bitburner with a comprehensive API that enables AI agents (specifically Claude Code via MCP) to autonomously play the game.

---

## Design Goals

1. **Complete Game Coverage** - Expose all 505+ game functions via API
2. **Native Claude Code Integration** - First-class MCP server support
3. **Real-time State Awareness** - Event subscriptions for reactive AI
4. **Replace Legacy API** - MCP replaces Remote File API (cleaner architecture)
5. **Clean Documentation** - Auto-generated, organized API docs
6. **Minimal Latency** - Direct function calls, no unnecessary overhead

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         Claude Code                              │
│                    (AI Agent / MCP Client)                       │
└─────────────────────────┬───────────────────────────────────────┘
                          │ MCP Protocol (JSON-RPC 2.0)
                          │ HTTP or stdio transport
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Bitburner Game (Fork)                         │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    MCP Server Layer                        │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │  │
│  │  │   Tools     │  │  Resources  │  │    Prompts          │ │  │
│  │  │  (Actions)  │  │   (State)   │  │   (Strategies)      │ │  │
│  │  └──────┬──────┘  └──────┬──────┘  └─────────────────────┘ │  │
│  └─────────┼────────────────┼────────────────────────────────┘  │
│            │                │                                    │
│  ┌─────────┴────────────────┴────────────────────────────────┐  │
│  │                  API Gateway Layer                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ │  │
│  │  │ Namespace    │  │ Validation   │  │ Rate Limiting    │ │  │
│  │  │ Router       │  │ & Auth       │  │ & Throttling     │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────────┘ │  │
│  └────────────────────────────┬──────────────────────────────┘  │
│                               │                                  │
│  ┌────────────────────────────┼──────────────────────────────┐  │
│  │                    Event System                            │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ │  │
│  │  │ Subscription │  │ Event        │  │ Notification     │ │  │
│  │  │ Manager      │  │ Emitters     │  │ Dispatcher       │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────────┘ │  │
│  └────────────────────────────┬──────────────────────────────┘  │
│                               │                                  │
│  ┌────────────────────────────┴──────────────────────────────┐  │
│  │               Netscript Function Bridge                    │  │
│  │  (Calls existing NS functions without WorkerScript ctx)   │  │
│  └────────────────────────────┬──────────────────────────────┘  │
│                               │                                  │
│  ┌────────────────────────────┴──────────────────────────────┐  │
│  │                    Game Engine                             │  │
│  │  Player │ Servers │ Scripts │ Factions │ Corps │ etc.     │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              (Remote File API - REPLACED by MCP)           │  │
│  │              All file operations now via MCP tools         │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Component Design

### 1. MCP Server Layer

The MCP server exposes three primitives:

#### Tools (Actions)

Each NS function becomes an MCP tool:

```typescript
interface MCPTool {
  name: string;           // e.g., "ns.hack"
  description: string;    // From JSDoc
  inputSchema: JSONSchema; // Parameter types
}

// Example tool definition
{
  name: "ns.hack",
  description: "Hack a server to steal money. Returns money stolen.",
  inputSchema: {
    type: "object",
    properties: {
      host: { type: "string", description: "Target server hostname" },
      opts: {
        type: "object",
        properties: {
          threads: { type: "number", default: 1 },
          stock: { type: "boolean", default: false }
        }
      }
    },
    required: ["host"]
  }
}
```

#### Resources (State)

Game state exposed as readable resources:

```typescript
interface MCPResource {
  uri: string;           // e.g., "bitburner://player"
  name: string;
  description: string;
  mimeType: string;      // "application/json"
}

// Example resources
const resources = [
  { uri: "bitburner://player", name: "Player State" },
  { uri: "bitburner://player/money", name: "Player Money" },
  { uri: "bitburner://servers", name: "All Servers" },
  { uri: "bitburner://servers/{hostname}", name: "Server Details" },
  { uri: "bitburner://scripts/running", name: "Running Scripts" },
  { uri: "bitburner://terminal/history", name: "Terminal History" },
  { uri: "bitburner://hacknet", name: "Hacknet State" },
  { uri: "bitburner://stocks", name: "Stock Market" },
  { uri: "bitburner://gang", name: "Gang State" },
  { uri: "bitburner://corp", name: "Corporation State" },
  { uri: "bitburner://sleeve", name: "Sleeve State" },
];
```

#### Prompts (Strategies)

Pre-built conversation starters for common tasks:

```typescript
const prompts = [
  {
    name: "early_game",
    description: "Strategy for early game progression",
    arguments: []
  },
  {
    name: "prepare_augment",
    description: "Plan augmentation installation",
    arguments: [{ name: "targetFaction", required: false }]
  },
  {
    name: "optimize_hacking",
    description: "Optimize hacking scripts for maximum income",
    arguments: [{ name: "targetServer", required: false }]
  }
];
```

### 2. API Gateway Layer

#### Namespace Router

Organizes 505+ endpoints into logical namespaces:

```typescript
const namespaces = {
  // Core NS functions (no prefix)
  "": ["hack", "grow", "weaken", "sleep", "print", ...],

  // Namespaced APIs
  "singularity": ["travelToCity", "purchaseTor", "workForFaction", ...],
  "hacknet": ["purchaseNode", "upgradeLevel", "upgradeRam", ...],
  "stock": ["buyStock", "sellStock", "getPosition", ...],
  "gang": ["recruitMember", "setMemberTask", "purchaseEquipment", ...],
  "bladeburner": ["startAction", "getCurrentAction", "getSkillLevel", ...],
  "corporation": ["createCorporation", "expandIndustry", "issueDividends", ...],
  "sleeve": ["setToShockRecovery", "setToSynchronize", "travel", ...],
  "codingcontract": ["attempt", "getContractType", "getData", ...],
  "grafting": ["graftAugmentation", "getGraftTime", ...],
  "go": ["makeMove", "passTurn", "getBoardState", ...],
  "stanek": ["chargeFragment", "placeFragment", ...],
  "infiltration": ["getInfiltrations", ...],
  "formulas": ["reputation", "skills", "hacking", "hacknetNodes", ...],
  "ui": ["openTail", "closeTail", "clearLog", ...],
};
```

#### Validation Layer

```typescript
interface ValidationResult {
  valid: boolean;
  errors?: ValidationError[];
}

function validateToolCall(tool: string, args: unknown): ValidationResult {
  const schema = getToolSchema(tool);
  return jsonSchemaValidate(args, schema);
}
```

#### Rate Limiting

```typescript
interface RateLimitConfig {
  requestsPerSecond: number;  // Overall limit
  burstLimit: number;         // Max burst
  perToolLimits?: {           // Tool-specific limits
    [tool: string]: number;
  };
}

const defaultConfig: RateLimitConfig = {
  requestsPerSecond: 100,
  burstLimit: 200,
  perToolLimits: {
    "ns.hack": 10,    // Expensive operations limited
    "ns.grow": 10,
    "ns.weaken": 10,
  }
};
```

### 3. Event System

#### Subscription Manager

```typescript
interface Subscription {
  id: string;
  event: EventType;
  filter?: EventFilter;
  clientId: string;
  createdAt: number;
}

class SubscriptionManager {
  private subscriptions = new Map<string, Subscription>();

  subscribe(clientId: string, event: EventType, filter?: EventFilter): string;
  unsubscribe(subscriptionId: string): boolean;
  getSubscriptions(clientId: string): Subscription[];
  onClientDisconnect(clientId: string): void;
}
```

#### Event Types

```typescript
enum EventType {
  // Script lifecycle
  SCRIPT_STARTED = "script.started",
  SCRIPT_FINISHED = "script.finished",
  SCRIPT_ERROR = "script.error",

  // Hacking operations
  HACK_COMPLETE = "hack.complete",
  GROW_COMPLETE = "grow.complete",
  WEAKEN_COMPLETE = "weaken.complete",

  // Player state
  MONEY_CHANGED = "player.money",
  SKILL_LEVELED = "player.skill",
  WORK_COMPLETED = "player.work",

  // Game events
  FACTION_INVITE = "faction.invite",
  SERVER_ROOTED = "server.rooted",
  AUGMENT_AVAILABLE = "augment.available",

  // Terminal
  TERMINAL_OUTPUT = "terminal.output",
  TERMINAL_INPUT = "terminal.input",

  // Ticks
  GAME_TICK = "game.tick",
}
```

#### Notification Dispatcher

```typescript
class NotificationDispatcher {
  dispatch(event: EventType, data: unknown): void {
    // Find matching subscriptions
    const subs = this.subscriptionManager.findMatching(event, data);

    // Send to each subscriber via MCP notifications
    for (const sub of subs) {
      this.mcpServer.notify("notifications/message", {
        level: "info",
        logger: "bitburner",
        data: JSON.stringify({ event, ...data })
      });
    }
  }
}
```

### 4. Netscript Function Bridge

The challenge: NS functions expect a `WorkerScript` context (for script execution tracking, RAM costs, etc.). For API calls, we need a bridge.

```typescript
class APIContext {
  // Simulated context for API calls
  private player: IPlayer;
  private currentServer: BaseServer;

  constructor() {
    this.player = Player;
    this.currentServer = GetServer("home");
  }

  // Wrapper that provides context to NS functions
  async callNSFunction<T>(
    fn: string,
    args: unknown[]
  ): Promise<T> {
    const nsFn = this.getNSFunction(fn);

    // Handle async functions (hack, grow, weaken, sleep, etc.)
    if (this.isAsyncFunction(fn)) {
      return await this.executeAsync(nsFn, args);
    }

    // Sync functions can be called directly
    return nsFn(...args);
  }

  private async executeAsync<T>(
    fn: Function,
    args: unknown[]
  ): Promise<T> {
    // For async operations, we track them and return when complete
    const operationId = this.trackOperation(fn, args);
    const result = await fn(...args);
    this.completeOperation(operationId);
    return result;
  }
}
```

---

## API Endpoint Mapping

### Complete Endpoint List (by Category)

See `research/api-audit-gaps.md` for the complete list. Here's the organization:

| Category | Endpoints | MCP Tool Prefix |
|----------|-----------|-----------------|
| Core NS | ~60 | `ns.*` |
| Player | 9 | `ns.player.*` |
| Servers | 20+ | `ns.server.*` |
| Scripts | 15 | `ns.script.*` |
| Terminal | 40 | `ns.terminal.*` |
| Hacking | 20 | `ns.hack.*` |
| Singularity | 50+ | `ns.singularity.*` |
| Hacknet | 22 | `ns.hacknet.*` |
| Stock | 30 | `ns.stock.*` |
| Gang | 26 | `ns.gang.*` |
| Bladeburner | 41 | `ns.bladeburner.*` |
| Corporation | 66 | `ns.corp.*` |
| Sleeve | 22 | `ns.sleeve.*` |
| CodingContract | 11 | `ns.contract.*` |
| Grafting | 6 | `ns.grafting.*` |
| Go | 15 | `ns.go.*` |
| Stanek | 11 | `ns.stanek.*` |
| Infiltration | 2 | `ns.infiltration.*` |
| Formulas | 55+ | `ns.formulas.*` |
| UI | 15 | `ns.ui.*` |
| Files | 15 | `ns.file.*` |
| Ports | 15 | `ns.port.*` |

---

## Configuration

### Server Settings

```typescript
interface AIAPIConfig {
  // MCP Server
  mcpEnabled: boolean;
  mcpPort: number;              // Default: 9990
  mcpTransport: "http" | "stdio";

  // Legacy WebSocket API
  legacyApiEnabled: boolean;
  legacyApiPort: number;        // Default: 9991

  // Security
  requireAuth: boolean;
  apiKey?: string;
  allowedOrigins: string[];

  // Rate limiting
  rateLimitEnabled: boolean;
  requestsPerSecond: number;

  // Events
  eventsEnabled: boolean;
  maxSubscriptionsPerClient: number;
  eventBufferSize: number;
}
```

### In-Game Settings UI

Add new page under Game Options:

```
AI Agent API Settings
├── Enable MCP Server: [Toggle]
├── MCP Port: [Number Input]
├── Enable Legacy WebSocket API: [Toggle]
├── Legacy API Port: [Number Input]
├── Require Authentication: [Toggle]
├── API Key: [Text Input] [Generate]
├── Rate Limit (requests/sec): [Number Input]
├── Enable Events: [Toggle]
└── Max Event Subscriptions: [Number Input]
```

---

## File Structure

```
bitburner-src/
├── src/
│   ├── AIAPI/                          # New directory
│   │   ├── index.ts                    # Main exports
│   │   ├── MCPServer.ts               # MCP server implementation
│   │   ├── MCPTools.ts                # Tool definitions
│   │   ├── MCPResources.ts            # Resource definitions
│   │   ├── MCPPrompts.ts              # Prompt definitions
│   │   ├── APIGateway.ts              # Request routing
│   │   ├── NSBridge.ts                # Netscript function bridge
│   │   ├── EventSystem/
│   │   │   ├── EventTypes.ts
│   │   │   ├── SubscriptionManager.ts
│   │   │   ├── NotificationDispatcher.ts
│   │   │   └── EventEmitters.ts
│   │   ├── Validation/
│   │   │   ├── SchemaValidator.ts
│   │   │   └── RateLimiter.ts
│   │   ├── Auth/
│   │   │   ├── APIKeyAuth.ts
│   │   │   └── OAuthProvider.ts
│   │   └── Config/
│   │       ├── AIAPISettings.ts
│   │       └── SettingsUI.tsx
│   │
│   ├── RemoteFileAPI/                  # Existing (keep for compatibility)
│   │   └── ...
│   │
│   └── ...existing code...
│
├── docs/
│   └── ai-api/
│       ├── README.md
│       ├── getting-started.md
│       ├── mcp-integration.md
│       ├── endpoints/
│       │   ├── core.md
│       │   ├── singularity.md
│       │   └── ...per-namespace.md
│       └── events.md
```

---

## Security Model

### Authentication Levels

| Level | Access | Use Case |
|-------|--------|----------|
| **None** | Full access | Local development |
| **API Key** | Full access with key | Single user |
| **OAuth** | Scoped access | Multi-user, hosted |

### Permission Scopes

```typescript
enum APIScope {
  READ_STATE = "read:state",      // Read player/server state
  WRITE_FILES = "write:files",    // Modify game files
  EXECUTE_SCRIPTS = "execute:scripts", // Run/kill scripts
  GAME_ACTIONS = "game:actions",  // Hack, grow, work, etc.
  ADMIN = "admin:*",              // Full access
}
```

### Sandboxing

The API should NOT be able to:
- Access the actual filesystem (only in-game files)
- Execute arbitrary code outside the game
- Modify game settings without user approval
- Access save data encryption keys

---

## Performance Considerations

### Expected Load

- ~100 requests/second typical AI gameplay
- Burst to ~500/s during intensive operations
- ~10 active event subscriptions

### Optimizations

1. **Connection pooling** - Reuse WebSocket connections
2. **Batch operations** - Support batched JSON-RPC calls
3. **Delta updates** - Send only changed state in events
4. **Caching** - Cache computed values (RAM costs, formulas)
5. **Lazy loading** - Don't compute state until requested

---

## Testing Strategy

### Unit Tests

```typescript
describe("MCPServer", () => {
  it("handles tools/list request", async () => {
    const response = await mcpServer.handleRequest({
      method: "tools/list",
      params: {}
    });
    expect(response.tools.length).toBeGreaterThan(500);
  });

  it("executes ns.hack tool", async () => {
    const response = await mcpServer.handleRequest({
      method: "tools/call",
      params: {
        name: "ns.hack",
        arguments: { host: "n00dles" }
      }
    });
    expect(response.content[0].type).toBe("text");
  });
});
```

### Integration Tests

- Test full Claude Code MCP connection
- Test event subscription flow
- Test rate limiting behavior
- Test authentication flows

### Load Tests

- Sustained 100 req/s for 1 hour
- Burst to 1000 req/s for 10 seconds
- Memory usage under sustained load

---

## Remote File API Migration

The existing Remote File API will be **replaced** by MCP. All current functionality must be covered:

### Current Remote API Endpoints → MCP Tools

| Remote API Method | MCP Tool Equivalent |
|-------------------|---------------------|
| `pushFile` | `ns.file.write` |
| `getFile` | `ns.file.read` |
| `deleteFile` | `ns.file.rm` |
| `getFileNames` | `ns.file.ls` |
| `getAllFiles` | `ns.file.getAll` |
| `getFileMetadata` | `ns.file.getMetadata` |
| `getAllFileMetadata` | `ns.file.getAllMetadata` |
| `calculateRam` | `ns.script.getRam` |
| `getDefinitionFile` | `resources://bitburner/definitions` |
| `getSaveFile` | `ns.singularity.getSaveData` |
| `getAllServers` | `resources://bitburner/servers` |

### Migration Notes

1. **Remove `src/RemoteFileAPI/`** directory entirely
2. **Update Settings UI** - Remove old API settings, keep MCP settings
3. **Documentation** - Document migration path for existing users
4. **Feature parity check** - Verify all edge cases covered
