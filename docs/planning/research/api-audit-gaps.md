# API Audit Gaps Analysis

## Overview
This document identifies missing components in the API_audit.md that are crucial for an AI agent to autonomously play Bitburner.

---

## CRITICAL MISSING COMPONENTS

### 1. Core NS Functions (Not in Audit)

These are fundamental functions that the AI needs but were not listed in the audit:

| Function | Description | Importance |
|----------|-------------|------------|
| `sleep(ms)` | Suspend execution | CRITICAL - needed for timing |
| `asleep(ms)` | Non-blocking sleep | CRITICAL - async operations |
| `print(...args)` | Log to script window | HIGH - debugging/monitoring |
| `tprint(...args)` | Print to terminal | HIGH - output to user |
| `prompt(txt, opts)` | User input dialog | MEDIUM - interactive mode |
| `alert(...args)` | Message box | LOW - notifications |
| `toast(msg, variant)` | Toast notification | LOW - notifications |
| `sprintf/vsprintf` | String formatting | MEDIUM - output formatting |
| `atExit(fn)` | Cleanup callback | MEDIUM - script lifecycle |
| `exit()` | Terminate script | HIGH - script control |
| `self()` | Get current RunningScript | HIGH - self-awareness |

### 2. File System Operations (Partially Missing)

| Function | Description | In Audit? |
|----------|-------------|-----------|
| `write(filename, data, mode)` | Write to file | NO |
| `read(filename)` | Read file content | NO |
| `clear(handle)` | Clear file content | NO |
| `mv(host, src, dest)` | Move/rename file | NO |
| `scp(files, dest, src)` | Copy files between servers | NO |
| `ls(host, substring)` | List files | NO |
| `fileExists(filename, host)` | Check if file exists | NO |
| `getFileMetadata(filename)` | Get file metadata | YES (partial) |

### 3. Script Management Functions (Missing)

| Function | Description |
|----------|-------------|
| `run(script, threads, ...args)` | Run script on current server |
| `exec(script, host, threads, ...args)` | Run script on any server |
| `spawn(script, threads, ...args)` | Terminate current and spawn new |
| `kill(pid/filename)` | Kill script(s) |
| `killall(host)` | Kill all scripts on server |
| `isRunning(script, host, ...args)` | Check if script running |
| `scriptRunning(script, host)` | Check if any instance running |
| `scriptKill(script, host)` | Kill all instances of script |
| `getScriptRam(script, host)` | Get RAM cost of script |
| `getScriptName()` | Get current script name |
| `getScriptLogs(fn, host, ...args)` | Get script logs |
| `getRunningScript(fn, host, ...args)` | Get RunningScript info |
| `getRecentScripts()` | Get recently killed scripts |
| `ramOverride(ram)` | Change RAM allocation |

### 4. Server Information Functions (Missing from Core)

| Function | Description |
|----------|-------------|
| `getHostname()` | Get current server hostname |
| `getIP()` | Get current server IP |
| `getHackingLevel()` | Get player hacking level |
| `getHackingMultipliers()` | Get hacking multipliers |
| `getHacknetMultipliers()` | Get hacknet multipliers |
| `getServerMoneyAvailable(host)` | Get money on server |
| `getServerMaxMoney(host)` | Get max money |
| `getServerGrowth(host)` | Get growth parameter |
| `getServerSecurityLevel(host)` | Get current security |
| `getServerMinSecurityLevel(host)` | Get min security |
| `getServerBaseSecurityLevel(host)` | Get base security |
| `getServerMaxRam(host)` | Get max RAM |
| `getServerUsedRam(host)` | Get used RAM |
| `getServerRequiredHackingLevel(host)` | Get required hacking level |
| `getServerNumPortsRequired(host)` | Get ports required |
| `dnsLookup(host)` | Convert hostname/IP |
| `serverExists(host)` | Check if server exists |
| `hasRootAccess(host)` | Check for root access |
| `hasTorRouter()` | Check if has TOR |

### 5. Hacking Analysis Functions (Missing)

| Function | Description |
|----------|-------------|
| `hackAnalyzeThreads(host, amount)` | Threads needed to hack amount |
| `hackAnalyze(host)` | Hack % per thread |
| `hackAnalyzeSecurity(threads)` | Security increase from hack |
| `hackAnalyzeChance(host)` | Chance to hack |
| `growthAnalyze(host, mult, cores)` | Threads for growth multiplier |
| `growthAnalyzeSecurity(threads)` | Security increase from grow |
| `getHackTime(host)` | Hack execution time |
| `getGrowTime(host)` | Grow execution time |
| `getWeakenTime(host)` | Weaken execution time |

### 6. Income/Experience Tracking (Missing)

| Function | Description |
|----------|-------------|
| `getTotalScriptIncome()` | Total income from all scripts |
| `getScriptIncome(script, host, ...args)` | Income from specific script |
| `getTotalScriptExpGain()` | Total exp from all scripts |
| `getScriptExpGain(script, host, ...args)` | Exp from specific script |
| `getMoneySources()` | Breakdown of income sources |
| `getPlayer()` | Full player info object |
| `getResetInfo()` | Augmentation/BitNode reset info |
| `getBitNodeMultipliers()` | Current BitNode modifiers |
| `getFavorToDonate()` | Favor required for donations |

### 7. Port Communication (Partially Missing)

| Function | Description | In Audit? |
|----------|-------------|-----------|
| `writePort(port, data)` | Write to port | YES |
| `readPort(port)` | Read from port | YES |
| `peek(port)` | Peek port without removing | YES |
| `clearPort(port)` | Clear port | YES |
| `tryWritePort(port, data)` | Non-blocking write | YES |
| `nextPortWrite(port)` | Wait for port write | YES |
| `getPortHandle(port)` | Get NetscriptPort object | YES |

### 8. Hidden/Special Functions (Missing)

| Function | Description |
|----------|-------------|
| `ns.heart.break()` | Get current karma |
| `wget(url, target, host)` | Download file from URL |

---

## CRITICAL SYSTEMS FOR AI AGENT

### 1. Event/Notification System (NOT IN GAME API)

The game uses internal `EventEmitter` classes but does NOT expose these via the Netscript API. For an AI agent, we need to add:

| Event Type | Description | Priority |
|------------|-------------|----------|
| `onMoneyChange` | Player money changed | HIGH |
| `onLevelUp` | Any skill level increased | HIGH |
| `onServerHacked` | Server was hacked | HIGH |
| `onScriptFinished` | Script completed | HIGH |
| `onFactionInvite` | Received faction invite | MEDIUM |
| `onAugmentationAvailable` | New aug available | MEDIUM |
| `onWorkCompleted` | Work action finished | HIGH |
| `onCrimeCompleted` | Crime action finished | HIGH |
| `onTerminalOutput` | New terminal output | HIGH |
| `onGameTick` | Game state updated | CRITICAL |

### 2. State Subscription System (NEEDS TO BE BUILT)

For efficient AI operation, we need push-based state updates rather than polling:

```
subscribe(eventType, callback) -> subscriptionId
unsubscribe(subscriptionId)
getSubscriptions() -> activeSubscriptions[]
```

### 3. Terminal Integration (Partially in Audit)

The audit mentions `executeCommand` but we need more:

| Endpoint | Description | In Audit? |
|----------|-------------|-----------|
| `executeCommand(cmd)` | Execute terminal command | YES |
| `getTerminalOutput()` | Get terminal history | YES |
| `getTerminalCwd()` | Get current directory | YES |
| `clearTerminal()` | Clear terminal | NO |
| `subscribeTerminal()` | Subscribe to output | NO |

### 4. UI State Information (Missing)

For the AI to understand what the user sees:

| Endpoint | Description |
|----------|-------------|
| `getCurrentPage()` | Which UI page is active |
| `getActiveModals()` | Any open dialogs |
| `getToastQueue()` | Pending notifications |
| `isGameFocused()` | Is game window focused |

---

## ARCHITECTURAL CONCERNS

### 1. Remote API Extension Pattern

The current Remote API uses a simple handler pattern in `MessageHandlers.ts`:

```typescript
export const RFARequestHandler: Record<string, (message: RFAMessage) => RFAMessage | Promise<RFAMessage>> = {
  methodName: function (msg: RFAMessage): RFAMessage {
    // handle request
    return new RFAMessage({ result: data, id: msg.id });
  }
}
```

Adding 500+ endpoints will require:
- Namespace organization (e.g., `player.getMoney`, `server.hack`)
- Consistent parameter validation
- Error handling standardization
- Type definitions for all requests/responses

### 2. Async Operations

Many NS functions are async (return Promises):
- `hack()`, `grow()`, `weaken()`
- `sleep()`, `asleep()`
- `prompt()`
- `wget()`
- Corporation `nextUpdate()`
- Gang `nextUpdate()`
- Stock `nextUpdate()`

The Remote API needs to handle:
- Long-running operations
- Operation cancellation
- Progress reporting
- Timeout handling

### 3. Authentication Concerns

Current API has no authentication. For AI agents, we may need:
- API key system
- Rate limiting
- Permission levels (read-only vs full access)

---

## SUMMARY: Missing from Audit

| Category | Count | Priority |
|----------|-------|----------|
| Core NS functions | ~25 | CRITICAL |
| File operations | ~8 | HIGH |
| Script management | ~15 | CRITICAL |
| Server info | ~20 | HIGH |
| Hacking analysis | ~10 | HIGH |
| Income/exp tracking | ~10 | MEDIUM |
| Event system | NEW | CRITICAL |
| State subscriptions | NEW | HIGH |
| UI state | NEW | MEDIUM |

**Total Missing: ~100+ functions plus entire event/subscription system**

---

## RECOMMENDATIONS

1. **Add all missing NS functions** - The audit focused on game mechanics APIs but missed core scripting functions that are essential.

2. **Build event subscription system** - Without push notifications, the AI must constantly poll, which is inefficient.

3. **Add terminal streaming** - Real-time terminal output is crucial for AI to observe game state.

4. **Create state snapshot endpoint** - Single call to get complete game state for AI initialization.

5. **Add operation tracking** - For long-running async operations, provide status/progress endpoints.
