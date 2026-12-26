# Installing FluxProof in Cline (and other MCP clients)

FluxProof is a hosted (remote) MCP server. There is nothing to download, build or run.

## Steps

1. The person makes a free account at https://fluxproof.steellantern.com/account (an email, no card) and a token at https://fluxproof.steellantern.com/account/ai.
2. Open Cline's MCP settings file (`cline_mcp_settings.json`) from the MCP Servers panel.
3. Add this entry inside `mcpServers`, with the token in place of `YOUR_TOKEN`:

```json
{
  "mcpServers": {
    "fluxproof": {
      "type": "streamableHttp",
      "url": "https://fluxproof.steellantern.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" },
      "disabled": false
    }
  }
}
```

4. Save the file. Cline connects and lists the tools.

Without the `headers` line the server still connects: `fluxproof_offer` and a few page tests a day work without a token.

## Other clients

- Claude Code: `claude mcp add --transport http fluxproof https://fluxproof.steellantern.com/claude/mcp`, then sign in when it asks.
- Codex: `codex mcp add fluxproof --url https://fluxproof.steellantern.com/chatgpt/mcp`, then sign in when it asks.
- Any other client that can send a header: `https://fluxproof.steellantern.com/mcp` with the same header.

## Check it works

Ask: "List my FluxProof pages." A new account has none yet. Then: "Use FluxProof to watch https://example.com/." A token can never pay for anything.
