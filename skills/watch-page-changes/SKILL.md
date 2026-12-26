---
name: watch-page-changes
description: Watch a public web page (pricing, terms, policy, changelog) with FluxProof, see what changed with the text before and after, and get dated copies. Use when someone wants to know when a page changes, asks what changed on the pages they watch, or needs to show what a page said and when. Free for three pages.
---

# Watch public pages with FluxProof

Use this when someone wants to be told when a public page changes (a competitor's prices, a supplier's terms, a changelog, a regulator's page), or needs to show what a page said on a date.

## 1. Connect

Remote MCP server (Streamable HTTP):

```
https://fluxproof.steellantern.com/mcp
```

The person makes a free account at https://fluxproof.steellantern.com/account (an email, no card), then a token at https://fluxproof.steellantern.com/account/ai. Send it as `Authorization: Bearer <token>`. Choose "Read and watch" to start watching pages, "Read only" to only look. Never ask the person to paste a token into the chat; it belongs in the client's settings. Claude (`https://fluxproof.steellantern.com/claude/mcp`) and Codex (`https://fluxproof.steellantern.com/chatgpt/mcp`) sign in with a button instead.

## 2. Start watching

1. `fluxproof_preflight` with the full address tests whether the page can be read. If it cannot, say so and stop.
2. `fluxproof_create_monitor` with `url` and a `label` starts watching. Optional: `watch_terms` such as `["price"]`, `part` to compare only one part of the page, `alert_when` for a text that appears or disappears.

The first look saves how the page reads now. It is not a change. Each call adds a page, so do not repeat it for the same address: `fluxproof_list_monitors` shows what is watched already.

A free account watches three pages once a day. Paid plans look every 15 minutes and can look at chosen pages every minute (`fluxproof_update_monitor` with `every_minute`). `fluxproof_offer` gives today's prices. Only the person can buy a plan.

## 3. Say what changed

- "What is new?": `fluxproof_list_changes` with `since`, for all pages at once.
- One page: `fluxproof_list_changes` with its `monitor_id`.
- "Look now": `fluxproof_check_now`.
- A dated copy: `fluxproof_get_proof`, on Evidence and Records plans. Each download link works for an hour.

Give the text before and after, and the time it was seen. When nothing changed, say that. A change says what the page showed when FluxProof looked; it does not say why it changed or whether it is true.

## 4. Fewer emails

`fluxproof_set_alerts` sets how many alert emails go out in 24 hours, on the Evidence plans. What does not fit waits and comes in one email.

More: [API](https://fluxproof.steellantern.com/openapi.json), [policies](https://fluxproof.steellantern.com/policies).
