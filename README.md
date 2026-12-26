# FluxProof

Prove what a web page said, even after it changes. FluxProof watches the public pages you name, tells you what changed, and on the Evidence plans keeps a sealed, dated copy of every version it finds. A [Steel Lantern](https://steellantern.com) product.

**[Open FluxProof](https://fluxproof.steellantern.com/?ref=github)** · [Quickstart](QUICKSTART.md) · [Connect Claude](https://fluxproof.steellantern.com/claude) · [API](https://fluxproof.steellantern.com/openapi.json) · [Policies](https://fluxproof.steellantern.com/policies)

## Use it from an AI assistant

Remote MCP server (Streamable HTTP):

```text
https://fluxproof.steellantern.com/mcp
```

Claude signs in with a button at `https://fluxproof.steellantern.com/claude/mcp`, and Codex with `codex mcp add fluxproof --url https://fluxproof.steellantern.com/chatgpt/mcp`. Assistants without a sign-in of their own use a token: [make an account](https://fluxproof.steellantern.com/account) with your email, then make a token under [Tokens for AI assistants](https://fluxproof.steellantern.com/account/ai) and send it as `Authorization: Bearer <token>`.

There are two kinds of token. **Read only** sees your pages, what changed and your saved copies. **Read and watch** also does the daily work for you. Neither can sign in, pay, cancel or delete.

| Tool | What it does | Token |
|---|---|---|
| `fluxproof_preflight` | Tests one public page and says whether it can be watched | none, or Read and watch |
| `fluxproof_offer` | Shows the plans and prices. Buys nothing | none |
| `fluxproof_get_free_key` | Says where a person makes a free account | none |
| `fluxproof_list_monitors` | Lists your pages and where your alert emails stand | Read only |
| `fluxproof_list_changes` | Shows what changed, on one page or on all of them since a given time | Read only |
| `fluxproof_get_proof` | Lists the sealed copies of a page, each with a download link that works for an hour | Read only |
| `fluxproof_create_monitor` | Starts watching a page and looks at it right away | Read and watch |
| `fluxproof_check_now` | Looks at a page now | Read and watch |
| `fluxproof_update_monitor` | Sets the name, a price floor, the part to compare, the text to look for, or the every-minute watch | Read and watch |
| `fluxproof_set_alerts` | Sets how many alert emails you get in 24 hours | Read and watch |
| `fluxproof_pause_monitor` | Pauses a page or starts it again | Read and watch |
| `fluxproof_delete_monitor` | Stops watching a page for good | only the key of a paid plan |

Good first questions: "Watch this pricing page for me." "What changed on my pages since yesterday?" "Get me the saved copy of the terms from last week."

## What it does

- **Looks often.** Paid plans look every 15 minutes. Evidence plans also look at chosen pages every minute: 5 pages on Starter, 30 on Pro.
- **Never writes over a copy.** Each change is a copy of its own, linked to the one before it. When a change is put back, the way back is saved too.
- **Dates every copy from outside.** Evidence copies are signed and carry a time stamp from an independent time service. Anyone can check one on the [free checker](https://fluxproof.steellantern.com/verify), without an account.
- **Tells you what matters.** On the Evidence plans, prices, rates, dates, rules and the words you watch are mailed at once. Small changes come together once a day. You choose the most emails you get in 24 hours; what does not fit waits and comes in one email.
- **Talks to your systems.** Signed HTTPS webhooks on the Monitor Pass and Evidence Pro, a REST API, and MCP.

## Plans

| Plan | Price | Pages | Looks | Keeps |
|---|---|---|---|---|
| Free | $0, no card, no end date | 3 | once a day, with an email when one changes | the changes; one sealed copy a day on request |
| Monitor Pass | $9 for 30 days | 5 | every 15 minutes, 1 of them every minute | full history of changes, webhooks |
| Evidence Starter | $29 a month | 25 | every 15 minutes, 5 of them every minute | a sealed copy of each change it finds |
| Evidence Pro | $99 a month | 150 | every 15 minutes, 30 of them every minute | a sealed copy of each change it finds, webhooks |
| Records | $49 a month | one investment adviser's website, up to 1,000 pages | up to 200 main pages every hour, the rest every day | every version found, with its dates, a second copy, an exam folder |

Evidence Starter can be tried free for 14 days with a card. [Plans and prices today](https://fluxproof.steellantern.com/#pricing).

## Try it without an account

[Check a public page in your browser](https://fluxproof.steellantern.com/examples/public-page?ref=github), or run the dependency-free [Node.js example](examples/preflight.mjs):

```bash
node examples/preflight.mjs https://example.com/
```

It says whether a page can be watched. It creates nothing and charges nothing. There is also an [n8n workflow](guides/n8n/README.md) for the same check.

## What it reads

Public HTTP and HTTPS pages: text, HTML, JSON and XML up to 3 MB. On the Evidence plans, pages that are built by scripts or refuse plain requests are opened in a full browser, at most once an hour. FluxProof never signs in to a site and never solves a bot check. A copy shows what the page said when we looked; it does not say whether that is true.

## Support and licence

Write to bryan@steellantern.com or [open an issue](https://github.com/steel-lantern/fluxproof-agent-card/issues). Never post keys, card data, passwords or private addresses.

The documentation, metadata and examples here are MIT licensed under [LICENSE](LICENSE). The FluxProof service itself is not in this repository and is not licensed here.
