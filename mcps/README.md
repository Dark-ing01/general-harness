# MCP Configuration

This folder contains MCP (Model Context Protocol) server definitions that are merged into the global agent configuration at `~/.pi/agent/mcp.json`.

## Configuration

Each server is defined with:

- `command`: The executable to run (typically via `npx`)
- `args`: Arguments passed to the command
- `description`: A brief description of what the server offers
- `enabled`: Whether the server is enabled by default (optional, defaults to true)
- `exposure`: How tools from this server are exposed to the model (optional)
- `toolExposure`: Which specific tools from this server are exposed (optional)

## Adding or updating servers

1. Add or modify a server definition in the appropriate JSON file in this folder
2. Run `/mcp` in the Pi agent to inspect or modify servers
3. Run `/reload` to pick up configuration changes

## Server configuration examples

### Stdio server (local command)

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["@upstash/context7-mcp"],
      "description": "Fetch up-to-date documentation for libraries and frameworks"
    }
  }
}
```

### HTTP server (remote)

```json
{
  "mcpServers": {
    "docs": {
      "url": "https://example.com/mcp",
      "headers": { "Authorization": "Bearer ${DOCS_TOKEN}" },
      "description": "Search and read the product documentation"
    }
  }
}
```

## Server configuration rules

- Server names may contain only letters, digits, `_`, and `-`
- Tools are named `mcp__<server>__<tool>`, with special characters replaced by `_`
- Names that differ only in `-` and `_` count as the same server
- Project-level configuration overrides user-level configuration for the same name
- Server configuration is merged into `~/.pi/agent/mcp.json` (user) and `.pi/mcp.json` (project)

## Verification

After making changes:

1. Run `pi mcp list` to verify the server is configured
2. Run `/mcp` in an interactive Pi session to inspect the server
3. Run `/reload` to apply configuration changes

## Adding to the global configuration

The `mcps/` directory is automatically merged into `~/.pi/agent/mcp.json` during agent initialization. No manual merging is required.