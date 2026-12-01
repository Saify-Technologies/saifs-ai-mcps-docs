# Revenue Recognition: ASC 606 - Saifs AI

**Revenue Recognition: ASC 606 - Saifs AI** helps revenue accountants and controllers decide **how much revenue do I book on this bundle**, and how to **allocate the discount**. You send one contract: the lines, the transaction price, and standalone selling price evidence. It returns an SSP for each item, the revenue allocation, a recognition schedule, and an audit pack with paragraph cites.

It is built for SaaS and software companies, equipment-plus-service sellers, telecom and construction-services firms, education-bundle sellers, Ind AS 115 preparers, and CA and audit firms. Finance-agent builders use it when an agent must not do the arithmetic itself.

**Publisher:** Saifs AI
**Website:** [https://saifs.ai/](https://saifs.ai/)
**Learn more:** [https://saifs.ai/](https://saifs.ai/)
**Pricing:** [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
**Contact and help:** [https://saifs.ai/contact-us](https://saifs.ai/contact-us)
**Privacy:** [https://saifs.ai/privacy_policy/revenue-recognition-asc-606](https://saifs.ai/privacy_policy/revenue-recognition-asc-606)
**Terms:** [https://saifs.ai/eula](https://saifs.ai/eula)
**Sign-in:** Microsoft single sign-on (OAuth 2.0). No API keys.

<!-- TODO Saifs AI: replace Learn more with a product page. https://saifs.ai/revenue-recognition-asc-606 returned 404 on 27 Nov 2026. -->

| If you are | Start with |
| --- | --- |
| A business owner, controller, or revenue accountant | [The problem it solves](#the-problem-it-solves), [Who should use this](#who-should-use-this), [Use cases](#use-cases) |
| An agent maker deciding what to build | [Agents you can build](#agents-you-can-build), [Where the data comes from](#where-the-data-comes-from) |
| An administrator or security reviewer | [Data handling and security](#data-handling-and-security), [Security and compliance](#security-and-compliance), [For administrators](#for-administrators) |
| A maker or developer | [How it works](#how-it-works), [Where the data comes from](#where-the-data-comes-from), [For developers](#for-developers) |
| A technical accounting or audit reviewer | [Inside the calculation](#inside-the-calculation), [Responsible use](#responsible-use) |

## The problem it solves

Step 4 of the revenue model says the deal price must be split across each promised item by its relative standalone selling price. Most mid-market teams still do that split in a spreadsheet. Standalone selling prices are often not observable, so the estimate needs evidence. A discount sometimes belongs to only some items. The residual approach is allowed only in narrow cases. A contract modification mid-term needs a defined treatment. Rounding has to leave the parts equal to the contract price.

People looking for revenue recognition software for this step need the evidence and a tie-out to the contract price. Someone who asks how much revenue do I book on this bundle needs a working that can be rerun.

Revenue Recognition: ASC 606 gives that calculation to any agent:

- **How to allocate the discount**: transaction price allocation by relative standalone selling price, or a specific discount when the three tests are met.
- **Whether the SSP is usable**: SSP analysis with a point, a range, the method, and a concentration test.
- **Whether the residual approach is allowed**: a residual check that can refuse the residual and say why.
- **How much to book this period**: a recognition schedule, plus the contract asset or liability.
- **What a contract modification does**: separate contract, prospective, or cumulative catch-up, from flags you set.
- **What an auditor can read**: an audit pack with paragraph cites and an input hash. It is evidence, not an opinion.

## Why choose it: the same allocation every time

The same contract, SSP evidence, and settings return the same numbers. The revenue allocation is calculated. It is not rewritten by a language model on each ask. That matters because controllers, auditors, and FP&A compare the working from one close to the next. The agent's wording around the numbers may vary. The numbers do not.

As revenue recognition software, it is there so a team can rerun transaction price allocation and get the same tie-out. The citation standard can be ASC 606, IFRS 15, or Ind AS 115. The Step 4 maths is the same in all three.

| What it does | Established method |
| --- | --- |
| Splits the transaction price across the items | Relative standalone selling price allocation |
| Estimates an SSP from standalone sales | Median, a band around it, and a concentration test |
| Estimates an SSP from market references | Adjusted market assessment |
| Estimates an SSP from cost and a margin | Expected cost plus a margin |
| Gives the whole discount to one group, when the tests pass | Specific-discount allocation |
| Checks a hard-to-price item | Residual approach, only in narrow cases |
| Estimates a bonus, rebate, or penalty | Expected value or most likely amount, from scenarios you supply |
| Makes the parts add up to the contract price | Largest-remainder rounding |
| Builds the period amounts | Point in time, straight-line, output, or input (cost-to-cost) |
| Treats a change to the contract | Contract modification: separate contract, prospective, or cumulative catch-up |

**It does not guess.** If an item has no SSP and no estimation inputs, allocation is refused and the gaps are listed. If too few standalone prices sit inside the band, SSP analysis returns range not established, and another method is required. A published check: prices 80, 90, 95, 100, 100, 105, 110, and 120 have median 100. The default band is 85 to 115. Six of the eight prices sit inside, which is 75 percent. The default concentration test wants 80 percent. The result is range not established.

**It calculates and does not post.** It never writes a journal. It never updates an ERP, a billing system, or Dataverse. Accounting judgments stay with the preparer.

## Who should use this

| Role | How it helps |
| --- | --- |
| **Revenue accountants** at SaaS and software companies | Transaction price allocation for a license, implementation, and support bundle, with a tie-out to the contract price |
| **Controllers and CFOs** of bundle sellers | How much revenue to book this period, and the contract asset or liability that follows |
| **Equipment and maintenance sellers** | SSP analysis when the service price is estimated, and a residual check when one item has no stable price |
| **Telecom finance teams** | Allocate the discount on a handset-plus-service contract, including a specific discount when the tests pass |
| **Construction-services finance teams** | An input (cost-to-cost) or output recognition schedule from the pattern on each line |
| **Education-bundle sellers** | A straight-line or point-in-time schedule when tuition and materials are one contract |
| **Ind AS 115 preparers, CA firms, and audit firms** | A paragraph-cited working under Ind AS 115, IFRS 15, or ASC 606. The pack is evidence for review, not an opinion |
| **FP&A** | The same allocation rerun at the next close, using the SSP evidence carried forward |
| **Agent makers and developers** | Revenue recognition software inside an agent, so the agent calls the allocation instead of inventing the split |

**Best fit:** SaaS, software, telecom, equipment-plus-service, construction services, and education sellers that bundle more than one item in a contract. CA and audit firms preparing the working fit as well.

**Not required:** a revenue subledger module, a technical-accounting team to maintain formulas, or an ERP. One contract file is enough to start. SSP evidence shows the prices behind each number.

## Use cases

Each use case below can be built as an agent. The agent types are listed in [Agents you can build](#agents-you-can-build).

**1. Allocate a bundled contract**
Scenario: a SaaS contract sells a license, implementation, and support for one price.
Outcome: each item receives a share of the transaction price by relative standalone selling price, and the shares add up to the contract price. The split follows the performance obligations you named.
Ask: "Allocate this 100 bundle across license, implementation, and support under ASC 606."

**2. SSP analysis before the allocation**
Scenario: support is rarely sold alone, and the file has a short list of standalone prices.
Outcome: SSP analysis returns a point, a range, and the concentration test. If the prices are too spread out, the status is range not established.
Ask: "Is our SSP for support well established?"

**3. Allocate the discount to the right items**
Scenario: two items are regularly sold together at a discount, and a third item is not.
Outcome: the specific-discount tests show whether the whole discount belongs to that group.
Ask: "Allocate the discount. Does it belong to the whole bundle, or only to support and maintenance?"

**4. Residual approach**
Scenario: one item has no stable standalone selling price, and the others have observable prices.
Outcome: the residual approach is allowed only when that item is highly variable or uncertain, and the residual sits inside the observable range. Otherwise the tool refuses the residual.
Ask: "Can we use the residual approach for the hardware in this bundle?"

**5. How much revenue this period**
Scenario: the quarter is closing on a contract that started mid-year.
Outcome: a recognition schedule by month or quarter, using point in time, straight-line, output, or input. The schedule includes the contract asset or liability.
Ask: "How much revenue do I book on this bundle this quarter?"

**6. Contract modification**
Scenario: the customer adds seats mid-year, or extends the term.
Outcome: separate contract, prospective, or cumulative catch-up, from the distinctness flags the accountant sets, plus the re-allocation.
Ask: "Customer added 50 seats mid-year. Is this contract modification prospective or catch-up?"

**7. Audit pack for a reviewer**
Scenario: an auditor asks how the allocation was built.
Outcome: a rebuild with paragraph cites and the input hash. Relay the disclaimer with the pack.
Ask: "Show the working for this allocation, with the paragraph cites."

**8. Variable consideration**
Scenario: the contract includes a bonus, rebate, or penalty with a few scenarios.
Outcome: expected value or most likely amount. Whether that amount is included in the transaction price is the caller's constraint judgment.
Ask: "What is the expected value of this bonus, and which item is it allocated to?"

**9. A book of contracts**
Scenario: the close has more than one contract, more than 2,000 lines, or more than 100,000 SSP observations.
Outcome: the same engine runs in the agent's own sandbox. The contract rows stay there.
Ask: "Run ASC 606 allocation on this contract export."

## Agents you can build

Each agent is one agent in your agent host with this connector added as a tool. The last column shows what else to add.

| Agent type | What it does | Add alongside this connector | Use case |
| --- | --- | --- | --- |
| Bundle allocation agent | Answers how the transaction price splits, and how to allocate the discount | A contract file, or a data source from [Where the data comes from](#where-the-data-comes-from) | 1, 3 |
| SSP analysis agent | Estimates standalone selling price and runs the concentration test | A file of standalone sales for the item | 2 |
| Residual review agent | Says whether the residual approach is allowed, or refuses it | SSP evidence for the other items, and the caller's highly-variable or uncertain flag | 4 |
| Close and schedule agent | Builds the recognition schedule and the contract asset or liability | Billing rows and the recognition pattern on each line | 5 |
| Contract modification agent | Applies separate contract, prospective, or cumulative catch-up | The original allocation and the modification flags the accountant sets | 6 |
| Audit-pack agent | Rebuilds the working with paragraph cites and the input hash | The prior audit hash, or the same contract and SSP evidence | 7 |
| Variable-consideration agent | Computes expected value or most likely amount from scenarios | The caller's constraint amount, if variable consideration is included | 8 |
| Large-book agent | Runs the local engine on an export of many contracts | Code execution on the agent host | 9 |
| CRM or ERP allocation agent | Reads the contract from the system of record, calculates, and hands the working back for a person to approve | That system's own MCP server | 1, 5 |
| Scheduled close agent | Produces the schedule at month or quarter end without a person asking | A flow with a recurrence trigger, and email or Teams | 5 |

The tools run on request. Scheduling comes from the flow, not from the connector. Nothing in these agents posts a journal.

## At a glance

| Item | Detail |
| --- | --- |
| Tools | `revenue_allocation` (hosted calculation) and `revenue_allocation_get_engine` (local engine) |
| What the hosted tool runs | One job per call: `allocate_transaction_price`, `estimate_ssp`, `explain_allocation`, `modification_treatment`, `recognition_schedule`, or `residual_check`. Omit `job` and the inputs choose it |
| Minimum input | One contract with `transaction_price` and lines, plus SSP evidence or estimation inputs. For SSP analysis alone: `item_ref` and `observations` |
| Hosted tool size | One contract. Up to 2,000 lines and 100,000 SSP observations |
| Larger files | Local engine, in your agent's code sandbox. Needs `numpy` only |
| Writes to your systems | None. Revenue allocation is not posted |
| Engine | `revenue-allocation/1.0.0` |
| Standards | ASC 606 (default), IFRS 15, or Ind AS 115 |

This revenue recognition software does the allocation step. It does not replace a subledger. Hosted revenue allocation is one contract per call.

## Where the data comes from

Revenue Recognition: ASC 606 does not connect to your systems. The agent brings the contract and the price evidence.

| Data source | How the agent gets the data | Route |
| --- | --- | --- |
| Spreadsheet or CSV export from a CRM, CPQ, billing system, or ERP (for example Excel, Dynamics 365, NetSuite, SAP, or Salesforce) | The user uploads the file to the agent | Local engine for a batch. Hosted tool for one contract inside the caps |
| An ERP, CRM, or CPQ product that has its own MCP server | The agent reads the contract and prices, then passes the rows | Hosted tool for one contract. For a book, export a file and use the local engine |
| Dataverse tables | The Dataverse MCP server or the Dataverse connector | Same as above |
| SQL database, Excel workbook online, or SharePoint list | A connector on the same agent or flow | Same as above |
| A scheduled flow | A flow reads the source on a schedule and calls this connector | Hosted tool, one contract per call |
| The previous close | Pass `snapshot`, or point the local engine at `ssp_evidence.json` | Either. Keep the file. The next run reuses the SSP evidence |

The connector needs rows only. It has not been certified against each source system. Any tool that returns contract lines and prices can feed it the same way.

**Works alongside your system of record.** An ERP or CPQ MCP server gives the agent that system's records. This connector adds transaction price allocation, SSP analysis, the schedule, and the audit pack. The source system supplies the rows. This connector calculates. A person posts the journal.

**What to pull from the source**

| Data in your system | Field it fills | Why it matters |
| --- | --- | --- |
| Contract header | `contract_ref`, `currency`, `transaction_price`, `start`, `standard` | Names the deal and the price to allocate. Send the price net of GST or VAT |
| Promised items | `lines[]`: `item_ref`, `qty`, `pattern`, `start`, `end` or `months`, `transfer_date` | The items and how each one is recognized |
| Progress, for over-time items | `units_total`, `progress`, `cost_total`, `costs` | Output method and input (cost-to-cost) method |
| Invoices or billings | `billings[]`: `date`, `amount` | Contract asset or liability |
| Standalone selling price evidence | `ssp[]`: `method`, `value`, `observations`, `range_low`, `range_high`, `cost`, `margin`, `market_refs` | The evidence behind each SSP |
| Policy | `rules`: band, concentration, rounding, specific-discount groups | Makes the SSP analysis and the discount test follow your policy |
| Variable consideration | `variable_consideration[]`, `vc_method`, `vc_included_amount` | The estimate. The constraint amount is yours to set |
| A change to the contract | `modification` | Which contract modification treatment applies |
| Judgments | `distinct_performance_obligations`, `principal_or_agent`, residual flags, modification distinctness | Echoed, not decided |

**Column names the local engine recognizes on standalone-sale files.** You do not need to rename these.

| Field | Headers recognized (examples) |
| --- | --- |
| `item_ref` | StockCode, sku, item |
| `price` | Price |
| `qty` | qty |
| `date` | date |

Other contract fields should use the names in the table above. Ambiguous numeric dates follow `date_order`: `DMY` or `MDY`.

**File formats for the local engine.** CSV, JSON, and JSON Lines. A contract can be one JSON object. A book can be a JSON list. Save an Excel sheet as CSV first, or ask the agent to convert it in the sandbox.

## How it works

The connector offers two routes to the same calculation. The agent picks the route from the size of the data.

| | Hosted tool | Local engine |
| --- | --- | --- |
| Tool name | `revenue_allocation` | `revenue_allocation_get_engine` |
| Use when | One contract, up to 2,000 lines and 100,000 SSP observations | More than one contract, anything over those caps, or when the rows must stay in your environment |
| What the agent sends | The contract, SSP evidence, and settings | File paths and settings only |
| What comes back | Decision cards and the full working | A ready-to-run Python script |
| Where the calculation runs | Saifs AI endpoint | Your agent's code-execution sandbox |
| Where the contract rows go | To the Saifs AI endpoint for calculation | They stay in the sandbox. This path does not send them |
| Requires | Nothing extra | An agent host with code execution, and `numpy` |

**Local engine, step by step**

1. The user uploads or points the agent to the contract file and the SSP file.
2. The agent calls `revenue_allocation_get_engine` with the paths and any settings.
3. The connector returns the calculation script.
4. The agent saves the script as `revenue.py` and runs it verbatim. Only the DATA path lines and PARAMS at the bottom may be edited.
5. The script prints the decision cards. It writes `revenue_result.json` and `ssp_evidence.json` in the working directory.
6. The agent reports the decisions. Keep `ssp_evidence.json` for the next close.

The script uses `numpy` only. It does not use `scipy`. Exact rounding uses the standard-library fractions module. The script makes no network call. Your security team can read it before allowing it to run.

### Inside the connector

1. The user asks how much revenue to book, or how to allocate the discount.
2. The agent chooses a tool and calls this connector. The call goes to the Saifs AI MCP server over HTTPS at `https://revenue-allocation-mcp-microsoft.saifs.ai/mcp`.
3. The server checks the signed-in account.
4. The hosted tool runs the engine on the contract and returns the result. The engine tool returns the same engine as a script, for the sandbox.
5. The agent reads the result and explains it in plain language. The numbers come from the engine. The wording comes from the agent. Relay the disclaimer with every answer.

### Inside the calculation

Both routes run the same engine. The hosted tool can run one job, or omit `job` and let the inputs choose: contract plus SSP runs allocation; a modification runs contract modification treatment; `item_ref` plus observations runs SSP analysis; an audit hash rebuilds the working.

| Step | What the engine does | Method |
| --- | --- | --- |
| 1. Read the contract | Takes the transaction price, the lines, the patterns, and the judgment flags. Prices are net of GST and VAT. A significant financing flag is refused. No interest is computed | Caller-supplied contract. Financing is out of scope |
| 2. Standalone selling price | Uses a given SSP, or estimates one. Observed sales use the median as the point. The range is the median plus or minus the band. Adjusted market assessment multiplies your market references by your adjustment factors. Expected cost plus a margin is cost times (1 + margin) | Observed median, adjusted market assessment, or expected cost plus a margin |
| 3. Concentration test | Share of observations inside the band. Default band is 15 percent. Default minimum share is 80 percent. Default minimum count is 5. Below the share, status is range not established | Band and concentration test |
| 4. Transaction price allocation | Discount is the sum of SSPs minus the transaction price. A negative discount is a premium. Each item gets SSP divided by the sum of SSPs, times the transaction price | Relative standalone selling price |
| 5. Specific discount | The whole discount can go to one group when three tests pass: each item is regularly sold alone, the group is regularly sold together at a discount, and that discount is about the contract discount | Specific-discount tests. Default tolerance is 5 percent |
| 6. Variable consideration | Computes expected value or most likely amount from the scenarios you send. The included amount is your constraint judgment. It can be allocated to one item when you set the criteria flags | Expected value or most likely amount |
| 7. Residual approach | Residual SSP is the transaction price minus the other SSPs, after any specific discount. Allowed only when you flag the item highly variable or uncertain and the dispersion test agrees. Refused when the residual is zero or negative, or outside the observable range | Residual approach eligibility |
| 8. Rounding | Largest-remainder rounding to the currency unit, so the parts equal the transaction price exactly. Default unit is 0.01. Use 1 for whole rupees or yen | Largest remainder |
| 9. Recognition schedule | Point in time on the transfer date. Straight-line over days or months. Output is units delivered divided by units total. Input is cost incurred divided by cost total. Billings versus revenue give the contract asset or liability | Point in time, straight-line, output, input (cost-to-cost) |
| 10. Contract modification | Added items that are distinct and priced at SSP: separate contract. Remaining items distinct: prospective, which re-allocates unrecognized consideration plus the new consideration. Not distinct: cumulative catch-up to date | Contract modification decision tree. Distinctness is your flag |
| 11. Decisions and audit pack | Ranked cards, plus steps, paragraph cites, and an input hash. Judgment flags are echoed as caller-supplied | Fixed cards filled with the calculated numbers |

**Why the answer does not change.** Every step is fixed arithmetic. The calculation does not call a language model. The same input produces the same numbers and the same input hash. The agent's wording may still differ.

**What happens when data is missing.** Missing SSP with no estimation inputs refuses the allocation and lists the gaps. A concentration test below the threshold returns range not established rather than a silent SSP. A residual that is not allowed is refused. A significant financing component is refused, and you send the adjusted transaction price. Defaults that are set in the tool: band 15 percent, concentration 80 percent, minimum observations 5, rounding unit 0.01, specific-discount tolerance 5 percent, citation standard ASC 606.

<!-- TODO Saifs AI: confirm defaults for use_contract_price_if_in_range, out_of_range_policy (nearest_bound or midpoint), straight_line_basis (months or days), highly_variable_cv, and ssp_tolerance_pct. The schema lists them and does not state defaults. Also confirm what happens when observations are fewer than min_observations. -->

**Where the working is shown.** Decision cards carry the action. The audit pack carries the steps, the paragraph cites, and the input hash. On the local engine, `revenue_result.json` holds the full result and `ssp_evidence.json` holds the SSP evidence and policy for the next run.

Paragraph cites follow the standard you set. ASC 606 is the default. IFRS 15 and Ind AS 115 use the same Step 4 maths. The pack is the working a reviewer can tick. It is not an opinion.

## Data handling and security

| Question | Local engine | Hosted tool |
| --- | --- | --- |
| Does contract data reach Saifs AI? | No. The tool states that contract rows are not sent on this path | Yes. The contract, SSP evidence, and settings in the call are sent |
| Where is it processed? | Your agent host's code sandbox | `revenue-allocation-mcp-microsoft.saifs.ai`, over HTTPS |
| What happens to the data after the call? | It stayed in your sandbox | <!-- TODO Saifs AI: confirm retention. Do not publish "discarded" or "stored" until the facts sheet confirms it. --> Not stated on this page until confirmed |
| What does Saifs AI record? | That the script was requested, at minimum | <!-- TODO Saifs AI: confirm whether the hosted call logs only account, time, tool name, and a hash, or also the contract rows. --> Not stated on this page until confirmed |

**What "sandbox" means.** The sandbox is the code-execution environment of your own agent host, such as Copilot Studio or Azure AI Foundry. It belongs to your tenant, not to Saifs AI. Your host's data policies still apply to it.

**Use the local engine only.** If policy says contract data must not leave your environment, turn off the hosted tool. In Copilot Studio, open the agent's **Tools** tab, select the Revenue Recognition: ASC 606 server, turn off **Allow all**, and switch off `revenue_allocation`. Leave `revenue_allocation_get_engine` on. The agent can then use only the local engine. A tool added to the server later stays off until you enable it. This setting is per agent.

**Sign-in.** Users sign in with Microsoft single sign-on through OAuth 2.0. Saifs AI holds the account details needed for sign-in. No API key is created, shared, or stored.

**No write access.** The connector has no action that creates, changes, or deletes records in any ERP, billing system, CRM, or Dataverse. It does not post a journal.

## Security and compliance

This section separates what an independent party reviews from what Saifs AI states about itself.

**Reviewed by Microsoft**

| Item | What it covers |
| --- | --- |
| Microsoft connector certification | Microsoft's certification review covers the connector's function and packaging. It does not cover Saifs AI's internal systems. This page does not claim that this connector has already completed that review. |

**Self-assessed by Saifs AI**

Self-assessments are statements Saifs AI makes about its own practices. They are not independent audits.

<!-- PUBLISH EACH ROW ONLY AFTER IT IS COMPLETED. Until then, keep the row inside this comment. Add the public link when you have it.

| Self-assessment | What it is | Where to read it |
| --- | --- | --- |
| Microsoft Publisher Attestation | Saifs AI's answers to Microsoft's questionnaire on security, data handling, and compliance. Microsoft publishes the answers and does not verify them. Renewed every year. | [link to the Microsoft app compliance page for this offer] |
| CSA STAR Level 1 | Saifs AI's completed Cloud Security Alliance questionnaire (CAIQ), published on the public STAR Registry. Updated every year. | [link to the STAR Registry entry] |
| CSA STAR for AI Level 1 | Saifs AI's completed AI questionnaire (AI-CAIQ) on the same registry. | [link to the STAR Registry entry] |

-->

| Design fact | Detail |
| --- | --- |
| Customer contract rows stored | Local engine: not sent to Saifs AI. Hosted tool: retention is not stated on this page until confirmed |
| Passwords held | None. Sign-in is Microsoft single sign-on |
| Write access to your systems | None. No journal posting |
| Local engine | Plain Python, `numpy` only, no network calls, open to review |
| Judgments | Echoed from the caller. Not decided by the tool |

**Independent audits.** Saifs AI does not yet hold an independently audited certificate such as SOC 2 or ISO 27001. If your review needs a completed security questionnaire, request it through the [contact page](https://saifs.ai/contact-us).

<!-- TODO Saifs AI: reconfirm the SOC 2 / ISO 27001 sentence before submission. It matches the live Inventory Intelligence listing as of that page. -->

## Responsible use

This connector calculates. It does not make the accounting judgment, and it is not accounting advice, audit advice, or a legal opinion.

- Distinct performance obligations, principal versus agent, and whether a contract modification is distinct are flags you set. The tool echoes them.
- The variable-consideration constraint is yours. Send `vc_included_amount`. The tool will compute expected value or most likely amount from the scenarios, and it will not decide how much is includable.
- The audit pack is a working paper with paragraph cites. It is not an audit opinion and not a conclusion that the allocation is appropriate.
- Do not present the result as a finished review, or as a substitute for your accounting policy.
- A significant financing component is not calculated. There is no interest figure in the result.
- Send contract prices net of GST and VAT. The tool does not strip tax.
- The standards in scope are ASC 606, IFRS 15, and Ind AS 115. AS 9 is out of scope.
- A person reviews the result before anything is booked.

## Token usage and cost

With the hosted tool, token use grows with the contract, the lines, and the SSP observations, because those rows are sent in the call. With the local engine, the rows do not pass through the model. The agent reads a script, runs it in the sandbox, and reads the printed decisions. That cost does not grow with the file in the same way.

<!-- TODO Saifs AI: measure tokens before publishing numbers. Need a table of three sizes (one small contract, the hosted cap of 2,000 lines, and a batch above the cap), tokens per line, tokens per SSP observation, the fixed script cost, a dated reference price per million input and output tokens, where the hosted tool uses fewer tokens, and the note for hosts that bill per action. Do not invent the figures. -->

No token counts or money estimates are published here until those measurements exist.

**Which route to choose, from the caps and from privacy**

- **One contract inside the caps**, and sending the rows is acceptable: the hosted tool. It is one call.
- **More than one contract, more than 2,000 lines, or more than 100,000 SSP observations:** the local engine. It is the only route.
- **Contract data must stay in your environment:** the local engine, with the hosted tool switched off.
- **The same book each close:** the local engine, and keep `ssp_evidence.json`.

**Hosts that bill per action.** Some agent hosts charge a fixed amount for each tool call and do not bill by token. On those hosts, a token saving does not change the bill. The local engine may use one extra action to run the script. Choose it there for file size and for where the data stays, not for a token saving.

## Prerequisites

- A Saifs AI account, created by signing in with Microsoft single sign-on
- A plan from the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Access to Copilot Studio, Microsoft 365 Copilot, Azure AI Foundry, Power Automate, Power Apps, or Azure Logic Apps
- One contract with a transaction price and lines, plus SSP evidence or the inputs for an estimate
- For the local engine: code execution enabled on the agent host

## How to get credentials

No keys or secrets are needed. When you create a connection, you are redirected to sign in with your Microsoft account and approve access. If the connection later expires, sign in again from the connection page.

## Get started with your connector

1. In Copilot Studio, open your agent and go to **Tools**, then **Add a tool**.
2. Search for **Revenue Recognition: ASC 606** and select it.
3. Create a connection and sign in.
4. Add this to the agent's instructions: "For any question about revenue allocation, standalone selling price, SSP analysis, a recognition schedule, or a contract modification, call the Revenue Recognition tool. Do not allocate the discount or build the schedule yourself. Relay the disclaimer with the answer."
5. Provide one contract and the SSP evidence, by pasting them or by pointing the agent at a file. Set the judgment flags yourself. Send prices net of GST or VAT.
6. Ask in plain language. For example: "How much revenue do I book on this bundle?" or "Allocate the discount under ASC 606."

Treat the result as a calculation under your accounting policy. A person reviews it before booking.

## For administrators

Enabling this connector gives the organization one approved way to answer how much revenue do I book on this bundle, and how to allocate the discount, inside the agents your makers already build.

**Why this is an administrator decision.** Without a calculation tool, makers ask an agent to split a contract in prose. A language model can return a different split on each run, and the parts may not add up to the contract price. A governed connector uses one method for every agent and team. The method can be rerun.

- **You choose who can connect it.** Tenant and environment permissions apply. Only users who can create a connection can call the tools.
- **You keep the ledger.** The connector calculates and explains. It does not post journals or write back to any system.
- **You can check the number.** The same input returns the same allocation. The audit pack shows the steps, the paragraph cites, and the input hash. Figures the evidence cannot support are refused.
- **You control where contract data goes.** Turn off the hosted tool per agent so rows stay in your environment.
- **You set data policy as usual.** Place the connector in the Business, Non-business, or Blocked group with Power Platform data loss prevention policies.
- **There are no secrets to rotate.** Expired connections are renewed by signing in again.

**Review checklist**

- Decide whether the hosted tool is allowed, or local engine only
- Assign the connector to the correct data policy group
- Confirm who is allowed to set judgment flags, and that a person reviews results before booking
- Review the privacy policy and terms
- Read any self-assessments listed under Security and compliance, once they are published
- Review the local engine script if your policy requires it

## For developers

Send a contract, SSP evidence, or both. Set `job` or let the inputs choose it. The response refuses a calculation it cannot support.

The six names below are jobs of `revenue_allocation`, not separate tools. `revenue_allocation_get_engine` is the second tool.

| `job` | When it runs if you omit `job` | What you get |
| --- | --- | --- |
| `allocate_transaction_price` | Contract plus SSP evidence | Transaction price allocation, discount treatment, and exact rounding |
| `estimate_ssp` | `item_ref` plus `observations` | SSP analysis: point, range, method, evidence, concentration test |
| `explain_allocation` | `audit_hash` from a prior pack | The working rebuilt, with paragraph cites |
| `modification_treatment` | A `modification` object | Separate contract, prospective, or cumulative catch-up |
| `recognition_schedule` | Set the job, with patterns and `period_grid` | Revenue by period, and contract asset or liability |
| `residual_check` | Set the job | Residual allowed or refused, with the reason |

### Contract fields

| Field | Meaning | Needed for |
| --- | --- | --- |
| `contract_ref` | Your id for the contract | The audit pack and a later explain call |
| `currency` | Display label. No foreign-exchange conversion | Labeling the amounts |
| `standard` | `ASC 606` (default), `IFRS 15`, or `Ind AS 115` | Which paragraph cites to use |
| `transaction_price` | Price for the contract, net of GST or VAT | The amount to allocate |
| `start` | Contract start | The schedule |
| `lines[]` | `item_ref`, `qty`, optional `contract_price`, `pattern` (`point_in_time`, `straight_line`, `output`, `input`), `start`, `end` or `months`, `transfer_date`, `units_total`, `progress`, `cost_total`, `costs` | Allocation and the recognition pattern |
| `billings[]` | `date`, `amount` | Contract asset or liability |
| `variable_consideration[]` | `scenario`, `amount`, `probability` | Expected value or most likely amount |
| `vc_method` | `expected_value` or `most_likely` | Which of those two to compute |
| `vc_included_amount` | The amount you include after the constraint | Your judgment. Echoed, not decided |
| `vc_allocate_to`, `vc_relates_specifically`, `vc_allocation_meets_objective` | Flags for allocating variable consideration to one item | Applied only when you set them |
| `distinct_performance_obligations` | Whether you have identified distinct performance obligations | Echoed. The tool does not decide this |
| `principal_or_agent` | Your principal or agent conclusion | Echoed. The tool does not decide this |
| `significant_financing_component` | `true` is refused | Send the adjusted transaction price instead. No interest is computed |

### SSP evidence

`ssp` may be a list of objects, or a map of `item_ref` to a value.

| Field | Meaning | Needed for |
| --- | --- | --- |
| `item_ref` | The item | Matching the line |
| `method` | `given`, `observed`, `adjusted_market`, `cost_plus`, or `residual` | Which SSP path to run |
| `value` | A standalone selling price you already use | Skipping the estimate |
| `range_low`, `range_high` | An observable range | The residual range check |
| `observations` | Standalone prices, or `{price, qty, date}` | Observed SSP and the concentration test. Cap 100,000 on the hosted tool |
| `window` | The period the observations cover | The evidence note |
| `market_refs`, `adjustments` | References and factors | Adjusted market assessment |
| `cost`, `margin` | Expected cost and margin rate | Expected cost plus a margin. SSP is cost times (1 + margin) |
| `highly_variable`, `uncertain` | Your flags for the residual approach | Residual eligibility. Echoed and tested, not invented |

For `estimate_ssp` without a contract, send `item_ref` and `observations`. Add `cost` and `margin`, or `market_refs`, when the observed range is not established.

### Policy, schedule, and modification

| Field | Default | Purpose |
| --- | --- | --- |
| `rules.band_pct` | 0.15 | Half-width of the band around the median |
| `rules.concentration_min` | 0.80 | Share of observations that must fall inside the band |
| `rules.min_observations` | 5 | Minimum standalone prices for an observed SSP |
| `rules.rounding_unit` | 0.01 | Currency unit. Use 1 for whole rupees or yen |
| `rules.discount_tolerance_pct` | 0.05 | How close the group discount must be to the contract discount |
| `rules.use_contract_price_if_in_range` | Not stated | When set, a contract price inside the SSP range may be used as the SSP |
| `rules.out_of_range_policy` | Not stated | `nearest_bound` or `midpoint` when the contract price falls outside the range |
| `rules.straight_line_basis` | Not stated | `months` or `days` |
| `rules.items_regularly_sold_standalone` | None | Input to the specific-discount tests |
| `rules.specific_discount_groups` | None | `{items, group_price, regularly_sold_together}` |
| `period_grid` | None | `{start, end, frequency}` with `monthly`, `quarterly`, or `annual`, or a list of periods |
| `modification` | None | `date`, `added_lines`, `price_change`, `added_distinct`, `priced_at_ssp`, `remaining_distinct`, and the progress fields for catch-up |
| `snapshot` | None | `rules_snapshot` from the last run. Reuse it at the next close |
| `audit_hash` | None | Rebuilds the working for `explain_allocation` |
| `date_order` | Not stated | `DMY` or `MDY` for ambiguous numeric dates |
| `standard` | ASC 606 | Citation standard |

### Sample request

One contract. SSPs are given. The caller has already treated the three lines as distinct performance obligations. Transaction price 100. SSPs 50, 25, and 75.

```json
{
  "standard": "ASC 606",
  "job": "allocate_transaction_price",
  "contract": {
    "contract_ref": "C-100",
    "currency": "USD",
    "transaction_price": 100,
    "start": "2026-04-01",
    "distinct_performance_obligations": true,
    "lines": [
      {"item_ref": "license", "qty": 1, "pattern": "point_in_time", "transfer_date": "2026-04-01"},
      {"item_ref": "implementation", "qty": 1, "pattern": "straight_line", "start": "2026-04-01", "months": 12},
      {"item_ref": "support", "qty": 1, "pattern": "straight_line", "start": "2026-04-01", "months": 12}
    ]
  },
  "ssp": [
    {"item_ref": "license", "method": "given", "value": 50},
    {"item_ref": "implementation", "method": "given", "value": 25},
    {"item_ref": "support", "method": "given", "value": 75}
  ]
}
```

### Sample result for this request

Relative standalone selling price gives license 33.33, implementation 16.67, and support 50.00. The three parts add up to 100.00.

| Item | Standalone selling price | Allocated amount |
| --- | --- | --- |
| license | 50 | 33.33 |
| implementation | 25 | 16.67 |
| support | 75 | 50.00 |
| Total | 150 | 100.00 |

The call also returns ranked decision cards and an audit pack with paragraph cites and an input hash. Relay the disclaimer. Judgment flags in the call are echoed.

<!-- TODO Saifs AI: paste a shortened payload from a real call. The endpoint https://revenue-allocation-mcp-microsoft.saifs.ai/mcp did not resolve on 27 Nov 2026, so no response body was captured. Do not invent JSON keys. The table above is the published check for this input (relative SSP, largest-remainder rounding to 0.01). -->

### Response sections

| Section | Use it for |
| --- | --- |
| Decision cards | The action to relay: ALLOCATE, SSP, RANGE NOT ESTABLISHED, RESIDUAL ALLOWED, REFUSE RESIDUAL, SCHEDULE, SEPARATE CONTRACT, PROSPECTIVE, CUMULATIVE CATCH-UP, CONFIRM, NOTE, CHECK INPUT, HUMAN REVIEW |
| SSP table | Method, point, range, and evidence, including the concentration test |
| Allocation table | The amount per item, and whether the discount was general or specific |
| Residual verdict | Allowed or refused, with the reason |
| Recognition schedule | Revenue by period, and the contract asset or liability |
| Modification treatment | Separate contract, prospective, or cumulative catch-up, and the catch-up amount |
| Audit pack | Steps, paragraph cites, and the input hash |
| Disclaimer | Relay it with every answer. Do not drop it |
| `revenue_result.json` | Full local-engine output |
| `ssp_evidence.json` | SSP evidence and policy to keep for the next close |

## Known issues and limitations

- **Decision support only.** It does not post journals, update a subledger, or write to any system. It is not an accounting opinion or an audit opinion.
- **Judgments stay with you.** Distinct performance obligations, the variable-consideration constraint, principal versus agent, specific-discount facts, residual flags, and modification distinctness are not decided by the tool.
- **No interest.** A significant financing component is refused. Send the adjusted transaction price.
- **Tax.** Send prices net of GST or VAT. The tool does not remove tax.
- **Standards.** ASC 606, IFRS 15, and Ind AS 115 only. AS 9 is out of scope. Step 4 maths matches across the three standards. The paragraph cites follow `standard`.
- **Hosted tool size.** One contract, 2,000 lines, and 100,000 SSP observations. A second contract, or anything larger, needs the local engine.
- **Thin SSP evidence.** Below the concentration test, the status is range not established. The tool does not invent an SSP to fill the gap.
- **Residual approach.** Refused when the item is not highly variable or uncertain, when the residual is zero or negative, or when it falls outside the observable range.
- **Currency.** The currency code is a display label. There is no conversion between currencies.
- **Rounding.** Parts are rounded to `rounding_unit` so they sum to the transaction price. They will not match a spreadsheet that rounds each line independently and then lives with a difference.
- **Regions.** Not available in US Government (GCC, GCC High, DoD) or China (21Vianet) clouds.

## Common errors and remedies

| What you see | Cause | Remedy |
| --- | --- | --- |
| The tool cannot run, or asks you to sign in again | The connection has expired | Open the connection and sign in again |
| CHECK INPUT, and no allocation | An item has no SSP and no estimation inputs | Send a given SSP, observations, market references, or cost and margin |
| RANGE NOT ESTABLISHED | The concentration test failed | Use adjusted market assessment or expected cost plus a margin, or widen the evidence |
| REFUSE RESIDUAL | The residual is not allowed, is zero or negative, or is outside the range | Do not use the residual approach for that item. Estimate the SSP another way |
| Financing component refused | `significant_financing_component` is true | Send the transaction price already adjusted. No interest is calculated |
| The parts do not match a hand spreadsheet | The spreadsheet did not use largest-remainder rounding | Compare to the audit pack. The tool's parts sum to the transaction price |
| The agent gives a split without calling the tool | The instructions do not require the tool | Add the instruction in Get started |
| The local engine does not run | Code execution is not enabled, or the script was edited above the path lines | Enable code execution. Run `revenue.py` verbatim except DATA paths and PARAMS |
| A batch was sent to the hosted tool | More than one contract, or over 2,000 lines or 100,000 observations | Call `revenue_allocation_get_engine` |

## FAQ

**Do I need a technical accounting specialist to run this?**
No. A user asks in plain language, and the agent returns the allocation and the schedule. The judgments listed under Responsible use still belong to a person. The formulas run inside the tool.

**What is the least data I need?**
A transaction price, the lines, and an SSP for each item. Observations, cost and margin, or market references can stand in for a missing SSP. Billing rows are needed for the contract asset or liability.

**Does my data leave my environment?**
Not with the local engine. With the hosted tool, the contract and SSP evidence in the call are sent to Saifs AI for the calculation. You can turn the hosted tool off.

**Will it change anything in my systems?**
No. It does not post a journal and it does not write to an ERP, billing system, CRM, or Dataverse.

**I already have an ERP or CPQ MCP server. Why add this?**
That server gives the agent the system's records. This connector gives the agent transaction price allocation, SSP analysis, the recognition schedule, and the audit pack. It works on rows from any source.

**Why do I get the same answer every time?**
The calculation is fixed arithmetic. The same input and settings return the same numbers and the same input hash. The agent's sentences around those numbers may change.

**What happens if my SSP evidence is incomplete?**
The tool still answers. It applies the documented defaults, refuses an allocation it cannot support, and returns range not established when the concentration test fails.

**Can I check how a result was produced?**
Yes. The audit pack has the steps, the paragraph cites, and the input hash. `explain_allocation` rebuilds that working from the hash.

**How large a file can it handle?**
The hosted tool takes one contract of up to 2,000 lines and 100,000 SSP observations. Larger files and batches use the local engine.

**Can it run on a schedule?**
Yes. Call it from a flow with a recurrence trigger. The connector itself does not schedule, and it does not send alerts.

**What does it cost?**
Plans and prices are on the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment).

## Support

**Revenue Recognition: ASC 606 - Saifs AI** is published by Saifs AI.

For revenue recognition software that must show its working, start with one contract and the SSP evidence, then read the audit pack before anyone books the result.

- Contact and help: [https://saifs.ai/contact-us](https://saifs.ai/contact-us)
- Learn more: [https://saifs.ai/](https://saifs.ai/)
- Pricing: [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Privacy: [https://saifs.ai/privacy_policy/revenue-recognition-asc-606](https://saifs.ai/privacy_policy/revenue-recognition-asc-606)
- Terms: [https://saifs.ai/eula](https://saifs.ai/eula)
- MCP endpoint: `https://revenue-allocation-mcp-microsoft.saifs.ai/mcp`
- Sign-in: Microsoft single sign-on through OAuth 2.0. No API keys.
