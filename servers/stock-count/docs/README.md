# Stock Count & Inventory Variance Checker - Saifs AI

**Stock Count & Inventory Variance Checker - Saifs AI** helps warehouse and inventory teams decide what to count, and why a count does not match the book. You send the item master, book stock, movements, and the counts. It returns a daily cycle-count plan, the variance against tolerance, a likely cause, a shrinkage estimate from a sample, and an inventory-record-accuracy trend.

It is built for teams that do one painful wall-to-wall count a year, or that cycle-count without a plan, and then adjust the book without knowing why the gap appeared.

**In plain language:** you give it the book and the count. It says what to count today, which gaps matter, and the likely reason.

**For technical readers:** classes follow ABC by annual consumption value. Counts are levelled across working days inside counter capacity. Variance is count minus book, after movements during the count are reversed. Tolerances differ by class. Causes are tested in a fixed order: unit of measure, cut-off, location swap, unposted document, then unexplained. A sample can estimate total shrinkage with a stratified ratio estimator. Inventory record accuracy is tracked on a p-chart.

It proposes an adjustment. A person posts it. It does not rank staff, and it is not a statutory stock-audit opinion.

**Publisher:** Saifs AI
**Website:** [https://saifs.ai](https://saifs.ai)
**Pricing:** [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
**Contact and help:** [https://saifs.ai/contact-us](https://saifs.ai/contact-us)
**Privacy:** [https://saifs.ai/privacy_policy/stock-count-variance](https://saifs.ai/privacy_policy/stock-count-variance)
**Terms:** [https://saifs.ai/eula](https://saifs.ai/eula)
**Sign-in:** Microsoft single sign-on (OAuth 2.0). No API keys.
**MCP endpoint:** [https://stock-count-mcp-microsoft.saifs.ai/mcp](https://stock-count-mcp-microsoft.saifs.ai/mcp)

<!-- TODO Saifs AI: publish the product page, then add a Learn more line here and in Support. Do not link a product URL until it opens. Confirm the privacy slug above is the live page. -->

| If you are | Start with |
| --- | --- |
| A warehouse manager, store keeper, or inventory controller | [The problem it solves](#the-problem-it-solves), [Who should use this](#who-should-use-this), [Use cases](#use-cases) |
| An agent maker deciding what to build | [Agents you can build](#agents-you-can-build), [Where the data comes from](#where-the-data-comes-from) |
| An administrator or security reviewer | [Data handling and security](#data-handling-and-security), [Security and compliance](#security-and-compliance), [For administrators](#for-administrators) |
| A maker or developer | [How it works](#how-it-works), [Where the data comes from](#where-the-data-comes-from), [For developers](#for-developers) |
| An auditor checking the method | [Inside the calculation](#inside-the-calculation), [Responsible use](#responsible-use) |

## The problem it solves

Book stock and shelf stock drift apart. A receipt was never posted. Someone counted a box as a piece. A pick came from the wrong bin. Damage was never written off. The same gap then breaks reorder plans, stock statements, and audits.

Companies either freeze the warehouse for a wall-to-wall count, or they cycle-count without a frequency, a tolerance, or a cause. When the numbers differ, the team adjusts the book, and the error comes back.

Stock Count & Inventory Variance Checker makes the plan and the explanation available to any AI agent:

- **What to count today:** ABC class, frequency, a levelled daily list, and trigger counts for negative stock, stock-outs, and items that missed tolerance last time.
- **What the variance is,** after movements during the count are taken out, and whether it is inside tolerance, needs a recount, or is ready to adjust.
- **Why it is short or over:** unit of measure, cut-off, a location swap, an unposted document, or unexplained.
- **What a sample says about the whole book:** shrinkage amount and percent, with a range.
- **Whether record accuracy is drifting:** inventory record accuracy by class, location, and counter, with control limits.

## Why choose it: the same plan every time

The same items, the same book, and the same policy are the same request. Classes, tolerances, and cause tests are a fixed method. They are not written afresh by a language model each time you ask.

That matters because a store keeper adjusts stock on the result, and an auditor may ask to see the count again. The agent's wording around the numbers may vary. The numbers do not.

| What it does | Established method |
| --- | --- |
| Splits items into classes | ABC by annual consumption value. A is about the top 80% of value, B the next 15%, C the rest. You can change the cut-offs. |
| Sets how often to count | Default: A monthly (12 a year), B quarterly (4), C annually (1). |
| Spreads the work | Total counts per year are spread over working days, inside counters times counts per hour, grouped by location. |
| Adds counts that should not wait | Negative book stock, zero book with recent sales, a reported stock-out, last variance above tolerance. |
| Measures the gap | Count minus book, after movements posted after cut-off are reversed. |
| Decides accept, recount, or adjust | Tolerance by class. Inside tolerance is accepted. Outside tolerance is a recount. If the recount agrees, the item is proposed for adjustment. |
| Suggests a cause, in order | Unit of measure, cut-off, location swap, unposted document, then unexplained. |
| Estimates shrinkage from a sample | Stratified ratio estimation. A range is given per stratum. |
| Watches accuracy | Inventory record accuracy is the share of counted items inside tolerance. A p-chart flags drift. |

**It proposes and does not act.** It never posts a stock adjustment. It reports process causes. It does not rank staff.

## Who should use this

| Role | How it helps |
| --- | --- |
| **Warehouse managers and store keepers** | A daily list that fits the counters, plus trigger counts for items already in trouble |
| **Inventory controllers** | A cause for a shortage, such as a location swap, instead of an immediate write-off |
| **Internal and statutory auditors, and CA firms on bank stock audits** | Count evidence, tolerances, and a shrinkage range they can rerun |
| **Distributor, retailer, manufacturer, pharma, and spares businesses** | Book stock that stays close enough to the shelf to trust a reorder or a stock statement |
| **Agent makers and developers** | A tested count plan inside an inventory agent, so the agent does not invent the list |

**Best fit:** any stock-holding business that can export an item master, book quantities, stock movements, and count sheets. Tally godown-wise stock maps to the inputs.

**Not required:** a warehouse-management module. The connector does not replace one. It plans the count and explains the gap from the rows you send.

## Use cases

Each use case below can be built as an agent. The agent types are listed in [Agents you can build](#agents-you-can-build).

**1. Today's list**
Scenario: the warehouse can count a few items a day and needs the list levelled, plus anything that cannot wait.
Outcome: `count_plan` returns classes, frequencies, and today's list, including trigger counts.
Ask: "Make today's cycle count list for the main warehouse."

**2. Record the count**
Scenario: the team has counted, and receipts or issues happened during the count.
Outcome: `record_counts` returns the variance per item and location, after the cut-off adjustment.
Ask: "Compare these counts with book stock and ignore movements that posted after we counted."

**3. Why this SKU is short**
Scenario: one item is short and the team wants the cause before anyone writes it off.
Outcome: `explain_variance` runs the cause tests and shows the evidence.
Ask: "Why is SKU 4471 short by 24 units?"

**4. What to adjust**
Scenario: the count is done and the controller wants three lists: inside tolerance, recount, and adjust.
Outcome: `variance_report` ranks them by value.
Ask: "Which variances should we recount, and which are large enough to adjust?"

**5. Shrinkage from a sample**
Scenario: the business did not count everything and still needs a figure for total shrinkage.
Outcome: `shrinkage_estimate` returns the amount and the percent, with a range, by stratum.
Ask: "Estimate our total stock shrinkage from last month's sample counts."

**6. Is accuracy slipping**
Scenario: the same class, location, or counter is outside tolerance more often.
Outcome: `accuracy_trend` returns inventory record accuracy with control limits, and flags drift.
Ask: "Is our inventory record accuracy getting worse in the main godown?"

## Agents you can build

Each agent is one agent in your agent host with this connector added as a tool. The last column shows what else to add.

| Agent type | What it does | Add alongside this connector | Use case |
| --- | --- | --- | --- |
| Morning count agent | Returns today's cycle-count list | Item master, policy, working days | 1 |
| Count-entry agent | Returns variances after cut-off | Counts, book stock, movements | 2 |
| Cause agent | Explains one item | The item reference and the count result | 3 |
| Adjustment-list agent | Splits accept, recount, and adjust, by value | The variance results | 4 |
| Shrinkage agent | Estimates total shrinkage from a sample | Sample counts and the population | 5 |
| Accuracy agent | Shows the accuracy trend and control limits | Count history | 6 |
| ERP stock agent | Reads stock and movements, calculates, and hands adjustments to a person | That system's own MCP server | 1, 2 |
| Scheduled count agent | Builds the list on a recurrence | A Power Automate flow with a recurrence trigger, and email or Teams | 1 |

The tools run on request. Scheduling comes from the flow, not from the connector. The connector does not post the adjustment.

## At a glance

| Item | Detail |
| --- | --- |
| Tools | `accuracy_trend`, `count_plan`, `explain_variance`, `record_counts`, `shrinkage_estimate`, `variance_report` |
| Default classes | A about the top 80% of annual consumption value, B the next 15%, C the rest |
| Default frequency | A monthly, B quarterly, C annually |
| Default tolerances | Examples in the product note: A ±0.5% or ±2 units, B ±2%, C ±5%. Send your own policy. |
| Shrinkage floor | Fewer than 30 counted items in a stratum: no shrinkage percent for that stratum |
| Cut-off | If movement times are missing, cut-off correction is skipped and the tool says so |
| Counter identity | Pseudonymous counter references. Not names. |
| Writes to your systems | None. The design is stateless. Adjustments are proposals. |
| Out of scope | Posting a stock journal. Ranking or accusing staff. A statutory stock-audit opinion. |

<!-- TODO Saifs AI: the product note lists six tools. It does not describe a local engine or a row cap. Confirm both from the live server before adding a size limit. Do not copy a cap from another connector. -->

## Where the data comes from

Stock Count & Inventory Variance Checker does not connect to your systems. The agent brings the rows to it, from Tally, an ERP, a warehouse system, or a count app.

| Data source | How the agent gets the data | Best route |
| --- | --- | --- |
| A Tally godown-wise stock export, or a spreadsheet | The user uploads the file to the agent | Hosted tools |
| An ERP or WMS that has its own MCP server | The agent reads items, balances, and movements, then passes the rows on | Hosted tools |
| Dataverse tables | The Dataverse MCP server or the Dataverse connector | Same as above |
| A SQL database, an Excel workbook online, or a SharePoint list | A connector added to the same agent or flow | Same as above |
| A count app | The agent receives the count sheet | `record_counts` |

**Works alongside your inventory system's MCP server.** That server gives the agent the book. This connector adds the count plan and the variance explanation. A person posts the adjustment. Corrected stock can then be passed to a reorder tool.

**What to pull from the source**

| Data in your system | What it fills | Why it matters |
| --- | --- | --- |
| SKU, description, unit, case pack, unit cost, annual quantity, location | `items` | Class, frequency, and the unit-of-measure test |
| Book quantity and the as-of time, by location | `book` | The quantity the count is compared with |
| Receipts, issues, transfers, adjustments, with document time and posted time | `movements` | Cut-off, and unposted documents |
| Counted quantity, counter reference, count time | `counts` | The variance |
| Class cut-offs, frequencies, tolerances, counter capacity | `policy` | Your count policy |
| Earlier count results | `history` | Trigger counts and the accuracy trend |

## How it works

1. The user asks what to count, why an item is short, or what the sample says about shrinkage.
2. The agent chooses a tool and calls the connector, which passes the call to the Saifs AI MCP server over HTTPS at `https://stock-count-mcp-microsoft.saifs.ai/mcp`.
3. The server checks the signed-in account.
4. The tool runs the plan or the variance tests and returns the result.
5. The agent explains it in plain language. The numbers come from the method. The wording comes from the agent. A person posts any adjustment.

### Inside the calculation

A signed-in response was not available while this page was written, so this page does not name the JSON keys inside the result. The steps below are the published method.

| Step | What the engine does | Method |
| --- | --- | --- |
| 1. Class the items | ABC by annual consumption value, at the cut-offs you send. | Pareto classes |
| 2. Set frequency | Default 12, 4, and 1 counts a year for A, B, and C. | Your policy, or those defaults |
| 3. Level the calendar | Spread the year's counts over working days, inside counter capacity, grouped by location. | Capacity levelling |
| 4. Add triggers | Negative book, zero book with recent sales, a reported stock-out, last variance above tolerance. | On top of the levelled list |
| 5. Adjust the book to the count time | Reverse movements posted after cut-off. If times are missing, skip this and say so. | Cut-off |
| 6. Variance and tolerance | Count minus adjusted book. Inside tolerance is accepted. Outside tolerance is a recount. A recount that agrees is proposed for adjustment. | Bands by class |
| 7. Cause, in order | A multiple of the case pack. A receipt or issue near the count, posted late. An equal-and-opposite quantity on the same SKU in another bin, or a similar SKU in the same bin. A goods receipt or delivery note with no stock posting. Otherwise unexplained. | The five tests |
| 8. Shrinkage | Ratio of count value to book value, applied to the book, with a standard-error range by stratum. No percent when the stratum has fewer than 30 counted items. | Stratified ratio estimation |
| 9. Accuracy | Share of counted items inside tolerance, by class, location, and counter, with control limits. | p-chart |

**Why the answer does not change.** The steps above are a fixed method. The same rows and the same policy return the same plan and the same variances.

## Data handling and security

| Question | Answer |
| --- | --- |
| Do item, book, movement, and count rows reach Saifs AI? | Yes. The rows passed in the call are sent for the plan or the variance. |
| Where are they processed? | `stock-count-mcp-microsoft.saifs.ai`, over HTTPS |
| What happens to the rows after the call? | The design is stateless. Nothing is stored. Confirm retention in writing before a wide rollout. |
| What about counters? | Send a pseudonymous counter reference. Do not send a person's name. The tool does not rank staff. |
| What is written to your stock ledger? | Nothing. Adjustments are proposals a person posts. |

<!-- TODO Saifs AI: confirm hosted-tool retention in writing. The design says nothing is stored. Say whether stock rows are discarded after the request, and whether any billing or audit log keeps a hash, the account, or the rows. Also confirm the hosting region, rate limits, and request timeout. The product note does not describe a local engine for this connector. -->

**Sign-in.** Users sign in with Microsoft single sign-on. Saifs AI holds only the account details needed for sign-in and billing. No API key is created, shared, or stored.

**No write access.** The connector has no action that creates, changes, or deletes a stock balance, a count, or a journal.

## Security and compliance

This section separates what an independent party has reviewed from what Saifs AI states about itself.

**Reviewed by Microsoft**

| Item | What it covers |
| --- | --- |
| Microsoft connector certification | Microsoft reviews and tests this connector before listing it as a certified connector. The review covers the connector's function and packaging, not Saifs AI's internal systems. |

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
| Stock rows stored | The design is stateless. Confirm the live retention note before rollout. |
| Passwords held | None. Sign-in is Microsoft single sign-on. |
| Write access to your systems | None |
| People | Counter references are pseudonymous. The tool does not rank staff. |

**Independent audits.** Saifs AI does not yet hold an independently audited certificate such as SOC 2 or ISO 27001. If your review needs a completed security questionnaire, request it through the [contact page](https://saifs.ai/contact-us).

## Responsible use

This connector is operational stock control. It proposes an adjustment. A person posts it.

Say "proposed." Do not say the book was adjusted, or that an auditor signed the count. A result is not a statutory stock-audit opinion.

Do not use the cause tests to rank or accuse a person. The tool reports process causes: unit of measure, cut-off, location, an unposted document, or unexplained. Unexplained includes possible damage or shrinkage. It is not a finding against a counter.

If movement times are missing, cut-off correction is skipped and the tool says so. Do not treat that variance as if the cut-off had been applied.

A shrinkage percent from a sample is an estimate with a range. It is not a promise of the exact loss. A stratum with fewer than 30 counted items does not get a shrinkage percent.

## Token usage and cost

The rows are part of the tool call, so token use grows with the item master and the movements.

<!-- TODO Saifs AI: measure tokens before publishing figures. Do not copy another product's token table. This connector's product note does not describe a local engine. -->

Until those figures are measured, this page does not state a token count or a dollar cost.

**Hosts that bill per action.** Some hosts charge a fixed amount per tool call and do not bill by token. On those hosts, a smaller token count may not reduce the bill.

## Prerequisites

- A Saifs AI account, created by signing in with Microsoft single sign-on
- A plan from the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Access to Copilot Studio, Microsoft 365 Copilot, Azure AI Foundry, Power Automate, Power Apps, or Azure Logic Apps
- An item master and book stock. Movements, counts, and a count policy make the variance and the plan follow your warehouse.

## How to get credentials

No keys or secrets are needed. When you create a connection, you are redirected to sign in with your Microsoft account and approve access. If the connection later expires, sign in again from the connection page.

## Get started with your connector

1. In Copilot Studio, open your agent and go to **Tools**, then **Add a tool**.
2. Search for **Stock Count & Inventory Variance Checker** and select it.
3. Create a connection and sign in.
4. Add this to the agent's instructions: "For any question about what to cycle-count, a stock variance, why a SKU is short, shrinkage, or inventory record accuracy, call Stock Count & Inventory Variance Checker. Do not invent the count list or the cause. Do not post a stock adjustment."
5. Provide items, book stock, movements, and counts by pasting them or pointing the agent at a Tally or ERP export. Send counter references, not names.
6. Ask in plain language. Two examples are "Make today's cycle count list" and "Why is this SKU short?"

Treat the result as a proposal. A person posts the adjustment.

## For administrators

Enabling this connector gives the organisation one approved way to plan cycle counts and explain variances. It does that inside the agents your makers already build.

**Why this is an administrator decision.** Without a count tool, makers ask an agent to compare two stock sheets. A language model can give a different cause on the next run, and the adjustment cannot be compared with last month. A governed connector uses one method for every warehouse and team.

- **You choose who can connect it.** Tenant and environment permissions apply.
- **You keep your system of record.** The connector proposes. It does not post a stock journal.
- **You set the policy.** Class cut-offs, frequencies, tolerances, and counter capacity are inputs.
- **You set data policy as usual.** Place the connector in the Business, Non-business, or Blocked group with Power Platform data loss prevention policies.
- **There are no secrets to rotate.** Expired connections are renewed by signing in again.

**Review checklist**

- Assign the connector to the correct data policy group
- Confirm makers will send pseudonymous counter references, not staff names
- Confirm the tolerance and frequency policy makers will send
- Review the privacy policy and terms
- Read the self-assessments listed under Security and compliance, once they are published
- Confirm that makers are told not to post an adjustment from the result alone

## For developers

### Tools

| Tool | What you send | What comes back |
| --- | --- | --- |
| `count_plan` | `items`, `policy`, working days | ABC classes, frequency, a levelled daily list, and trigger counts |
| `record_counts` | `counts`, `book`, `movements`, cut-off | Variance per item and location, after cut-off |
| `explain_variance` | An item reference | Cause tests and the evidence |
| `variance_report` | The count results | Inside tolerance, recount, and adjust, ranked by value |
| `shrinkage_estimate` | Sample counts and the population | Shrinkage amount and percent, with a range, by stratum |
| `accuracy_trend` | Count history | Inventory record accuracy by class, location, and counter, with control limits |

### Document fields

| Field | Meaning |
| --- | --- |
| `items` | `sku`, `description`, `uom`, optional `case_pack`, `unit_cost`, optional `annual_qty`, optional `location` |
| `book` | `sku`, optional `location`, `qty`, `as_of` |
| `movements` | `sku`, optional `location`, `type` (`receipt`, `issue`, `transfer`, `adjust`), `qty`, `doc_ref`, `doc_time`, optional `posted_time` |
| `counts` | `sku`, optional `location`, `qty`, optional `counter_ref`, `count_time` |
| `policy` | Class cut-offs, frequencies, tolerances, counter capacity |
| `history` | Optional snapshot of earlier counts |

### Sample request

The shape below follows the product note. It is not a captured live call, and the key names may differ on the server.

```json
{
  "items": [
    {
      "sku": "4471",
      "description": "Bolt 10mm",
      "uom": "pcs",
      "case_pack": 12,
      "unit_cost": 8,
      "annual_qty": 12000,
      "location": "A-01"
    }
  ],
  "book": [
    { "sku": "4471", "location": "A-01", "qty": 1200, "as_of": "2026-11-30T18:00:00" }
  ],
  "counts": [
    { "sku": "4471", "location": "A-01", "qty": 1176, "counter_ref": "C-04", "count_time": "2026-11-30T18:10:00" }
  ],
  "policy": {
    "tolerances": { "A": { "pct": 0.5, "units": 2 }, "B": { "pct": 2 }, "C": { "pct": 5 } }
  }
}
```

### Sample response (shortened)

A signed-in call was not available while this page was written. No response body is shown here.

<!-- TODO Saifs AI: replace this note with a shortened real response. Include one variance, one cause, and the status (inside tolerance, recount, or adjust). Do not invent field names. -->

The product states what a result contains: the count plan, variances with status and cause, a shrinkage estimate with a range, an inventory-record-accuracy trend, and an updated snapshot.

## Known issues and limitations

- **A proposal only.** It does not post a stock adjustment or update a ledger.
- **Not an audit opinion.** It is operational stock control, not a statutory stock audit.
- **No staff ranking.** Causes are process causes. Do not use the result to accuse a person.
- **Tolerances and frequencies are yours.** The defaults above apply when you do not send a policy. Send the policy when it differs.
- **Thin samples.** Fewer than 30 counted items in a stratum: no shrinkage percent for that stratum.
- **Missing movement times.** Cut-off correction is skipped, and the tool says so.
- **Currency.** Figures follow the unit cost you send. This page does not claim a conversion between currencies.
- **Regions.** Not available in US Government (GCC, GCC High, DoD) or China (21Vianet) clouds.

<!-- TODO Saifs AI: rate limits, timeouts, service region, and any row cap are not in the product note. Add them when the live server confirms them. -->

## Common errors and remedies

| What you see | Cause | Remedy |
| --- | --- | --- |
| The tool cannot run, or the call returns unauthorized | The connection is missing or expired | Open the connection and sign in again |
| Cut-off was not applied | Movement times were missing | Send `doc_time` and `posted_time`. Until then the tool compares count with the book as sent, and it says correction was skipped. |
| No shrinkage percent for a stratum | Fewer than 30 counted items in that stratum | Count more of that class or location, or report the stratum without a percent |
| A unit-of-measure cause did not appear | `case_pack` was not sent | Send the pack size so a box-versus-piece gap can be tested |
| The daily list is uneven | Working days or counter capacity were not sent | Send both. Trigger counts sit on top of the levelled list. |
| The agent posts an adjustment in its answer | The instructions do not require the tool, or they allow the agent to act | Add the instruction in Get started. A person posts. |

## FAQ

**Do I need a warehouse system to use this?**
No. An item list, book stock, and the counts are enough to start. Movements make the cut-off real. A Tally godown export is a typical source.

**What is the least data I need?**
For a count plan: items, annual quantity or value, and the policy. For a variance: book quantity and counted quantity. Causes and cut-off need movements, pack size, and times.

**Does my data leave my environment?**
The rows in the call are sent to Saifs AI for the calculation. The design says nothing is stored. Send a counter reference, not a name.

**Will it change anything in my systems?**
No. It proposes an adjustment. It does not post one.

**I already have an inventory MCP server. Why add this?**
That server gives the agent your stock records. This connector gives the agent the cycle-count plan and the cause tests.

**Why do I get the same list every time?**
The method is fixed. The same items and the same policy return the same plan. The agent's sentences may change.

**Can it accuse someone of theft?**
No. Unexplained is a process bucket. It can include damage or shrinkage. The tool does not rank counters.

**How small a sample is too small?**
Fewer than 30 counted items in a stratum, and that stratum does not get a shrinkage percent.

**Can it run on a schedule?**
Yes. Call `count_plan` from a Power Automate flow with a recurrence trigger. The connector does not post the adjustment.

**What does it cost?**
Plans and prices are on the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment). Microsoft Premium connector licensing applies separately.

**Does a variance mean we should adjust the book?**
Only when it is outside tolerance and a recount agrees. Even then it is a proposal. A person posts.

## Support

**Stock Count & Inventory Variance Checker - Saifs AI** is published by Saifs AI.

- Contact and help: [https://saifs.ai/contact-us](https://saifs.ai/contact-us)
- Pricing: [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Privacy: [https://saifs.ai/privacy_policy/stock-count-variance](https://saifs.ai/privacy_policy/stock-count-variance)
- Terms: [https://saifs.ai/eula](https://saifs.ai/eula)
- MCP endpoint: `https://stock-count-mcp-microsoft.saifs.ai/mcp`

<!-- OPEN QUESTIONS
1. Hosted-tool retention, hosting region, rate limits, and timeout. The design says nothing is stored.
2. A shortened real response, including JSON field names, from a signed-in call.
3. Whether a local engine exists. The product note lists six tools and does not describe one.
4. Row caps, if any.
5. Token counts. Not measured.
6. Product page URL. Add it when the page is public.
7. Privacy slug. Confirm https://saifs.ai/privacy_policy/stock-count-variance is the live page.
-->
