# Customer LTV & CLV Calculator

Calculates what each customer is really worth from order history, subscription records, cohort survival counts, or a quick retention check. Returns per-customer P(alive), expected purchases, horizon and lifetime CLV with P10 to P90 ranges, customer equity, at-risk lists, retention curves, LTV:CAC, and CAC payback. The same file and settings return the same numbers.

| | |
|---|---|
| **Registry name** | `ai.saifs/customer-lifetime-value` |
| **Endpoint** | `https://customer-lifetime-value-mcp.saifs.ai/mcp` |
| **Transport** | Streamable HTTP (remote, nothing to install) |
| **Auth** | OAuth 2.1 — PKCE (S256) and dynamic client registration; your client opens a sign-in page on first use |
| **Publisher** | [SAIFS AI](https://saifs.ai) |

## Install

### VS Code / GitHub Copilot

Add to `.vscode/mcp.json` (workspace) or your user `mcp.json`:

```json
{
  "servers": {
    "saifs-customer-lifetime-value": {
      "type": "http",
      "url": "https://customer-lifetime-value-mcp.saifs.ai/mcp"
    }
  }
}
```

Then start the server from the MCP view and sign in when prompted.

### Claude (claude.ai, Desktop)

Settings → Connectors → **Add custom connector**, and paste:

```
https://customer-lifetime-value-mcp.saifs.ai/mcp
```

### Claude Code

```bash
claude mcp add --transport http saifs-customer-lifetime-value https://customer-lifetime-value-mcp.saifs.ai/mcp
```

### Any other MCP client

Point it at `https://customer-lifetime-value-mcp.saifs.ai/mcp` using the Streamable HTTP transport. The server returns `401` with a
`WWW-Authenticate: Bearer … resource_metadata=…` challenge, so OAuth-aware clients sign in automatically.

## Tools

| Tool | What it does |
|---|---|
| `customer_lifetime_value` | Scores up to 2,500 rows — orders, subscriptions, cohort survival, a summary, or a transition matrix — and also runs the quick CLV formula. Returns decision cards, P(alive), horizon and lifetime CLV, customer equity, and LTV:CAC. |
| `customer_lifetime_value_get_engine` | For books over 2,500 rows, or when customer rows must stay in your environment: returns a numpy-only Python script that runs the same engine locally. |

## More detail

Which model is used, what a CLV figure means, and how to send orders or subscriptions are in [docs/README.md](docs/README.md).

## Example prompts

- “Here is our order export. What is each customer's 12-month CLV, and who are we about to lose?”
- “What is expected lifetime and LTV from this cohort survival table?”
- “Is this channel CAC worth it at our gross margin?”

## Support

- Website: https://saifs.ai
- Issues: https://github.com/Saify-Technologies/saifs-ai-mcps-docs/issues
- Privacy: https://saifs.ai/privacy_policy
