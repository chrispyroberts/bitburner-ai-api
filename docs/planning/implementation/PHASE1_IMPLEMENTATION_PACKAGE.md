# Phase 1 Implementation Package

## Instructions for Implementation Agent

**Goal:** Create a working MCP server that Claude Code can connect to.

**How to use this document:**
1. Create all files in Section 1 (copy-paste the code)
2. Fill in all `// TODO:` comments with implementation
3. Make modifications to existing files in Section 2
4. Run verification commands in Section 3

**Success Criteria:**
```bash
claude mcp add --transport http bitburner http://localhost:9990/mcp
# Then in Claude Code:
/mcp
# Should show "bitburner" as connected with 0 tools
```

---

# Section 1: New Files to Create

## 1.1 Directory Structure

Create this exact structure inside `C:\Users\chris\bitburner-cli\bitburner-src\src\`:

```
AIAPI/
├── index.ts
├── types.ts
├── constants.ts
├── MCPProtocol.ts
├── MCPServer.ts
├── MCPTransport.ts
├── MCPTools.ts
└── MCPResources.ts
```

---

## 1.2 File: `src/AIAPI/types.ts`

```typescript
/**
 * MCP Protocol Type Definitions
 * These types implement the Model Context Protocol specification.
 */

// =============================================================================
// JSON-RPC 2.0 Base Types
// =============================================================================

export interface JSONRPCRequest {
  jsonrpc: "2.0";
  id: number | string;
  method: string;
  params?: unknown;
}

export interface JSONRPCResponse {
  jsonrpc: "2.0";
  id: number | string;
  result?: unknown;
  error?: JSONRPCError;
}

export interface JSONRPCError {
  code: number;
  message: string;
  data?: unknown;
}

export interface JSONRPCNotification {
  jsonrpc: "2.0";
  method: string;
  params?: unknown;
}

// =============================================================================
// MCP Protocol Types
// =============================================================================

export interface MCPClientInfo {
  name: string;
  version: string;
}

export interface MCPServerInfo {
  name: string;
  version: string;
}

export interface MCPClientCapabilities {
  roots?: {
    listChanged?: boolean;
  };
  sampling?: Record<string, unknown>;
  experimental?: Record<string, unknown>;
}

export interface MCPServerCapabilities {
  tools?: {
    listChanged?: boolean;
  };
  resources?: {
    subscribe?: boolean;
    listChanged?: boolean;
  };
  prompts?: {
    listChanged?: boolean;
  };
  logging?: Record<string, unknown>;
  experimental?: Record<string, unknown>;
}

export interface InitializeParams {
  protocolVersion: string;
  capabilities: MCPClientCapabilities;
  clientInfo: MCPClientInfo;
}

export interface InitializeResult {
  protocolVersion: string;
  capabilities: MCPServerCapabilities;
  serverInfo: MCPServerInfo;
}

// =============================================================================
// MCP Tool Types
// =============================================================================

export interface JSONSchema {
  type: string;
  properties?: Record<string, JSONSchema>;
  required?: string[];
  description?: string;
  items?: JSONSchema;
  enum?: unknown[];
  default?: unknown;
  [key: string]: unknown;
}

export interface MCPTool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
}

export interface ToolCallParams {
  name: string;
  arguments?: Record<string, unknown>;
}

export interface ToolCallResult {
  content: ToolResultContent[];
  isError?: boolean;
}

export interface ToolResultContent {
  type: "text" | "image" | "resource";
  text?: string;
  data?: string;
  mimeType?: string;
}

export type ToolHandler = (args: Record<string, unknown>) => Promise<unknown> | unknown;

// =============================================================================
// MCP Resource Types
// =============================================================================

export interface MCPResource {
  uri: string;
  name: string;
  description?: string;
  mimeType?: string;
}

export interface ResourceReadParams {
  uri: string;
}

export interface ResourceContent {
  uri: string;
  mimeType?: string;
  text?: string;
  blob?: string;
}

export type ResourceHandler = () => Promise<unknown> | unknown;

// =============================================================================
// MCP Prompt Types (minimal for Phase 1)
// =============================================================================

export interface MCPPrompt {
  name: string;
  description?: string;
  arguments?: MCPPromptArgument[];
}

export interface MCPPromptArgument {
  name: string;
  description?: string;
  required?: boolean;
}

// =============================================================================
// Internal Types
// =============================================================================

export interface RegisteredTool {
  definition: MCPTool;
  handler: ToolHandler;
}

export interface RegisteredResource {
  definition: MCPResource;
  handler: ResourceHandler;
}

export type MCPMethodHandler = (params: unknown) => Promise<unknown> | unknown;
```

---

## 1.3 File: `src/AIAPI/constants.ts`

```typescript
/**
 * Constants for the AI API
 */

// MCP Protocol version we support
export const MCP_PROTOCOL_VERSION = "2024-11-05";

// Server identification
export const SERVER_NAME = "bitburner";
export const SERVER_VERSION = "1.0.0";

// Default settings
export const DEFAULT_PORT = 9990;
export const DEFAULT_HOST = "127.0.0.1";

// JSON-RPC error codes
export const ErrorCodes = {
  // Standard JSON-RPC errors
  PARSE_ERROR: -32700,
  INVALID_REQUEST: -32600,
  METHOD_NOT_FOUND: -32601,
  INVALID_PARAMS: -32602,
  INTERNAL_ERROR: -32603,

  // Custom MCP errors
  NOT_INITIALIZED: -32002,
  ALREADY_INITIALIZED: -32003,

  // Custom Bitburner errors
  FEATURE_NOT_AVAILABLE: -1001,
  INSUFFICIENT_FUNDS: -1002,
  INVALID_TARGET: -1003,
  ACTION_IN_PROGRESS: -1004,
} as const;

// MCP method names
export const MCPMethods = {
  INITIALIZE: "initialize",
  INITIALIZED: "notifications/initialized",
  TOOLS_LIST: "tools/list",
  TOOLS_CALL: "tools/call",
  RESOURCES_LIST: "resources/list",
  RESOURCES_READ: "resources/read",
  PROMPTS_LIST: "prompts/list",
  PROMPTS_GET: "prompts/get",
  PING: "ping",
} as const;
```

---

## 1.4 File: `src/AIAPI/MCPProtocol.ts`

```typescript
/**
 * JSON-RPC 2.0 Protocol Handler for MCP
 */

import {
  JSONRPCRequest,
  JSONRPCResponse,
  JSONRPCError,
  JSONRPCNotification,
} from "./types";
import { ErrorCodes } from "./constants";

export class MCPProtocol {
  /**
   * Parse a raw JSON string into a request or batch of requests
   */
  parseMessage(raw: string): JSONRPCRequest | JSONRPCRequest[] {
    // TODO: Implement JSON parsing
    // 1. Try to parse as JSON
    // 2. If it's an array, validate each element is a valid request
    // 3. If it's an object, validate it's a valid request
    // 4. Throw error with appropriate code if invalid

    try {
      const parsed = JSON.parse(raw);

      if (Array.isArray(parsed)) {
        // Batch request
        return parsed.map((item) => this.validateRequest(item));
      } else {
        // Single request
        return this.validateRequest(parsed);
      }
    } catch (e) {
      throw this.createError(ErrorCodes.PARSE_ERROR, "Parse error: invalid JSON");
    }
  }

  /**
   * Validate a parsed object is a valid JSON-RPC request
   */
  private validateRequest(obj: unknown): JSONRPCRequest {
    // TODO: Implement request validation
    // 1. Check obj is an object
    // 2. Check jsonrpc === "2.0"
    // 3. Check method is a string
    // 4. Check id exists and is string or number (for requests, not notifications)
    // 5. params is optional but must be object or array if present

    if (typeof obj !== "object" || obj === null) {
      throw this.createError(ErrorCodes.INVALID_REQUEST, "Invalid request: not an object");
    }

    const req = obj as Record<string, unknown>;

    if (req.jsonrpc !== "2.0") {
      throw this.createError(ErrorCodes.INVALID_REQUEST, "Invalid request: jsonrpc must be '2.0'");
    }

    if (typeof req.method !== "string") {
      throw this.createError(ErrorCodes.INVALID_REQUEST, "Invalid request: method must be a string");
    }

    // id is required for requests (optional for notifications)
    if (req.id !== undefined && typeof req.id !== "string" && typeof req.id !== "number") {
      throw this.createError(ErrorCodes.INVALID_REQUEST, "Invalid request: id must be string or number");
    }

    return {
      jsonrpc: "2.0",
      id: req.id as number | string,
      method: req.method as string,
      params: req.params,
    };
  }

  /**
   * Format a successful response
   */
  formatResponse(id: number | string, result: unknown): string {
    const response: JSONRPCResponse = {
      jsonrpc: "2.0",
      id,
      result,
    };
    return JSON.stringify(response);
  }

  /**
   * Format an error response
   */
  formatError(id: number | string | null, code: number, message: string, data?: unknown): string {
    const response: JSONRPCResponse = {
      jsonrpc: "2.0",
      id: id ?? 0,
      error: {
        code,
        message,
        data,
      },
    };
    return JSON.stringify(response);
  }

  /**
   * Format a notification (no id, no response expected)
   */
  formatNotification(method: string, params?: unknown): string {
    const notification: JSONRPCNotification = {
      jsonrpc: "2.0",
      method,
      params,
    };
    return JSON.stringify(notification);
  }

  /**
   * Create an error object
   */
  private createError(code: number, message: string): JSONRPCError {
    return { code, message };
  }
}
```

---

## 1.5 File: `src/AIAPI/MCPTools.ts`

```typescript
/**
 * MCP Tool Registry
 * Tools are registered here and exposed via tools/list
 */

import { MCPTool, RegisteredTool, ToolHandler, ToolCallResult } from "./types";

export class MCPToolRegistry {
  private tools = new Map<string, RegisteredTool>();

  /**
   * Register a tool with its handler
   */
  register(tool: MCPTool, handler: ToolHandler): void {
    this.tools.set(tool.name, {
      definition: tool,
      handler,
    });
  }

  /**
   * Get all registered tool definitions
   */
  list(): MCPTool[] {
    return Array.from(this.tools.values()).map((t) => t.definition);
  }

  /**
   * Check if a tool exists
   */
  has(name: string): boolean {
    return this.tools.has(name);
  }

  /**
   * Execute a tool by name
   */
  async call(name: string, args: Record<string, unknown>): Promise<ToolCallResult> {
    const tool = this.tools.get(name);

    if (!tool) {
      return {
        content: [{ type: "text", text: `Tool not found: ${name}` }],
        isError: true,
      };
    }

    try {
      const result = await tool.handler(args);
      return {
        content: [{
          type: "text",
          text: typeof result === "string" ? result : JSON.stringify(result, null, 2),
        }],
      };
    } catch (error) {
      return {
        content: [{
          type: "text",
          text: `Error executing ${name}: ${error instanceof Error ? error.message : String(error)}`,
        }],
        isError: true,
      };
    }
  }

  /**
   * Clear all registered tools
   */
  clear(): void {
    this.tools.clear();
  }
}

// Singleton instance
export const toolRegistry = new MCPToolRegistry();
```

---

## 1.6 File: `src/AIAPI/MCPResources.ts`

```typescript
/**
 * MCP Resource Registry
 * Resources are registered here and exposed via resources/list
 */

import { MCPResource, RegisteredResource, ResourceHandler, ResourceContent } from "./types";

export class MCPResourceRegistry {
  private resources = new Map<string, RegisteredResource>();

  /**
   * Register a resource with its handler
   */
  register(resource: MCPResource, handler: ResourceHandler): void {
    this.resources.set(resource.uri, {
      definition: resource,
      handler,
    });
  }

  /**
   * Get all registered resource definitions
   */
  list(): MCPResource[] {
    return Array.from(this.resources.values()).map((r) => r.definition);
  }

  /**
   * Check if a resource exists
   */
  has(uri: string): boolean {
    return this.resources.has(uri);
  }

  /**
   * Read a resource by URI
   */
  async read(uri: string): Promise<ResourceContent> {
    const resource = this.resources.get(uri);

    if (!resource) {
      throw new Error(`Resource not found: ${uri}`);
    }

    try {
      const result = await resource.handler();
      return {
        uri,
        mimeType: resource.definition.mimeType ?? "application/json",
        text: typeof result === "string" ? result : JSON.stringify(result, null, 2),
      };
    } catch (error) {
      throw new Error(`Error reading ${uri}: ${error instanceof Error ? error.message : String(error)}`);
    }
  }

  /**
   * Clear all registered resources
   */
  clear(): void {
    this.resources.clear();
  }
}

// Singleton instance
export const resourceRegistry = new MCPResourceRegistry();
```

---

## 1.7 File: `src/AIAPI/MCPServer.ts`

```typescript
/**
 * MCP Server Implementation
 * Handles MCP protocol messages and routes to appropriate handlers
 */

import { MCPProtocol } from "./MCPProtocol";
import { toolRegistry } from "./MCPTools";
import { resourceRegistry } from "./MCPResources";
import {
  JSONRPCRequest,
  InitializeParams,
  InitializeResult,
  ToolCallParams,
  ResourceReadParams,
  MCPServerCapabilities,
} from "./types";
import {
  MCP_PROTOCOL_VERSION,
  SERVER_NAME,
  SERVER_VERSION,
  ErrorCodes,
  MCPMethods,
} from "./constants";

export class MCPServer {
  private protocol: MCPProtocol;
  private initialized: boolean = false;
  private clientInfo: { name: string; version: string } | null = null;

  constructor() {
    this.protocol = new MCPProtocol();
  }

  /**
   * Handle an incoming JSON-RPC message string
   * Returns the response string to send back
   */
  async handleMessage(rawMessage: string): Promise<string> {
    try {
      const request = this.protocol.parseMessage(rawMessage);

      // Handle batch requests
      if (Array.isArray(request)) {
        const responses = await Promise.all(
          request.map((req) => this.handleSingleRequest(req))
        );
        return "[" + responses.join(",") + "]";
      }

      // Handle single request
      return await this.handleSingleRequest(request);
    } catch (error) {
      // Parse error or other top-level error
      const code = (error as any)?.code ?? ErrorCodes.INTERNAL_ERROR;
      const message = error instanceof Error ? error.message : "Unknown error";
      return this.protocol.formatError(null, code, message);
    }
  }

  /**
   * Handle a single parsed request
   */
  private async handleSingleRequest(request: JSONRPCRequest): Promise<string> {
    const { id, method, params } = request;

    try {
      // Route to appropriate handler
      let result: unknown;

      switch (method) {
        case MCPMethods.INITIALIZE:
          result = this.handleInitialize(params as InitializeParams);
          break;

        case MCPMethods.INITIALIZED:
          // Notification, no response needed but we return empty for consistency
          result = {};
          break;

        case MCPMethods.PING:
          result = {};
          break;

        case MCPMethods.TOOLS_LIST:
          result = this.handleToolsList();
          break;

        case MCPMethods.TOOLS_CALL:
          result = await this.handleToolsCall(params as ToolCallParams);
          break;

        case MCPMethods.RESOURCES_LIST:
          result = this.handleResourcesList();
          break;

        case MCPMethods.RESOURCES_READ:
          result = await this.handleResourcesRead(params as ResourceReadParams);
          break;

        case MCPMethods.PROMPTS_LIST:
          result = this.handlePromptsList();
          break;

        default:
          return this.protocol.formatError(
            id,
            ErrorCodes.METHOD_NOT_FOUND,
            `Method not found: ${method}`
          );
      }

      return this.protocol.formatResponse(id, result);
    } catch (error) {
      const message = error instanceof Error ? error.message : "Unknown error";
      return this.protocol.formatError(id, ErrorCodes.INTERNAL_ERROR, message);
    }
  }

  /**
   * Handle initialize request
   */
  private handleInitialize(params: InitializeParams): InitializeResult {
    // TODO: Implement initialization
    // 1. Check if already initialized (return error if so)
    // 2. Store client info
    // 3. Set initialized = true
    // 4. Return server capabilities

    if (this.initialized) {
      throw { code: ErrorCodes.ALREADY_INITIALIZED, message: "Server already initialized" };
    }

    this.clientInfo = params.clientInfo;
    this.initialized = true;

    const capabilities: MCPServerCapabilities = {
      tools: {
        listChanged: true,
      },
      resources: {
        subscribe: false,
        listChanged: true,
      },
      prompts: {
        listChanged: false,
      },
    };

    return {
      protocolVersion: MCP_PROTOCOL_VERSION,
      capabilities,
      serverInfo: {
        name: SERVER_NAME,
        version: SERVER_VERSION,
      },
    };
  }

  /**
   * Handle tools/list request
   */
  private handleToolsList(): { tools: unknown[] } {
    // TODO: Check if initialized, throw error if not
    this.ensureInitialized();

    return {
      tools: toolRegistry.list(),
    };
  }

  /**
   * Handle tools/call request
   */
  private async handleToolsCall(params: ToolCallParams): Promise<unknown> {
    // TODO: Implement tool execution
    // 1. Check if initialized
    // 2. Validate params.name exists
    // 3. Call toolRegistry.call()
    // 4. Return result

    this.ensureInitialized();

    if (!params?.name) {
      throw { code: ErrorCodes.INVALID_PARAMS, message: "Missing tool name" };
    }

    if (!toolRegistry.has(params.name)) {
      throw { code: ErrorCodes.INVALID_PARAMS, message: `Unknown tool: ${params.name}` };
    }

    return await toolRegistry.call(params.name, params.arguments ?? {});
  }

  /**
   * Handle resources/list request
   */
  private handleResourcesList(): { resources: unknown[] } {
    this.ensureInitialized();

    return {
      resources: resourceRegistry.list(),
    };
  }

  /**
   * Handle resources/read request
   */
  private async handleResourcesRead(params: ResourceReadParams): Promise<{ contents: unknown[] }> {
    // TODO: Implement resource reading
    // 1. Check if initialized
    // 2. Validate params.uri exists
    // 3. Call resourceRegistry.read()
    // 4. Return contents array

    this.ensureInitialized();

    if (!params?.uri) {
      throw { code: ErrorCodes.INVALID_PARAMS, message: "Missing resource URI" };
    }

    const content = await resourceRegistry.read(params.uri);

    return {
      contents: [content],
    };
  }

  /**
   * Handle prompts/list request
   */
  private handlePromptsList(): { prompts: unknown[] } {
    this.ensureInitialized();

    // No prompts in Phase 1
    return {
      prompts: [],
    };
  }

  /**
   * Ensure server is initialized, throw error if not
   */
  private ensureInitialized(): void {
    if (!this.initialized) {
      throw { code: ErrorCodes.NOT_INITIALIZED, message: "Server not initialized" };
    }
  }

  /**
   * Check if server is initialized
   */
  isInitialized(): boolean {
    return this.initialized;
  }

  /**
   * Reset server state (for testing)
   */
  reset(): void {
    this.initialized = false;
    this.clientInfo = null;
  }
}
```

---

## 1.8 File: `src/AIAPI/MCPTransport.ts`

```typescript
/**
 * HTTP Transport for MCP Server
 * Handles HTTP requests and forwards to MCPServer
 */

import * as http from "http";
import { MCPServer } from "./MCPServer";
import { DEFAULT_HOST, DEFAULT_PORT } from "./constants";

export class MCPHttpTransport {
  private server: http.Server | null = null;
  private mcpServer: MCPServer;
  private port: number;
  private host: string;

  constructor(mcpServer: MCPServer, port: number = DEFAULT_PORT, host: string = DEFAULT_HOST) {
    this.mcpServer = mcpServer;
    this.port = port;
    this.host = host;
  }

  /**
   * Start the HTTP server
   */
  start(): Promise<void> {
    return new Promise((resolve, reject) => {
      if (this.server) {
        reject(new Error("Server already running"));
        return;
      }

      this.server = http.createServer((req, res) => {
        this.handleRequest(req, res);
      });

      this.server.on("error", (error) => {
        console.error("[AIAPI] Server error:", error);
        reject(error);
      });

      this.server.listen(this.port, this.host, () => {
        console.log(`[AIAPI] MCP server listening on http://${this.host}:${this.port}/mcp`);
        resolve();
      });
    });
  }

  /**
   * Stop the HTTP server
   */
  stop(): Promise<void> {
    return new Promise((resolve) => {
      if (!this.server) {
        resolve();
        return;
      }

      this.server.close(() => {
        console.log("[AIAPI] MCP server stopped");
        this.server = null;
        resolve();
      });
    });
  }

  /**
   * Handle incoming HTTP request
   */
  private handleRequest(req: http.IncomingMessage, res: http.ServerResponse): void {
    // Set CORS headers
    this.setCorsHeaders(res);

    // Handle preflight
    if (req.method === "OPTIONS") {
      res.writeHead(204);
      res.end();
      return;
    }

    // Only accept POST to /mcp
    if (req.method !== "POST") {
      res.writeHead(405, { "Content-Type": "application/json" });
      res.end(JSON.stringify({ error: "Method not allowed" }));
      return;
    }

    if (req.url !== "/mcp" && req.url !== "/mcp/") {
      res.writeHead(404, { "Content-Type": "application/json" });
      res.end(JSON.stringify({ error: "Not found. Use POST /mcp" }));
      return;
    }

    // Collect request body
    let body = "";

    req.on("data", (chunk) => {
      body += chunk.toString();
    });

    req.on("end", async () => {
      try {
        // Process the message
        const response = await this.mcpServer.handleMessage(body);

        res.writeHead(200, { "Content-Type": "application/json" });
        res.end(response);
      } catch (error) {
        console.error("[AIAPI] Error handling request:", error);
        res.writeHead(500, { "Content-Type": "application/json" });
        res.end(JSON.stringify({
          jsonrpc: "2.0",
          id: null,
          error: {
            code: -32603,
            message: error instanceof Error ? error.message : "Internal error",
          },
        }));
      }
    });

    req.on("error", (error) => {
      console.error("[AIAPI] Request error:", error);
      res.writeHead(400, { "Content-Type": "application/json" });
      res.end(JSON.stringify({ error: "Bad request" }));
    });
  }

  /**
   * Set CORS headers for browser clients
   */
  private setCorsHeaders(res: http.ServerResponse): void {
    res.setHeader("Access-Control-Allow-Origin", "*");
    res.setHeader("Access-Control-Allow-Methods", "POST, OPTIONS");
    res.setHeader("Access-Control-Allow-Headers", "Content-Type");
    res.setHeader("Access-Control-Max-Age", "86400");
  }

  /**
   * Check if server is running
   */
  isRunning(): boolean {
    return this.server !== null;
  }

  /**
   * Get current port
   */
  getPort(): number {
    return this.port;
  }
}
```

---

## 1.9 File: `src/AIAPI/index.ts`

```typescript
/**
 * AI API Entry Point
 * Manages the lifecycle of the MCP server
 */

import { MCPServer } from "./MCPServer";
import { MCPHttpTransport } from "./MCPTransport";
import { toolRegistry } from "./MCPTools";
import { resourceRegistry } from "./MCPResources";
import { Settings } from "../Settings/Settings";

// Server instances
let mcpServer: MCPServer | null = null;
let mcpTransport: MCPHttpTransport | null = null;

/**
 * Start the AI API server
 */
export function startAIAPI(): void {
  if (mcpTransport?.isRunning()) {
    console.log("[AIAPI] Server already running");
    return;
  }

  // Create server instances
  mcpServer = new MCPServer();
  mcpTransport = new MCPHttpTransport(mcpServer, Settings.AIAPIPort);

  // Register initial tools and resources (empty for Phase 1)
  registerInitialTools();
  registerInitialResources();

  // Start the transport
  mcpTransport.start().catch((error) => {
    console.error("[AIAPI] Failed to start server:", error);
  });
}

/**
 * Stop the AI API server
 */
export function stopAIAPI(): void {
  if (!mcpTransport) {
    return;
  }

  mcpTransport.stop().then(() => {
    mcpServer = null;
    mcpTransport = null;
    toolRegistry.clear();
    resourceRegistry.clear();
  });
}

/**
 * Initialize AI API on game start (if enabled)
 */
export function initAIAPI(): void {
  if (Settings.AIAPIEnabled) {
    startAIAPI();
  }
}

/**
 * Check if AI API is running
 */
export function isAIAPIRunning(): boolean {
  return mcpTransport?.isRunning() ?? false;
}

/**
 * Get the current port
 */
export function getAIAPIPort(): number {
  return mcpTransport?.getPort() ?? Settings.AIAPIPort;
}

/**
 * Register initial tools (expanded in Phase 2)
 */
function registerInitialTools(): void {
  // Phase 1: No tools yet
  // Phase 2 will add: ns.hack, ns.grow, ns.getServer, etc.
}

/**
 * Register initial resources (expanded in Phase 2)
 */
function registerInitialResources(): void {
  // Phase 1: No resources yet
  // Phase 2 will add: bitburner://player, bitburner://servers, etc.
}

// Export types and registries for use by other modules
export { toolRegistry } from "./MCPTools";
export { resourceRegistry } from "./MCPResources";
export type { MCPTool, MCPResource, ToolHandler, ResourceHandler } from "./types";
```

---

# Section 2: Modifications to Existing Files

## 2.1 Add Settings

**File:** `src/Settings/Settings.ts`

Find the `defaultSettings` object and add these properties:

```typescript
// ADD these lines inside defaultSettings object:
AIAPIEnabled: false,
AIAPIPort: 9990,
```

Find the `Settings` interface/type and add:

```typescript
// ADD these properties to the Settings interface:
AIAPIEnabled: boolean;
AIAPIPort: number;
```

---

## 2.2 Add Settings UI

**File:** `src/GameOptions/ui/RemoteAPIPage.tsx`

Replace the entire file content OR add a new section. Here's what to add:

```tsx
// ADD these imports at the top:
import { startAIAPI, stopAIAPI, isAIAPIRunning, getAIAPIPort } from "../../AIAPI";

// ADD this component (can be in the same file or a new AIAPIPage.tsx):
export function AIAPISection(): React.ReactElement {
  const [running, setRunning] = useState(isAIAPIRunning());

  const handleToggle = (enabled: boolean): void => {
    Settings.AIAPIEnabled = enabled;
    if (enabled) {
      startAIAPI();
    } else {
      stopAIAPI();
    }
    setRunning(isAIAPIRunning());
  };

  const handlePortChange = (port: number): void => {
    if (port >= 1024 && port <= 65535) {
      Settings.AIAPIPort = port;
      // Restart if running
      if (running) {
        stopAIAPI();
        startAIAPI();
        setRunning(isAIAPIRunning());
      }
    }
  };

  return (
    <>
      <Typography variant="h5">AI Agent API (MCP)</Typography>

      <OptionSwitch
        checked={Settings.AIAPIEnabled}
        onChange={handleToggle}
        text="Enable AI API Server"
        tooltip="Allow AI agents like Claude Code to connect via MCP protocol"
      />

      <TextField
        label="Port"
        type="number"
        value={Settings.AIAPIPort}
        onChange={(e) => handlePortChange(parseInt(e.target.value, 10))}
        inputProps={{ min: 1024, max: 65535 }}
        disabled={!Settings.AIAPIEnabled}
        size="small"
        sx={{ width: 120, mt: 1 }}
      />

      <Typography variant="body2" sx={{ mt: 2, color: running ? "success.main" : "text.secondary" }}>
        Status: {running ? "Running" : "Stopped"}
      </Typography>

      {running && (
        <Typography variant="caption" sx={{ display: "block", mt: 1, fontFamily: "monospace" }}>
          Connect with: claude mcp add --transport http bitburner http://localhost:{getAIAPIPort()}/mcp
        </Typography>
      )}
    </>
  );
}
```

---

## 2.3 Initialize on Game Start

**File:** `src/engine.tsx` (or wherever the game initializes)

Find the initialization section and add:

```typescript
// ADD this import at the top:
import { initAIAPI } from "./AIAPI";

// ADD this call in the initialization function (e.g., in Engine.start() or similar):
initAIAPI();
```

---

## 2.4 Remove Legacy Remote File API

**DELETE the entire directory:** `src/RemoteFileAPI/`

**Find and remove all imports from RemoteFileAPI** in these likely files:
- `src/engine.tsx`
- `src/GameOptions/ui/RemoteAPIPage.tsx`
- `src/index.tsx`

Search for: `from "./RemoteFileAPI"` or `from "../RemoteFileAPI"`

---

# Section 3: Verification

## 3.1 Build the Project

```bash
cd C:\Users\chris\bitburner-cli\bitburner-src
npm run build
```

Should complete without errors.

---

## 3.2 Start the Game

Launch Bitburner (electron or web). Go to Options → Remote API (or wherever the settings are).

1. Enable "AI API Server"
2. Verify port is 9990
3. Check status shows "Running"

---

## 3.3 Test with curl

```bash
# Test initialize
curl -X POST http://localhost:9990/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```

**Expected response:**
```json
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{"listChanged":true},"resources":{"subscribe":false,"listChanged":true},"prompts":{"listChanged":false}},"serverInfo":{"name":"bitburner","version":"1.0.0"}}}
```

```bash
# Test tools/list
curl -X POST http://localhost:9990/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

**Expected response:**
```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[]}}
```

---

## 3.4 Test with Claude Code

```bash
# Add the server
claude mcp add --transport http bitburner http://localhost:9990/mcp

# Verify it's added
claude mcp list
```

Then start Claude Code and run:
```
/mcp
```

Should show `bitburner` as connected.

---

# Section 4: Troubleshooting

## Common Issues

### "Connection refused"
- Check the game is running
- Check AI API is enabled in settings
- Check port is correct (default 9990)
- Check no firewall blocking

### "Method not found"
- Server is running but method name is wrong
- Check spelling of method names

### Build errors
- Check all imports are correct
- Check Settings properties are added
- Check no duplicate exports

### "Server already initialized"
- This is normal if you send initialize twice
- The server only accepts one initialize per connection

---

# Section 5: What's Next (Phase 2 Preview)

After Phase 1 is complete, Phase 2 will add:

1. **Tools** in `registerInitialTools()`:
   - `ns.hack`, `ns.grow`, `ns.weaken`
   - `ns.scan`, `ns.getServer`
   - `ns.run`, `ns.kill`, `ns.ps`
   - etc.

2. **Resources** in `registerInitialResources()`:
   - `bitburner://player`
   - `bitburner://servers`
   - `bitburner://scripts/running`
   - etc.

3. **Event System** for real-time notifications

The architecture is ready - Phase 2 just fills in the handlers.
