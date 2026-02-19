# Bitburner Codebase Structure Research

## Overview

The Bitburner codebase is a TypeScript + React web application that can run as an Electron desktop app.

---

## Technology Stack

| Category | Technology |
|----------|-----------|
| **Language** | TypeScript 5.9.3 |
| **Frontend** | React 17.0.2 |
| **UI Library** | Material-UI (MUI) v5 |
| **Desktop** | Electron 38.4.0 |
| **Build Tool** | Webpack 5 |
| **Transpiler** | Babel 7.26, SWC 1.12 |
| **Code Editor** | Monaco Editor v0.55 |
| **Testing** | Jest |
| **Linting** | ESLint 8.52 |

---

## Directory Structure

```
bitburner-src/
├── src/                           # Main source code (10MB)
│   ├── Achievements/              # Achievement system
│   ├── Augmentation/              # Augmentation mechanics
│   ├── BitNode/                   # BitNode system
│   ├── Bladeburner/               # Bladeburner faction content
│   ├── Casino/                    # Casino mini-game (UI only)
│   ├── CodingContract/            # Coding contract system
│   ├── Company/                   # Company employment
│   ├── Corporation/               # Corporation mechanics
│   ├── Crime/                     # Crime system
│   ├── DarkNet/                   # DarkNet/DarkWeb
│   ├── DevMenu/                   # Developer menu
│   ├── Faction/                   # Faction system
│   ├── GameOptions/               # Game settings & options
│   ├── Gang/                      # Gang management
│   ├── Go/                        # Go mini-game (IPvGO)
│   ├── Hacking/                   # Hacking mechanics
│   ├── Hacknet/                   # Hacknet system
│   ├── Locations/                 # Game locations
│   ├── Netscript/                 # Netscript engine core
│   ├── NetscriptFunctions/        # Individual API implementations
│   ├── Programs/                  # Executable programs
│   ├── RemoteFileAPI/             # Remote API implementation ★
│   ├── ScriptEditor/              # Script editor UI
│   ├── Server/                    # Server data structures
│   ├── Settings/                  # Game settings
│   ├── Sleeve/                    # Sleeve system
│   ├── StockMarket/               # Stock trading
│   ├── Terminal/                  # Terminal UI/functionality
│   └── ui/                        # React components
├── electron/                      # Electron main process
├── dist/                          # Build output
├── test/                          # Test files
└── tools/                         # Build tools
```

---

## Key File Locations

### Remote API Implementation
**Directory:** `src/RemoteFileAPI/`

| File | Size | Purpose |
|------|------|---------|
| `RemoteFileAPI.ts` | 612B | Main entry point |
| `Remote.ts` | 4KB | WebSocket connection handler |
| `MessageHandlers.ts` | 9KB | Request handlers |
| `MessageDefinitions.ts` | 2.4KB | Message type definitions |

### Netscript Engine
**Directory:** `src/Netscript/`

| File | Size | Purpose |
|------|------|---------|
| `APIWrapper.ts` | 5.3KB | Wraps API calls with validation |
| `NetscriptHelpers.tsx` | 34KB | Helper functions |
| `RamCostGenerator.ts` | 25KB | RAM cost calculations |
| `WorkerScript.ts` | 4.8KB | Script execution context |

### API Function Implementations
**Directory:** `src/NetscriptFunctions/`

| File | Size | Purpose |
|------|------|---------|
| `Singularity.ts` | 48KB | Automation API (largest) |
| `Corporation.ts` | 40KB | Business operations |
| `Darknet.ts` | 28KB | Hacking tools API |
| `Formulas.ts` | 21KB | Mathematical formulas |
| `Gang.ts` | - | Gang API |
| `Hacknet.ts` | - | Hacknet API |
| `Go.ts` | - | Go game API |
| `Sleeve.ts` | - | Sleeve API |
| `Bladeburner.ts` | - | Bladeburner API |
| `Cloud.ts` | - | Purchased servers API |
| `StockMarket.ts` | - | Stock market API |
| `UserInterface.ts` | - | UI control API |

### Type Definitions
**File:** `src/ScriptEditor/NetscriptDefinitions.d.ts`
- Size: 371KB (11,110 lines)
- Contains all Netscript API type definitions
- Served to clients via `getDefinitionFile` endpoint

---

## Current Remote API Architecture

### Protocol
- **Type:** JSON-RPC 2.0
- **Transport:** WebSocket (ws:// or wss://)

### Message Format
```typescript
interface RFAMessage {
  jsonrpc: "2.0";
  method?: string;        // Request method name
  params?: FileDescription; // Request parameters
  result?: ResultType;    // Response data
  error?: string;         // Error message
  id?: number;           // Request/response correlation
}
```

### Current Endpoints (10 total)
```typescript
RFARequestHandler = {
  pushFile,           // Write file to server
  getFile,            // Read file from server
  getFileMetadata,    // Get file timestamps
  deleteFile,         // Remove file
  getFileNames,       // List files on server
  getAllFiles,        // Get all files with content
  getAllFileMetadata, // Get metadata for all files
  calculateRam,       // Calculate script RAM
  getDefinitionFile,  // Get NetscriptDefinitions.d.ts
  getSaveFile,        // Export save data
  getAllServers       // List all game servers
}
```

### Settings (in `src/Settings/Settings.ts`)
```typescript
RemoteFileApiAddress        // Hostname/IP (default: "localhost")
RemoteFileApiPort          // Port number (1-65535, default: 0)
UseWssForRemoteFileApi     // Use secure WebSocket
RemoteFileApiReconnectionDelay  // Auto-reconnect delay in seconds
```

---

## Event System

The game uses a simple EventEmitter pattern:

**File:** `src/utils/EventEmitter.ts`
```typescript
class EventEmitter<T extends any[]> {
  subscribe(s: (...args: [...T]) => void): () => void
  emit(...args: [...T]): void
  hasSubscribers(): boolean
}
```

**UI Events:** `src/ui/UIEventEmitter.ts`
```typescript
enum UIEventType {
  MainUILoaded,
}
export const UIEventEmitter = new EventEmitter<UIEventType[]>();
```

**Note:** Events are NOT exposed via any API - internal use only.

---

## Player & Server State

### Player Object (`@player`)
- Central player state singleton
- Contains: money, skills, exp, multipliers, jobs, factions, etc.

### Server Management
- `GetServer(hostname)` - Get server by name
- `GetAllServers()` - Get all servers
- Servers contain: scripts, textFiles, RAM, security, money

---

## Build System

### TypeScript Config (`tsconfig.json`)
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@player": ["src/Player"],
      "@enums": ["src/Enums"],
      "@nsdefs": ["src/ScriptEditor/NetscriptDefinitions"]
    },
    "jsx": "react",
    "target": "ESNext",
    "strict": true
  }
}
```

### Webpack Config
- Entry: `./src/index.tsx`
- Output: `dist/` directory
- Dev server: Port 8000
- Monaco Editor integration

---

## Key Integration Points for AI Agent

### 1. Remote API Extension
Add new handlers to `MessageHandlers.ts`:
```typescript
RFARequestHandler.newMethod = function(msg: RFAMessage): RFAMessage {
  // Validate params
  // Execute game logic
  return new RFAMessage({ result: data, id: msg.id });
}
```

### 2. Accessing Game State
```typescript
import { Player } from "@player";          // Player state
import { GetServer } from "../Server/AllServers"; // Server access
import { saveObject } from "../SaveObject"; // Save system
```

### 3. Calling NS Functions
The actual NS functions are in `src/NetscriptFunctions.ts` (61KB) and the namespaced files in `src/NetscriptFunctions/`. These need WorkerScript context.

### 4. Adding Event Subscriptions
Would need to:
1. Create subscription manager
2. Track WebSocket connections
3. Emit events when game state changes
4. Push notifications to subscribed clients

---

## Considerations for Fork

1. **Maintain compatibility** - Keep existing Remote API working
2. **Namespace new endpoints** - Use `ns.` prefix pattern
3. **Add authentication** - Optional API keys
4. **Handle async operations** - Many NS functions return Promises
5. **Event system** - Build WebSocket push notifications
6. **Rate limiting** - Prevent abuse
7. **Documentation generation** - Auto-generate from types
