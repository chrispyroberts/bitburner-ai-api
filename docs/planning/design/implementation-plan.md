# Bitburner AI Agent API - Implementation Plan

## Overview

This plan outlines the phased implementation of the AI Agent API for Bitburner.

---

## Phase 1: Foundation (Core Infrastructure)

### 1.1 MCP Server Skeleton

**Files to create:**
- `src/AIAPI/MCPServer.ts` - Main MCP server class
- `src/AIAPI/MCPTransport.ts` - HTTP and stdio transports
- `src/AIAPI/MCPProtocol.ts` - JSON-RPC 2.0 message handling

**Tasks:**
- [ ] Set up MCP server that handles `initialize` handshake
- [ ] Implement `tools/list` endpoint (empty initially)
- [ ] Implement `resources/list` endpoint (empty initially)
- [ ] Add HTTP transport on configurable port
- [ ] Add stdio transport for local development
- [ ] Test connection from Claude Code

**Acceptance criteria:**
- Claude Code can connect and see empty tool list
- Server responds to ping/initialize correctly

### 1.2 Settings Integration

**Files to modify:**
- `src/Settings/Settings.ts` - Add AI API settings
- `src/GameOptions/ui/RemoteAPIPage.tsx` - Add AI API settings UI

**Tasks:**
- [ ] Add `AIAPIEnabled`, `AIAPIPort`, `AIAPIKey` settings
- [ ] Create settings UI component
- [ ] Wire up server start/stop to settings changes

### 1.3 Netscript Bridge Foundation

**Files to create:**
- `src/AIAPI/NSBridge.ts` - Bridge to NS functions
- `src/AIAPI/APIContext.ts` - Execution context for API calls

**Tasks:**
- [ ] Create mock execution context (no WorkerScript)
- [ ] Implement basic function dispatch
- [ ] Handle sync vs async function detection

---

## Phase 2: Core Gameplay APIs

### 2.1 Player State (9 endpoints)

**MCP Resources:**
```
bitburner://player
bitburner://player/money
bitburner://player/skills
bitburner://player/multipliers
```

**MCP Tools:**
```
ns.getPlayer
ns.getMoney (alias for getServerMoneyAvailable("home"))
ns.getHackingLevel
ns.getHackingMultipliers
ns.getHacknetMultipliers
ns.getBitNodeMultipliers
ns.getResetInfo
ns.getMoneySources
ns.getFavorToDonate
```

### 2.2 Server Operations (20+ endpoints)

**MCP Resources:**
```
bitburner://servers
bitburner://servers/{hostname}
```

**MCP Tools:**
```
ns.scan
ns.getServer
ns.getServerMoneyAvailable
ns.getServerMaxMoney
ns.getServerGrowth
ns.getServerSecurityLevel
ns.getServerMinSecurityLevel
ns.getServerMaxRam
ns.getServerUsedRam
ns.getServerRequiredHackingLevel
ns.getServerNumPortsRequired
ns.hasRootAccess
ns.serverExists
ns.nuke
ns.brutessh
ns.ftpcrack
ns.relaysmtp
ns.httpworm
ns.sqlinject
ns.hasTorRouter
```

### 2.3 Hacking Operations (10 endpoints)

**MCP Tools:**
```
ns.hack (async)
ns.grow (async)
ns.weaken (async)
ns.hackAnalyze
ns.hackAnalyzeThreads
ns.hackAnalyzeSecurity
ns.hackAnalyzeChance
ns.growthAnalyze
ns.growthAnalyzeSecurity
ns.weakenAnalyze
ns.getHackTime
ns.getGrowTime
ns.getWeakenTime
```

### 2.4 Script Management (15 endpoints)

**MCP Resources:**
```
bitburner://scripts/running
bitburner://scripts/{pid}
```

**MCP Tools:**
```
ns.run
ns.exec
ns.spawn
ns.kill
ns.killall
ns.isRunning
ns.scriptRunning
ns.scriptKill
ns.getScriptRam
ns.getRunningScript
ns.getScriptLogs
ns.getRecentScripts
ns.ps
ns.self
ns.exit
```

### 2.5 File Operations (15 endpoints)

**MCP Resources:**
```
bitburner://files/{server}
bitburner://files/{server}/{path}
```

**MCP Tools:**
```
ns.read
ns.write
ns.clear
ns.rm
ns.mv
ns.scp
ns.ls
ns.fileExists
ns.getFileMetadata
ns.wget
```

### 2.6 Terminal (40 endpoints)

**MCP Resources:**
```
bitburner://terminal/history
bitburner://terminal/cwd
```

**MCP Tools:**
```
ns.terminal.executeCommand
ns.terminal.getOutput
ns.terminal.clear
# Plus all terminal commands as individual tools:
ns.terminal.alias, ns.terminal.analyze, ns.terminal.backdoor...
```

---

## Phase 3: Automation APIs

### 3.1 Singularity API (50+ endpoints)

**Tasks:**
- [ ] Map all Singularity functions to MCP tools
- [ ] Handle focus parameter appropriately
- [ ] Implement work tracking

**Key functions:**
```
ns.singularity.universityCourse
ns.singularity.gymWorkout
ns.singularity.travelToCity
ns.singularity.purchaseTor
ns.singularity.purchaseProgram
ns.singularity.isBusy
ns.singularity.stopAction
ns.singularity.workForCompany
ns.singularity.workForFaction
ns.singularity.applyToCompany
ns.singularity.getCompanyRep/Favor
ns.singularity.joinFaction
ns.singularity.purchaseAugmentation
ns.singularity.installAugmentations
ns.singularity.softReset
# ... etc
```

### 3.2 Hacknet API (22 endpoints)

**MCP Resources:**
```
bitburner://hacknet
bitburner://hacknet/nodes
bitburner://hacknet/nodes/{index}
```

**MCP Tools:**
```
ns.hacknet.numNodes
ns.hacknet.purchaseNode
ns.hacknet.getNodeStats
ns.hacknet.upgradeLevel
ns.hacknet.upgradeRam
ns.hacknet.upgradeCore
ns.hacknet.upgradeCache
ns.hacknet.getLevelUpgradeCost
# ... etc
```

### 3.3 Stock Market API (30 endpoints)

**MCP Resources:**
```
bitburner://stocks
bitburner://stocks/{symbol}
```

**MCP Tools:**
```
ns.stock.getSymbols
ns.stock.getPrice
ns.stock.getPosition
ns.stock.getMaxShares
ns.stock.buy
ns.stock.sell
ns.stock.buyShort
ns.stock.sellShort
ns.stock.getForecast
ns.stock.getVolatility
# ... etc
```

---

## Phase 4: Advanced Mechanics

### 4.1 Gang API (26 endpoints)

### 4.2 Bladeburner API (41 endpoints)

### 4.3 Corporation API (66 endpoints)

### 4.4 Sleeve API (22 endpoints)

---

## Phase 5: Miscellaneous

### 5.1 Coding Contracts (11 endpoints)

### 5.2 Grafting (6 endpoints)

### 5.3 Go / IPvGO (15+ endpoints)

### 5.4 Stanek's Gift (11 endpoints)

### 5.5 Infiltration (2 endpoints)

### 5.6 Formulas (55+ endpoints)

### 5.7 UI Functions (15 endpoints)

---

## Phase 6: Event System

### 6.1 Core Event Infrastructure

**Files to create:**
- `src/AIAPI/EventSystem/EventTypes.ts`
- `src/AIAPI/EventSystem/SubscriptionManager.ts`
- `src/AIAPI/EventSystem/NotificationDispatcher.ts`

**Tasks:**
- [ ] Define all event types
- [ ] Implement subscription manager
- [ ] Add MCP `subscribe` custom method
- [ ] Integrate with game engine for event emission

### 6.2 Event Integration Points

**Modify existing code to emit events:**
- `src/Hacking/` - hackComplete, growComplete, weakenComplete
- `src/Netscript/WorkerScript.ts` - scriptFinished, scriptError
- `src/Player.ts` - moneyChanged, skillLeveled
- `src/Faction/` - factionInvite
- `src/Terminal/` - terminalOutput

### 6.3 MCP Resource Updates

**Implement `notifications/resources/updated`:**
- [ ] Track resource state changes
- [ ] Debounce frequent updates
- [ ] Send delta updates when possible

---

## Phase 7: Documentation

### 7.1 Auto-Generate from Types

**Tasks:**
- [ ] Parse `NetscriptDefinitions.d.ts` for JSDoc
- [ ] Generate markdown for each namespace
- [ ] Create endpoint reference tables
- [ ] Add examples for each tool

### 7.2 Getting Started Guide

**Contents:**
- Installation and setup
- Connecting from Claude Code
- First automation script
- Understanding game mechanics

### 7.3 API Reference

**Per-namespace documentation:**
- Function signatures
- Parameters with types
- Return values
- Examples
- Related functions

---

## Phase 8: Polish & Testing

### 8.1 Error Handling

- [ ] Consistent error response format
- [ ] Helpful error messages
- [ ] Error codes for common issues

### 8.2 Rate Limiting

- [ ] Per-endpoint limits
- [ ] Burst handling
- [ ] Rate limit headers in responses

### 8.3 Testing

- [ ] Unit tests for each tool
- [ ] Integration tests with Claude Code
- [ ] Load testing
- [ ] Stress testing event system

### 8.4 Performance Optimization

- [ ] Profile hot paths
- [ ] Cache computed values
- [ ] Optimize event dispatch

---

## Milestone Summary

| Phase | Description | Endpoints | Effort |
|-------|-------------|-----------|--------|
| 1 | Foundation | 0 | Medium |
| 2 | Core Gameplay | ~100 | High |
| 3 | Automation | ~100 | High |
| 4 | Advanced | ~155 | High |
| 5 | Miscellaneous | ~100 | Medium |
| 6 | Events | N/A | High |
| 7 | Documentation | N/A | Medium |
| 8 | Polish | N/A | Medium |

---

## Dependencies

### External Libraries

```json
{
  "@modelcontextprotocol/sdk": "^1.0.0",
  "json-schema": "^0.4.0"
}
```

### Game Code Dependencies

The API needs access to:
- `Player` singleton
- `GetServer`, `GetAllServers`
- All NS function implementations
- Terminal command handlers
- Event emitters (need to add hooks)

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| NS functions require WorkerScript | High | Create API-specific context |
| Async operations complex | Medium | Track operations, handle cancellation |
| Event system overhead | Medium | Debounce, batch, limit subscriptions |
| Breaking game state | High | Read-only mode option, validation |
| Version compatibility | Medium | Version API, document changes |

---

## Success Criteria

1. **Claude Code can connect** - MCP handshake successful
2. **All endpoints work** - 505+ tools callable
3. **Events are real-time** - <100ms latency
4. **Documentation is complete** - Every endpoint documented
5. **AI can play the game** - Full gameplay loop possible
