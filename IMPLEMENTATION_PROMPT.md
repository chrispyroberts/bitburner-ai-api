# Bitburner AI Agent API - Implementation Prompt

## Context

You are implementing an MCP (Model Context Protocol) server for the Bitburner game that allows Claude Code to autonomously play the game. This replaces the existing Remote File API with a comprehensive 505+ endpoint API.

**Project Location:** `C:\Users\chris\bitburner-cli\bitburner-src\`

**Key Documents:**
- Implementation Package (Phase 1 code): `.sop/planning/implementation/PHASE1_IMPLEMENTATION_PACKAGE.md`
- Architecture Design: `.sop/planning/design/architecture.md`
- Full Task Breakdowns: `.sop/planning/implementation/phase*.md`
- API Audit (original requirements): `API_audit.md`

**Technology Stack:**
- TypeScript 5.9.3
- React 17.0.2
- Electron 38.4.0
- Webpack 5

---

## Critical Rules

1. **Test after EVERY component** - Do not proceed until tests pass
2. **Read before modifying** - Always read existing files before editing
3. **Preserve game functionality** - The game must still work normally
4. **Use existing patterns** - Match the codebase's coding style
5. **Check imports** - Verify all imports resolve correctly

---

## Phase 1: MCP Server Foundation

### Objective
Create a working MCP server that Claude Code can connect to.

### Pre-Implementation
- [ ] Read the implementation package: `.sop/planning/implementation/PHASE1_IMPLEMENTATION_PACKAGE.md`
- [ ] Verify project builds: `cd bitburner-src && npm run build`
- [ ] Understand existing Remote API: Read `src/RemoteFileAPI/MessageHandlers.ts`

### 1.1 Create Directory Structure
- [ ] Create `src/AIAPI/` directory
- [ ] Create empty files: `index.ts`, `types.ts`, `constants.ts`, `MCPProtocol.ts`, `MCPServer.ts`, `MCPTransport.ts`, `MCPTools.ts`, `MCPResources.ts`

**Verify:** `ls src/AIAPI/` shows all 8 files

### 1.2 Implement Type Definitions
- [ ] Copy `types.ts` content from implementation package
- [ ] Verify no TypeScript errors: `npx tsc --noEmit src/AIAPI/types.ts`

**Verify:** File compiles without errors

### 1.3 Implement Constants
- [ ] Copy `constants.ts` content from implementation package
- [ ] Verify no TypeScript errors

**Verify:** File compiles without errors

### 1.4 Implement Protocol Handler
- [ ] Copy `MCPProtocol.ts` content from implementation package
- [ ] Complete any TODO sections
- [ ] Write test:
```typescript
// Test in a scratch file or console
const protocol = new MCPProtocol();
const parsed = protocol.parseMessage('{"jsonrpc":"2.0","id":1,"method":"test","params":{}}');
console.assert(parsed.method === "test", "Parse failed");
console.log("MCPProtocol: PASS");
```

**Verify:** Parse and format methods work correctly

### 1.5 Implement Tool Registry
- [ ] Copy `MCPTools.ts` content from implementation package
- [ ] Test registration and listing:
```typescript
toolRegistry.register({
  name: "test.echo",
  description: "Test tool",
  inputSchema: { type: "object", properties: { msg: { type: "string" } } }
}, (args) => args.msg);

console.assert(toolRegistry.list().length === 1, "Registration failed");
console.assert(toolRegistry.has("test.echo"), "Has check failed");
toolRegistry.clear();
console.log("MCPTools: PASS");
```

**Verify:** Tools can be registered, listed, and called

### 1.6 Implement Resource Registry
- [ ] Copy `MCPResources.ts` content from implementation package
- [ ] Test registration and reading:
```typescript
resourceRegistry.register({
  uri: "test://hello",
  name: "Test Resource",
  mimeType: "text/plain"
}, () => "Hello World");

console.assert(resourceRegistry.list().length === 1, "Registration failed");
const content = await resourceRegistry.read("test://hello");
console.assert(content.text === "Hello World", "Read failed");
resourceRegistry.clear();
console.log("MCPResources: PASS");
```

**Verify:** Resources can be registered, listed, and read

### 1.7 Implement MCP Server
- [ ] Copy `MCPServer.ts` content from implementation package
- [ ] Complete any TODO sections
- [ ] Test full request/response cycle:
```typescript
const server = new MCPServer();

// Test initialize
let response = await server.handleMessage(JSON.stringify({
  jsonrpc: "2.0",
  id: 1,
  method: "initialize",
  params: {
    protocolVersion: "2024-11-05",
    capabilities: {},
    clientInfo: { name: "test", version: "1.0" }
  }
}));
let parsed = JSON.parse(response);
console.assert(parsed.result.serverInfo.name === "bitburner", "Initialize failed");

// Test tools/list
response = await server.handleMessage(JSON.stringify({
  jsonrpc: "2.0",
  id: 2,
  method: "tools/list",
  params: {}
}));
parsed = JSON.parse(response);
console.assert(Array.isArray(parsed.result.tools), "Tools list failed");

console.log("MCPServer: PASS");
```

**Verify:** Server handles initialize, tools/list, resources/list

### 1.8 Implement HTTP Transport
- [ ] Copy `MCPTransport.ts` content from implementation package
- [ ] Test server starts and stops:
```typescript
const server = new MCPServer();
const transport = new MCPHttpTransport(server, 19990); // Use test port
await transport.start();
console.assert(transport.isRunning(), "Start failed");
await transport.stop();
console.assert(!transport.isRunning(), "Stop failed");
console.log("MCPTransport: PASS");
```

**Verify:** HTTP server starts on port, accepts connections, stops cleanly

### 1.9 Implement Entry Point
- [ ] Copy `index.ts` content from implementation package
- [ ] Verify exports are correct

**Verify:** `import { startAIAPI, stopAIAPI } from "./AIAPI"` works

### 1.10 Add Settings
- [ ] Read `src/Settings/Settings.ts`
- [ ] Add `AIAPIEnabled: boolean` and `AIAPIPort: number` to Settings
- [ ] Add defaults: `AIAPIEnabled: false`, `AIAPIPort: 9990`

**Verify:** `Settings.AIAPIEnabled` and `Settings.AIAPIPort` are accessible

### 1.11 Add Settings UI
- [ ] Read `src/GameOptions/ui/RemoteAPIPage.tsx`
- [ ] Add AI API settings section with toggle and port input
- [ ] Wire toggle to `startAIAPI()` / `stopAIAPI()`

**Verify:** Settings page shows AI API controls

### 1.12 Initialize on Game Start
- [ ] Find game initialization in `src/engine.tsx` or `src/index.tsx`
- [ ] Add `import { initAIAPI } from "./AIAPI"`
- [ ] Call `initAIAPI()` during startup

**Verify:** Server auto-starts if `AIAPIEnabled` is true

### 1.13 Remove Legacy Remote File API
- [ ] Search for all imports from `RemoteFileAPI`
- [ ] Remove or comment out those imports
- [ ] Delete `src/RemoteFileAPI/` directory (or rename to `RemoteFileAPI.bak/`)
- [ ] Remove old settings (`RemoteFileApiPort`, `RemoteFileApiAddress`, etc.)

**Verify:** Build succeeds without RemoteFileAPI

### 1.14 Full Integration Test
- [ ] Build project: `npm run build`
- [ ] Start game (electron or web)
- [ ] Enable AI API in settings
- [ ] Test with curl:
```bash
curl -X POST http://localhost:9990/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```
- [ ] Verify response contains `serverInfo.name: "bitburner"`

**Verify:** Claude Code can connect: `claude mcp add --transport http bitburner http://localhost:9990/mcp`

### Phase 1 Complete Criteria
- [ ] MCP server starts when enabled
- [ ] Server responds to initialize, tools/list, resources/list
- [ ] Claude Code shows "bitburner" in `/mcp` output
- [ ] Game still functions normally
- [ ] Build has no errors

---

## Phase 2: Core APIs + Event System

### Objective
Implement ~100 core gameplay tools, resources, and real-time events.

### 2.1 Create NS Bridge
- [ ] Create `src/AIAPI/NSBridge.ts`
- [ ] Implement function to call NS functions without WorkerScript:
```typescript
export class NSBridge {
  execute<T>(fnPath: string, args: unknown[]): T | Promise<T> {
    // Map fnPath to actual function
    // Handle sync vs async
    // Return result
  }
}
```
- [ ] Test with simple function:
```typescript
const bridge = new NSBridge();
const hostname = bridge.execute("getHostname", []);
console.assert(typeof hostname === "string", "getHostname failed");
console.log("NSBridge basic: PASS");
```

**Verify:** Can call at least one NS function via bridge

### 2.2 Player State Tools (9 tools)
Create `src/AIAPI/tools/PlayerTools.ts`:

- [ ] `ns.getPlayer` - Return Player object
- [ ] `ns.getMoney` - Return `Player.money`
- [ ] `ns.getHackingLevel` - Return `Player.skills.hacking`
- [ ] `ns.getHackingMultipliers` - Return hacking mults
- [ ] `ns.getHacknetMultipliers` - Return hacknet mults
- [ ] `ns.getBitNodeMultipliers` - Return BitNode mults
- [ ] `ns.getResetInfo` - Return reset info
- [ ] `ns.getMoneySources` - Return money sources
- [ ] `ns.getFavorToDonate` - Return favor threshold

**Test each tool:**
```typescript
const result = await toolRegistry.call("ns.getPlayer", {});
console.assert(!result.isError, "ns.getPlayer failed");
console.assert(result.content[0].text.includes("money"), "Missing money field");
```

**Verify:** All 9 tools return correct data

### 2.3 Server Tools (20 tools)
Create `src/AIAPI/tools/ServerTools.ts`:

- [ ] `ns.scan` - Return connected servers
- [ ] `ns.getServer` - Return server object
- [ ] `ns.getServerMoneyAvailable` - Return money
- [ ] `ns.getServerMaxMoney` - Return max money
- [ ] `ns.getServerGrowth` - Return growth
- [ ] `ns.getServerSecurityLevel` - Return security
- [ ] `ns.getServerMinSecurityLevel` - Return min security
- [ ] `ns.getServerMaxRam` - Return max RAM
- [ ] `ns.getServerUsedRam` - Return used RAM
- [ ] `ns.getServerRequiredHackingLevel` - Return required level
- [ ] `ns.getServerNumPortsRequired` - Return ports required
- [ ] `ns.hasRootAccess` - Return boolean
- [ ] `ns.serverExists` - Return boolean
- [ ] `ns.nuke` - Execute NUKE
- [ ] `ns.brutessh` - Execute BruteSSH
- [ ] `ns.ftpcrack` - Execute FTPCrack
- [ ] `ns.relaysmtp` - Execute relaySMTP
- [ ] `ns.httpworm` - Execute HTTPWorm
- [ ] `ns.sqlinject` - Execute SQLInject
- [ ] `ns.hasTorRouter` - Return boolean

**Test each tool with known server:**
```typescript
const result = await toolRegistry.call("ns.getServer", { host: "home" });
console.assert(!result.isError, "ns.getServer failed");
```

**Verify:** All 20 tools work with valid inputs

### 2.4 Hacking Tools (13 tools)
Create `src/AIAPI/tools/HackingTools.ts`:

- [ ] `ns.hack` - Async, steal money (COMPLEX - see note)
- [ ] `ns.grow` - Async, grow money (COMPLEX)
- [ ] `ns.weaken` - Async, reduce security (COMPLEX)
- [ ] `ns.hackAnalyze` - Return hack percent
- [ ] `ns.hackAnalyzeThreads` - Return threads needed
- [ ] `ns.hackAnalyzeSecurity` - Return security increase
- [ ] `ns.hackAnalyzeChance` - Return success chance
- [ ] `ns.growthAnalyze` - Return threads for growth
- [ ] `ns.growthAnalyzeSecurity` - Return security increase
- [ ] `ns.weakenAnalyze` - Return security decrease
- [ ] `ns.getHackTime` - Return milliseconds
- [ ] `ns.getGrowTime` - Return milliseconds
- [ ] `ns.getWeakenTime` - Return milliseconds

**Note on async operations (hack/grow/weaken):**
These are the most complex. Options:
1. Call the calculation functions but skip the actual delay
2. Implement simplified versions that apply effects immediately
3. Create async operation tracking system

**Test analysis functions first:**
```typescript
const result = await toolRegistry.call("ns.hackAnalyze", { host: "n00dles" });
console.assert(!result.isError && parseFloat(result.content[0].text) > 0, "hackAnalyze failed");
```

**Verify:** Analysis functions work; hack/grow/weaken at least don't crash

### 2.5 Script Tools (12 tools)
Create `src/AIAPI/tools/ScriptTools.ts`:

- [ ] `ns.run` - Run script on current server
- [ ] `ns.exec` - Run script on any server
- [ ] `ns.kill` - Kill script by PID or name
- [ ] `ns.killall` - Kill all scripts on server
- [ ] `ns.isRunning` - Check if script running
- [ ] `ns.scriptRunning` - Check any instance
- [ ] `ns.scriptKill` - Kill all instances
- [ ] `ns.getScriptRam` - Get RAM cost
- [ ] `ns.getRunningScript` - Get script info
- [ ] `ns.getScriptLogs` - Get logs
- [ ] `ns.getRecentScripts` - Get killed scripts
- [ ] `ns.ps` - List running scripts

**Test with existing script:**
```typescript
const result = await toolRegistry.call("ns.ps", { host: "home" });
console.assert(!result.isError, "ns.ps failed");
```

**Verify:** Can list, run, and kill scripts

### 2.6 File Tools (10 tools)
Create `src/AIAPI/tools/FileTools.ts`:

- [ ] `ns.read` - Read file content
- [ ] `ns.write` - Write file content
- [ ] `ns.clear` - Clear file
- [ ] `ns.rm` - Delete file
- [ ] `ns.mv` - Move/rename file
- [ ] `ns.scp` - Copy between servers
- [ ] `ns.ls` - List files
- [ ] `ns.fileExists` - Check existence
- [ ] `ns.getFileMetadata` - Get timestamps
- [ ] `ns.wget` - Download from URL

**Test:**
```typescript
await toolRegistry.call("ns.write", { filename: "test.txt", data: "hello", mode: "w" });
const result = await toolRegistry.call("ns.read", { filename: "test.txt" });
console.assert(result.content[0].text.includes("hello"), "read/write failed");
await toolRegistry.call("ns.rm", { name: "test.txt" });
```

**Verify:** Can create, read, and delete files

### 2.7 Terminal Tools (5 core tools)
Create `src/AIAPI/tools/TerminalTools.ts`:

- [ ] `ns.tprint` - Print to terminal
- [ ] `ns.tprintRaw` - Print raw HTML
- [ ] `ns.clearTerminal` - Clear terminal
- [ ] `ns.getTerminalInput` - Get current input (if possible)
- [ ] `ns.terminal.exec` - Execute command string

**Test:**
```typescript
await toolRegistry.call("ns.tprint", { message: "Test from API" });
// Visually verify in game terminal
```

**Verify:** Can print to terminal

### 2.8 Register All Tools
- [ ] Update `src/AIAPI/index.ts` `registerInitialTools()` function
- [ ] Import and register all tool modules
- [ ] Verify tool count:
```typescript
console.log(`Registered ${toolRegistry.list().length} tools`);
// Should be ~70-80 tools
```

**Verify:** `tools/list` returns all registered tools

### 2.9 Player Resources
Update `src/AIAPI/index.ts` `registerInitialResources()`:

- [ ] `bitburner://player` - Full player state
- [ ] `bitburner://player/money` - Current money
- [ ] `bitburner://player/skills` - All skills
- [ ] `bitburner://player/factions` - Faction memberships

**Test:**
```typescript
const result = await resourceRegistry.read("bitburner://player");
console.assert(result.text.includes("money"), "player resource failed");
```

**Verify:** Resources return correct JSON

### 2.10 Server Resources
- [ ] `bitburner://servers` - All servers list
- [ ] `bitburner://servers/home` - Specific server (parameterized)
- [ ] `bitburner://servers/owned` - Player-owned servers

**Verify:** Can list and read server data

### 2.11 Script Resources
- [ ] `bitburner://scripts/running` - All running scripts
- [ ] `bitburner://terminal/history` - Terminal output

**Verify:** Resources work correctly

### 2.12 Event System Foundation
Create `src/AIAPI/events/`:

- [ ] Create `EventTypes.ts` with event enum
- [ ] Create `GameEventEmitter.ts` with singleton emitter
- [ ] Create `SubscriptionManager.ts` for tracking subscriptions

**Test:**
```typescript
const subId = subscriptionManager.subscribe("client1", [GameEvent.MONEY_CHANGED]);
console.assert(subId.length > 0, "Subscribe failed");
subscriptionManager.unsubscribe(subId);
```

**Verify:** Can subscribe and unsubscribe

### 2.13 Hook Events into Game
Find and modify these locations to emit events:

- [ ] Money changes: Find where `Player.money` is modified
- [ ] Script lifecycle: `src/Netscript/WorkerScript.ts`
- [ ] Server rooted: Find nuke success location

**Test by triggering action and checking event fires**

**Verify:** At least one event type works end-to-end

### 2.14 Add MCP Subscribe Methods
- [ ] Add `subscribe` method handler to MCPServer
- [ ] Add `unsubscribe` method handler
- [ ] Return subscription IDs

**Verify:** Can subscribe via MCP protocol

### Phase 2 Complete Criteria
- [ ] 70+ tools registered and working
- [ ] All resources return valid data
- [ ] At least basic events work
- [ ] Claude Code can read game state
- [ ] Claude Code can execute basic actions

---

## Phase 3: Automation APIs

### Objective
Add Singularity, Hacknet, and Stock Market APIs.

### 3.1 Singularity Tools (~50 tools)
Create `src/AIAPI/tools/SingularityTools.ts`:

- [ ] University/Gym: `universityCourse`, `gymWorkout`
- [ ] Travel: `travelToCity`, `purchaseTor`, `purchaseProgram`
- [ ] Work: `isBusy`, `stopAction`, `workForCompany`, `workForFaction`
- [ ] Companies: `getCompanyRep`, `getCompanyFavor`, `applyToCompany`, `quitJob`
- [ ] Factions: `checkFactionInvitations`, `joinFaction`, `getFactionRep`, `donateToFaction`
- [ ] Augmentations: `getAugmentationPrice`, `purchaseAugmentation`, `installAugmentations`
- [ ] Programs: `createProgram`, `getOwnedPrograms`
- [ ] Home: `upgradeHomeRam`, `upgradeHomeCores`
- [ ] Crimes: `commitCrime`, `getCrimeChance`, `getCrimeStats`
- [ ] Other: `getCurrentWork`, `softReset`

**Test key functions:**
```typescript
const busy = await toolRegistry.call("ns.singularity.isBusy", {});
console.assert(!busy.isError, "isBusy failed");
```

**Verify:** Core singularity functions work

### 3.2 Hacknet Tools (~22 tools)
Create `src/AIAPI/tools/HacknetTools.ts`:

- [ ] Node management: `numNodes`, `purchaseNode`, `getNodeStats`
- [ ] Upgrades: `upgradeLevel`, `upgradeRam`, `upgradeCore`, `upgradeCache`
- [ ] Costs: `getLevelUpgradeCost`, `getRamUpgradeCost`, etc.
- [ ] Hashes: `numHashes`, `spendHashes`, `getHashUpgrades`

**Verify:** Can read hacknet state and perform upgrades

### 3.3 Stock Market Tools (~30 tools)
Create `src/AIAPI/tools/StockTools.ts`:

- [ ] Access: `hasWSEAccount`, `hasTIXAPIAccess`, `has4SData`
- [ ] Info: `getSymbols`, `getPrice`, `getPosition`, `getForecast`
- [ ] Trading: `buyStock`, `sellStock`, `buyShort`, `sellShort`
- [ ] Orders: `placeOrder`, `cancelOrder`, `getOrders`
- [ ] Purchase: `purchaseWseAccount`, `purchaseTixApi`

**Verify:** Can read stock data and execute trades (if player has access)

### 3.4 Automation Resources
- [ ] `bitburner://hacknet` - Hacknet state
- [ ] `bitburner://stocks` - Stock market data
- [ ] `bitburner://work` - Current work info

**Verify:** Resources return correct data

### Phase 3 Complete Criteria
- [ ] ~100 additional tools registered
- [ ] Singularity automation works
- [ ] Hacknet management works
- [ ] Stock trading works (with access)

---

## Phase 4: Advanced Mechanics

### Objective
Add Gang, Bladeburner, Corporation, and Sleeve APIs.

### 4.1 Gang Tools (~26 tools)
Create `src/AIAPI/tools/GangTools.ts`:

- [ ] Core: `inGang`, `createGang`, `getGangInformation`
- [ ] Members: `getMemberNames`, `recruitMember`, `setMemberTask`, `ascendMember`
- [ ] Equipment: `purchaseEquipment`, `getEquipmentCost`
- [ ] Territory: `setTerritoryWarfare`, `getChanceToWinClash`

**Verify:** Gang functions work (if player has gang)

### 4.2 Bladeburner Tools (~41 tools)
Create `src/AIAPI/tools/BladeburnerTools.ts`:

- [ ] Core: `inBladeburner`, `joinBladeburnerDivision`, `getRank`
- [ ] Skills: `getSkillLevel`, `upgradeSkill`, `getSkillPoints`
- [ ] Actions: `startAction`, `stopBladeburnerAction`, `getCurrentAction`
- [ ] Cities: `getCity`, `switchCity`, `getCityChaos`

**Verify:** Bladeburner functions work (if player has access)

### 4.3 Corporation Tools (~66 tools)
Create `src/AIAPI/tools/CorporationTools.ts`:

- [ ] Core: `hasCorporation`, `createCorporation`, `getCorporation`
- [ ] Divisions: `expandIndustry`, `getDivision`
- [ ] Employees: `hireEmployee`, `setAutoJobAssignment`
- [ ] Products: `makeProduct`, `sellProduct`, `sellMaterial`
- [ ] Warehouse: `purchaseWarehouse`, `upgradeWarehouse`

**Verify:** Corporation functions work (if player has corp)

### 4.4 Sleeve Tools (~22 tools)
Create `src/AIAPI/tools/SleeveTools.ts`:

- [ ] Core: `getNumSleeves`, `getSleeve`, `getTask`
- [ ] Tasks: `setToShockRecovery`, `setToSynchronize`, `setToCommitCrime`
- [ ] Work: `setToCompanyWork`, `setToFactionWork`
- [ ] Augs: `getSleeveAugmentations`, `purchaseSleeveAug`

**Verify:** Sleeve functions work (if player has sleeves)

### Phase 4 Complete Criteria
- [ ] ~155 additional tools registered
- [ ] Gang management works
- [ ] Bladeburner works
- [ ] Corporation works
- [ ] Sleeve management works

---

## Phase 5: Miscellaneous

### Objective
Add remaining game systems and utilities.

### 5.1 Coding Contracts (~11 tools)
- [ ] `attempt`, `getContractType`, `getData`, `getDescription`, `getNumTriesRemaining`

### 5.2 Grafting (~6 tools)
- [ ] `graftAugmentation`, `getGraftTime`, `getGraftableAugmentations`

### 5.3 Go/IPvGO (~15 tools)
- [ ] `makeMove`, `passTurn`, `getBoardState`, `getCurrentPlayer`
- [ ] Analysis functions

### 5.4 Stanek's Gift (~11 tools)
- [ ] `chargeFragment`, `placeFragment`, `removeFragment`, `activeFragments`

### 5.5 Infiltration (~2 tools)
- [ ] `getInfiltrations`, `getPossibleLocations`

### 5.6 Formulas (~55 tools)
- [ ] `formulas.reputation.*`
- [ ] `formulas.skills.*`
- [ ] `formulas.hacking.*`
- [ ] `formulas.hacknetNodes.*`
- [ ] `formulas.gang.*`
- [ ] `formulas.work.*`

### 5.7 UI Functions (~15 tools)
- [ ] `ui.openTail`, `ui.closeTail`, `ui.getTheme`, `ui.setTheme`

### Phase 5 Complete Criteria
- [ ] All remaining tools registered
- [ ] Total tool count: 505+
- [ ] All game systems accessible via API

---

## Phase 6: Documentation

### Objective
Auto-generate API documentation.

### 6.1 Create Doc Generator
- [ ] Create `tools/generate-docs.ts`
- [ ] Parse tool definitions from registry
- [ ] Generate markdown for each namespace

### 6.2 Generate Endpoint Docs
- [ ] Run generator
- [ ] Output to `docs/ai-api/endpoints/`
- [ ] Create index/table of contents

### 6.3 Write Guides
- [ ] `docs/ai-api/getting-started.md`
- [ ] `docs/ai-api/events.md`
- [ ] `docs/ai-api/migration.md` (from old Remote API)

### Phase 6 Complete Criteria
- [ ] All tools documented
- [ ] Getting started guide complete
- [ ] Docs are accurate and helpful

---

## Phase 7: Polish & Testing

### Objective
Ensure quality, performance, and reliability.

### 7.1 Error Handling
- [ ] Standardize error codes
- [ ] Add helpful error messages
- [ ] Test error paths

### 7.2 Rate Limiting (Optional)
- [ ] Implement request throttling
- [ ] Add rate limit headers
- [ ] Test under load

### 7.3 Comprehensive Testing
- [ ] Unit tests for all tools
- [ ] Integration tests for workflows
- [ ] Test with Claude Code for real gameplay

### 7.4 Performance
- [ ] Profile slow operations
- [ ] Optimize hot paths
- [ ] Test memory usage

### Phase 7 Complete Criteria
- [ ] No crashes under normal use
- [ ] Errors are clear and actionable
- [ ] Performance is acceptable
- [ ] Claude Code can play the game autonomously

---

## Final Verification

After all phases complete:

1. **Build check:**
   ```bash
   npm run build
   # Should complete with no errors
   ```

2. **Tool count:**
   ```typescript
   console.log(toolRegistry.list().length);
   // Should be 505+
   ```

3. **Claude Code test:**
   ```bash
   claude mcp add --transport http bitburner http://localhost:9990/mcp
   ```
   Then in Claude Code:
   ```
   /mcp
   # Should show bitburner with 505+ tools

   # Test basic gameplay:
   "What servers can I hack?"
   "Hack n00dles for me"
   "What's my current money?"
   ```

4. **Game still works:**
   - UI is responsive
   - Scripts still run
   - All menus accessible

---

## Notes for Implementation Agent

1. **When stuck:** Read existing code in `src/NetscriptFunctions/` for implementation patterns
2. **For async operations:** Look at how `NetscriptFunctions.ts` handles `hack`, `grow`, `weaken`
3. **For type definitions:** Reference `src/ScriptEditor/NetscriptDefinitions.d.ts`
4. **Import Player:** Use `import { Player } from "@player"`
5. **Import Servers:** Use `import { GetServer, GetAllServers } from "../Server/AllServers"`

Good luck. Build something amazing.
