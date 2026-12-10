# Customer LTV & CLV Calculator - Saifs AI

**Customer LTV & CLV Calculator - Saifs AI** helps marketing, growth, finance, and RevOps teams calculate **what each customer is really worth**, using the right model for how they buy. You send order history, subscription records, cohort survival counts, or quick retention inputs. It returns per-customer probability of being active (`P(alive)`), expected future purchases, horizon and lifetime customer lifetime value (CLV) with P10 to P90 ranges, total customer equity, at-risk customer lists, retention curves, LTV:CAC ratios, and CAC payback.

It is built for teams that run customer lifetime value analysis in spreadsheets or ad-hoc scripts and need repeatable, audited CLV numbers they can act on today.

| If you are | Start with |
| --- | --- |
| A business owner, marketing, growth, or finance lead | [The problem it solves](#the-problem-it-solves), [Who should use this](#who-should-use-this), [Use cases](#use-cases) |
| An agent maker deciding what to build | [Agents you can build](#agents-you-can-build), [Where the data comes from](#where-the-data-comes-from) |
| An administrator or security reviewer | [Data handling and security](#data-handling-and-security), [Security and compliance](#security-and-compliance), [For administrators](#for-administrators) |
| A maker or developer | [How it works](#how-it-works), [Where the data comes from](#where-the-data-comes-from), [For developers](#for-developers) |
| A finance or audit reviewer checking the method | [Inside the calculation](#inside-the-calculation) |

## The problem it solves

Most teams still estimate customer lifetime value with a single spreadsheet formula, such as average order value times purchase frequency times an assumed lifespan, or a flat retention rate applied to every customer. That treats loyal repeat buyers and customers who have silently stopped buying the same way. Applying a repeat-purchase formula to subscriptions, or a subscription formula to retail orders, produces the wrong customer value and the wrong acquisition budget.

Customer LTV & CLV Calculator makes established predictive CLV models available to any AI agent:

- **What each customer is really worth**: per-customer horizon and lifetime CLV on gross margin, with P10 to P90 uncertainty ranges.
- **Who is still active and who is slipping away**: individual `P(alive)` scores and ranked at-risk customer lists before churn becomes permanent.
- **How much you can spend to acquire a customer**: LTV:CAC ratio and CAC payback period overall and by acquisition channel.
- **What your customer base is worth as a whole**: total customer equity and CLV broken down by acquisition cohort and channel.
- **How subscription retention evolves over time**: SaaS LTV and tenure-based retention curves that reflect rising retention among longer-tenured subscribers.
- **Quick formula checks when you have no transaction file**: a quick LTV calculator mode that shows the exact textbook formula and explains when it misleads.

## Why choose it: the same answer every time

Customer LTV & CLV Calculator is deterministic. The same order history, subscription file, or cohort table, with the same settings, produces the same fitted parameters, `P(alive)` scores, retention curves, customer equity, and LTV:CAC ratios. Results are calculated by maximum-likelihood fitting of established customer lifetime value models. They are not written afresh by a language model each time you ask.

That matters because marketing and finance set acquisition budgets and retention priorities from these numbers. They need a CLV calculator they can rerun, audit, and compare quarter to quarter. The agent's wording around the numbers may vary. The numbers do not.

| What it does | Established method |
| --- | --- |
| Predicts repeat purchases and `P(alive)` when customers buy at any time with no contract | BG/NBD (and Pareto/NBD on request) |
| Predicts repeat purchases on fixed occasions such as annual events, seasonal orders, or renewals | BG/BB (Beta-Geometric / Beta-Binomial) |
| Models subscription and contract retention curves, survival, and discounted expected lifetime | Shifted-beta-geometric (sBG) |
| Estimates expected spend per transaction, pulling thin-history customers toward the book average | Gamma-Gamma spend model |
| Calculates customer lifetime value when customers move between states (active, lapsed, won back) | Markov chain CLV |
| Provides a fast formula estimate from margin and retention, or AOV, frequency, and lifespan | Simple retention and textbook CLV formula |

**It does not guess.** When history is too thin for a probabilistic fit, the tool flags provisional customers or falls back to the simple formula and states why. Every fit also includes a holdout check and assumption checks.

**It recommends and does not act.** It never modifies records in your CRM, billing system, ERP, or e-commerce platform, and it does not provide financial or accounting advice.

## Who should use this

| Role | How it helps |
| --- | --- |
| **Marketing and growth leads** at e-commerce and D2C brands | Sets channel CAC limits using LTV:CAC and identifies high-value customers whose `P(alive)` is dropping |
| **SaaS and subscription operators** | Models SaaS LTV, churn rate curves by tenure, and discounted expected lifetime from subscription dates or cohort survival |
| **Finance and FP&A leads** | Values the active customer base (customer equity) on gross margin with P10 to P90 ranges and CAC payback |
| **RevOps managers** | Compares customer lifetime value across acquisition cohorts and channels from CRM or billing exports |
| **Distributors, wholesalers, and B2B account teams** | Flags repeat-order accounts that have silently gone quiet so account managers can intervene early |
| **Agencies and fractional CFOs** | Runs consistent, repeatable CLV models across multiple client books without maintaining custom code |
| **Agent makers and developers** | Adds a tested multi-model CLV calculator to an agent without building or maintaining maximum-likelihood fitting |

**Best fit:** e-commerce sellers, D2C brands, SaaS and subscription businesses, distributors, B2B repeat-order businesses, membership organisations, and advisory firms that need to know what each customer is really worth.

**Not required:** a data science team, a customer data platform, or custom Python libraries. An order export, subscription list, or cohort survival table is enough to start.

## Use cases

Each use case below can be built as an agent. The agent types are listed in [Agents you can build](#agents-you-can-build).

**1. E-commerce and D2C 12-month CLV and at-risk list**
Scenario: a growth lead exports order history from Shopify or an online store and wants to know who is worth retaining.
Outcome: BG/NBD + Gamma-Gamma fit with per-customer 12-month CLV, lifetime CLV, `P(alive)`, and a ranked list of at-risk high-value customers.
Ask: "Here is our Shopify order export. What is each customer's 12-month CLV, and who are we about to lose?"

**2. SaaS LTV and subscription retention curve**
Scenario: a subscription team has cohort survival counts or subscription start and end dates and needs an accurate churn rate and lifetime estimate.
Outcome: shifted-beta-geometric (sBG) retention curve by tenure, discounted expected lifetime, and SaaS LTV at the chosen discount rate and gross margin.
Ask: "Our SaaS cohorts kept 100%, 63%, 47%, 38% of customers by year. What is the expected lifetime and LTV at 1,200 ARR, 80% margin, and 10% discount?"

**3. Channel LTV:CAC and CAC payback check**
Scenario: a marketing manager wants to know whether paid acquisition spend on a channel pays back.
Outcome: channel-level CLV, LTV:CAC ratio, and CAC payback period on gross margin.
Ask: "Is a 2,500 CAC on Meta worth it if our gross margin is 35%?"

**4. Customer equity for finance and planning**
Scenario: finance needs a defensible valuation of the existing customer base on a margin basis rather than revenue.
Outcome: total customer equity with P10 to P90 ranges, holdout fit check, and cohort breakdown.
Ask: "Calculate our total customer equity over a 10-year lifetime at 10% discount and 40% gross margin."

**5. Fixed-occasion and seasonal customer value**
Scenario: an organisation with annual renewals, seasonal buyers, or periodic donations wants to predict next-period participation.
Outcome: BG/BB discrete-time `P(alive)` and expected purchases across future occasions.
Ask: "Score our annual renewal buyers using the BG/BB model for the next 5 years."

**6. State-transition CLV for win-back campaigns**
Scenario: a retention team tracks customers moving between active, lapsed, and won-back states.
Outcome: Markov chain CLV by state from a transition matrix and state margins.
Ask: "Calculate CLV for active and lapsed customers from this transition matrix."

**7. Quick LTV calculator without a transaction file**
Scenario: a founder or marketer wants a fast sanity check from retention rate and margin, or AOV, frequency, and lifespan.
Outcome: textbook CLV with the exact formula shown and a clear note on when the simple formula misleads.
Ask: "Quick CLV check: 400 margin per year, 80% retention, 10% discount rate."

**8. Large customer books**
Scenario: an order or subscription file has more than 2,500 rows, or company policy requires customer records to stay inside the tenant.
Outcome: the same CLV engine runs inside the agent's own sandbox through the local engine, and the data never leaves the environment.
Ask: "Run a full CLV analysis on this 50,000-row invoice export."

## Agents you can build

Each agent is one agent in your agent host with this connector added as a tool. The last column shows what else to add.

| Agent type | What it does | Add alongside this connector | Use case |
| --- | --- | --- | --- |
| E-commerce CLV and churn agent | Scores repeat buyers for 12-month CLV, lifetime CLV, and `P(alive)`, and lists at-risk customers | An order file upload, or a data source from [Where the data comes from](#where-the-data-comes-from) | 1 |
| SaaS retention and LTV agent | Fits sBG retention curves and calculates SaaS LTV from subscription records or cohort survival | Subscription export or billing data source | 2 |
| Channel LTV:CAC budget agent | Evaluates acquisition cost against margin-based CLV and payback by channel | Channel spend or CAC table alongside order or subscription data | 3 |
| Customer equity finance agent | Reports book-level customer equity, cohort CLV, and P10 to P90 ranges for planning | Margin inputs and invoice history | 4 |
| Annual renewal and donor agent | Predicts discrete-occasion participation and lifetime value with BG/BB | Occasion-level history | 5 |
| Win-back Markov agent | Values active and lapsed segments from a state transition matrix | State transition counts and per-state margin | 6 |
| Quick CLV estimator agent | Runs instant formula checks from retention, margin, or AOV and frequency | None | 7 |
| Large-book CLV agent | Runs the local engine on tens of thousands of orders or subscriptions | Code execution on the agent host | 8 |
| CRM and ERP customer value agent | Reads invoices or subscriptions from a system of record and scores customer lifetime value | The CRM, billing, or ERP system's own MCP server | 1, 2, 3 |
| Scheduled cohort review agent | Produces a weekly or monthly CLV and at-risk summary without anyone asking | A Power Automate flow with a recurrence trigger, and email or Teams | 1, 4 |

The tools run on request. Scheduling comes from the flow, not from the connector.

## At a glance

| Item | Detail |
| --- | --- |
| Tools | `customer_lifetime_value` (hosted calculation and quick calculator) and `customer_lifetime_value_get_engine` (local engine) |
| Minimum input | Transactions, subscriptions, cohort survival, summary, transition matrix, or quick calculator inputs (`margin` + `retention`, or `aov` + `purchase_frequency` + `lifespan_years`) |
| Hosted tool size | 2,500 rows or fewer per call |
| Larger files | Local engine, runs in your agent's code sandbox, needs only `numpy` (no `scipy`) |
| Writes to your systems | None |
| Engine version | `customer-lifetime-value/1.0.0` (returned in every response) |

## Where the data comes from

Customer LTV & CLV Calculator does not connect to your systems. The agent brings the data to it, from any source that can supply order, subscription, or cohort rows.

| Data source | How the agent gets the data | Best route |
| --- | --- | --- |
| Spreadsheet or CSV export from e-commerce, billing, or accounting software (for example Shopify, WooCommerce, Stripe, Tally, QuickBooks) | The user uploads the file to the agent | Local engine for files over 2,500 rows, hosted tool for 2,500 rows or fewer |
| A CRM, ERP, or billing system that has its own MCP server (for example Dynamics 365, Business Central, Salesforce, HubSpot) | The agent calls that system's MCP tools to read invoices, orders, or subscriptions, then passes the rows on | Hosted tool up to 2,500 rows. For more, export to a file and use the local engine. |
| Dataverse tables | The Dataverse MCP server or the Dataverse connector | Same as above |
| SQL database, Excel workbook online, or SharePoint list | A Power Platform connector added to the same agent or flow | Same as above |
| A scheduled flow | A Power Automate flow reads the source on a schedule and calls this connector | Hosted tool |

The connector needs only rows of data and has not been certified against each individual system listed above. Any tool that returns order, subscription, or cohort records can feed it in the same way.

**Works alongside your CRM or ERP's MCP server.** A CRM or ERP MCP server gives the agent access to your customer and invoice records. This connector adds predictive customer lifetime value modelling, retention curves, and LTV:CAC analysis without requiring a separate analytics warehouse or data science runtime.

**What to pull from the source**

| Data in your system | Field it fills | Why it matters |
| --- | --- | --- |
| Orders or invoices | `transactions`: `customer_id`, `date`, `amount` (or `quantity` × `unit_price`), optional `margin`, `channel`, `occasion` | Fits repeat-purchase CLV models (BG/NBD, Pareto/NBD, BG/BB, Gamma-Gamma) |
| Subscription records | `subscriptions`: `customer_id`, `start`, `end` (blank if active), `active` / `status`, value per period (`mrr` / `arr` / `fee`), optional `margin`, `channel` | Fits sBG retention curves and SaaS LTV |
| Cohort retention table | `cohort_survival`: counts still subscribed `[start, end of period 1, ...]` or `[{cohort, survival: [...]}]` | Fits sBG when only aggregate cohort counts are available |
| Pre-aggregated RFM summary | `summary`: `frequency`, `recency`, `T` (weeks), `monetary_value` (or `periods`, `weight` for occasions) | Scores pre-summarised customer tables |
| State transitions | `transition_matrix`: `states`, `matrix`, `margin`, `periods_per_year` | Computes Markov chain CLV by customer state |
| Gross margin and CAC | `margin_pct`, `cac` (single value or `{channel: cac}`) | Keeps CLV on a margin basis and unlocks LTV:CAC and payback |

**Column names are recognised as they are.** Common export headers such as `Party Name`, `Invoice Date`, `Invoice Amount`, and `AccountId` are mapped automatically without manual renaming.

**File formats for the local engine.** CSV, TSV, and JSON files for transactions, subscriptions, summaries, or cohort survival tables. Save an Excel workbook as CSV first, or ask the agent to convert it in the sandbox.

## How it works

The connector offers two routes to the same calculation. The agent picks the route by the size of the data and your data residency policy.

| | Hosted tool | Local engine |
| --- | --- | --- |
| Tool name | `customer_lifetime_value` | `customer_lifetime_value_get_engine` |
| Use when | 2,500 rows or fewer, or quick calculator checks | More than 2,500 rows, or when customer data must stay in your environment |
| What the agent sends | The data rows and options | File paths and options only |
| What comes back | The full result and decision cards | A ready-to-run Python script (`clv.py`) |
| Where the calculation runs | Saifs AI endpoint | Your agent's code-execution sandbox |
| Where your customer data goes | To the Saifs AI endpoint for calculation | Nowhere. It stays in the sandbox. |
| Requires | Nothing extra | An agent host with code execution, and `numpy` (no `scipy`) |

**Local engine, step by step**

1. The user uploads or points the agent to an order, subscription, summary, or cohort file.
2. The agent calls `customer_lifetime_value_get_engine` with the file path and options.
3. The connector returns the calculation script.
4. The agent saves the script verbatim as `clv.py` and runs it in its sandbox against the file.
5. The script prints ranked decision cards and key tables, and writes full detail to `clv_result.json` and `clv_customers.csv` in the sandbox.
6. The agent reports the decisions and tables to the user.

### Inside the connector

1. The user asks the agent a customer lifetime value, churn, retention, or LTV:CAC question.
2. The agent chooses a tool and calls the connector's operation, which passes the call to the Saifs AI MCP server over HTTPS at `https://customer-lifetime-value-mcp-microsoft.saifs.ai/mcp`.
3. The server checks the signed-in account.
4. The hosted tool runs the CLV engine on the rows and returns the result. The engine tool returns the same engine as a Python script for the agent to run in its sandbox.
5. The agent reads the result and explains it in plain language. The numbers come from the engine. The wording comes from the agent.

### Inside the calculation

Both routes run the same engine. It works through the customer data in fixed steps.

| Step | What the engine does | Method |
| --- | --- | --- |
| 1. Clean and map data | Maps common column headers (such as `Party Name`, `Invoice Date`, `Invoice Amount`, `AccountId`), parses dates using `date_order` when ambiguous, and checks margin inputs. | Rule-based mapping and validation |
| 2. Choose the model | Selects the model that matches how customers buy (`auto`), or uses the model you specify: sBG for contracts and subscriptions, BG/BB for fixed occasions, BG/NBD (or Pareto/NBD) for continuous repeat purchases, Markov for transition matrices, or simple formula when history is too thin. | Data-driven model selection with stated reason |
| 3. Fit parameters | Estimates model parameters from the calibration period. | Maximum-likelihood estimation |
| 4. Check fit and assumptions | Runs a holdout test (fit on the earlier period, check predictions on the later period) and checks whether spend is independent of purchase frequency for Gamma-Gamma. | Holdout validation (`holdout_weeks`) and assumption checks |
| 5. Score customers | Computes per-customer `P(alive)`, expected purchases, expected spend per transaction, and horizon and lifetime CLV on gross margin, discounted to present value. | Conditional expectation + Gamma-Gamma + present-value discounting at `discount_rate` |
| 6. Estimate uncertainty | Produces P10 to P90 ranges around CLV and customer equity so finance sees parameter uncertainty rather than false precision. | Parameter uncertainty intervals |
| 7. Roll up finance outputs | Computes total customer equity, top and at-risk customer lists, cohort and channel CLV, retention curves, LTV:CAC ratio, and CAC payback. | Margin-based aggregation and ratio calculation |
| 8. Rank decisions | Formats ranked plain-language decision cards (`MODEL`, `CUSTOMER EQUITY`, `AT RISK`, `LTV:CAC`, `FIT CHECK`, `CHECK FIT`, `CHECK ASSUMPTION`, `PROVISIONAL`, `ADD MARGIN`, `QUICK CLV`). | Fixed templates filled with calculated numbers |

**Why the answer does not change.** Every step uses deterministic maximum-likelihood fitting and closed-form or fixed numerical evaluation, with no language model involved. You can also save `model_snapshot` from a run and pass it back in `parameters` to score new data with the exact same fitted model.

**What happens when data is missing.** Defaults apply when omitted: `horizon_months` 12, `lifetime_years` 10, `discount_rate` 0.10. When only revenue is supplied without `margin_pct`, the engine flags `ADD MARGIN` because CLV should be measured on gross margin. Customers with only one purchase are flagged as provisional, and books with too little history fall back to the simple formula with the reason stated.

**Each run shows its own working.** The response reports the chosen model and reason, the holdout fit check, assumption checks, and ranked decision cards explaining every figure.

## Data handling and security

| Question | Local engine | Hosted tool |
| --- | --- | --- |
| Does customer data reach Saifs AI? | No | Yes, the rows passed in the call |
| Where is it processed? | Your agent host's code sandbox | `customer-lifetime-value-mcp-microsoft.saifs.ai`, over HTTPS |
| What happens to the data after the call? | It never left your sandbox | <!-- TODO Saifs AI: Confirm exact hosted tool retention / statelessness statement from facts sheet. --> It is processed in the request and discarded. The service is stateless and does not store your customer rows. |
| What does Saifs AI record? | Only that the engine script was requested | <!-- TODO Saifs AI: Confirm exact audit/billing log fields from facts sheet. --> For audit and billing: the time, the signed-in account, and the tool called. Not the customer rows themselves. |

**What "sandbox" means.** The sandbox is the code-execution environment of your own agent host, such as Copilot Studio or Azure AI Foundry. It belongs to your tenant, not to Saifs AI, and your host's data policies continue to apply to it.

**Use the local engine only.** If your policy requires that customer data never leaves your environment, turn off the hosted tool. In Copilot Studio, open the agent's **Tools** tab, select the Customer LTV & CLV Calculator server, turn off **Allow all**, and switch off `customer_lifetime_value`. Leave `customer_lifetime_value_get_engine` on. The agent can then use only the local engine, and any tool added to the server later stays off by default. This setting is per agent.

**Sign-in.** Users sign in with Microsoft single sign-on (OAuth 2.0). Saifs AI holds only the account details needed for sign-in and billing. No API key is created, shared, or stored.

**No write access.** The connector has no action that creates, changes, or deletes records in any CRM, ERP, billing system, or Dataverse.

**The script is open to review.** The local engine script is plain Python with a single dependency, `numpy`, and makes no network calls. Your security team can read it before allowing it to run.

**Personal data guidance.** The tools need only pseudonymous customer IDs, dates, and amounts. Do not send names, emails, or phone numbers when an opaque customer ID will work.

## Security and compliance

This section separates what an independent party has reviewed from what Saifs AI states about itself.

**Reviewed by Microsoft**

| Item | What it covers |
| --- | --- |
| Microsoft connector certification | Microsoft reviewed and tested this connector before listing it as a certified connector. The review covers the connector's function and packaging, not Saifs AI's internal systems. |

**Self-assessed by Saifs AI**

Self-assessments are statements Saifs AI makes about its own practices. They are published so that you can check them, and they are not independent audits.

<!-- PUBLISH EACH ROW ONLY AFTER IT IS COMPLETED. Until then, keep the row inside this comment. Add the public link when you have it.

| Self-assessment | What it is | Where to read it |
| --- | --- | --- |
| Microsoft Publisher Attestation | Saifs AI's answers to Microsoft's questionnaire on security, data handling and compliance. Microsoft publishes the answers and does not verify them. Renewed every year. | [link to the Microsoft app compliance page for this offer] |
| CSA STAR Level 1 | Saifs AI's completed Cloud Security Alliance questionnaire (CAIQ), published on the public STAR Registry. Updated every year. | [link to the STAR Registry entry] |
| CSA STAR for AI Level 1 | Saifs AI's completed AI questionnaire (AI-CAIQ) on the same registry. | [link to the STAR Registry entry] |

-->

| Design fact | Detail |
| --- | --- |
| Customer data stored | None. The hosted tool is stateless, and the local engine keeps data in your sandbox. |
| Passwords held | None. Sign-in is Microsoft single sign-on. |
| Write access to your systems | None |
| Local engine | Plain Python, one dependency (`numpy`), no network calls, open to review |

**Independent audits.** Saifs AI does not yet hold an independently audited certificate such as SOC 2 or ISO 27001. If your review needs a completed security questionnaire, request it through the [contact page](https://saifs.ai/contact-us).

## Token usage and cost

With the hosted tool, token use grows with every row sent. With the local engine, token use is a fixed amount that does not grow with the file, because the rows never pass through the model.

<!-- TODO Saifs AI: Measure token counts for customer_lifetime_value and customer_lifetime_value_get_engine using o200k_base on three sample file sizes (small, 2,500 rows, and >2,500 rows), plus per-row tokens, script size, and dated reference pricing per Rule 34. -->

**Which route to choose**

- **Small files or quick formula checks:** the hosted tool (`customer_lifetime_value`). It uses fewer tokens on small inputs and needs a single call.
- **More than 2,500 rows:** the local engine (`customer_lifetime_value_get_engine`). It is the only route above the hosted limit.
- **Repeated runs in one session or strict data residency:** the local engine. Once the script is written to the sandbox, later runs only read the printed summary.

**Hosts that bill per action.** Some agent hosts charge a fixed amount for each tool call or response and do not bill by token. On those hosts the two routes cost about the same, and the local engine may use one extra action. There, choose the local engine for file size and data privacy, not for cost.

## Prerequisites

- A Saifs AI account, created by signing in with Microsoft single sign-on
- A plan from the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Access to Copilot Studio, Microsoft 365 Copilot, Azure AI Foundry, Power Automate, Power Apps, or Azure Logic Apps
- Customer order history, subscription records, cohort survival counts, or quick CLV inputs
- For the local engine: code execution enabled on the agent host

## How to get credentials

No keys or secrets are needed. When you create a connection, you are redirected to sign in with your Microsoft account and approve access. If the connection later expires, sign in again from the connection page.

## Get started with your connector

1. In Copilot Studio, open your agent and go to **Tools**, then **Add a tool**.
2. Search for **Customer LTV & CLV Calculator** and select it.
3. Create a connection and sign in.
4. Add this to the agent's instructions: "For any question about customer lifetime value, CLV, LTV, P(alive), retention curves, or LTV:CAC, call the Customer LTV & CLV Calculator tool. Do not calculate CLV or fit models yourself."
5. Provide an order export, subscription list, cohort survival table, or quick CLV numbers by pasting or uploading a file.
6. Ask in plain language, for example "What is each customer's 12-month CLV, and who are we about to lose?" or "Is a 2,500 CAC on Meta worth it if our gross margin is 35%?"

Treat results as decision support. Review model fit checks, margin assumptions, and provisional flags before setting budgets.

## For administrators

Enabling this connector gives the organisation one approved way to calculate what each customer is really worth, inside the agents your makers already build.

**Why this is an administrator decision.** Without a calculation tool, makers ask an agent to estimate CLV from a spreadsheet. A language model can pick a different formula and return a different figure on each run, and the result cannot be audited or compared quarter to quarter. A governed connector replaces that with one repeatable method for every agent and team.

- **You choose who can connect it.** Tenant and environment permissions apply. Only users who can create a connection can call the tools.
- **You keep your system of record.** The connector calculates and explains. It does not write back to any CRM, ERP, billing system, or Dataverse.
- **You can check the number.** Results can be rerun on the same file, holdout fit checks are included, and thin-history customers are flagged rather than guessed.
- **You control where data goes.** Turn off the hosted tool per agent to keep customer data in your environment.
- **You set data policy as usual.** Place the connector in the Business, Non-business, or Blocked group with Power Platform data loss prevention policies.
- **There are no secrets to rotate.** Expired connections are renewed by signing in again.

**Review checklist**

- Decide whether the hosted tool is allowed, or local engine only
- Assign the connector to the correct data policy group
- Review the privacy policy and terms
- Read the self-assessments listed under Security and compliance
- Review the local engine script if your policy requires it

## For developers

Supply one data input (`transactions`, `subscriptions`, `cohort_survival`, `summary`, or `transition_matrix`) for `customer_lifetime_value`, or supply quick-calculator inputs (`margin` + `retention`, or `aov` + `purchase_frequency` + `lifespan_years`) with no data array.

### Primary input fields

| Field | Meaning | Needed for |
| --- | --- | --- |
| `job` | `customer_lifetime_value` or `ltv_quick_calculator`. Omit to auto-detect. | Selecting full predictive modelling vs quick formula |
| `transactions` | Array of orders or invoices: `customer_id`, `date`, `amount` (or `quantity` × `unit_price`), optional `margin`, `channel`, `occasion` | Repeat-purchase CLV (BG/NBD, Pareto/NBD, BG/BB, Gamma-Gamma) |
| `subscriptions` | Array of subscription records: `customer_id`, `start`, `end` (blank if active), `active` / `status`, value per period (`mrr` / `arr` / `fee`), optional `margin`, `channel` | Subscription retention curves and SaaS LTV (sBG) |
| `cohort_survival` | Counts still subscribed: `[start, end of period 1, ...]` or `[{cohort, survival: [...]}]` | sBG retention and lifetime from aggregate cohort counts |
| `summary` | Per-customer RFM or pattern summary: `frequency`, `recency`, `T` (weeks), `monetary_value`, or `frequency`, `recency`, `periods`, `weight` | Scoring pre-aggregated customer tables |
| `transition_matrix` | `{states: [...], matrix: [[...]], margin: {state: value}, periods_per_year}` | Markov chain CLV by customer state |

### Quick calculator fields (optional)

| Field | Meaning | Needed for |
| --- | --- | --- |
| `retention` | Retention rate per period | Simple formula `m × r / (1 + d − r)` |
| `margin` | Gross margin per period | Simple formula CLV |
| `aov` | Average order value | Textbook `AOV × frequency × lifespan` estimate |
| `purchase_frequency` | Purchases per year | Textbook estimate |
| `lifespan_years` | Assumed customer lifespan in years | Textbook estimate |

### Options and defaults

| Option | Default | Purpose |
| --- | --- | --- |
| `model` | `auto` | Force `bg_nbd`, `pareto_nbd`, `bg_bb`, `sbg`, `markov`, or `simple`, or leave `auto` |
| `as_of` | Last date in data | Calibration end date |
| `horizon_months` | `12` | Forecast horizon in months (1 to 120) |
| `lifetime_years` | `10` | Lifetime horizon in years (1 to 50) |
| `discount_rate` | `0.10` | Annual discount rate for present value only |
| `margin_pct` | None | Gross margin share (for example `0.35` or `"35%"`). CLV is on margin. |
| `cac` | None | Acquisition cost as a number or `{channel: cac}` for LTV:CAC and payback |
| `holdout_weeks` | None | Holdout window in weeks for the fit check |
| `occasion_grain`, `occasions_per_year` | None | Grain (`year`, `half`, `quarter`, `month`) or count per year for BG/BB |
| `billing_period`, `value_per_period` | None | Billing period (`month`, `quarter`, `year`) and fee per period for sBG money values |
| `parameters` | None | Fixed parameters or a `model_snapshot` from an earlier run |
| `markov_grain`, `lapsed_states` | None | Grain and number of lapsed states (1 to 12) for Markov CLV |
| `cohort_grain` | None | Cohort grouping (`month`, `quarter`, `year`) |
| `currency` | None | Display label only. No currency conversion. |
| `date_order` | None | `DMY` or `MDY` for ambiguous dates |

### Sample request

```json
{
  "job": "customer_lifetime_value",
  "cohort_survival": [1000, 631, 468, 382, 326, 289, 262, 241],
  "billing_period": "year",
  "value_per_period": 1200,
  "margin_pct": 0.8,
  "discount_rate": 0.1,
  "cac": 800,
  "currency": "USD"
}
```

### Sample response (shortened)

<!-- TODO Saifs AI: Run the sample request above against the live endpoint https://customer-lifetime-value-mcp-microsoft.saifs.ai/mcp and paste the shortened real JSON response here per Rule 21. -->

### Response sections

| Section | Use it for |
| --- | --- |
| `decisions` | Ranked plain-language decision cards (`MODEL`, `CUSTOMER EQUITY`, `AT RISK`, `LTV:CAC`, `FIT CHECK`, `CHECK FIT`, `CHECK ASSUMPTION`, `PROVISIONAL`, `ADD MARGIN`, `QUICK CLV`) |
| Per-customer outputs | `P(alive)`, expected purchases, expected spend, and horizon and lifetime CLV (P10 to P90) |
| Customer equity and cohorts | Total customer base value, top and at-risk lists, and CLV by cohort and channel |
| Retention curve and LTV:CAC | Tenure-based retention curve, LTV:CAC ratio, and CAC payback |
| Fit check and `model_snapshot` | Holdout validation results, assumption checks, and snapshot to reuse in `parameters` |

## Known issues and limitations

- **Decision support only.** It does not write back to CRM, billing, ERP, or e-commerce systems, and it is not financial or accounting advice.
- **Hosted tool size.** 2,500 rows or fewer per call. Use `customer_lifetime_value_get_engine` for larger files.
- **Thin history.** Customers with only one purchase are flagged as provisional. Books with too few periods fall back to the simple formula with the reason stated.
- **Margin vs revenue.** CLV should be calculated on gross margin. If only revenue is sent without `margin_pct`, the tool flags `ADD MARGIN`.
- **Currency.** The currency field is a display label only. There is no conversion between currencies.
- **Discounting.** `discount_rate` is used for present value only (default 0.10).
- **Regions.** Not available in US Government (GCC, GCC High, DoD) or China (21Vianet) clouds.

## Common errors and remedies

| What you see | Cause | Remedy |
| --- | --- | --- |
| The tool cannot run, or asks you to sign in again | The connection has expired | Open the connection and sign in again |
| An `ADD MARGIN` card appears | Revenue was sent without `margin_pct` or per-row `margin` | Supply `margin_pct` (for example `0.35`) so CLV is calculated on gross margin |
| Customers are flagged `PROVISIONAL` or model falls back to `simple` | Most customers have only one purchase or history is too short | Provide a longer transaction history, or use the quick calculator for rough estimates |
| The agent calculates CLV without calling the tool | Agent instructions do not require the tool | Add the instruction shown in Get started |
| The local engine does not run | Code execution is not enabled on the agent host | Enable code execution, or use the hosted tool for files of 2,500 rows or fewer |

## FAQ

**Do I need a data scientist to use this?**
No. A user asks in plain language and the agent returns per-customer CLV, retention curves, and LTV:CAC. The model selection and maximum-likelihood fitting run inside the tool.

**What is the least data I need?**
For quick estimates, just margin and retention (or AOV, purchase frequency, and lifespan). For predictive CLV, an order export (`customer_id`, `date`, `amount`), subscription dates, or a cohort survival table.

**Does my data leave my environment?**
Not with the local engine. With the hosted tool, the rows in the call are sent to Saifs AI for calculation. You can turn the hosted tool off per agent.

**Will it change anything in my CRM or ERP?**
No. The connector is read-only and has no action that writes to any external system.

**My CRM or ERP already has an MCP server. Why add this?**
That server gives the agent your customer and invoice records. This connector adds predictive customer lifetime value modelling, holdout checks, and LTV:CAC analysis without building custom code.

**Why do I get the same answer every time?**
The engine uses deterministic maximum-likelihood fitting and fixed formulas, not language-model estimation. The agent's wording may vary, but the numbers do not.

**What happens if my data is incomplete?**
The tool still runs. It applies documented defaults, flags provisional customers or missing margin inputs, and falls back to the simple formula with a stated reason when history is too thin.

**How large a file can it handle?**
Up to 2,500 rows with the hosted tool, and tens of thousands of rows through the local engine in your agent's code sandbox.

**Can it run on a schedule?**
Yes, by calling the connector from a Power Automate flow with a recurrence trigger.

**What does it cost?**
Plans and prices are on the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment). Microsoft Premium connector licensing applies separately.

## Support

**Customer LTV & CLV Calculator - Saifs AI** is published by Saifs AI.

- Publisher: Saifs AI
- Website: [https://saifs.ai](https://saifs.ai)
- Learn more: [https://saifs.ai/customer-lifetime-value](https://saifs.ai/customer-lifetime-value)
- Pricing: [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Contact and help: [https://saifs.ai/contact-us](https://saifs.ai/contact-us)
- Privacy: [https://saifs.ai/privacy_policy/customer-ltv-&-clv-calculator](https://saifs.ai/privacy_policy/customer-ltv-&-clv-calculator)
- Terms: [https://saifs.ai/eula](https://saifs.ai/eula)
- Sign-in: Microsoft single sign-on (OAuth 2.0). No API keys.
- MCP endpoint: `https://customer-lifetime-value-mcp-microsoft.saifs.ai/mcp`
