# MCP Server — Unity Docs (Coming Soon)

This folder will contain an MCP (Model Context Protocol) server that gives Claude **live access** to:

- `docs.unity3d.com/6000.0` — Official Unity 6 API reference
- `learn.unity.com` — Unity Learn tutorials
- `discussions.unity.com` — Community solutions

## Planned tools

| Tool | Description |
|------|-------------|
| `search_unity_docs` | Full-text search across all Unity 6 documentation |
| `get_unity_api` | Fetch a specific class/method documentation |
| `get_unity_tutorial` | Fetch a Unity Learn tutorial |
| `search_unity_forum` | Search solved issues on Unity Discussions |

## Installation (when available)

```json
// .claude/settings.json
{
  "mcpServers": {
    "unity-docs": {
      "command": "python",
      "args": ["mcp/unity_mcp_server.py"]
    }
  }
}
```

## Status

🔜 In development. Contributions welcome!
