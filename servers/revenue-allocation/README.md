# Revenue Recognition: ASC 606

Splits a bundled contract price across each promised item by standalone selling price. Returns an SSP for each item, the allocation, a recognition schedule, and an audit pack with paragraph cites under ASC 606, IFRS 15, or Ind AS 115. The same contract and settings return the same numbers.

| | |
|---|---|
| **Registry name** | `ai.saifs/revenue-allocation` |
| **Endpoint** | `https://revenue-allocation-mcp.saifs.ai/mcp` |
| **Transport** | Streamable HTTP (remote, nothing to install) |
| **Auth** | OAuth 2.1 — PKCE (S256) and dynamic client registration; your client opens a sign-in page on first use |
| **Publisher** | [SAIFS AI](https://saifs.ai) |

## Install

### VS Code / GitHub Copilot

Add to `.vscode/mcp.json` (workspace) or your user `mcp.json`:

```json
{
  "servers": {
    "saifs-revenue-allocation": {
      "type": "http",
      "url": "https://revenue-allocation-mcp.saifs.ai/mcp"
    }
  }
}
```

Then start the server from the MCP view and sign in when prompted.

### Claude (claude.ai, Desktop)

Settings → Connectors → **Add custom connector**, and paste:

```
https://revenue-allocation-mcp.saifs.ai/mcp
```

### Claude Code

```bash
claude mcp add --transport http saifs-revenue-allocation https://revenue-allocation-mcp.saifs.ai/mcp
```

### Any other MCP client

Point it at `https://revenue-allocation-mcp.saifs.ai/mcp` using the Streamable HTTP transport. The server returns `401` with a
`WWW-Authenticate: Bearer … resource_metadata=…` challenge, so OAuth-aware clients sign in automatically.

## Tools

| Tool | What it does |
|---|---|
| `revenue_allocation` | Allocates one contract, up to 2,000 lines and 100,000 SSP observations. One job per call: `allocate_transaction_price`, `estimate_ssp`, `explain_allocation`, `modification_treatment`, `recognition_schedule`, or `residual_check`. Omit `job` and the inputs choose it. |
| `revenue_allocation_get_engine` | For more than one contract, anything over those caps, or when the rows must stay in your environment: returns a numpy-only Python script that runs the same engine locally. |

## More detail

How standalone selling price is estimated, how a discount is allocated, and how to send a contract are in [docs/README.md](docs/README.md).

## Example prompts

- “Allocate this $100 bundle across licence, implementation and support under ASC 606.”
- “Is our SSP for support well established?”
- “Customer added 50 seats mid-year: prospective or catch-up?”
- “Build the revenue schedule for this contract by month.”

## Support

- Website: https://saifs.ai
- Issues: https://github.com/Saify-Technologies/saifs-ai-mcps-docs/issues
- Privacy: https://saifs.ai/privacy_policy
