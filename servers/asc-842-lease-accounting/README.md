# ASC 842 Lease Accounting: IFRS 16 & Ind AS 116 Schedules

Measures the lease liability, the right-of-use asset, the amortization schedule, and the journal entries for each lease under ASC 842, IFRS 16, or Ind AS 116. Classification, modifications, portfolio totals, and disclosures come back in the same call. The same lease and settings return the same numbers.

| | |
|---|---|
| **Registry name** | `ai.saifs/asc-842-lease-accounting` |
| **Endpoint** | `https://lease-accounting-mcp.saifs.ai/mcp` |
| **Transport** | Streamable HTTP (remote, nothing to install) |
| **Auth** | OAuth 2.1 — PKCE (S256) and dynamic client registration; your client opens a sign-in page on first use |
| **Publisher** | [SAIFS AI](https://saifs.ai) |

## Install

### VS Code / GitHub Copilot

Add to `.vscode/mcp.json` (workspace) or your user `mcp.json`:

```json
{
  "servers": {
    "saifs-asc-842-lease-accounting": {
      "type": "http",
      "url": "https://lease-accounting-mcp.saifs.ai/mcp"
    }
  }
}
```

Then start the server from the MCP view and sign in when prompted.

### Claude (claude.ai, Desktop)

Settings → Connectors → **Add custom connector**, and paste:

```
https://lease-accounting-mcp.saifs.ai/mcp
```

### Claude Code

```bash
claude mcp add --transport http saifs-asc-842-lease-accounting https://lease-accounting-mcp.saifs.ai/mcp
```

### Any other MCP client

Point it at `https://lease-accounting-mcp.saifs.ai/mcp` using the Streamable HTTP transport. The server returns `401` with a
`WWW-Authenticate: Bearer … resource_metadata=…` challenge, so OAuth-aware clients sign in automatically.

## Tools

| Tool | What it does |
|---|---|
| `lease_accounting` | Measures up to 1,000 leases in one call: classification, commencement measurement, amortization schedule, journal entries, modification, portfolio summary, and disclosures. A missing discount rate is refused. |
| `lease_accounting_get_engine` | For more than 1,000 leases, or when the register must stay in your environment: returns a numpy-only Python script that runs the same engine locally. |

## More detail

How the liability is discounted, how an operating lease is straight-lined, and how to send a lease are in [docs/README.md](docs/README.md).

## Example prompts

- “Build the ASC 842 schedule for this warehouse lease: ₹2,50,000 a month in advance, 5 years, 3% annual escalation, IBR 9%.”
- “Is this equipment lease finance or operating under ASC 842? Fair value $45,000, 5 payments of $10,000.”
- “We extended the office lease by 2 years at a higher rent from 1 April. Remeasure it and give me the journal entries.”
- “Give me the IFRS 16 maturity analysis and weighted-average discount rate for all 37 leases at year end.”

## Support

- Website: https://saifs.ai
- Issues: https://github.com/Saify-Technologies/saifs-ai-mcps-docs/issues
- Privacy: https://saifs.ai/privacy_policy
