# Start with FluxProof

The full guide is the [FluxProof Quickstart](https://fluxproof.steellantern.com/quickstart?ref=github).

## 1. Make a free account

A person signs up with an email at [fluxproof.steellantern.com/account](https://fluxproof.steellantern.com/account?ref=github). No card, no end date. A free account watches three pages, looks at each once a day, and mails you when one changes.

## 2. Connect your assistant

**Claude** signs in with a button. Add this address as a custom connector:

```text
https://fluxproof.steellantern.com/claude/mcp
```

**Codex** signs in too:

```bash
codex mcp add fluxproof --url https://fluxproof.steellantern.com/chatgpt/mcp
```

**Clients that send a token** (Streamable HTTP):

```text
https://fluxproof.steellantern.com/mcp
```

Make a token at [Tokens for AI assistants](https://fluxproof.steellantern.com/account/ai) and send it as `Authorization: Bearer <token>`. **Read only** sees your pages, what changed and your saved copies. **Read and watch** also tests a page, starts watching one, looks at it now, pauses it, and changes how it is watched. No token can sign in, pay, cancel or delete.

`fluxproof_offer` and a few page tests a day work without a token.

## 3. Watch a page

Ask your assistant: "Use FluxProof to watch https://example.com/pricing."

The first look saves how the page reads now. It is not a change. After that, "What changed on my pages this week?" shows each change with the text before and after.

## REST

A page test needs no key:

```bash
curl -X POST https://fluxproof.steellantern.com/v1/preflight \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```

The rest of the API uses the key of a paid plan:

```bash
curl -X POST https://fluxproof.steellantern.com/v1/monitors \
  -H "Authorization: Bearer $FLUXPROOF_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/pricing","label":"Pricing","watch_terms":["price"],"interval_minutes":15}'
```

Paid plans look every 15 minutes. Evidence plans look at chosen pages every minute and save a sealed, dated copy of each change they find. [Plans and prices today](https://fluxproof.steellantern.com/#pricing).

## A pass bought by an agent

An agent with its owner's authority to pay can buy the $9 Monitor Pass (30 days, 5 pages) in one call. FluxProof tests the page first; if it cannot be read, you get `424` and no charge. Otherwise you get a `402` Stripe payment challenge. Send the same request again with the payment credential and you get `201` and the key. The `idempotency_key` is 24 to 120 characters of `A-Z a-z 0-9 _ -`; use the same one again when you retry.

```bash
curl -X POST https://fluxproof.steellantern.com/v1/passes \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","idempotency_key":"'"$(openssl rand -hex 16)"'"}'
```

## More

[API](https://fluxproof.steellantern.com/openapi.json) · [Offers for programs](https://fluxproof.steellantern.com/.well-known/agent-commerce.json) · [MCP card](https://fluxproof.steellantern.com/.well-known/mcp/server-card.json) · [Policies](https://fluxproof.steellantern.com/policies)

This repository holds documentation, metadata and examples. The FluxProof service itself is not in it.
