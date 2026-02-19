# Phase 1: MCP Server Foundation - Detailed Tasks

## Overview
Build the core MCP server infrastructure that Claude Code can connect to.

**Estimated Scope:** ~15 files, ~2000 lines of code

---

## 1.1 Project Setup

### Task 1.1.1: Add MCP SDK Dependency
**File:** `bitburner-src/package.json`

```bash
npm install @modelcontextprotocol/sdk
```

**Acceptance:** Package installed, types available

---

### Task 1.1.2: Create AIAPI Directory Structure
**Location:** `bitburner-src/src/AIAPI/`

```
AIAPI/
├── index.ts                 # Main exports
├── MCPServer.ts            # MCP server class
├── MCPTransport.ts         # HTTP transport handler
├── MCPProtocol.ts          # JSON-RPC message handling
├── MCPTools.ts             # Tool registry (empty initially)
├── MCPResources.ts         # Resource registry (empty initially)
├── types.ts                # TypeScript interfaces
└── constants.ts            # Configuration constants
```

**Acceptance:** Directory structure exists, all files created with basic exports

---

## 1.2 MCP Protocol Implementation

### Task 1.2.1: Create Type Definitions
**File:** `src/AIAPI/types.ts`

```typescript
// Core MCP types
export interface MCPRequest {
  jsonrpc: "2.0";
  id: number | string;
  method: string;
  params?: unknown;
}

export interface MCPResponse {
  jsonrpc: "2.0";
  id: number | string;
  result?: unknown;
  error?: MCPError;
}

export interface MCPError {
  code: number;
  message: string;
  data?: unknown;
}

export interface MCPTool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
}

export interface MCPResource {
  uri: string;
  name: string;
  description?: string;
  mimeType?: string;
}

export interface ServerCapabilities {
  tools?: { listChanged?: boolean };
  resources?: { subscribe?: boolean; listChanged?: boolean };
  prompts?: { listChanged?: boolean };
}

export interface ClientCapabilities {
  roots?: { listChanged?: boolean };
  sampling?: object;
}

export interface InitializeParams {
  protocolVersion: string;
  capabilities: ClientCapabilities;
  clientInfo: { name: string; version: string };
}

export interface InitializeResult {
  protocolVersion: string;
  capabilities: ServerCapabilities;
  serverInfo: { name: string; version: string };
}
```

**Acceptance:** All MCP protocol types defined, compiles without errors

---

### Task 1.2.2: Implement Protocol Handler
**File:** `src/AIAPI/MCPProtocol.ts`

```typescript
export class MCPProtocol {
  // Parse incoming JSON-RPC message
  parseMessage(raw: string): MCPRequest | MCPRequest[];

  // Format outgoing response
  formatResponse(id: number | string, result: unknown): string;

  // Format error response
  formatError(id: number | string, code: number, message: string): string;

  // Validate request structure
  validateRequest(request: MCPRequest): ValidationResult;
}
```

**Methods to implement:**
- [ ] `parseMessage()` - Parse JSON, handle batch requests
- [ ] `formatResponse()` - Create valid JSON-RPC response
- [ ] `formatError()` - Create error response with code
- [ ] `validateRequest()` - Check required fields

**Acceptance:** Can parse/format all JSON-RPC 2.0 message types

---

### Task 1.2.3: Implement MCP Server Core
**File:** `src/AIAPI/MCPServer.ts`

```typescript
export class MCPServer {
  private protocol: MCPProtocol;
  private tools: Map<string, MCPTool>;
  private resources: Map<string, MCPResource>;
  private initialized: boolean = false;

  // Handle incoming request
  async handleRequest(request: MCPRequest): Promise<MCPResponse>;

  // MCP method handlers
  private handleInitialize(params: InitializeParams): InitializeResult;
  private handleToolsList(): { tools: MCPTool[] };
  private handleToolsCall(params: { name: string; arguments: unknown }): Promise<unknown>;
  private handleResourcesList(): { resources: MCPResource[] };
  private handleResourcesRead(params: { uri: string }): Promise<unknown>;

  // Tool/Resource registration
  registerTool(tool: MCPTool, handler: ToolHandler): void;
  registerResource(resource: MCPResource, handler: ResourceHandler): void;
}
```

**Methods to implement:**
- [ ] `handleRequest()` - Route to correct handler
- [ ] `handleInitialize()` - MCP handshake
- [ ] `handleToolsList()` - Return registered tools
- [ ] `handleToolsCall()` - Execute tool by name
- [ ] `handleResourcesList()` - Return registered resources
- [ ] `handleResourcesRead()` - Read resource by URI
- [ ] `registerTool()` - Add tool to registry
- [ ] `registerResource()` - Add resource to registry

**Acceptance:** Server responds correctly to initialize, tools/list, resources/list

---

## 1.3 HTTP Transport

### Task 1.3.1: Implement HTTP Server
**File:** `src/AIAPI/MCPTransport.ts`

```typescript
export class MCPHttpTransport {
  private server: http.Server | null = null;
  private mcpServer: MCPServer;

  constructor(mcpServer: MCPServer);

  // Start listening on port
  start(port: number): Promise<void>;

  // Stop server
  stop(): Promise<void>;

  // Handle HTTP request
  private handleRequest(req: http.IncomingMessage, res: http.ServerResponse): void;

  // CORS headers for browser clients
  private setCorsHeaders(res: http.ServerResponse): void;
}
```

**Methods to implement:**
- [ ] `start()` - Create HTTP server, bind to localhost:port
- [ ] `stop()` - Close server gracefully
- [ ] `handleRequest()` - Parse body, call MCPServer, send response
- [ ] `setCorsHeaders()` - Allow localhost origins

**Acceptance:** Can connect via HTTP POST to localhost:9990/mcp

---

### Task 1.3.2: Add SSE Support for Notifications (Optional)
**File:** `src/AIAPI/MCPTransport.ts` (extend)

```typescript
// Server-Sent Events for push notifications
private sseClients: Set<http.ServerResponse>;

handleSSE(req: http.IncomingMessage, res: http.ServerResponse): void;
broadcastNotification(notification: MCPNotification): void;
```

**Note:** This is optional for Phase 1, can defer to Phase 2 with events

---

## 1.4 Settings Integration

### Task 1.4.1: Add AI API Settings
**File:** `src/Settings/Settings.ts`

Add to defaultSettings:
```typescript
AIAPIEnabled: false,
AIAPIPort: 9990,
```

Add to Settings interface and implementation.

**Acceptance:** Settings appear in Settings object, persist across sessions

---

### Task 1.4.2: Create Settings UI
**File:** `src/GameOptions/ui/AIAPIPage.tsx` (new file)

```tsx
export function AIAPIPage(): React.ReactElement {
  return (
    <GameOptionsPage title="AI Agent API">
      <OptionSwitch
        checked={Settings.AIAPIEnabled}
        onChange={(v) => { Settings.AIAPIEnabled = v; /* start/stop server */ }}
        text="Enable AI API Server"
        tooltip="Allow AI agents to connect via MCP protocol"
      />
      <NumberInput
        value={Settings.AIAPIPort}
        onChange={(v) => { Settings.AIAPIPort = v; }}
        label="API Port"
        min={1024}
        max={65535}
      />
      <Typography>
        Status: {serverRunning ? "Running" : "Stopped"}
      </Typography>
      <Typography variant="caption">
        Connect with: claude mcp add --transport http bitburner http://localhost:{Settings.AIAPIPort}/mcp
      </Typography>
    </GameOptionsPage>
  );
}
```

**Acceptance:** Settings page visible in Game Options, toggles work

---

### Task 1.4.3: Wire Settings to Server Lifecycle
**File:** `src/AIAPI/index.ts`

```typescript
let mcpTransport: MCPHttpTransport | null = null;

export function startAIAPI(): void {
  if (mcpTransport) return;
  const server = new MCPServer();
  mcpTransport = new MCPHttpTransport(server);
  mcpTransport.start(Settings.AIAPIPort);
}

export function stopAIAPI(): void {
  if (!mcpTransport) return;
  mcpTransport.stop();
  mcpTransport = null;
}

// Call on game start if enabled
export function initAIAPI(): void {
  if (Settings.AIAPIEnabled) {
    startAIAPI();
  }
}
```

**Acceptance:** Server starts/stops when setting toggled

---

## 1.5 Remove Legacy Remote File API

### Task 1.5.1: Identify All References
Search codebase for:
- `RemoteFileAPI`
- `RFARequestHandler`
- `Remote.ts`
- `RemoteFileApiPort`
- `RemoteFileApiAddress`

Document all files that import from `src/RemoteFileAPI/`

---

### Task 1.5.2: Remove Remote File API Code
**Delete:** `src/RemoteFileAPI/` directory entirely

**Modify:**
- `src/Settings/Settings.ts` - Remove old settings
- `src/GameOptions/ui/RemoteAPIPage.tsx` - Remove or repurpose
- Any imports from RemoteFileAPI

---

### Task 1.5.3: Add Legacy Tool Equivalents
Ensure these tools are registered in MCPServer:

| Legacy Method | MCP Tool Name |
|---------------|---------------|
| pushFile | `file.write` |
| getFile | `file.read` |
| deleteFile | `file.delete` |
| getFileNames | `file.list` |
| getAllFiles | `file.getAll` |
| getFileMetadata | `file.getMetadata` |
| getAllFileMetadata | `file.getAllMetadata` |
| calculateRam | `script.calculateRam` |
| getDefinitionFile | Resource: `bitburner://definitions` |
| getSaveFile | `game.getSaveData` |
| getAllServers | Resource: `bitburner://servers` |

---

## 1.6 Testing & Validation

### Task 1.6.1: Manual Connection Test
```bash
# From terminal, test server responds
curl -X POST http://localhost:9990/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```

**Expected response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": { "tools": {}, "resources": {} },
    "serverInfo": { "name": "bitburner", "version": "1.0.0" }
  }
}
```

---

### Task 1.6.2: Claude Code Connection Test
```bash
# Add the server
claude mcp add --transport http bitburner http://localhost:9990/mcp

# In Claude Code, verify connection
/mcp
# Should show "bitburner" as connected
```

**Acceptance:** Claude Code shows bitburner server as connected

---

### Task 1.6.3: Create Integration Test
**File:** `test/AIAPI/MCPServer.test.ts`

```typescript
describe("MCPServer", () => {
  let server: MCPServer;

  beforeEach(() => {
    server = new MCPServer();
  });

  test("handles initialize", async () => {
    const response = await server.handleRequest({
      jsonrpc: "2.0",
      id: 1,
      method: "initialize",
      params: {
        protocolVersion: "2024-11-05",
        capabilities: {},
        clientInfo: { name: "test", version: "1.0" }
      }
    });
    expect(response.result.protocolVersion).toBe("2024-11-05");
  });

  test("returns empty tool list", async () => {
    // After initialize
    const response = await server.handleRequest({
      jsonrpc: "2.0",
      id: 2,
      method: "tools/list",
      params: {}
    });
    expect(response.result.tools).toEqual([]);
  });
});
```

---

## Phase 1 Checklist

- [ ] 1.1.1 Add MCP SDK dependency
- [ ] 1.1.2 Create directory structure
- [ ] 1.2.1 Create type definitions
- [ ] 1.2.2 Implement protocol handler
- [ ] 1.2.3 Implement MCP server core
- [ ] 1.3.1 Implement HTTP transport
- [ ] 1.4.1 Add settings
- [ ] 1.4.2 Create settings UI
- [ ] 1.4.3 Wire settings to lifecycle
- [ ] 1.5.1 Identify legacy API references
- [ ] 1.5.2 Remove legacy API code
- [ ] 1.5.3 Add legacy tool equivalents
- [ ] 1.6.1 Manual connection test
- [ ] 1.6.2 Claude Code connection test
- [ ] 1.6.3 Create integration tests

---

## Definition of Done

Phase 1 is complete when:
1. MCP server starts when enabled in settings
2. Claude Code can connect and see server info
3. `tools/list` returns empty array (tools added in Phase 2)
4. `resources/list` returns empty array (resources added in Phase 2)
5. Legacy Remote File API is completely removed
6. All tests pass
