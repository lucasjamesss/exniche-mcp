# Installing exNiche

exNiche is a remote MCP server. There is nothing to download, build or configure, and no API key is needed.

Add this server to your MCP settings:

```json
{
  "mcpServers": {
    "exniche": {
      "type": "streamableHttp",
      "url": "https://exniche.com/mcp"
    }
  }
}
```

If the client supports only stdio, use the bridge instead:

```json
{
  "mcpServers": {
    "exniche": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://exniche.com/mcp"]
    }
  }
}
```

Check the install by calling `search_products` with `{"query": "espresso machine", "country": "AU"}`. It returns listings with
price, store and product url.
