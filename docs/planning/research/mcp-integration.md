# MCP Integration Research for Bitburner AI Agent

## Overview

The Model Context Protocol (MCP) is an open standard for connecting AI agents to external tools and data sources. It was introduced by Anthropic in November 2024 and has become the de-facto standard for AI-tool integration.

**Key Insight:** Rather than extending the existing Remote API, we should build a **native MCP server** for Bitburner. This provides the best integration with Claude Code.

---

## MCP Architecture

### Core Primitives

MCP provides three core primitives:

| Primitive | Description | Use in Bitburner |
|-----------|-------------|------------------|
| **Tools** | Functions the AI can call | Game actions (hack, grow, buy, etc.) |
| **Resources** | Data the AI can read | Game state (servers, player, etc.) |
| **Prompts** | Predefined conversation starters | Game strategies, tutorials |

### Transport Options

| Transport | Description | Recommended? |
|-----------|-------------|--------------|
| **HTTP** | Remote server, stateless | YES - Best for production |
| **SSE** | Server-Sent Events (deprecated) | NO |
| **stdio** | Local process, bidirectional | YES - Best for development |

### Message Format

MCP uses JSON-RPC 2.0, which is the SAME protocol as the existing Remote API:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "hack",
    "arguments": {
      "target": "n00dles"
    }
  }
}
```

---

## Claude Code Integration

### Adding the Bitburner MCP Server

Users would connect to Bitburner with a simple command:

```bash
# HTTP transport (game running remotely)
claude mcp add --transport http bitburner http://localhost:9990/mcp

# stdio transport (local development)
claude mcp add --transport stdio bitburner -- npx bitburner-mcp-server
```

### Configuration Scopes

| Scope | Location | Use Case |
|-------|----------|----------|
| `local` | `~/.claude.json` | Personal dev setup |
| `project` | `.mcp.json` | Team shared config |
| `user` | `~/.claude.json` | Cross-project access |

### OAuth Support

For hosted Bitburner instances, MCP supports OAuth 2.0:

```bash
claude mcp add --transport http bitburner https://bitburner.example.com/mcp
# Use /mcp command in Claude Code to authenticate
```

---

## MCP Server Implementation

### Tool Definition Example

```typescript
{
  name: "ns_hack",
  description: "Hack a server to steal money. Returns money stolen or 0 on failure.",
  inputSchema: {
    type: "object",
    properties: {
      host: {
        type: "string",
        description: "Hostname of the server to hack"
      },
      opts: {
        type: "object",
        properties: {
          threads: { type: "number" },
          stock: { type: "boolean" }
        }
      }
    },
    required: ["host"]
  }
}
```

### Resource Definition Example

```typescript
{
  uri: "bitburner://player/stats",
  name: "Player Statistics",
  description: "Current player money, skills, and multipliers",
  mimeType: "application/json"
}
```

### Dynamic Tool Updates

MCP supports `list_changed` notifications - when the game state changes (e.g., player unlocks Singularity API), the server can notify Claude Code that new tools are available.

---

## Integration Architecture

### Option 1: Extend Existing Remote API with MCP Layer

```
Claude Code <--MCP--> MCP Adapter <--JSON-RPC--> Bitburner Remote API
```

**Pros:** Minimal changes to game code
**Cons:** Translation layer adds complexity, duplicate endpoints

### Option 2: Native MCP Server in Bitburner (RECOMMENDED)

```
Claude Code <--MCP--> Bitburner (built-in MCP server)
```

**Pros:** Direct integration, single source of truth, full MCP features
**Cons:** More extensive game modifications

### Option 3: Standalone MCP Server Process

```
Claude Code <--MCP--> bitburner-mcp-server <--WebSocket--> Bitburner
```

**Pros:** Separation of concerns, can work with unmodified game
**Cons:** Extra process to manage, potential state sync issues

---

## Recommended Approach: Hybrid

Build **both**:

1. **Native MCP Server** (Option 2) - Built into the game for best experience
2. **Standalone MCP Server** (Option 3) - For users who can't modify the game

The native server exposes HTTP MCP endpoint at `http://localhost:PORT/mcp` alongside the existing WebSocket Remote API.

---

## Tool Organization

Based on the API audit, organize tools into namespaces:

```
# Core
ns.hack, ns.grow, ns.weaken
ns.run, ns.exec, ns.kill

# Player
ns.player.getMoney, ns.player.getSkills

# Servers
ns.server.get, ns.server.scan, ns.server.nuke

# Singularity (automation)
ns.singularity.travel, ns.singularity.work

# ... etc for each namespace
```

Claude Code will automatically search and discover these tools using MCP Tool Search when there are many (>10% of context).

---

## Resources to Expose

| Resource URI | Content |
|--------------|---------|
| `bitburner://player` | Full player object |
| `bitburner://servers` | All server data |
| `bitburner://scripts` | Running scripts |
| `bitburner://terminal/history` | Terminal output |
| `bitburner://files/{server}/{path}` | File contents |

---

## Event Notifications

MCP supports server-to-client notifications. We can use these for:

```typescript
// When money changes significantly
{
  "method": "notifications/resources/updated",
  "params": {
    "uri": "bitburner://player"
  }
}

// When a script finishes
{
  "method": "notifications/message",
  "params": {
    "level": "info",
    "data": "Script hack.js on n00dles completed"
  }
}
```

---

## Security Considerations

1. **Local-only by default** - MCP server only binds to localhost
2. **Optional authentication** - API key or OAuth for remote access
3. **Rate limiting** - Prevent abuse
4. **Permission levels** - Read-only vs full access modes

---

## Sources

- [Model Context Protocol Official](https://modelcontextprotocol.io/)
- [Claude Code MCP Documentation](https://code.claude.com/docs/en/mcp)
- [MCP GitHub](https://github.com/modelcontextprotocol)
- [Anthropic MCP Announcement](https://www.anthropic.com/news/model-context-protocol)
