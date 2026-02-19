# Bitburner AI API (MCP Server)

A fork of [Bitburner](https://github.com/bitburner-official/bitburner-src) with an embedded MCP (Model Context Protocol) server that enables AI agents to autonomously play the game.

## Project Goal

Build an expanded API that allows AI agents (specifically Claude Code) to:
- Connect via MCP protocol
- Execute all 500+ game functions
- Receive real-time events via subscriptions
- Autonomously play while users watch

## Repository Structure

```
bitburner-ai-api/
├── API_AUDIT.md                 # Complete audit of 505+ API endpoints
├── IMPLEMENTATION_PROMPT.md     # One-shot implementation prompt for all 7 phases
├── bitburner-src/               # Full Bitburner game source code
└── docs/
    └── planning/
        ├── rough-idea.md        # Original project concept
        ├── idea-honing.md       # Requirements decisions
        ├── research/
        │   ├── api-audit-gaps.md       # Missing APIs identified
        │   ├── codebase-structure.md   # Bitburner architecture analysis
        │   ├── mcp-integration.md      # MCP protocol research
        │   └── websocket-events.md     # Event system design
        ├── design/
        │   ├── architecture.md         # Full system architecture
        │   └── implementation-plan.md  # 8-phase implementation plan
        └── implementation/
            ├── phase1-foundation.md              # Phase 1 task breakdown
            ├── phase2-core-apis.md               # Phase 2 task breakdown
            ├── phase3-7-remaining.md             # Phases 3-7 task breakdown
            └── PHASE1_IMPLEMENTATION_PACKAGE.md  # Copy-paste ready code
```

## Implementation Phases

1. **Foundation** - MCP server, types, transport layer
2. **Core APIs** - Essential gameplay (hack, grow, weaken, script management)
3. **Game State** - Server info, player stats, purchased servers
4. **Navigation** - Singularity functions, programs, factions
5. **Advanced** - Hacknet, Sleeves, Gang, Corporation
6. **Events** - Real-time WebSocket subscriptions
7. **Polish** - Error handling, testing, documentation

## Quick Start (For Implementation)

The `IMPLEMENTATION_PROMPT.md` file contains a complete, copy-paste ready prompt that an AI agent can execute to implement all 7 phases. It includes:
- Checklist format for each phase
- Verification steps for each component
- Test code snippets
- Pre-written boilerplate code (in Phase 1 package)

## Key Technical Decisions

- **MCP embedded in game** (not separate server)
- **Replace Remote File API** with MCP (not keep both)
- **Local-only** (no authentication required)
- **Events in Phase 2** (early, not late)
- **Auto-generate docs** from types
- **Integration tests** (not unit tests)

## MCP Connection

Once implemented, connect Claude Code:
```bash
claude mcp add --transport http bitburner http://localhost:9990/mcp
```

## License

Bitburner source code is under its original license. Planning documents are provided for implementation purposes.
