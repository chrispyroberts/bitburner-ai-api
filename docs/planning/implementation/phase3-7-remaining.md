# Phases 3-7: Remaining Implementation - Detailed Tasks

---

# Phase 3: Automation APIs

## Overview
Implement Singularity, Hacknet, and Stock Market APIs for autonomous gameplay.

**Estimated Scope:** ~100 tools, ~3000 lines

---

## 3.1 Singularity API (50+ tools)

**File:** `src/AIAPI/tools/SingularityTools.ts`

### University/Gym
| Tool | Description |
|------|-------------|
| `ns.singularity.universityCourse` | Start studying |
| `ns.singularity.gymWorkout` | Start working out |

### Travel
| Tool | Description |
|------|-------------|
| `ns.singularity.travelToCity` | Travel to city |
| `ns.singularity.purchaseTor` | Buy TOR router |
| `ns.singularity.purchaseProgram` | Buy darkweb program |

### Work
| Tool | Description |
|------|-------------|
| `ns.singularity.isBusy` | Check if busy |
| `ns.singularity.stopAction` | Stop current action |
| `ns.singularity.workForCompany` | Work at company |
| `ns.singularity.workForFaction` | Work for faction |
| `ns.singularity.applyToCompany` | Apply for job |
| `ns.singularity.quitJob` | Quit job |

### Companies
| Tool | Description |
|------|-------------|
| `ns.singularity.getCompanyRep` | Get reputation |
| `ns.singularity.getCompanyFavor` | Get favor |
| `ns.singularity.getCompanyFavorGain` | Get pending favor |
| `ns.singularity.getCompanyPositions` | List positions |
| `ns.singularity.getCompanyPositionInfo` | Position requirements |

### Factions
| Tool | Description |
|------|-------------|
| `ns.singularity.checkFactionInvitations` | Get invites |
| `ns.singularity.joinFaction` | Join faction |
| `ns.singularity.getFactionRep` | Get reputation |
| `ns.singularity.getFactionFavor` | Get favor |
| `ns.singularity.getFactionFavorGain` | Get pending favor |
| `ns.singularity.donateToFaction` | Donate for rep |
| `ns.singularity.getFactionInviteRequirements` | Get requirements |

### Augmentations
| Tool | Description |
|------|-------------|
| `ns.singularity.getAugmentationPrice` | Get cost |
| `ns.singularity.getAugmentationRepReq` | Get rep requirement |
| `ns.singularity.getAugmentationPrereq` | Get prerequisites |
| `ns.singularity.getAugmentationStats` | Get stat bonuses |
| `ns.singularity.getAugmentationsFromFaction` | List available |
| `ns.singularity.getOwnedAugmentations` | List owned |
| `ns.singularity.purchaseAugmentation` | Buy augmentation |
| `ns.singularity.installAugmentations` | Install and reset |

### Programs
| Tool | Description |
|------|-------------|
| `ns.singularity.createProgram` | Start creating |
| `ns.singularity.getOwnedPrograms` | List programs |

### Home
| Tool | Description |
|------|-------------|
| `ns.singularity.upgradeHomeRam` | Upgrade RAM |
| `ns.singularity.upgradeHomeCores` | Upgrade cores |
| `ns.singularity.getUpgradeHomeRamCost` | Get cost |
| `ns.singularity.getUpgradeHomeCoresCost` | Get cost |

### Crimes
| Tool | Description |
|------|-------------|
| `ns.singularity.commitCrime` | Start crime |
| `ns.singularity.getCrimeChance` | Success chance |
| `ns.singularity.getCrimeStats` | Crime info |

### Other
| Tool | Description |
|------|-------------|
| `ns.singularity.getCurrentWork` | Get current work |
| `ns.singularity.hospitalize` | Go to hospital |
| `ns.singularity.softReset` | Soft reset |
| `ns.singularity.destroyW0r1dD43m0n` | Destroy BitNode |
| `ns.singularity.exportGame` | Export save |
| `ns.singularity.getSaveData` | Get save data |

### Tasks
- [ ] 3.1.1 Implement university/gym tools
- [ ] 3.1.2 Implement travel tools
- [ ] 3.1.3 Implement work tools
- [ ] 3.1.4 Implement company tools
- [ ] 3.1.5 Implement faction tools
- [ ] 3.1.6 Implement augmentation tools
- [ ] 3.1.7 Implement program tools
- [ ] 3.1.8 Implement home upgrade tools
- [ ] 3.1.9 Implement crime tools
- [ ] 3.1.10 Implement misc tools

---

## 3.2 Hacknet API (22 tools)

**File:** `src/AIAPI/tools/HacknetTools.ts`

| Tool | Description |
|------|-------------|
| `ns.hacknet.numNodes` | Count of nodes |
| `ns.hacknet.maxNumNodes` | Max purchasable |
| `ns.hacknet.purchaseNode` | Buy new node |
| `ns.hacknet.getNodeStats` | Node statistics |
| `ns.hacknet.upgradeLevel` | Upgrade level |
| `ns.hacknet.upgradeRam` | Upgrade RAM |
| `ns.hacknet.upgradeCore` | Upgrade cores |
| `ns.hacknet.upgradeCache` | Upgrade cache |
| `ns.hacknet.getLevelUpgradeCost` | Cost to upgrade |
| `ns.hacknet.getRamUpgradeCost` | Cost to upgrade |
| `ns.hacknet.getCoreUpgradeCost` | Cost to upgrade |
| `ns.hacknet.getCacheUpgradeCost` | Cost to upgrade |
| `ns.hacknet.numHashes` | Current hashes |
| `ns.hacknet.hashCapacity` | Max hashes |
| `ns.hacknet.hashCost` | Cost of upgrade |
| `ns.hacknet.spendHashes` | Spend hashes |
| `ns.hacknet.getHashUpgrades` | List upgrades |
| `ns.hacknet.getHashUpgradeLevel` | Current level |
| `ns.hacknet.getStudyMult` | Study multiplier |
| `ns.hacknet.getTrainingMult` | Training mult |

### Resources
| URI | Returns |
|-----|---------|
| `bitburner://hacknet` | All hacknet state |
| `bitburner://hacknet/nodes` | Node list |
| `bitburner://hacknet/nodes/{index}` | Single node |
| `bitburner://hacknet/hashes` | Hash info |

### Tasks
- [ ] 3.2.1 Implement node management tools
- [ ] 3.2.2 Implement upgrade tools
- [ ] 3.2.3 Implement hash tools
- [ ] 3.2.4 Create hacknet resources

---

## 3.3 Stock Market API (30 tools)

**File:** `src/AIAPI/tools/StockTools.ts`

| Tool | Description |
|------|-------------|
| `ns.stock.hasWSEAccount` | Has WSE access |
| `ns.stock.hasTIXAPIAccess` | Has TIX API |
| `ns.stock.has4SData` | Has 4S data |
| `ns.stock.has4SDataTIXAPI` | Has 4S API |
| `ns.stock.getSymbols` | List symbols |
| `ns.stock.getPrice` | Current price |
| `ns.stock.getAskPrice` | Ask price |
| `ns.stock.getBidPrice` | Bid price |
| `ns.stock.getPosition` | Current position |
| `ns.stock.getMaxShares` | Max purchasable |
| `ns.stock.getPurchaseCost` | Cost to buy |
| `ns.stock.getSaleGain` | Gain from sale |
| `ns.stock.buyStock` | Buy shares |
| `ns.stock.sellStock` | Sell shares |
| `ns.stock.buyShort` | Short sell |
| `ns.stock.sellShort` | Cover short |
| `ns.stock.placeOrder` | Limit order |
| `ns.stock.cancelOrder` | Cancel order |
| `ns.stock.getOrders` | List orders |
| `ns.stock.getVolatility` | Stock volatility |
| `ns.stock.getForecast` | Price forecast |
| `ns.stock.purchaseWseAccount` | Buy WSE |
| `ns.stock.purchaseTixApi` | Buy TIX API |
| `ns.stock.purchase4SMarketData` | Buy 4S data |
| `ns.stock.purchase4SMarketDataTixApi` | Buy 4S API |
| `ns.stock.getConstants` | Market constants |

### Resources
| URI | Returns |
|-----|---------|
| `bitburner://stocks` | All stock data |
| `bitburner://stocks/{symbol}` | Single stock |
| `bitburner://stocks/portfolio` | Current positions |

### Events
| Event | Trigger |
|-------|---------|
| `stock.price` | Price changed |
| `stock.order.filled` | Order executed |

### Tasks
- [ ] 3.3.1 Implement query tools
- [ ] 3.3.2 Implement trading tools
- [ ] 3.3.3 Implement order tools
- [ ] 3.3.4 Implement purchase tools
- [ ] 3.3.5 Create stock resources
- [ ] 3.3.6 Add stock events

---

## Phase 3 Checklist

- [ ] 3.1 Singularity API (50+ tools)
- [ ] 3.2 Hacknet API (22 tools)
- [ ] 3.3 Stock Market API (30 tools)
- [ ] Integration tests for automation workflows

---

# Phase 4: Advanced Mechanics

## Overview
Gang, Bladeburner, Corporation, and Sleeve systems.

**Estimated Scope:** ~155 tools, ~4000 lines

---

## 4.1 Gang API (26 tools)

**File:** `src/AIAPI/tools/GangTools.ts`

| Tool | Description |
|------|-------------|
| `ns.gang.createGang` | Create gang |
| `ns.gang.inGang` | Check if in gang |
| `ns.gang.getMemberNames` | List members |
| `ns.gang.getGangInformation` | Gang info |
| `ns.gang.getOtherGangInformation` | Other gangs |
| `ns.gang.getMemberInformation` | Member info |
| `ns.gang.canRecruitMember` | Can recruit |
| `ns.gang.recruitMember` | Recruit member |
| `ns.gang.getTaskNames` | List tasks |
| `ns.gang.getTaskStats` | Task info |
| `ns.gang.setMemberTask` | Assign task |
| `ns.gang.getEquipmentNames` | List equipment |
| `ns.gang.getEquipmentCost` | Equipment cost |
| `ns.gang.getEquipmentType` | Equipment type |
| `ns.gang.getEquipmentStats` | Equipment stats |
| `ns.gang.purchaseEquipment` | Buy equipment |
| `ns.gang.ascendMember` | Ascend member |
| `ns.gang.getAscensionResult` | Preview ascend |
| `ns.gang.setTerritoryWarfare` | Toggle warfare |
| `ns.gang.getChanceToWinClash` | Win chance |
| `ns.gang.getBonusTime` | Bonus time |
| `ns.gang.nextUpdate` | Wait for tick |

### Tasks
- [ ] 4.1.1 Implement gang management tools
- [ ] 4.1.2 Implement member tools
- [ ] 4.1.3 Implement equipment tools
- [ ] 4.1.4 Implement territory tools
- [ ] 4.1.5 Create gang resources

---

## 4.2 Bladeburner API (41 tools)

**File:** `src/AIAPI/tools/BladeburnerTools.ts`

| Tool | Description |
|------|-------------|
| `ns.bladeburner.inBladeburner` | Check access |
| `ns.bladeburner.joinBladeburnerDivision` | Join |
| `ns.bladeburner.getRank` | Get rank |
| `ns.bladeburner.getSkillPoints` | Get SP |
| `ns.bladeburner.getSkillLevel` | Skill level |
| `ns.bladeburner.getSkillUpgradeCost` | Upgrade cost |
| `ns.bladeburner.upgradeSkill` | Upgrade skill |
| `ns.bladeburner.getTeamSize` | Team size |
| `ns.bladeburner.setTeamSize` | Set team |
| `ns.bladeburner.getCityEstimatedPopulation` | Est. pop |
| `ns.bladeburner.getCityChaos` | City chaos |
| `ns.bladeburner.getCity` | Current city |
| `ns.bladeburner.switchCity` | Switch city |
| `ns.bladeburner.getStamina` | Stamina |
| `ns.bladeburner.getActionTypes` | Action types |
| `ns.bladeburner.getActionNames` | Action names |
| `ns.bladeburner.getActionTime` | Action time |
| `ns.bladeburner.getActionCurrentTime` | Current time |
| `ns.bladeburner.getActionEstimatedSuccessChance` | Success % |
| `ns.bladeburner.getActionRepGain` | Rep gain |
| `ns.bladeburner.getActionCountRemaining` | Remaining |
| `ns.bladeburner.getActionMaxLevel` | Max level |
| `ns.bladeburner.getActionCurrentLevel` | Current level |
| `ns.bladeburner.getActionAutolevel` | Auto level |
| `ns.bladeburner.setActionAutolevel` | Set auto |
| `ns.bladeburner.setActionLevel` | Set level |
| `ns.bladeburner.startAction` | Start action |
| `ns.bladeburner.stopBladeburnerAction` | Stop action |
| `ns.bladeburner.getCurrentAction` | Current action |
| `ns.bladeburner.getSkillNames` | Skill names |
| `ns.bladeburner.getBonusTime` | Bonus time |
| `ns.bladeburner.nextUpdate` | Wait tick |

### Tasks
- [ ] 4.2.1 Implement core tools
- [ ] 4.2.2 Implement skill tools
- [ ] 4.2.3 Implement action tools
- [ ] 4.2.4 Implement city tools
- [ ] 4.2.5 Create bladeburner resources

---

## 4.3 Corporation API (66 tools)

**File:** `src/AIAPI/tools/CorporationTools.ts`

### Core
| Tool | Description |
|------|-------------|
| `ns.corporation.hasCorporation` | Has corp |
| `ns.corporation.createCorporation` | Create corp |
| `ns.corporation.getCorporation` | Get corp info |
| `ns.corporation.getDivision` | Get division |
| `ns.corporation.expandIndustry` | New division |
| `ns.corporation.expandCity` | Expand to city |
| `ns.corporation.purchaseUnlock` | Buy unlock |
| `ns.corporation.levelUpgrade` | Level upgrade |
| `ns.corporation.issueDividends` | Issue dividends |
| `ns.corporation.issueNewShares` | Issue shares |
| `ns.corporation.buyBackShares` | Buy back |
| `ns.corporation.sellShares` | Sell shares |
| `ns.corporation.goPublic` | Go public |
| `ns.corporation.acceptInvestmentOffer` | Accept invest |

### Employees
| Tool | Description |
|------|-------------|
| `ns.corporation.hireEmployee` | Hire |
| `ns.corporation.setAutoJobAssignment` | Auto assign |
| `ns.corporation.getOfficeSizeUpgradeCost` | Upgrade cost |
| `ns.corporation.upgradeOfficeSize` | Upgrade office |
| `ns.corporation.throwParty` | Throw party |
| `ns.corporation.buyTea` | Buy tea |
| `ns.corporation.hireAdVert` | Hire AdVert |
| `ns.corporation.getHireAdVertCost` | AdVert cost |
| `ns.corporation.getHireAdVertCount` | AdVert count |
| `ns.corporation.research` | Do research |
| `ns.corporation.getResearchCost` | Research cost |
| `ns.corporation.hasResearched` | Has research |

### Products/Materials
| Tool | Description |
|------|-------------|
| `ns.corporation.makeProduct` | Make product |
| `ns.corporation.limitProductProduction` | Limit prod |
| `ns.corporation.limitMaterialProduction` | Limit mat |
| `ns.corporation.sellProduct` | Sell product |
| `ns.corporation.sellMaterial` | Sell material |
| `ns.corporation.setProductMarketTA1` | Market TA1 |
| `ns.corporation.setProductMarketTA2` | Market TA2 |
| `ns.corporation.setMaterialMarketTA1` | Material TA1 |
| `ns.corporation.setMaterialMarketTA2` | Material TA2 |
| `ns.corporation.exportMaterial` | Export |
| `ns.corporation.cancelExportMaterial` | Cancel export |
| `ns.corporation.purchaseMaterial` | Purchase |
| `ns.corporation.getMaterial` | Get material |
| `ns.corporation.getProduct` | Get product |
| `ns.corporation.discontinueProduct` | Discontinue |
| `ns.corporation.setSmartSupply` | Smart supply |
| `ns.corporation.setSmartSupplyOption` | Supply opts |

### Warehouse
| Tool | Description |
|------|-------------|
| `ns.corporation.purchaseWarehouse` | Buy warehouse |
| `ns.corporation.upgradeWarehouse` | Upgrade |
| `ns.corporation.getUpgradeWarehouseCost` | Upgrade cost |
| `ns.corporation.hasWarehouse` | Has warehouse |
| `ns.corporation.getWarehouse` | Get warehouse |
| `ns.corporation.setSmartSupplyUseLeftovers` | Leftovers |

### Constants
| Tool | Description |
|------|-------------|
| `ns.corporation.getConstants` | Get constants |
| `ns.corporation.getIndustryData` | Industry data |
| `ns.corporation.getMaterialData` | Material data |
| `ns.corporation.getUnlockCost` | Unlock cost |
| `ns.corporation.getUpgradeLevelCost` | Level cost |
| `ns.corporation.getInvestmentOffer` | Get offer |

### Other
| Tool | Description |
|------|-------------|
| `ns.corporation.getBonusTime` | Bonus time |
| `ns.corporation.nextUpdate` | Wait tick |

### Tasks
- [ ] 4.3.1 Implement core tools
- [ ] 4.3.2 Implement employee tools
- [ ] 4.3.3 Implement product tools
- [ ] 4.3.4 Implement material tools
- [ ] 4.3.5 Implement warehouse tools
- [ ] 4.3.6 Create corporation resources

---

## 4.4 Sleeve API (22 tools)

**File:** `src/AIAPI/tools/SleeveTools.ts`

| Tool | Description |
|------|-------------|
| `ns.sleeve.getNumSleeves` | Count sleeves |
| `ns.sleeve.getSleeve` | Get sleeve info |
| `ns.sleeve.getTask` | Current task |
| `ns.sleeve.setToShockRecovery` | Shock recovery |
| `ns.sleeve.setToSynchronize` | Synchronize |
| `ns.sleeve.setToCommitCrime` | Commit crime |
| `ns.sleeve.setToUniversityCourse` | Study |
| `ns.sleeve.setToGymWorkout` | Workout |
| `ns.sleeve.setToCompanyWork` | Work company |
| `ns.sleeve.setToFactionWork` | Work faction |
| `ns.sleeve.setToBladeburnerAction` | Bladeburner |
| `ns.sleeve.travel` | Travel |
| `ns.sleeve.getSleeveAugmentations` | Get augs |
| `ns.sleeve.getSleevePurchasableAugs` | Purchasable |
| `ns.sleeve.purchaseSleeveAug` | Buy aug |

### Tasks
- [ ] 4.4.1 Implement sleeve management tools
- [ ] 4.4.2 Implement task tools
- [ ] 4.4.3 Implement augmentation tools
- [ ] 4.4.4 Create sleeve resources

---

## Phase 4 Checklist

- [ ] 4.1 Gang API (26 tools)
- [ ] 4.2 Bladeburner API (41 tools)
- [ ] 4.3 Corporation API (66 tools)
- [ ] 4.4 Sleeve API (22 tools)
- [ ] Integration tests

---

# Phase 5: Miscellaneous

## Overview
Remaining game systems and utilities.

**Estimated Scope:** ~100 tools, ~2500 lines

---

## 5.1 Coding Contracts (11 tools)

| Tool | Description |
|------|-------------|
| `ns.codingcontract.attempt` | Solve contract |
| `ns.codingcontract.getContractType` | Contract type |
| `ns.codingcontract.getContractTypes` | All types |
| `ns.codingcontract.getDescription` | Description |
| `ns.codingcontract.getData` | Input data |
| `ns.codingcontract.getNumTriesRemaining` | Tries left |

---

## 5.2 Grafting (6 tools)

| Tool | Description |
|------|-------------|
| `ns.grafting.graftAugmentation` | Start graft |
| `ns.grafting.getGraftTime` | Graft duration |
| `ns.grafting.getGraftableAugmentations` | Available |
| `ns.grafting.getAugmentationGraftPrice` | Graft cost |
| `ns.grafting.getAugmentationGraftTime` | Specific time |

---

## 5.3 Go/IPvGO (15+ tools)

| Tool | Description |
|------|-------------|
| `ns.go.makeMove` | Place stone |
| `ns.go.passTurn` | Pass |
| `ns.go.getBoardState` | Current board |
| `ns.go.getCurrentPlayer` | Whose turn |
| `ns.go.getGameState` | Game state |
| `ns.go.resetBoardState` | Reset game |
| `ns.go.analysis.getValidMoves` | Valid moves |
| `ns.go.analysis.getChains` | Get chains |
| `ns.go.analysis.getLiberties` | Liberties |
| `ns.go.analysis.getControlledEmptyNodes` | Territory |
| `ns.go.cheat.getCheatSuccessChance` | Cheat chance |
| `ns.go.cheat.playTwoMoves` | Play twice |
| `ns.go.cheat.repairOfflineNode` | Repair |
| `ns.go.cheat.destroyNode` | Destroy |

---

## 5.4 Stanek's Gift (11 tools)

| Tool | Description |
|------|-------------|
| `ns.stanek.giftWidth` | Grid width |
| `ns.stanek.giftHeight` | Grid height |
| `ns.stanek.chargeFragment` | Charge fragment |
| `ns.stanek.fragmentDefinitions` | Definitions |
| `ns.stanek.activeFragments` | Active list |
| `ns.stanek.clearGift` | Clear grid |
| `ns.stanek.canPlaceFragment` | Can place |
| `ns.stanek.placeFragment` | Place fragment |
| `ns.stanek.getFragment` | Get fragment |
| `ns.stanek.removeFragment` | Remove |
| `ns.stanek.acceptGift` | Accept gift |

---

## 5.5 Infiltration (2 tools)

| Tool | Description |
|------|-------------|
| `ns.infiltration.getInfiltrations` | List locations |
| `ns.infiltration.getPossibleLocations` | Possible |

---

## 5.6 Formulas (55+ tools)

### Categories
- `ns.formulas.reputation.*` - Rep calculations
- `ns.formulas.skills.*` - Skill formulas
- `ns.formulas.hacking.*` - Hacking formulas
- `ns.formulas.hacknetNodes.*` - Hacknet formulas
- `ns.formulas.hacknetServers.*` - Hacknet servers
- `ns.formulas.gang.*` - Gang formulas
- `ns.formulas.work.*` - Work formulas

---

## 5.7 UI Functions (15 tools)

| Tool | Description |
|------|-------------|
| `ns.ui.openTail` | Open tail window |
| `ns.ui.closeTail` | Close tail |
| `ns.ui.resizeTail` | Resize window |
| `ns.ui.moveTail` | Move window |
| `ns.ui.setTailTitle` | Set title |
| `ns.ui.setTailFontSize` | Set font size |
| `ns.ui.clearTerminal` | Clear terminal |
| `ns.ui.windowSize` | Get window size |
| `ns.ui.getTheme` | Get theme |
| `ns.ui.setTheme` | Set theme |
| `ns.ui.resetTheme` | Reset theme |
| `ns.ui.getStyles` | Get styles |
| `ns.ui.setStyles` | Set styles |
| `ns.ui.resetStyles` | Reset styles |
| `ns.ui.getGameInfo` | Game info |

---

## Phase 5 Checklist

- [ ] 5.1 Coding Contracts (11 tools)
- [ ] 5.2 Grafting (6 tools)
- [ ] 5.3 Go/IPvGO (15+ tools)
- [ ] 5.4 Stanek's Gift (11 tools)
- [ ] 5.5 Infiltration (2 tools)
- [ ] 5.6 Formulas (55+ tools)
- [ ] 5.7 UI Functions (15 tools)

---

# Phase 6: Documentation

## 6.1 Auto-Generation System

### Task 6.1.1: Create Doc Generator
**File:** `tools/generate-docs.ts`

```typescript
// Parse NetscriptDefinitions.d.ts
// Extract JSDoc comments
// Generate markdown for each namespace
```

### Task 6.1.2: Template System
Create markdown templates for:
- Namespace overview
- Function reference
- Parameter tables
- Return value tables
- Examples

### Task 6.1.3: Run Doc Generation
```bash
npm run generate:docs
```

Output: `docs/ai-api/endpoints/*.md`

---

## 6.2 Manual Documentation

### Task 6.2.1: Getting Started Guide
**File:** `docs/ai-api/getting-started.md`

Contents:
1. Prerequisites
2. Enabling the API
3. Connecting from Claude Code
4. First commands
5. Reading game state
6. Executing actions
7. Subscribing to events

### Task 6.2.2: Architecture Overview
**File:** `docs/ai-api/architecture.md`

### Task 6.2.3: Event Reference
**File:** `docs/ai-api/events.md`

### Task 6.2.4: Migration Guide
**File:** `docs/ai-api/migration.md`

For users of old Remote File API.

---

## Phase 6 Checklist

- [ ] 6.1.1 Create doc generator
- [ ] 6.1.2 Create templates
- [ ] 6.1.3 Generate endpoint docs
- [ ] 6.2.1 Getting started guide
- [ ] 6.2.2 Architecture overview
- [ ] 6.2.3 Event reference
- [ ] 6.2.4 Migration guide

---

# Phase 7: Polish & Testing

## 7.1 Error Handling

### Task 7.1.1: Standardize Errors
```typescript
enum ErrorCode {
  INVALID_PARAMS = -32602,
  METHOD_NOT_FOUND = -32601,
  INTERNAL_ERROR = -32603,
  // Custom
  NOT_AVAILABLE = -1001,      // Feature not unlocked
  INSUFFICIENT_FUNDS = -1002,
  INVALID_TARGET = -1003,
  ACTION_IN_PROGRESS = -1004,
}
```

### Task 7.1.2: Add Context to Errors
Include helpful information:
- What went wrong
- What was expected
- Suggestions to fix

---

## 7.2 Rate Limiting

### Task 7.2.1: Implement Limiter
```typescript
class RateLimiter {
  private requests: number[] = [];
  private limit: number;
  private window: number;

  canProceed(): boolean;
  recordRequest(): void;
  getRetryAfter(): number;
}
```

### Task 7.2.2: Add Rate Limit Headers
```typescript
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1234567890
```

---

## 7.3 Comprehensive Testing

### Task 7.3.1: Unit Test Coverage
Target: 80% coverage for:
- All tools
- All resources
- Event system
- Protocol handling

### Task 7.3.2: Integration Tests
- Full Claude Code workflows
- Multi-step automation scenarios
- Error handling paths

### Task 7.3.3: Load Testing
```bash
# 100 requests/second for 60 seconds
npm run test:load
```

### Task 7.3.4: Regression Tests
- Ensure all legacy Remote API functionality works via MCP

---

## 7.4 Performance

### Task 7.4.1: Profile Hot Paths
- Tool execution
- Resource reads
- Event dispatch

### Task 7.4.2: Optimize
- Cache computed values
- Batch event dispatches
- Lazy load resources

---

## Phase 7 Checklist

- [ ] 7.1.1 Standardize errors
- [ ] 7.1.2 Add error context
- [ ] 7.2.1 Implement rate limiter
- [ ] 7.2.2 Add rate limit headers
- [ ] 7.3.1 Unit test coverage
- [ ] 7.3.2 Integration tests
- [ ] 7.3.3 Load testing
- [ ] 7.3.4 Regression tests
- [ ] 7.4.1 Profile hot paths
- [ ] 7.4.2 Optimize performance

---

# Summary: All Phases

| Phase | Tools | Key Deliverables |
|-------|-------|------------------|
| 1 | 0 | MCP server, settings, remove legacy API |
| 2 | ~100 | Core tools, resources, events |
| 3 | ~100 | Singularity, Hacknet, Stocks |
| 4 | ~155 | Gang, Bladeburner, Corp, Sleeve |
| 5 | ~100 | Contracts, Grafting, Go, Formulas, UI |
| 6 | N/A | Documentation |
| 7 | N/A | Polish, testing, optimization |

**Total: 505+ tools**
