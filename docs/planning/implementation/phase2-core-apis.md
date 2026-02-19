# Phase 2: Core APIs + Event System - Detailed Tasks

## Overview
Implement core gameplay APIs and the real-time event system.

**Estimated Scope:** ~25 files, ~5000 lines of code

---

## 2.1 Netscript Bridge

### Task 2.1.1: Create NS Bridge Core
**File:** `src/AIAPI/NSBridge.ts`

```typescript
import { Player } from "@player";
import { GetServer, GetAllServers } from "../Server/AllServers";

export class NSBridge {
  // Execute an NS function without WorkerScript context
  async execute<T>(
    functionPath: string,  // e.g., "hack", "singularity.travelToCity"
    args: unknown[]
  ): Promise<T>;

  // Get function by path
  private getFunction(path: string): Function | null;

  // Check if function is async
  private isAsync(path: string): boolean;

  // Validate arguments against schema
  private validateArgs(path: string, args: unknown[]): ValidationResult;
}
```

**Implementation notes:**
- Map function paths to actual implementations
- Handle both sync and async functions
- For async ops (hack/grow/weaken), need special handling

---

### Task 2.1.2: Create Function Registry
**File:** `src/AIAPI/FunctionRegistry.ts`

```typescript
interface FunctionDefinition {
  path: string;
  handler: (...args: any[]) => any;
  isAsync: boolean;
  schema: JSONSchema;
  description: string;
  ramCost: number;
}

export const functionRegistry = new Map<string, FunctionDefinition>();

// Register all NS functions
export function initializeFunctionRegistry(): void {
  // Core functions
  registerFunction("getHostname", ...);
  registerFunction("getHackingLevel", ...);
  registerFunction("scan", ...);
  // ... etc
}
```

---

### Task 2.1.3: Handle Async Operations
**File:** `src/AIAPI/AsyncOperations.ts`

```typescript
// For hack/grow/weaken, we need to simulate the async behavior
// without a real WorkerScript

export class AsyncOperationManager {
  private operations = new Map<string, AsyncOperation>();

  // Start a hack/grow/weaken operation
  async startHack(target: string, opts?: HackOptions): Promise<number>;
  async startGrow(target: string, opts?: GrowOptions): Promise<number>;
  async startWeaken(target: string, opts?: WeakenOptions): Promise<number>;

  // These call the actual game logic but return a Promise
  // that resolves when the operation completes
}
```

**Key insight:** The existing NS functions in `NetscriptFunctions.ts` use `netscriptDelay()` which requires WorkerScript. We need to either:
1. Create a minimal WorkerScript-like context, or
2. Reimplement the core logic without WorkerScript dependency

---

## 2.2 Tool Registration System

### Task 2.2.1: Create Tool Generator
**File:** `src/AIAPI/ToolGenerator.ts`

```typescript
// Generate MCP tools from function registry
export function generateTools(): MCPTool[] {
  const tools: MCPTool[] = [];

  for (const [path, def] of functionRegistry) {
    tools.push({
      name: `ns.${path}`,
      description: def.description,
      inputSchema: def.schema
    });
  }

  return tools;
}
```

---

### Task 2.2.2: Create Tool Executor
**File:** `src/AIAPI/ToolExecutor.ts`

```typescript
export class ToolExecutor {
  private bridge: NSBridge;

  async execute(toolName: string, args: unknown): Promise<ToolResult> {
    // Parse tool name (remove "ns." prefix)
    const fnPath = toolName.replace(/^ns\./, "");

    // Convert args object to array based on schema
    const argArray = this.parseArgs(fnPath, args);

    // Execute via bridge
    const result = await this.bridge.execute(fnPath, argArray);

    return {
      content: [{ type: "text", text: JSON.stringify(result) }]
    };
  }
}
```

---

## 2.3 Core Function Implementations

### Task 2.3.1: Player State Functions (9 tools)

| Tool | Implementation |
|------|----------------|
| `ns.getPlayer` | Return `Player` object (sanitized) |
| `ns.getMoney` | Return `Player.money` |
| `ns.getHackingLevel` | Return `Player.skills.hacking` |
| `ns.getHackingMultipliers` | Return `Player.mults` subset |
| `ns.getHacknetMultipliers` | Return hacknet mults |
| `ns.getBitNodeMultipliers` | Return `BitNodeMultipliers` |
| `ns.getResetInfo` | Return reset timestamps |
| `ns.getMoneySources` | Return money breakdown |
| `ns.getFavorToDonate` | Return favor threshold |

**File:** `src/AIAPI/tools/PlayerTools.ts`

---

### Task 2.3.2: Server Functions (20+ tools)

| Tool | Implementation |
|------|----------------|
| `ns.scan` | Call existing `scan()` logic |
| `ns.getServer` | Return `GetServer(host)` |
| `ns.getServerMoneyAvailable` | `server.moneyAvailable` |
| `ns.getServerMaxMoney` | `server.moneyMax` |
| `ns.getServerGrowth` | `server.serverGrowth` |
| `ns.getServerSecurityLevel` | `server.hackDifficulty` |
| `ns.getServerMinSecurityLevel` | `server.minDifficulty` |
| `ns.getServerMaxRam` | `server.maxRam` |
| `ns.getServerUsedRam` | `server.ramUsed` |
| `ns.getServerRequiredHackingLevel` | `server.requiredHackingSkill` |
| `ns.getServerNumPortsRequired` | `server.numOpenPortsRequired` |
| `ns.hasRootAccess` | `server.hasAdminRights` |
| `ns.serverExists` | `GetServer(host) !== null` |
| `ns.nuke` | Execute NUKE logic |
| `ns.brutessh` | Execute BruteSSH logic |
| `ns.ftpcrack` | Execute FTPCrack logic |
| `ns.relaysmtp` | Execute relaySMTP logic |
| `ns.httpworm` | Execute HTTPWorm logic |
| `ns.sqlinject` | Execute SQLInject logic |
| `ns.hasTorRouter` | `Player.hasTorRouter()` |

**File:** `src/AIAPI/tools/ServerTools.ts`

---

### Task 2.3.3: Hacking Functions (13 tools)

| Tool | Implementation | Async? |
|------|----------------|--------|
| `ns.hack` | Hack server, return money | YES |
| `ns.grow` | Grow server money | YES |
| `ns.weaken` | Reduce server security | YES |
| `ns.hackAnalyze` | % per thread | No |
| `ns.hackAnalyzeThreads` | Threads for amount | No |
| `ns.hackAnalyzeSecurity` | Security increase | No |
| `ns.hackAnalyzeChance` | Success probability | No |
| `ns.growthAnalyze` | Threads for growth | No |
| `ns.growthAnalyzeSecurity` | Security from grow | No |
| `ns.weakenAnalyze` | Security reduction | No |
| `ns.getHackTime` | Milliseconds to hack | No |
| `ns.getGrowTime` | Milliseconds to grow | No |
| `ns.getWeakenTime` | Milliseconds to weaken | No |

**File:** `src/AIAPI/tools/HackingTools.ts`

**Note:** hack/grow/weaken are the most complex - they're async and modify game state over time.

---

### Task 2.3.4: Script Functions (15 tools)

| Tool | Implementation |
|------|----------------|
| `ns.run` | Start script on home |
| `ns.exec` | Start script on any server |
| `ns.spawn` | (Not applicable for API) |
| `ns.kill` | Kill by PID or filename |
| `ns.killall` | Kill all on server |
| `ns.isRunning` | Check if script running |
| `ns.scriptRunning` | Check any instance |
| `ns.scriptKill` | Kill all instances |
| `ns.getScriptRam` | Get RAM cost |
| `ns.getRunningScript` | Get RunningScript info |
| `ns.getScriptLogs` | Get script logs |
| `ns.getRecentScripts` | Get killed scripts |
| `ns.ps` | List running scripts |
| `ns.self` | (Not applicable for API) |
| `ns.exit` | (Not applicable for API) |

**File:** `src/AIAPI/tools/ScriptTools.ts`

---

### Task 2.3.5: File Functions (10 tools)

| Tool | Implementation |
|------|----------------|
| `ns.read` | Read file content |
| `ns.write` | Write file content |
| `ns.clear` | Clear file |
| `ns.rm` | Delete file |
| `ns.mv` | Move/rename file |
| `ns.scp` | Copy between servers |
| `ns.ls` | List files |
| `ns.fileExists` | Check file exists |
| `ns.getFileMetadata` | Get file timestamps |
| `ns.wget` | Download from URL |

**File:** `src/AIAPI/tools/FileTools.ts`

---

### Task 2.3.6: Terminal Functions (3 + commands)

| Tool | Implementation |
|------|----------------|
| `ns.terminal.exec` | Execute terminal command |
| `ns.terminal.getHistory` | Get terminal output |
| `ns.terminal.clear` | Clear terminal |

Plus expose individual commands:
- `analyze`, `backdoor`, `buy`, `cat`, `cd`, `check`, `cls`, `connect`, `download`, `expr`, `free`, `grow`, `hack`, `help`, `history`, `home`, `hostname`, `kill`, `killall`, `ls`, `lscpu`, `mem`, `mv`, `nano`, `ps`, `pwd`, `rm`, `run`, `scan`, `scan-analyze`, `scp`, `sudov`, `tail`, `top`, `unalias`, `weaken`, `wget`

**File:** `src/AIAPI/tools/TerminalTools.ts`

---

## 2.4 Resource Implementations

### Task 2.4.1: Create Resource System
**File:** `src/AIAPI/MCPResources.ts`

```typescript
export class ResourceManager {
  private resources = new Map<string, ResourceHandler>();

  register(uri: string, handler: ResourceHandler): void;

  async read(uri: string): Promise<ResourceContent>;

  list(): MCPResource[];
}

type ResourceHandler = () => Promise<unknown> | unknown;
```

---

### Task 2.4.2: Player Resources

| URI | Returns |
|-----|---------|
| `bitburner://player` | Full player object |
| `bitburner://player/money` | Current money |
| `bitburner://player/skills` | All skill levels |
| `bitburner://player/multipliers` | All multipliers |
| `bitburner://player/factions` | Faction memberships |
| `bitburner://player/augmentations` | Installed augs |

---

### Task 2.4.3: Server Resources

| URI | Returns |
|-----|---------|
| `bitburner://servers` | All servers summary |
| `bitburner://servers/{hostname}` | Single server details |
| `bitburner://servers/owned` | Player-owned servers |
| `bitburner://servers/rooted` | Servers with root |

---

### Task 2.4.4: Script Resources

| URI | Returns |
|-----|---------|
| `bitburner://scripts/running` | All running scripts |
| `bitburner://scripts/running/{pid}` | Single script details |
| `bitburner://scripts/recent` | Recently killed |

---

### Task 2.4.5: Other Resources

| URI | Returns |
|-----|---------|
| `bitburner://terminal/history` | Terminal output |
| `bitburner://definitions` | NetscriptDefinitions.d.ts |
| `bitburner://game/state` | Full game state snapshot |

---

## 2.5 Event System

### Task 2.5.1: Define Event Types
**File:** `src/AIAPI/events/EventTypes.ts`

```typescript
export enum GameEvent {
  // Hacking
  HACK_STARTED = "hack.started",
  HACK_COMPLETE = "hack.complete",
  GROW_COMPLETE = "grow.complete",
  WEAKEN_COMPLETE = "weaken.complete",

  // Scripts
  SCRIPT_STARTED = "script.started",
  SCRIPT_FINISHED = "script.finished",
  SCRIPT_ERROR = "script.error",
  SCRIPT_LOG = "script.log",

  // Player
  MONEY_CHANGED = "player.money",
  SKILL_CHANGED = "player.skill",
  WORK_STARTED = "player.work.started",
  WORK_COMPLETE = "player.work.complete",

  // Factions
  FACTION_INVITE = "faction.invite",
  FACTION_JOINED = "faction.joined",
  REP_CHANGED = "faction.rep",

  // Servers
  SERVER_ROOTED = "server.rooted",
  SERVER_BACKDOOR = "server.backdoor",

  // Game
  GAME_TICK = "game.tick",
  GAME_SAVED = "game.saved",
  BITNODE_DESTROYED = "game.bitnode",
}

export interface GameEventPayload {
  event: GameEvent;
  timestamp: number;
  data: unknown;
}
```

---

### Task 2.5.2: Create Event Emitter
**File:** `src/AIAPI/events/GameEventEmitter.ts`

```typescript
import { EventEmitter } from "../../utils/EventEmitter";

// Singleton event emitter for game events
export const gameEvents = new EventEmitter<[GameEvent, unknown]>();

// Helper to emit events
export function emitGameEvent(event: GameEvent, data: unknown): void {
  gameEvents.emit(event, data);
}
```

---

### Task 2.5.3: Create Subscription Manager
**File:** `src/AIAPI/events/SubscriptionManager.ts`

```typescript
interface Subscription {
  id: string;
  events: GameEvent[];  // Which events to listen for
  filter?: (data: unknown) => boolean;
}

export class SubscriptionManager {
  private subscriptions = new Map<string, Subscription>();
  private clientSubscriptions = new Map<string, Set<string>>(); // clientId -> subIds

  subscribe(clientId: string, events: GameEvent[], filter?: object): string;
  unsubscribe(subscriptionId: string): boolean;
  unsubscribeAll(clientId: string): void;

  // Get subscriptions that match an event
  getMatching(event: GameEvent, data: unknown): Subscription[];
}
```

---

### Task 2.5.4: Create Notification Dispatcher
**File:** `src/AIAPI/events/NotificationDispatcher.ts`

```typescript
export class NotificationDispatcher {
  private subManager: SubscriptionManager;
  private transport: MCPHttpTransport;

  constructor(subManager: SubscriptionManager, transport: MCPHttpTransport) {
    // Listen for all game events
    gameEvents.subscribe((event, data) => {
      this.dispatch(event, data);
    });
  }

  private dispatch(event: GameEvent, data: unknown): void {
    const subs = this.subManager.getMatching(event, data);

    for (const sub of subs) {
      // Send MCP notification
      this.transport.sendNotification({
        method: "notifications/message",
        params: {
          level: "info",
          logger: "bitburner",
          data: JSON.stringify({ event, data, subscriptionId: sub.id })
        }
      });
    }
  }
}
```

---

### Task 2.5.5: Add Event Hooks to Game Code

**Files to modify:**

1. **Hacking completion:**
   - Find where hack/grow/weaken resolve
   - Add `emitGameEvent(GameEvent.HACK_COMPLETE, { server, amount })`

2. **Script lifecycle:**
   - `src/Netscript/WorkerScript.ts`
   - Add events on start/finish/error

3. **Money changes:**
   - `src/Player.ts` or wherever money is modified
   - Add `emitGameEvent(GameEvent.MONEY_CHANGED, { old, new, source })`

4. **Faction invites:**
   - Find faction invite logic
   - Add `emitGameEvent(GameEvent.FACTION_INVITE, { faction })`

---

### Task 2.5.6: Add Subscribe/Unsubscribe MCP Methods
**File:** `src/AIAPI/MCPServer.ts` (extend)

```typescript
// Custom MCP methods for subscriptions
private handleSubscribe(params: { events: string[] }): { subscriptionId: string };
private handleUnsubscribe(params: { subscriptionId: string }): { success: boolean };
```

---

## 2.6 Testing

### Task 2.6.1: Tool Unit Tests
**File:** `test/AIAPI/tools/*.test.ts`

Test each tool category:
- PlayerTools.test.ts
- ServerTools.test.ts
- HackingTools.test.ts
- ScriptTools.test.ts
- FileTools.test.ts
- TerminalTools.test.ts

---

### Task 2.6.2: Resource Unit Tests
**File:** `test/AIAPI/resources/*.test.ts`

Test each resource:
- Verify correct data returned
- Test parameterized URIs (e.g., `/servers/{hostname}`)

---

### Task 2.6.3: Event System Tests
**File:** `test/AIAPI/events/*.test.ts`

- Test subscription creation
- Test event dispatch
- Test filter matching
- Test unsubscribe

---

### Task 2.6.4: Integration Tests
**File:** `test/AIAPI/integration/*.test.ts`

- Full flow: connect → subscribe → trigger event → receive notification
- Tool execution with real game state

---

## Phase 2 Checklist

### 2.1 NS Bridge
- [ ] 2.1.1 Create NS Bridge core
- [ ] 2.1.2 Create function registry
- [ ] 2.1.3 Handle async operations

### 2.2 Tool System
- [ ] 2.2.1 Create tool generator
- [ ] 2.2.2 Create tool executor

### 2.3 Core Tools
- [ ] 2.3.1 Player state functions (9)
- [ ] 2.3.2 Server functions (20+)
- [ ] 2.3.3 Hacking functions (13)
- [ ] 2.3.4 Script functions (15)
- [ ] 2.3.5 File functions (10)
- [ ] 2.3.6 Terminal functions (40+)

### 2.4 Resources
- [ ] 2.4.1 Create resource system
- [ ] 2.4.2 Player resources
- [ ] 2.4.3 Server resources
- [ ] 2.4.4 Script resources
- [ ] 2.4.5 Other resources

### 2.5 Event System
- [ ] 2.5.1 Define event types
- [ ] 2.5.2 Create event emitter
- [ ] 2.5.3 Create subscription manager
- [ ] 2.5.4 Create notification dispatcher
- [ ] 2.5.5 Add event hooks to game code
- [ ] 2.5.6 Add subscribe/unsubscribe MCP methods

### 2.6 Testing
- [ ] 2.6.1 Tool unit tests
- [ ] 2.6.2 Resource unit tests
- [ ] 2.6.3 Event system tests
- [ ] 2.6.4 Integration tests

---

## Definition of Done

Phase 2 is complete when:
1. All ~100 core tools callable via MCP
2. All resources return correct data
3. Event subscriptions work end-to-end
4. Claude Code can:
   - Read player/server state
   - Execute hack/grow/weaken
   - Run/kill scripts
   - Receive real-time events
5. All tests pass
