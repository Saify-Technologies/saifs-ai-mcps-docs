# SAIFS AI — MCP servers

Hosted [Model Context Protocol](https://modelcontextprotocol.io) servers from [SAIFS AI](https://saifs.ai) for sales,
inventory, marketing, HR, education, logistics, collections, procurement, finance, operations, media generation and travel.
Every server is remote (Streamable HTTP) with OAuth 2.1 sign-in, so there is nothing to install — add
the URL to any MCP client.

All servers are published in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.saifs)
under the DNS-verified `ai.saifs` namespace.

| Server | Registry name | What it does |
|---|---|---|
| [Customer Intelligence & Segmentation](servers/customer-intelligence) | `ai.saifs/customer-intelligence` | Segment customers into A/B/C/D tiers, flag at-risk accounts and build a daily sales call list. |
| [Demand Forecasting](servers/demand-forecasting) | `ai.saifs/demand-forecasting` | Forecast product demand from historical sales and market signals. |
| [Inventory Intelligence & Optimizer](servers/inventory-intelligence-optimizer) | `ai.saifs/inventory-intelligence-optimizer` | Work out what to order, when to reorder, what is overstocked and how much cash is tied up in stock. |
| [Lead Intelligence](servers/lead-intelligence) | `ai.saifs/lead-intelligence` | Score leads to identify high-potential prospects and prioritize sales outreach. |
| [Marketing Intelligence & Optimization](servers/marketing-intelligence) | `ai.saifs/marketing-intelligence` | Channel ROI and budget mix, product bundles, A/B test verdicts and CAC/LTV from marketing data. |
| [Hiring Fairness & Selection ROI](servers/hiring-fairness) | `ai.saifs/hiring-fairness` | Detect hiring adverse impact and estimate whether a selection method is worth its cost. |
| [Media Generator — Images & Audio](servers/media-generator-images-videos) | `ai.saifs/media-generator-images-videos` | Generate and edit images, music, and speech. |
| [Synthetic Data — Random User](servers/synthetic-data-random-user) | `ai.saifs/synthetic-data-random-user` | Generate synthetic user data for testing, demos and development without real personal data. |
| [Indian Railways IRCTC](servers/indian-railways-irctc) | `ai.saifs/indian-railways-irctc` | Look up Indian Railways trains, routes, live running status, and station boards. Information only. |
| [Scientific Calculator](servers/scientific-calculator) | `ai.saifs/scientific-calculator` | Exact arithmetic, algebra, calculus, physics, chemistry and finance with a checkable formula. |
| [Procurement & Supplier Selection](servers/procurement-and-supplier-selection) | `ai.saifs/procurement-and-supplier-selection` | Choose and rank suppliers, size orders and classify spend from delivery and purchase data. |
| [Learning Optimizer](servers/learning-optimizer) | `ai.saifs/learning-optimizer` | Schedule spaced reviews and exam study plans from each learner's forgetting curve. |
| [Route & Logistics Optimizer](servers/route-optimizer) | `ai.saifs/route-optimizer` | Plan vehicle routes, job assignments and load packing from stops, fleet and constraints. |
| [Assessment Intelligence](servers/assessment-intelligence) | `ai.saifs/assessment-intelligence` | Analyse tests for item quality, true ability, reliability and learner mastery. |
| [Mathematical Code Execution](servers/code-execution) | `ai.saifs/code-execution` | Run sandboxed Python for calculations and PDFs; no other languages, installs or network. |
| [Collections Optimizer](servers/collections-optimizer) | `ai.saifs/collections-optimizer` | Prioritise overdue accounts by recovery uplift and recommend a compliant contact strategy. |
| [Mastery Pathing](servers/mastery-pathing) | `ai.saifs/mastery-pathing` | Map prerequisites, track mastery and recommend the next topic each learner is ready for. |
| [Payment Reconciliation & Matching](servers/payment-reconciliation) | `ai.saifs/payment-reconciliation` | Match bank receipts and payments to invoices with confidence, deductions and exceptions. |
| [Statistical Process Control & Anomaly Alerts](servers/process-control) | `ai.saifs/process-control` | Monitor metric streams with control charts and alert only on statistically real drift. |
| [Dynamic Pricing & Overbooking](servers/revenue-optimization) | `ai.saifs/revenue-optimization` | Set prices, protection levels and overbooking limits from demand and remaining capacity. |
| [Optimization Solver (LP / MIP Scheduling)](servers/optimization-solver) | `ai.saifs/optimization-solver` | Solve production, blending, transport and scheduling problems with LP and MIP. |
| [ASC 842 Lease Accounting: IFRS 16 & Ind AS 116 Schedules](servers/asc-842-lease-accounting) | `ai.saifs/asc-842-lease-accounting` | Lease liability, right-of-use asset, schedules and journals under ASC 842, IFRS 16 and Ind AS 116. |
| [Revenue Recognition: ASC 606](servers/revenue-allocation) | `ai.saifs/revenue-allocation` | Allocate transaction price by standalone selling price under ASC 606, IFRS 15 and Ind AS 115. |
| [Order Credit Hold Decision: Release, Part-Release or Hold](servers/credit-hold) | `ai.saifs/credit-hold` | Recommend release, part-release or hold, with the reason and amount safe to ship. |
| [Stock Count & Inventory Variance Checker](servers/stock-count) | `ai.saifs/stock-count` | Plan cycle counts, explain shortages and estimate shrinkage so book stock stays true. |
| [Customer LTV & CLV Calculator](servers/customer-lifetime-value) | `ai.saifs/customer-lifetime-value` | Predict what each customer is worth: P(alive), horizon and lifetime CLV, customer equity, retention curves and LTV:CAC. |

## Quick start

1. Open the folder for the server you want and copy its URL.
2. Add it to your client — VS Code / Copilot (`mcp.json`), Claude (Settings → Connectors), Claude Code, Cursor or any MCP client.
3. Sign in when the client prompts you.

Each folder's README has client-specific config, the tool list and example prompts.

## This repository

This repo holds the public listing for each server: README, `server.json` (the registry manifest) and
install config. The servers themselves are hosted by SAIFS AI. New versions are published to the
official MCP Registry by [`.github/workflows/publish-mcp.yml`](.github/workflows/publish-mcp.yml).

## Support

Open an [issue](https://github.com/Saify-Technologies/saifs-ai-mcps-docs/issues) or visit https://saifs.ai.

## License

The documentation and configuration in this repository are MIT licensed. Use of the hosted services is
subject to SAIFS AI's terms.
