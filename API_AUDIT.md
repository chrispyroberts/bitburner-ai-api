# Bitburner CLI API Audit - Complete Endpoint Plan

## Existing Remote API (JSON-RPC 2.0 over WebSocket)
Currently supports only file operations:
- `pushFile`, `getFile`, `deleteFile`, `getAllFiles`
- `getFileNames`, `getFileMetadata`, `getAllFileMetadata`
- `calculateRam`, `getDefinitionFile`
- `getSaveFile`, `getAllServers`

---

## NEW ENDPOINTS TO ADD

### 1. PLAYER STATE

| Endpoint | Description | Returns |
|----------|-------------|---------|
| `getPlayer` | Full player state | money, skills, exp, mults, city, location, karma, factions, jobs |
| `getPlayerMoney` | Current money | number |
| `getPlayerSkills` | All skill levels | hacking, strength, defense, dexterity, agility, charisma, intelligence |
| `getPlayerHP` | Health status | current, max |
| `getPlayerMults` | All multipliers | hacking_chance, hacking_speed, hacking_money, etc. |
| `getPlayerLocation` | Current location | city, location name |
| `getPlayerWork` | Current work status | work type, progress, earnings |
| `getResetInfo` | Augmentation/BitNode info | lastAugReset, currentNode, ownedAugs, ownedSF |
| `getMoneySources` | Income breakdown | sinceInstall, sinceStart by category |

### 2. TERMINAL COMMANDS (37 commands)

| Endpoint | Description |
|----------|-------------|
| `executeCommand` | Execute any terminal command and return output |
| `getTerminalOutput` | Get recent terminal output history |
| `getTerminalCwd` | Get current working directory |

**All terminal commands accessible via executeCommand:**
- Navigation: `connect`, `home`, `cd`, `scan`, `scan-analyze`
- Hacking: `hack`, `grow`, `weaken`, `backdoor`, `analyze`
- Files: `ls`, `cat`, `nano`, `vim`, `rm`, `mv`, `cp`, `scp`, `wget`, `download`
- Scripts: `run`, `kill`, `killall`, `ps`, `top`, `tail`, `mem`, `check`
- Info: `hostname`, `ipaddr`, `free`, `lscpu`, `expr`
- Misc: `alias`, `unalias`, `history`, `help`, `clear`, `buy`, `sudov`, `grep`

### 3. SCRIPT EXECUTION

| Endpoint | Description |
|----------|-------------|
| `runScript` | Run a script with args and threads |
| `execScript` | Run script on remote server |
| `killScript` | Kill a running script by PID or name |
| `killAllScripts` | Kill all scripts on server |
| `getRunningScripts` | List all running scripts (ps) |
| `getScriptLogs` | Get logs from a running script |
| `getScriptIncome` | Get script's money/sec |
| `getScriptExpGain` | Get script's exp/sec |

### 4. SERVER OPERATIONS

| Endpoint | Description |
|----------|-------------|
| `getServer` | Full server details |
| `getServerMoney` | Current/max money on server |
| `getServerSecurity` | Current/min/base security |
| `getServerPorts` | Port status (SSH, FTP, SMTP, HTTP, SQL) |
| `getServerRam` | Used/max RAM |
| `hasRootAccess` | Check admin rights |
| `nuke` | Execute NUKE.exe |
| `brutessh` | Execute BruteSSH.exe |
| `ftpcrack` | Execute FTPCrack.exe |
| `relaysmtp` | Execute relaySMTP.exe |
| `httpworm` | Execute HTTPWorm.exe |
| `sqlinject` | Execute SQLInject.exe |
| `installBackdoor` | Install backdoor on current server |

### 5. HACKING OPERATIONS

| Endpoint | Description |
|----------|-------------|
| `hack` | Execute hack on server |
| `grow` | Execute grow on server |
| `weaken` | Execute weaken on server |
| `hackAnalyze` | Calculate hack chance/percent |
| `growthAnalyze` | Calculate growth threads needed |
| `weakenAnalyze` | Calculate weaken effect |
| `getHackTime` | Get hack duration |
| `getGrowTime` | Get grow duration |
| `getWeakenTime` | Get weaken duration |

### 6. SINGULARITY (Automation)

| Endpoint | Description |
|----------|-------------|
| **Augmentations** | |
| `getOwnedAugmentations` | List owned augs |
| `getAugmentationPrice` | Get aug cost |
| `getAugmentationRepReq` | Get aug rep requirement |
| `purchaseAugmentation` | Buy an augmentation |
| `installAugmentations` | Install queued augs (soft reset) |
| **Factions** | |
| `checkFactionInvitations` | Get pending invites |
| `joinFaction` | Join a faction |
| `workForFaction` | Start faction work |
| `getFactionRep` | Get rep with faction |
| `donateToFaction` | Donate money for rep |
| **Companies** | |
| `applyToCompany` | Apply for job |
| `workForCompany` | Start working |
| `getCompanyRep` | Get company rep |
| `quitJob` | Quit job |
| **Programs** | |
| `purchaseTor` | Buy TOR router |
| `purchaseProgram` | Buy darkweb program |
| `createProgram` | Start creating program |
| **Travel/Location** | |
| `travelToCity` | Travel to city |
| `goToLocation` | Go to specific location |
| **Education** | |
| `universityCourse` | Take university class |
| `gymWorkout` | Work out at gym |
| **Crime** | |
| `commitCrime` | Commit a crime |
| `getCrimeChance` | Get success chance |
| **Home** | |
| `upgradeHomeRam` | Upgrade home RAM |
| `upgradeHomeCores` | Upgrade home cores |
| **State** | |
| `getCurrentWork` | Get current work info |
| `stopAction` | Stop current action |
| `isBusy` | Check if busy |
| `isFocused` | Check focus state |
| `hospitalize` | Go to hospital |

### 7. HACKNET

| Endpoint | Description |
|----------|-------------|
| `hacknetNumNodes` | Number of hacknet nodes |
| `hacknetPurchaseNode` | Buy new node |
| `hacknetGetNodeStats` | Get node stats |
| `hacknetUpgradeLevel` | Upgrade node level |
| `hacknetUpgradeRam` | Upgrade node RAM |
| `hacknetUpgradeCore` | Upgrade node cores |
| `hacknetUpgradeCache` | Upgrade hash cache |
| `hacknetNumHashes` | Current hashes |
| `hacknetSpendHashes` | Spend hashes on upgrade |

### 8. STOCK MARKET

| Endpoint | Description |
|----------|-------------|
| `stockGetSymbols` | Get all stock symbols |
| `stockGetPrice` | Get stock price |
| `stockGetPosition` | Get owned shares |
| `stockBuy` | Buy shares |
| `stockSell` | Sell shares |
| `stockBuyShort` | Short sell |
| `stockSellShort` | Cover short |
| `stockGetForecast` | Get 4S forecast (if owned) |
| `stockGetVolatility` | Get volatility (if owned) |
| `stockPlaceOrder` | Place limit/stop order |
| `stockCancelOrder` | Cancel order |
| `stockGetOrders` | Get all orders |

### 9. GANG

| Endpoint | Description |
|----------|-------------|
| `gangInGang` | Check if in gang |
| `gangCreateGang` | Create gang |
| `gangGetInfo` | Get gang info |
| `gangGetMembers` | Get member names |
| `gangGetMemberInfo` | Get member details |
| `gangRecruitMember` | Recruit new member |
| `gangSetMemberTask` | Assign task |
| `gangPurchaseEquipment` | Buy equipment |
| `gangAscendMember` | Ascend member |
| `gangSetTerritoryWarfare` | Toggle warfare |

### 10. BLADEBURNER

| Endpoint | Description |
|----------|-------------|
| `bladeburnerInBladeburner` | Check if in BB |
| `bladeburnerJoinDivision` | Join Bladeburner |
| `bladeburnerGetRank` | Get current rank |
| `bladeburnerGetSkillPoints` | Get SP |
| `bladeburnerGetStamina` | Get stamina |
| `bladeburnerStartAction` | Start action |
| `bladeburnerStopAction` | Stop action |
| `bladeburnerGetCurrentAction` | Get current action |
| `bladeburnerUpgradeSkill` | Upgrade skill |
| `bladeburnerGetActionTime` | Get action duration |
| `bladeburnerGetSuccessChance` | Get success chance |

### 11. CORPORATION

| Endpoint | Description |
|----------|-------------|
| `corpHasCorporation` | Check if has corp |
| `corpCreateCorporation` | Create corp |
| `corpGetCorporation` | Get corp info |
| `corpGetDivision` | Get division info |
| `corpExpandIndustry` | Start new division |
| `corpExpandCity` | Expand to city |
| `corpPurchaseWarehouse` | Buy warehouse |
| `corpUpgradeWarehouse` | Upgrade warehouse |
| `corpHireEmployee` | Hire employee |
| `corpSetJobAssignment` | Assign jobs |
| `corpBuyMaterial` | Buy materials |
| `corpSellMaterial` | Sell materials |
| `corpMakeProduct` | Develop product |
| `corpSellProduct` | Sell product |
| `corpIssueDividends` | Pay dividends |
| `corpGoPublic` | Go public |

### 12. SLEEVE

| Endpoint | Description |
|----------|-------------|
| `sleeveGetNumSleeves` | Number of sleeves |
| `sleeveGetSleeve` | Get sleeve info |
| `sleeveSetToIdle` | Set to idle |
| `sleeveSetToShockRecovery` | Recover shock |
| `sleeveSetToSynchronize` | Synchronize |
| `sleeveSetToCommitCrime` | Commit crime |
| `sleeveSetToFactionWork` | Work for faction |
| `sleeveSetToCompanyWork` | Work for company |
| `sleeveSetToGymWorkout` | Work out |
| `sleeveSetToUniversityCourse` | Study |
| `sleeveTravel` | Travel |
| `sleevePurchaseAug` | Buy augmentation |

### 13. CODING CONTRACTS

| Endpoint | Description |
|----------|-------------|
| `codingContractAttempt` | Submit answer |
| `codingContractGetType` | Get contract type |
| `codingContractGetData` | Get problem data |
| `codingContractGetDescription` | Get description |
| `codingContractGetTriesRemaining` | Get tries left |

### 14. GRAFTING

| Endpoint | Description |
|----------|-------------|
| `graftingGetAugmentations` | Get graftable augs |
| `graftingGetPrice` | Get graft price |
| `graftingGetTime` | Get graft time |
| `graftingGraftAugmentation` | Start grafting |

### 15. GO (IPvGO Board Game)

| Endpoint | Description |
|----------|-------------|
| `goGetBoardState` | Get current board |
| `goGetGameState` | Get game state |
| `goMakeMove` | Place stone |
| `goPassTurn` | Pass turn |
| `goResetBoard` | Start new game |

### 16. STANEK'S GIFT

| Endpoint | Description |
|----------|-------------|
| `stanekGetGiftSize` | Get gift dimensions |
| `stanekGetActiveFragments` | Get placed fragments |
| `stanekPlaceFragment` | Place fragment |
| `stanekRemoveFragment` | Remove fragment |
| `stanekChargeFragment` | Charge fragment |
| `stanekAcceptGift` | Accept Stanek's gift |

### 17. INFILTRATION

| Endpoint | Description |
|----------|-------------|
| `infiltrationGetLocations` | Get infiltration locations |
| `infiltrationGetInfo` | Get location difficulty/rewards |

### 18. CLOUD (Purchased Servers)

| Endpoint | Description |
|----------|-------------|
| `cloudGetServerCost` | Get purchase cost |
| `cloudPurchaseServer` | Buy server |
| `cloudUpgradeServer` | Upgrade RAM |
| `cloudDeleteServer` | Delete server |
| `cloudRenameServer` | Rename server |
| `cloudGetServerNames` | List all purchased servers |
| `cloudGetServerLimit` | Max servers allowed |
| `cloudGetRamLimit` | Max RAM allowed |

### 19. FORMULAS (Calculations)

| Endpoint | Description |
|----------|-------------|
| `formulasHackChance` | Calculate hack chance |
| `formulasHackExp` | Calculate hack exp |
| `formulasHackPercent` | Calculate money stolen |
| `formulasGrowPercent` | Calculate growth |
| `formulasGrowThreads` | Calculate threads needed |
| `formulasWeakenTime` | Calculate weaken time |
| `formulasRepToFavor` | Calculate rep to favor |
| `formulasFavorToRep` | Calculate favor to rep |

### 20. DARKNET (New System)

| Endpoint | Description |
|----------|-------------|
| `dnetAuthenticate` | Authenticate to server |
| `dnetConnectToSession` | Connect to session |
| `dnetHeartbleed` | Execute heartbleed |
| `dnetOpenCache` | Open cache file |
| `dnetProbe` | Probe server |
| `dnetSetStasisLink` | Set stasis link |
| `dnetGetServerAuthDetails` | Get auth details |
| `dnetPacketCapture` | Capture packets |
| `dnetIsDarknetServer` | Check if darknet server |

### 21. UI CONTROL

| Endpoint | Description |
|----------|-------------|
| `uiClearTerminal` | Clear terminal |
| `uiGetTheme` | Get current theme |
| `uiSetTheme` | Set theme |
| `uiGetGameInfo` | Get game version info |

---

## IMPLEMENTATION PRIORITY

### Phase 1 - Core Gameplay (Essential)
1. Player state (getPlayer, getMoney, getSkills)
2. Terminal commands (executeCommand)
3. Server operations (getServer, nuke, ports)
4. Script execution (run, kill, ps)
5. Hacking (hack, grow, weaken)

### Phase 2 - Automation
6. Singularity (travel, work, factions, augs)
7. Hacknet
8. Stock Market

### Phase 3 - Advanced
9. Gang
10. Bladeburner
11. Corporation
12. Sleeve

### Phase 4 - Misc
13. Coding Contracts
14. Grafting
15. Go, Stanek, Infiltration
16. Darknet
17. UI/Formulas

---

## TOTAL: ~220+ API Endpoints

This covers the complete game functionality needed for CLI control.

---

## ADDITIONAL ITEMS FOUND IN RE-AUDIT

### 22. PORTS (Inter-script Communication)

| Endpoint | Description |
|----------|-------------|
| `writePort` | Write data to port |
| `readPort` | Read data from port |
| `peek` | Peek at port without removing |
| `clearPort` | Clear port contents |
| `tryWritePort` | Try write (non-blocking) |
| `nextPortWrite` | Wait for next write |
| `getPortHandle` | Get full port handle |

### 23. SHARE (Network Share)

| Endpoint | Description |
|----------|-------------|
| `share` | Share computing power |
| `getSharePower` | Get current share power |

### 24. ACHIEVEMENTS

| Endpoint | Description |
|----------|-------------|
| `getUnlockedAchievements` | Get all unlocked achievements |

### 25. ADDITIONAL SINGULARITY

| Endpoint | Description |
|----------|-------------|
| `getAugmentationFactions` | Get factions offering aug |
| `getAugmentationsFromFaction` | Get augs from faction |
| `getAugmentationPrereq` | Get aug prerequisites |
| `getAugmentationStats` | Get aug stat bonuses |
| `getAugmentationBasePrice` | Get base price (before mults) |
| `getFactionWorkTypes` | Get available work types |
| `getFactionFavor` | Get faction favor |
| `getFactionFavorGain` | Get favor gain on reset |
| `getCompanyFavor` | Get company favor |
| `getCompanyFavorGain` | Get favor gain on reset |
| `getCompanyPositions` | List all positions at company |
| `getCompanyPositionInfo` | Get position requirements |
| `getCrimeStats` | Get full crime stats |
| `getUpgradeHomeRamCost` | Get RAM upgrade cost |
| `getUpgradeHomeCoresCost` | Get cores upgrade cost |
| `getDarkwebPrograms` | List all darkweb programs |
| `getDarkwebProgramCost` | Get program price |
| `getHackingLevelRequirementOfProgram` | Get hacking level to create |
| `setFocus` | Set focus on work |
| `softReset` | Soft reset (without augs) |
| `b1tflum3` | BitNode flume |
| `destroyW0r1dD43m0n` | Destroy world daemon |
| `getSaveData` | Get save data |
| `exportGame` | Export game |
| `exportGameBonus` | Check if can get export bonus |
| `cat` | Display file content |
| `manualHack` | Manual hack from terminal |
| `getFactionInviteRequirements` | Get faction requirements |
| `getFactionEnemies` | Get faction enemies |

### 26. ADDITIONAL BLADEBURNER

| Endpoint | Description |
|----------|-------------|
| `getContractNames` | List all contracts |
| `getOperationNames` | List all operations |
| `getBlackOpNames` | List all black ops |
| `getNextBlackOp` | Get next available black op |
| `getBlackOpRank` | Get rank required for black op |
| `getGeneralActionNames` | List general actions |
| `getSkillNames` | List all skills |
| `getActionCountRemaining` | Get remaining action count |
| `getActionMaxLevel` | Get max level for action |
| `getActionCurrentLevel` | Get current action level |
| `getActionAutolevel` | Check if autolevel enabled |
| `setActionAutolevel` | Set autolevel |
| `setActionLevel` | Set action level |
| `getActionSuccesses` | Get success count |
| `getActionRepGain` | Get rep gain from action |
| `getTeamSize` | Get team size |
| `setTeamSize` | Set team size |
| `getCityEstimatedPopulation` | Get city population |
| `getCityCommunities` | Get city communities |
| `getCityChaos` | Get city chaos |
| `getCity` | Get current city |
| `switchCity` | Switch cities |
| `joinBladeburnerFaction` | Join Bladeburner faction |
| `getBonusTime` | Get bonus time |
| `nextUpdate` | Wait for next update |

### 27. ADDITIONAL GANG

| Endpoint | Description |
|----------|-------------|
| `renameMember` | Rename gang member |
| `getOtherGangInformation` | Get rival gang info |
| `canRecruitMember` | Check if can recruit |
| `getRecruitsAvailable` | Get available recruit slots |
| `respectForNextRecruit` | Respect needed for next recruit |
| `getTaskNames` | List all tasks |
| `getTaskStats` | Get task statistics |
| `getEquipmentNames` | List all equipment |
| `getEquipmentCost` | Get equipment cost |
| `getEquipmentType` | Get equipment type |
| `getEquipmentStats` | Get equipment stats |
| `getAscensionResult` | Preview ascension result |
| `getInstallResult` | Preview install result |
| `getChanceToWinClash` | Get territory clash chance |
| `getBonusTime` | Get bonus time |
| `nextUpdate` | Wait for next update |

### 28. ADDITIONAL CORPORATION

| Endpoint | Description |
|----------|-------------|
| `getConstants` | Get corp constants |
| `getIndustryData` | Get industry info |
| `getMaterialData` | Get material info |
| `getMaterial` | Get material in warehouse |
| `getProduct` | Get product info |
| `hasWarehouse` | Check if has warehouse |
| `getWarehouse` | Get warehouse info |
| `getUpgradeWarehouseCost` | Get upgrade cost |
| `setSmartSupply` | Set smart supply |
| `setSmartSupplyOption` | Set smart supply options |
| `bulkPurchase` | Bulk buy materials |
| `limitProductProduction` | Limit product production |
| `limitMaterialProduction` | Limit material production |
| `exportMaterial` | Export materials |
| `cancelExportMaterial` | Cancel export |
| `setMaterialMarketTA1` | Set Market-TA.I |
| `setMaterialMarketTA2` | Set Market-TA.II |
| `setProductMarketTA1` | Set product Market-TA.I |
| `setProductMarketTA2` | Set product Market-TA.II |
| `getHireAdVertCost` | Get AdVert cost |
| `getHireAdVertCount` | Get AdVert count |
| `getResearchCost` | Get research cost |
| `hasResearched` | Check if researched |
| `getOfficeSizeUpgradeCost` | Get office upgrade cost |
| `getOffice` | Get office info |
| `throwParty` | Throw office party |
| `buyTea` | Buy tea for office |
| `research` | Research a tech |
| `canCreateCorporation` | Check if can create corp |
| `hasUnlock` | Check if has unlock |
| `getUnlockCost` | Get unlock cost |
| `getUpgradeLevel` | Get upgrade level |
| `getUpgradeLevelCost` | Get upgrade cost |
| `getInvestmentOffer` | Get investment offer |
| `acceptInvestmentOffer` | Accept investment |
| `sellShares` | Sell corp shares |
| `buyBackShares` | Buy back shares |
| `bribe` | Bribe faction |
| `discontinueProduct` | Discontinue product |
| `issueNewShares` | Issue new shares |

### 29. ADDITIONAL SLEEVE

| Endpoint | Description |
|----------|-------------|
| `getTask` | Get current sleeve task |
| `getSleeveAugmentations` | Get sleeve augs |
| `getSleevePurchasableAugs` | Get purchasable augs |
| `getSleeveAugmentationPrice` | Get aug price for sleeve |
| `getSleeveAugmentationRepReq` | Get rep requirement |
| `setToBladeburnerAction` | Set to bladeburner |
| `purchaseSleeve` | Purchase new sleeve |
| `upgradeMemory` | Upgrade sleeve memory |
| `getSleeveCost` | Get sleeve cost |
| `getMemoryUpgradeCost` | Get memory upgrade cost |

### 30. ADDITIONAL HACKNET

| Endpoint | Description |
|----------|-------------|
| `maxNumNodes` | Get max node count |
| `hashCapacity` | Get hash capacity |
| `hashCost` | Get hash upgrade cost |
| `getHashUpgrades` | List all hash upgrades |
| `getHashUpgradeLevel` | Get upgrade level |
| `getStudyMult` | Get study multiplier |
| `getTrainingMult` | Get training multiplier |

### 31. ADDITIONAL GO (Analysis & Cheat)

| Endpoint | Description |
|----------|-------------|
| `goGetMoveHistory` | Get move history |
| `goGetCurrentPlayer` | Get current player turn |
| `goGetOpponent` | Get opponent info |
| **Analysis** | |
| `goAnalysisGetValidMoves` | Get valid moves |
| `goAnalysisGetLiberties` | Get liberties |
| `goAnalysisGetControlledEmptyNodes` | Get controlled nodes |
| `goAnalysisGetStats` | Get game statistics |
| **Cheat** | |
| `goCheatPlayTwoMoves` | Play two moves |
| `goCheatRemoveRouter` | Remove opponent router |
| `goCheatRepairOfflineNode` | Repair offline node |

### 32. ADDITIONAL STOCK

| Endpoint | Description |
|----------|-------------|
| `getConstants` | Get stock market constants |
| `getOrganization` | Get company for symbol |
| `getAskPrice` | Get ask price |
| `getBidPrice` | Get bid price |
| `getMaxShares` | Get max purchasable shares |
| `getPurchaseCost` | Calculate purchase cost |
| `getSaleGain` | Calculate sale gain |
| `purchaseWseAccount` | Purchase WSE account |
| `purchaseTixApi` | Purchase TIX API access |
| `getBonusTime` | Get bonus time |
| `nextUpdate` | Wait for next update |

### 33. ENUMS (Constants)

| Endpoint | Description |
|----------|-------------|
| `getEnums` | Get all game enums/constants |

**Available enums:**
- CityName, CrimeType, FactionWorkType, GymType
- JobName, JobField, LocationName, ToastVariant
- UniversityClassType, CompanyName, FactionName
- CodingContractName, PositionType, OrderType
- BladeburnerActionType, FragmentType, ProgramName
- DarknetResponseCode

### 34. FORMULAS (Complete)

| Endpoint | Description |
|----------|-------------|
| `mockServer` | Create mock server for formulas |
| `mockPlayer` | Create mock player for formulas |
| `mockPerson` | Create mock person for formulas |
| **reputation** | |
| `calculateFavorToRep` | Favor to rep conversion |
| `calculateRepToFavor` | Rep to favor conversion |
| `repFromDonation` | Rep from donation |
| `donationForRep` | Donation needed for rep |
| `sharePower` | Calculate share power |
| **skills** | |
| `calculateSkill` | Calculate skill level |
| `calculateExp` | Calculate exp needed |
| **hacking** | |
| `hackChance` | Calculate hack chance |
| `hackExp` | Calculate hack exp |
| `hackPercent` | Calculate hack percent |
| `growPercent` | Calculate grow percent |
| `growThreads` | Calculate threads needed |
| `hackTime` | Calculate hack time |
| `growTime` | Calculate grow time |
| `weakenTime` | Calculate weaken time |
| **hacknetNodes** | |
| `moneyGainRate` | Calculate money rate |
| `levelUpgradeCost` | Calculate level cost |
| `ramUpgradeCost` | Calculate RAM cost |
| `coreUpgradeCost` | Calculate core cost |
| `hacknetNodeCost` | Calculate node cost |
| `constants` | Get hacknet constants |
| **hacknetServers** | |
| `hashGainRate` | Calculate hash rate |
| `levelUpgradeCost` | Calculate level cost |
| `ramUpgradeCost` | Calculate RAM cost |
| `coreUpgradeCost` | Calculate core cost |
| `cacheUpgradeCost` | Calculate cache cost |
| `hashUpgradeCost` | Calculate hash upgrade cost |
| `serverCost` | Calculate server cost |
| `constants` | Get server constants |
| **gang** | |
| `wantedPenalty` | Calculate wanted penalty |
| `respectGain` | Calculate respect gain |
| `wantedLevelGain` | Calculate wanted gain |
| `moneyGain` | Calculate money gain |
| `ascensionPointsGain` | Calculate ascension points |
| `ascensionMultiplier` | Calculate ascension mult |
| **work** | |
| `crimeSuccessChance` | Calculate crime success |
| `crimeGains` | Calculate crime gains |
| `classGains` | Calculate class gains |
| `factionRepGain` | Calculate faction rep gain |
| `companyRepGain` | Calculate company rep gain |

---

### 35. FORMAT (Number Formatting)

| Endpoint | Description |
|----------|-------------|
| `formatNumber` | Format number with suffixes |
| `formatRam` | Format RAM value |
| `formatPercent` | Format as percentage |
| `formatTime` | Format time duration |

### 36. GO ANALYSIS (Complete)

| Endpoint | Description |
|----------|-------------|
| `getValidMoves` | Get all valid moves |
| `getChains` | Get stone chains |
| `getLiberties` | Get liberties for each point |
| `getControlledEmptyNodes` | Get controlled empty spaces |
| `getStats` | Get game statistics |
| `resetStats` | Reset statistics |
| `setTestingBoardState` | Set board for testing |
| `highlightPoint` | Highlight a point on board |
| `clearPointHighlight` | Clear point highlight |
| `clearAllPointHighlights` | Clear all highlights |

### 37. GO CHEAT (Complete)

| Endpoint | Description |
|----------|-------------|
| `getCheatSuccessChance` | Get cheat success chance |
| `getCheatCount` | Get number of cheats used |
| `removeRouter` | Remove opponent router |
| `playTwoMoves` | Play two consecutive moves |
| `repairOfflineNode` | Repair offline node |
| `destroyNode` | Destroy a node |

### 38. DARKNET FORMULAS

| Endpoint | Description |
|----------|-------------|
| `getAuthenticateTime` | Calculate auth time |
| `getHeartbleedTime` | Calculate heartbleed time |
| `getExpectedRamBlockRemoved` | Calculate RAM removal |

### 39. BLADEBURNER FORMULAS

| Endpoint | Description |
|----------|-------------|
| `skillMaxUpgradeCount` | Calculate max skill upgrades |

### 40. WORK FORMULAS (Complete)

| Endpoint | Description |
|----------|-------------|
| `crimeGains` | Calculate crime gains |
| `gymGains` | Calculate gym gains |
| `universityGains` | Calculate university gains |
| `factionGains` | Calculate faction work gains |
| `companyGains` | Calculate company work gains |

### 41. ADDITIONAL HACKING FORMULAS

| Endpoint | Description |
|----------|-------------|
| `growAmount` | Calculate exact grow amount |

### 42. CORPORATION ADDITIONAL

| Endpoint | Description |
|----------|-------------|
| `sellDivision` | Sell/close a division |

### 43. NETSCRIPT PORT OBJECT

When you call `getPortHandle()`, returns object with:

| Method | Description |
|--------|-------------|
| `write` | Write to port |
| `tryWrite` | Try write (non-blocking) |
| `nextWrite` | Wait for next write |
| `read` | Read from port |
| `peek` | Peek without removing |
| `full` | Check if port full |
| `empty` | Check if port empty |
| `clear` | Clear port |

### 44. CODING CONTRACT ADDITIONAL

| Endpoint | Description |
|----------|-------------|
| `getContract` | Get full contract info |
| `createDummyContract` | Create test contract |
| `getContractTypes` | List all contract types |

### 45. GRAFTING ADDITIONAL

| Endpoint | Description |
|----------|-------------|
| `waitForOngoingGrafting` | Wait for graft completion |

### 46. MISSED NS.HEART

| Endpoint | Description |
|----------|-------------|
| `ns.heart.break()` | Get current karma (hidden function) |

### 47. MISSED GO FUNCTIONS

| Endpoint | Description |
|----------|-------------|
| `makeMove` | Place a stone on the board |
| `opponentNextTurn` | Wait for opponent's move |

### 48. MISSED CORPORATION FUNCTIONS

| Endpoint | Description |
|----------|-------------|
| `makeProduct` | Start developing a product |
| `sellProduct` | Set product sale price |
| `setJobAssignment` | Assign employees to jobs |
| `setMaterialMarketTA1` | Set Material Market-TA.I |
| `setMaterialMarketTA2` | Set Material Market-TA.II |
| `setProductMarketTA1` | Set Product Market-TA.I |
| `setProductMarketTA2` | Set Product Market-TA.II |
| `setSmartSupplyOption` | Configure smart supply |

### 49. MISSED SLEEVE FUNCTIONS

| Endpoint | Description |
|----------|-------------|
| `setToFactionWork` | Set sleeve to faction work |
| `setToUniversityCourse` | Set sleeve to university |

### 50. MISSED STOCK FUNCTIONS

| Endpoint | Description |
|----------|-------------|
| `has4SData` | Check if has 4S data |
| `has4SDataTixApi` | Check if has 4S TIX API |
| `purchase4SMarketData` | Purchase 4S data |
| `purchase4SMarketDataTixApi` | Purchase 4S TIX API |

---

## FINAL SUMMARY

| Category | Endpoints |
|----------|-----------|
| Player State | 9 |
| Terminal | 3 + 37 commands |
| Scripts | 8 |
| Servers | 13 |
| Hacking | 9 |
| Singularity | 50+ |
| Hacknet | 22 |
| Stock Market | 30 |
| Gang | 26 |
| Bladeburner | 41 |
| Corporation | 66 |
| Sleeve | 22 |
| Coding Contracts | 11 |
| Grafting | 6 |
| Go + Analysis + Cheat | 26 |
| Stanek | 11 |
| Infiltration | 2 |
| Cloud | 8 |
| Darknet | 22 |
| UI | 15 |
| Ports | 7 + 8 (handle object) |
| Share | 2 |
| Format | 4 |
| Formulas (all) | 55+ |
| Enums | 19 types |
| **TOTAL** | **505 unique functions** |

**Verified against NetscriptDefinitions.d.ts:**
- File size: 11,110 lines
- Unique function signatures: 505

---

## GAME SYSTEMS NOT ACCESSIBLE VIA API

These exist in the game but are UI-only (no scripting API):

1. **Casino** - Blackjack, Roulette, CoinFlip, SlotMachine (random gambling)
2. **Arcade** - Minigames
3. **Infiltration gameplay** - The actual minigames (only rewards queryable)
4. **Literature/Messages** - Story content (readable via cat command)
5. **Achievements display** - Full achievement system (only unlocked list available)
