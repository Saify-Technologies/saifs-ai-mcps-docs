# Credit Hold/Release Decision - Saifs AI

**Credit Hold/Release Decision - Saifs AI** helps accounts and credit-control teams decide whether to **release it, hold it, or ship part of it**. You send the order, what the customer owes, the credit limit, and payment history when you have it. It returns a release, a part-release, or a hold, with the reason, the amount safe to ship, and the payment that releases the rest.

It is built for distributors, wholesalers, and manufacturers that sell to other businesses on trade credit, and that decide each blocked order at the accounts desk.

| If you are | Start with |
| --- | --- |
| A business owner, credit controller, or sales lead | [The problem it solves](#the-problem-it-solves), [Who should use this](#who-should-use-this), [Use cases](#use-cases) |
| An agent maker deciding what to build | [Agents you can build](#agents-you-can-build), [Where the data comes from](#where-the-data-comes-from) |
| An administrator or security reviewer | [Data handling and security](#data-handling-and-security), [Security and compliance](#security-and-compliance), [For administrators](#for-administrators) |
| A maker or developer | [How it works](#how-it-works), [Where the data comes from](#where-the-data-comes-from), [For developers](#for-developers) |
| A credit or audit reviewer checking the method | [Inside the calculation](#inside-the-calculation), [Responsible use](#responsible-use) |

## The problem it solves

At a distributor, a wholesaler, or a manufacturer, a new order from a customer who already owes money raises one question: release it, hold it, or ship part of it. Order blocking in the system is usually a single credit limit check. Over the limit means blocked. Under the limit means released.

In practice the accountant or the sales head decides by habit from the accounts receivable list, and by pressure from the sales rep. Releasing to a slow payer ties up cash and can become a bad debt. Holding a customer who pays can lose the sale. The right call weighs what is owed, how this customer actually pays, the margin on the order, and what could be lost.

Credit Hold/Release Decision makes that call available to any AI agent:

- **Should we release this order**: release, part-release, or hold, with reason codes.
- **How much is safe to ship**: the amount that fits the credit limit, and the rest that stays on hold.
- **How much must they pay to ship**: the payment that releases the rest of the order.
- **What is different about this customer**: days late, the trend, and broken promises, from payment history.
- **Which blocked orders matter today**: a queue ranked by the margin at stake.
- **Is the credit limit still right**: a review of whether the limit looks high or low for how this customer buys and pays.

## Why choose it: the same answer every time

Credit Hold/Release Decision is deterministic. The same order, account, payment history, and policy return the same decision. The same inputs do not produce a different release one day and a hold the next. Results come from fixed credit rules. They are not written afresh by a language model each time you ask.

That matters because accounts and sales act on cash and on customer relationships. They need a recommendation they can rerun, explain, and compare with yesterday. The agent's wording around the decision may vary. The decision does not.

**In plain language:** you give it one blocked order, or today's queue. It tells you to release it, hold it, or ship part of it, and why.

**For technical readers:** the calculation uses credit exposure against the credit limit, payment behaviour from a Kaplan-Meier estimate of days late, and expected loss against expected margin. Company policy sets the cut-offs, the risk bands, and the loss rate.

| What it does | Established method |
| --- | --- |
| Compares what the customer will owe after this order with the credit limit | Credit exposure rules |
| Reads how late this customer pays, including invoices still open | Kaplan-Meier estimate of days late, plus the trend and broken promises |
| Compares the money that could be lost with the margin on the order | Expected loss against expected margin |
| Chooses release, part-release, or hold | A fixed decision rule, with a rule trace |
| Ranks today's blocked orders | Margin at stake, using payment behaviour |
| Tests a payment, a post-dated cheque, a smaller order, or a new limit | Before-and-after comparison on the same rule |

**It does not guess.** A customer with fewer than 5 paid invoices is judged on the credit limit and the ageing only. The tool does not invent a payment pattern for them.

**It recommends and does not act.** It never releases an order, never changes a credit limit, and never writes to an ERP, an accounting system, or Dataverse. A person makes the final decision.

## Who should use this

| Role | How it helps |
| --- | --- |
| **Credit controllers** and accounts staff | A morning list of blocked orders, each with release, part-release, or hold, and a reason to send back to the rep |
| **Sales coordinators** | The amount safe to ship now, and how much the customer must pay to release the rest |
| **Sales heads** | A credit hold decision that weighs margin against how the customer pays, instead of a yes or no block |
| **Owners** at distributors, wholesalers, and manufacturers | Which credit limits no longer match how customers buy and pay |
| **Accounts receivable leads** | Overdue ageing, exposure, and the payment that would clear a credit hold |
| **Order-to-cash and credit control leads** | One order release method for every agent and every branch desk |
| **Agent makers and developers** | A tested trade credit decision in an agent, without rebuilding the rules |

**Best fit:** distributors, wholesalers, and manufacturers that sell to business customers on trade credit and decide order release every day.

**Not required:** a credit bureau, a data science team, or an ERP. An order and a customer balance are enough to start. Payment history makes the answer sharper.

This is not the right tool for consumer lending, credit cards, or loan underwriting.

## Use cases

Each use case below can be built as an agent. The agent types are listed in [Agents you can build](#agents-you-can-build).

**1. Release a credit hold on one order**
Scenario: a customer with an outstanding balance places an order, and the system has blocked it.
Outcome: release, part-release, or hold, with reason codes and the amount safe to ship.
Ask: "Should we release this order?"

**2. Today's blocked orders**
Scenario: the credit controller opens a list of orders blocked this morning.
Outcome: a queue ranked by the margin at stake, each with its own decision and reason.
Ask: "Review today's blocked orders."

**3. Payment that releases the order**
Scenario: the customer is over limit, and the rep wants a number to collect.
Outcome: the payment that moves the decision to a full release, and the amount that can ship before that payment.
Ask: "How much must this customer pay to release the order?"

**4. Ship part of the order**
Scenario: the full order would take the account over the limit, and the margin still covers the expected loss.
Outcome: a part-release up to the headroom, with the rest held until payment arrives.
Ask: "How much of this order can we ship now?"

**5. Try a payment or a smaller order**
Scenario: the customer offers a part payment, a post-dated cheque, or a smaller order.
Outcome: the decision before and after that change, on the same rules.
Ask: "If they pay part of the balance, does the order release?"

**6. Credit limit review**
Scenario: a limit was set years ago and no longer matches how the customer buys and pays.
Outcome: whether the credit limit looks high or low, from behaviour and history.
Ask: "Is this customer's credit limit too high or too low?"

**7. Hard stop**
Scenario: an invoice is past the company's hard cut-off, a payment was dishonoured, or the account is flagged.
Outcome: hold, with the hard stop named in the reason codes. Margin does not override a hard stop.
Ask: "Why is this account still on credit hold?"

**8. A new or thin account**
Scenario: the customer has fewer than 5 paid invoices.
Outcome: a decision from the credit limit and the ageing only. Payment behaviour is not estimated.
Ask: "This customer is new. Should we release this order?"

**9. A large ledger**
Scenario: more than about 2,000 orders or accounts, or more than about 100,000 payment rows.
Outcome: the same calculation runs in the agent's own sandbox through the local engine, and the ledger stays there.
Ask: "Review the blocked-order export for the whole branch."

## Agents you can build

Each agent is one agent in your agent host with this connector added as a tool. The last column shows what else to add.

| Agent type | What it does | Add alongside this connector | Use case |
| --- | --- | --- | --- |
| Order release agent | Decides release, part-release, or hold for one blocked order, with the reason | A file upload, or a data source from [Where the data comes from](#where-the-data-comes-from) | 1, 7, 8 |
| Blocked-order queue agent | Ranks today's blocked orders by the margin at stake | The same data source, with the order list and the accounts | 2 |
| Payment-to-release agent | States how much the customer must pay before a full release | The same data source | 3, 4 |
| What-if agent | Shows the decision after a payment, a post-dated cheque, a smaller order, or a new limit | The change the user describes | 5 |
| Credit limit agent | Reviews whether a limit looks high or low for how the customer buys and pays | Payment history or a behaviour snapshot | 6 |
| Large-ledger agent | Runs the local engine on a full export | Code execution on the agent host | 9 |
| ERP credit agent | Reads the order, the balance, and open invoices from the ERP, then returns a decision for a person to approve | The ERP's own MCP server | 1, 2 |
| Receivables agent | Passes invoice and payment rows from a receivables export into the payment history | That export, or another tool that returns those rows | 1, 6 |
| Scheduled queue agent | Sends the morning blocked-order queue without anyone asking | A Power Automate flow with a recurrence trigger, and email or Teams | 2 |

The tools run on request. Scheduling comes from the flow, not from the connector.

## At a glance

| Item | Detail |
| --- | --- |
| Tools | `credit_hold_decision` (hosted calculation) and `credit_hold_decision_get_engine` (local engine) |
| Jobs on the hosted tool | `credit_decision`, `explain_decision`, `payment_to_release`, `queue_decisions`, `review_limit`, `what_if`. Omit `job` and the tool runs what the inputs allow. |
| Minimum input | No field is mandatory. A useful call sends an order amount and a customer reference, or a list of orders. |
| Hosted tool size | Up to about 2,000 orders or accounts, and about 100,000 payment rows, per call |
| Larger files | Local engine, runs in your agent's code sandbox, needs only `numpy` |
| Writes to your systems | None |
| Local engine files | `credit_result.json` and `credit_behaviour.json` in the sandbox |
| Pricing | [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment) |

## Where the data comes from

Credit Hold/Release Decision does not connect to your systems. The agent brings the data to it, from any source that can supply an order, an accounts receivable balance, and payment rows.

The connector needs only rows of data. It has not been certified against each system named below. Any other tool that returns the same rows can feed it in the same way.

| Data source | How the agent gets the data | Best route |
| --- | --- | --- |
| Spreadsheet or CSV export from accounting or receivables software (for example Tally) | The user uploads the file to the agent | Local engine for large files, hosted tool for small ones |
| An ERP that has its own MCP server (for example Dynamics 365 Finance, Business Central, SAP, NetSuite) | The agent calls the ERP's MCP tools to read the order, the credit limit, open invoices, and receipts, then passes the rows on | Hosted tool up to about 2,000 orders or accounts. Above that, export a file and use the local engine. |
| Dataverse tables | The Dataverse MCP server or the Dataverse connector | Same as above |
| SQL database, Excel workbook online, or SharePoint list | A Power Platform connector added to the same agent or flow | Same as above |
| A scheduled flow | A Power Automate flow reads the source on a schedule and calls this connector | Hosted tool |
| A behaviour snapshot from the last run | Pass `payment_behaviour_snapshot` instead of the full payment history | Either |

**Works alongside your ERP's MCP server.** An ERP's MCP server gives the agent the ERP's records and functions. This connector adds the credit hold decision, with no credit module to configure. The ERP supplies the data. Credit Hold/Release Decision recommends the order release. A person, or the ERP, releases the order.

**What to pull from the source**

| Data in your system | Field it fills | Why it matters |
| --- | --- | --- |
| Sales order | `order_ref`, `customer_ref`, `amount`, `margin_pct` or `margin_amount`, `order_date` | Identifies the order and the margin at stake |
| Credit master | `credit_limit`, `credit_terms_days`, `customer_type` | The limit the exposure is judged against |
| Accounts receivable balance | `outstanding` | What is already owed |
| Ageing, or open invoices | `ageing_buckets` or `open_invoices` | Overdue beyond the company's cut-offs |
| Open orders not yet delivered | `open_orders` | Exposure includes stock that is not yet shipped |
| Unapplied receipts | `unapplied_receipts` | Cash received that is not yet matched to invoices |
| Account flags | `flagged`, `flag_reason`, `dishonoured_payments` | Hard stops |
| Promises to pay | `promises` | Broken promises in the payment behaviour |
| Invoice and receipt lines | Payment history: dates, `amount`, `status` | Days late, the trend, and the risk band |
| Credit policy | `policy` | The company's own cut-offs, bands, and loss rate |

**Column names.** The tool maps common ERP and Tally headers onto these fields. You can pass a `mapping` object when a header should fill a different field. Set `date_order` to `DMY` or `MDY` when a date can be read either way.

<!-- TODO Saifs AI: the tool says ERP and Tally headers are mapped, but the schema does not list the alias dictionary. Add the recognised headers here only after they are taken from the live server. -->

**File formats for the local engine.** CSV, TSV, and JSON. Orders, accounts, and payment history can be separate files. Paths are `orders_path`, `accounts_path`, `payment_history_path`, and, for one account, `order_path`, `customer_account_path`, and `payment_behaviour_snapshot_path`. Save an Excel sheet as CSV first, or ask the agent to convert it in the sandbox.

## How it works

The connector offers two routes to the same calculation. The agent picks the route by the size of the data.

| | Hosted tool | Local engine |
| --- | --- | --- |
| Tool name | `credit_hold_decision` | `credit_hold_decision_get_engine` |
| Use when | Up to about 2,000 orders or accounts, and about 100,000 payment rows | Anything larger, or when the ledger must stay in your environment |
| What the agent sends | The order, the account, the payment rows, and the policy | File paths and settings only |
| What comes back | The decision, the queue, and the working | A ready-to-run Python script |
| Where the calculation runs | Saifs AI endpoint | Your agent's code-execution sandbox |
| Where the receivables data goes | To the Saifs AI endpoint for calculation | Nowhere. It stays in the sandbox. |
| Requires | Nothing extra | An agent host with code execution, and `numpy` |

**Local engine, step by step**

1. The user uploads or points the agent to the order, account, and payment files.
2. The agent calls `credit_hold_decision_get_engine` with the file paths and any settings.
3. The connector returns the calculation script.
4. The agent runs the script in its sandbox against the files.
5. The script prints the decision cards and the ranked queue, and writes `credit_result.json` and `credit_behaviour.json` in the sandbox.
6. The agent reports the decisions to the user.

### Inside the connector

1. The user asks the agent whether to release an order, what a customer must pay, or which blocked orders to review.
2. The agent chooses a tool and calls the connector, which passes the call to the Saifs AI MCP server over HTTPS.
3. The server checks the signed-in account.
4. The hosted tool runs the engine on the rows and returns the result. The engine tool returns the same engine as a script, for the agent to run in its sandbox.
5. The agent reads the decision cards and explains them in plain language. The decision comes from the engine. The wording comes from the agent.

<!-- TODO Saifs AI: paste the public MCP endpoint URL into step 2 when mcpServerUrl is set in the manifest. It is intentionally blank. -->

### Inside the calculation

Both routes run the same engine. It works through the order in fixed steps. The rule trace on the result shows which step fired.

| Step | What the engine does | Method |
| --- | --- | --- |
| 1. Read the inputs | Takes the order, the customer account, payment history or a behaviour snapshot, and the company policy. Maps ERP and Tally headers. Reads dates as `DMY` or `MDY` when you say so. | Field mapping |
| 2. Exposure | Adds outstanding, open undelivered orders, and this order. Subtracts unapplied receipts when they are supplied. Headroom is the credit limit minus exposure after the order. | Credit exposure rules |
| 3. Overdue | Compares ageing, or open invoices, with the hard stop and the soft cut-off. | Day-count against policy cut-offs |
| 4. Payment behaviour | From paid and open invoices, estimates typical days late, the share paid late, whether the pattern is improving or worsening, and whether promises were kept. Dishonoured payments are marked. | Kaplan-Meier estimate of days late |
| 5. Expected loss | Turns the risk band into a probability of default from the company's write-off history, or from bands you supply. Expected loss is that probability times exposure after the order times the loss rate, shown as a range. Expected margin comes from `margin_pct` or `margin_amount`. | Expected loss against expected margin |
| 6. Decision | Applies the rule below. A hard stop wins over margin. | Fixed decision rule |
| 7. Queue | When you send many orders, ranks them by the margin at stake and by how the customer pays. | Ranking from margin and payment behaviour |
| 8. Limit review | Compares the credit limit with how the customer buys and pays. | Comparison against behaviour and history |
| 9. What-if | Re-runs the same rule after a payment, a post-dated cheque, a smaller order amount, or a different credit limit. | Before-and-after on the same rule |
| 10. Decision cards | Turns the result into plain-language actions, each with its reason. | Fixed wording filled with the calculated figures |

**The decision rule**

1. **Hold** if any hard stop applies. A hard stop is overdue beyond the hard cut-off, a dishonoured payment, or an account the company has flagged.
2. **Release** if exposure after the order is within the credit limit and nothing is overdue beyond the soft cut-off.
3. **Part-release** if exposure after the order is over the limit, expected margin is above expected loss, and no hard stop applies. The amount safe to ship is the headroom. The result states the payment that releases the rest.
4. **Hold** otherwise, with the payment required for a release.

Set `decision_basis` to `marginal` or `total`, using the basis in your credit policy. The rule trace shows which basis fired.

**Why the answer does not change.** Every step is a fixed rule. There is no language model in the calculation. The same order, account, payment history, and policy return the same decision. The call is safe to repeat.

**What happens when data is missing.** No field is mandatory, so the tool still runs. It uses a stated default where the tool defines one, and it says so.

| Input left out | What the tool does |
| --- | --- |
| `hard_stop_days` | Uses 90 days |
| `soft_cutoff_days` | Uses 60 days |
| `min_history_invoices` | Uses 5 |
| `band_days` | Uses 30 |
| `as_of` | Uses the order date |
| `max_listed` | Lists up to 500 rows |
| Fewer than 5 paid invoices | Judges the credit limit and the ageing only. Payment behaviour is not estimated. |
| No loss rate, and no risk band or write-off history | Still decides from the limit and the cut-offs. Expected loss is included when a loss rate and a band, or a write-off history, are supplied. |
| `flagged` or `dishonoured_payments` left out | Those hard stops cannot fire |

Other policy switches apply only when you supply them. They include `limit_tolerance_pct`, `loss_rate`, `pd_bands`, `new_customer_band`, `band_thresholds`, `min_part_release_amount`, `min_part_release_pct`, `part_release_with_soft_overdue`, `dishonour_lookback_days`, `pdc_credit_pct`, and `pdc_max_days`. The result should be read with the rule trace, which shows the rule that fired.

<!-- TODO Saifs AI: confirm the on-result names for defaults, refusals, and the limited-history label against a live call. The numbers 90, 60, 5, 30, and 500 are the defaults written on the tool schema. -->

**Each decision carries its working.** The rule trace states the exposure, the cut-offs that were crossed, the payment behaviour, and the comparison of expected loss with expected margin. `explain_decision` returns those figures for a `decision_id` from an earlier result. Send the same order, account, and payment history with that id.

## Data handling and security

| Question | Local engine | Hosted tool |
| --- | --- | --- |
| Do order and receivables data reach Saifs AI? | No | Yes, the rows passed in the call |
| Where are they processed? | Your agent host's code sandbox | The Saifs AI endpoint for this connector, over HTTPS |
| What happens to the data after the call? | It never left your sandbox | It is processed in the request and not stored. The service is stateless and does not keep your orders, balances, or payment rows. |
| What does Saifs AI record? | Only that the engine script was requested | For audit and billing: the time, the signed-in account, the tool called, and a hash of the request and result. Not the rows themselves. |
| Who keeps the behaviour snapshot? | Your sandbox, in `credit_behaviour.json` | You do, if you store the snapshot and send it on the next call. The connector does not keep a customer file. |

**What "sandbox" means.** The sandbox is the code-execution environment of your own agent host, such as Copilot Studio or Azure AI Foundry. It belongs to your tenant, not to Saifs AI. Your host's data policies continue to apply to it.

**Use the local engine only.** If your policy requires that receivables data never leaves your environment, turn off the hosted tool. In Copilot Studio, open the agent's **Tools** tab, select the Credit Hold/Release Decision server, turn off **Allow all**, and switch off `credit_hold_decision`. Leave `credit_hold_decision_get_engine` on. The agent can then use only the local engine, and any tool added to the server later stays off by default. This setting is per agent.

**Sign-in.** Users sign in with Microsoft single sign-on. Saifs AI holds only the account details needed for sign-in and billing. No API key is created, shared, or stored.

**No write access.** The connector has no action that creates, changes, or deletes records in any ERP, accounting system, or Dataverse. Both tools are read-only.

**The script is open to review.** The local engine script is plain Python with a single dependency, `numpy`. Your security team can read it before allowing it to run.

<!-- TODO Saifs AI: confirm, from the script, that the local engine makes no network calls. The tool describes it as numpy-only. It does not state the network behaviour in the schema. -->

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
| Local engine | Plain Python, one dependency (`numpy`), returned as text so it can be reviewed |

**Independent audits.** Saifs AI does not yet hold an independently audited certificate such as SOC 2 or ISO 27001. If your review needs a completed security questionnaire, request it through the [contact page](https://saifs.ai/contact-us).

## Responsible use

This connector supports a person who decides a business trade credit order. It does not make the decision. It does not grant credit, collect a debt, or tell a customer they must pay.

- **A person decides.** Release the order, ship part of it, or keep the hold only after someone accountable has read the reason.
- **Business customers only.** Do not use it for consumers, credit cards, personal loans, or loan underwriting.
- **No interest and no late fees.** The tool does not compute either.
- **No protected attributes.** Decide from the order, the exposure, the ageing, and how invoices were paid. Do not send gender, age, religion, caste, marital status, or any similar attribute. Do not put those attributes in `customer_type` or in a free-text field.
- **Send references, not identity documents.** `customer_ref` should be your own account code. Do not send a person's name, phone number, or national identifier.
- **The same rules for every customer.** Cut-offs, bands, and the loss rate come from your policy, and the same policy is applied to every order in the call.
- **Not financial or legal advice.** The result is decision support for your credit control process. Your team remains responsible for the release and for any notice you send the customer.
- **Thin history stays thin.** Do not treat a short payment record as if the customer had a long one.

## Token usage and cost

With the hosted tool, token use grows with every order and every payment row you send. With the local engine, it does not grow with the ledger, because the rows never pass through the model. The agent reads a script, runs it in the sandbox, and reads the printed decisions.

| Ledger | Hosted tool | Local engine |
| --- | --- | --- |
| One order and a short payment history | One call. Token use follows the rows you send. This is the lighter route for a single order. | The script costs more than one small order on the first run. |
| About 2,000 orders or about 100,000 payment rows | The top of what the hosted tool accepts. | Later runs in the same session stay smaller if the sandbox keeps the script. |
| Above those caps | Not accepted on the hosted tool. | The only route. |

**Which route to choose**

- **One order, or a short queue:** the hosted tool. It is one call, and it does not need code execution.
- **About 2,000 orders or accounts, or about 100,000 payment rows, and above:** the local engine. It is the only route past the hosted caps.
- **The ledger must stay in your environment:** the local engine. Turn the hosted tool off.
- **Repeated runs in one session:** the local engine, once the script is already in the sandbox.

**Hosts that bill per action.** Some agent hosts charge a fixed amount for each tool call and do not bill by token. On those hosts the two routes cost about the same, and the local engine may use one extra action. There, choose the local engine for file size and for privacy, not for the token saving.

<!-- TODO Saifs AI: measured token counts are not available. Do not add a tokens-per-row table, a dollar example, or a crossover point until the counts are taken with a named tokenizer on sample files, for a first run and a later run, at the three sizes above. Quote a reference model price and the month of the measurement. Do not invent the figures. -->

## Prerequisites

- A Saifs AI account, created by signing in with Microsoft single sign-on
- A plan from the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Access to Copilot Studio, Microsoft 365 Copilot, Azure AI Foundry, Power Automate, Power Apps, or Azure Logic Apps
- An order and a customer balance. Payment history, ageing, and your credit policy give a fuller answer.
- For the local engine: code execution enabled on the agent host

## How to get credentials

No keys or secrets are needed. When you create a connection, you are redirected to sign in with your Microsoft account and approve access. If the connection later expires, sign in again from the connection page.

## Get started with your connector

1. In Copilot Studio, open your agent and go to **Tools**, then **Add a tool**.
2. Search for **Credit Hold/Release Decision** and select it.
3. Create a connection and sign in.
4. Add this to the agent's instructions: "For any question about a credit hold, an order release, a credit limit, or how much a customer must pay to ship, call the Credit Hold/Release Decision tool. Do not decide the release yourself."
5. Provide the order, the customer balance, and payment history when you have it. Include flagged accounts and dishonoured payments if you have them.
6. Ask in plain language, for example "Should we release this order?" or "Review today's blocked orders."

Treat the result as decision support. A person should read the reason before the order is released.

## For administrators

Enabling this connector gives the organisation one approved way to decide whether to release it, hold it, or ship part of it, inside the agents your makers already build.

**Why this is an administrator decision.** Without a calculation tool, makers ask an agent to judge a credit hold from a spreadsheet. A language model can give a different release on each run, and the result cannot be rerun or compared with yesterday. A governed connector replaces that with one method for every agent and every desk. The connector does not replace your credit policy. It applies the policy you send.

- **You choose who can connect it.** Tenant and environment permissions apply. Only users who can create a connection can call the tools.
- **You keep your system of record.** The connector recommends and explains. It does not release orders or write back to any system. A person makes the final decision.
- **You can check the decision.** The same file returns the same decision, and the rule trace shows which step fired. Thin history is not filled in.
- **You control where data goes.** Turn off the hosted tool per agent to keep receivables data in your environment.
- **You set data policy as usual.** Place the connector in the Business, Non-business, or Blocked group with Power Platform data loss prevention policies.
- **There are no secrets to rotate.** Expired connections are renewed by signing in again.

**Review checklist**

- Decide whether the hosted tool is allowed, or local engine only
- Confirm the policy cut-offs, risk bands, and loss rate that agents will send
- Assign the connector to the correct data policy group
- Review the privacy policy and terms
- Read the self-assessments listed under Security and compliance
- Review the local engine script if your policy requires it
- Confirm agents send customer references, not names or national identifiers

## For developers

No field is required. Send whatever columns the business has. The response shows what was missing and which rule fired.

Set `job` when you want one operation. Omit it and the tool runs what the inputs allow: one order is a decision, and `orders` plus `accounts` is a queue.

### Order fields

| Field | Meaning | Needed for |
| --- | --- | --- |
| `order_ref` | Your order number | The decision and the queue |
| `customer_ref` | Your account code for a business customer | Joining the account and the payment history |
| `amount` | Order value | Exposure and the amount safe to ship |
| `margin_pct` or `margin_amount` | Margin on the order | Expected margin against expected loss |
| `order_date` | Order date | The default decision date |
| `currency` | Currency label | Display only. No conversion. |
| `lines` | Optional lines, each with `sku`, `amount`, and `margin_pct` | Line detail when you have it |

### Customer account fields

| Field | Meaning | Needed for |
| --- | --- | --- |
| `customer_ref` | Same account code as on the order | The join |
| `credit_limit` | Credit limit | Headroom and the release test |
| `outstanding` | Amount owed | Exposure |
| `ageing_buckets` | `current`, `1-30`, `31-60`, `61-90`, `90+` | Overdue against the cut-offs |
| `open_invoices` | `invoice_ref`, `due_date`, `amount` | The same overdue test, from invoices |
| `open_orders` | Orders not yet delivered | Exposure |
| `unapplied_receipts` | Cash not yet matched | Exposure |
| `flagged`, `flag_reason` | Company hold flag | A hard stop |
| `dishonoured_payments` | Returned or bounced payments | A hard stop |
| `promises` | `promised_date`, `kept` | Broken promises |
| `credit_terms_days` | Agreed credit days | The behaviour reading |
| `customer_type` | Your own business label | Readable output. Do not put a protected attribute here. |

### Payment history (optional)

One row per invoice: `customer_ref`, `invoice_ref`, `invoice_date`, `due_date`, `paid_date`, `amount`, `status`. Status is `paid`, `open`, `dishonoured`, or `written off`.

Or send `payment_behaviour_snapshot`, the snapshot from the last run, instead of the full history. For a queue, key that object by `customer_ref`.

### Jobs

| `job` | What it returns | Send with it |
| --- | --- | --- |
| `credit_decision` | Release, part-release, or hold, with reason codes and the amount safe to ship | `order`, `customer_account`, and history or a snapshot |
| `explain_decision` | Exposure, ageing, payment behaviour, margin, and expected loss for one decision | `decision_id`, plus the same order and account |
| `payment_to_release` | The payment that releases the rest of the order | `order` and `customer_account` |
| `queue_decisions` | Blocked orders ranked by margin at stake | `orders` and `accounts` |
| `review_limit` | Whether the credit limit looks high or low | `customer_account` and history or a snapshot |
| `what_if` | The decision before and after a change | The order and account, plus `change` |
| Omit `job` | Whichever of the above the inputs support | Whatever you have |

`change` accepts `payment`, `post_dated_cheque` (`amount`, `date`), `order_amount`, and `credit_limit`.

### Options and defaults

| Option | Default | Purpose |
| --- | --- | --- |
| `hard_stop_days` | 90 | Overdue at or beyond this is a hard stop |
| `soft_cutoff_days` | 60 | Overdue beyond this blocks a clean release |
| `min_history_invoices` | 5 | Below this, payment behaviour is not estimated |
| `band_days` | 30 | The day step used for late-payment bands |
| `as_of` | The order date | The decision date |
| `max_listed` | 500 | How many rows are listed in the result |
| `date_order` | Not set | `DMY` or `MDY` for ambiguous dates |
| `mapping` | Not set | Header-to-field overrides for the order, the account, or the payment history |
| `decision_basis` | Not set | `marginal` or `total` |
| `loss_rate`, `pd_bands`, `write_off_history` | Not set | Required before expected loss is calculated |
| `limit_tolerance_pct`, `new_customer_band`, `band_thresholds` | Not set | Company policy, applied only when supplied |
| `min_part_release_amount`, `min_part_release_pct`, `part_release_with_soft_overdue` | Not set | When a part-release is allowed |
| `dishonour_lookback_days`, `pdc_credit_pct`, `pdc_max_days` | Not set | How dishonoured payments and post-dated cheques are treated |

### Sample request

```json
{
  "job": "credit_decision",
  "as_of": "2026-11-27",
  "order": {
    "order_ref": "SO-1001",
    "customer_ref": "CUST-014",
    "amount": 150000,
    "margin_pct": 0.18,
    "order_date": "2026-11-27",
    "currency": "USD"
  },
  "customer_account": {
    "customer_ref": "CUST-014",
    "credit_limit": 200000,
    "outstanding": 120000,
    "open_orders": 40000,
    "ageing_buckets": {
      "current": 70000,
      "1-30": 30000,
      "31-60": 20000,
      "61-90": 0,
      "90+": 0
    },
    "dishonoured_payments": 0,
    "flagged": false
  },
  "policy": {
    "hard_stop_days": 90,
    "soft_cutoff_days": 60,
    "loss_rate": 0.4,
    "decision_basis": "marginal"
  }
}
```

### Sample response (shortened)

<!-- TODO Saifs AI: replace this note with a shortened response from one live call. Do not invent JSON keys. The table is taken from the tool description only. -->

A captured response is not included. The package endpoint was not set when this page was written. When you call the tool, read these parts of the result. Do not recompute the decision in the agent.

### Response sections

| Part of the result | Use it for |
| --- | --- |
| Decision cards | The first plain-language action. Lead with these. |
| Decision and reason codes | Release, part-release, or hold, and why |
| Exposure against the credit limit | Outstanding, open orders, and this order, beside the limit and the headroom |
| Overdue beyond the cut-offs | Whether the hard stop or the soft cut-off was crossed |
| Payment behaviour | Kaplan-Meier days late, the trend, and broken promises |
| Expected loss range and expected margin | The comparison the rule uses, when a loss rate and a band are available |
| Rule trace | The step that fired, so the decision can be checked |
| Ranked queue | Today's blocked orders, by margin at stake |
| Limit review | Whether the credit limit looks high or low |
| What-if before and after | A payment, a post-dated cheque, a smaller order, or a new limit |

On the local engine, the same material is written to `credit_result.json`, and the behaviour snapshot to `credit_behaviour.json`.

## Known issues and limitations

- **Decision support only.** It does not release an order, change a credit limit, or update any system. A person makes the final decision.
- **Business trade credit only.** Not consumer credit, credit cards, personal loans, or loan underwriting. No interest and no late fees. Not financial or legal advice.
- **Hosted tool size.** About 2,000 orders or accounts, and about 100,000 payment rows, per call. Use the local engine for more.
- **Thin history.** With fewer than 5 paid invoices, the account is judged on the credit limit and the ageing only. Payment behaviour is not estimated.
- **Hard stops you do not send.** If `flagged` or `dishonoured_payments` is left out, that hard stop cannot fire.
- **Policy you do not send.** Day cut-offs default to 90 and 60. Expected loss needs a loss rate and a risk band, or a write-off history.
- **Currency.** `currency` is a display label. There is no conversion between currencies.
- **One policy per call.** Cut-offs and bands in `policy` apply to every customer in that call.
- **Regions.** Not available in US Government (GCC, GCC High, DoD) or China (21Vianet) clouds.

## Common errors and remedies

| What you see | Cause | Remedy |
| --- | --- | --- |
| The tool cannot run, or asks you to sign in again | The connection has expired | Open the connection and sign in again |
| Payment behaviour is missing on a short account | Fewer than 5 paid invoices | Treat the result as a limit and ageing check. Add payment history when you have it. |
| A flagged or dishonoured account is released | `flagged` or `dishonoured_payments` was not sent | Include those fields. A hard stop cannot fire from data you omit. |
| Expected loss is missing | No loss rate, and no band or write-off history | Set `loss_rate` and `pd_bands`, or send `write_off_history` |
| The agent gives a decision without calling the tool | Agent instructions do not require the tool | Add the instruction shown in Get started |
| The local engine does not run | Code execution is not enabled on the agent host | Enable code execution, or use the hosted tool inside its size caps |
| `explain_decision` has nothing to explain | `decision_id` was not sent | Send the id returned with the decision, and the same order and account |

## FAQ

**Do I need a credit specialist or a data scientist?**
No. A user asks in plain language. The agent returns a release, a part-release, or a hold. The rules run inside the tool. A person still makes the final decision.

**What is the least data I need?**
An order amount and a customer reference. The credit limit, the accounts receivable balance, ageing, and payment history make the answer more complete.

**Does my data leave my environment?**
Not with the local engine. With the hosted tool, the rows in the call are sent to Saifs AI for the calculation and are not stored. You can turn the hosted tool off.

**Will it change anything in my systems?**
No. It does not release the order, change the credit limit, or write to an ERP or to Dataverse.

**We already have an ERP MCP server. Why add this?**
That server gives the agent your ERP's records and functions. This connector gives the agent the credit hold decision. It applies the policy you send, and it works on data from any source.

**Why do I get the same answer every time?**
The decision is a fixed rule. The same order, account, payment history, and policy return the same decision. The agent's wording around it may vary.

**What happens if my data is incomplete?**
The tool still runs. It applies the documented defaults, labels thin history, and withholds expected loss when it has no loss rate and no risk band.

**Can I check how a result was produced?**
Yes. Read the rule trace. Use `explain_decision` with the `decision_id` and the same inputs. On the local engine, read `credit_result.json`.

**How large a file can it handle?**
The hosted tool accepts about 2,000 orders or accounts and about 100,000 payment rows. Above that, use the local engine.

**Can it run on a schedule?**
Yes. The tools run on request. Call the connector from a scheduled flow for a morning queue.

**What does it cost?**
Plans and prices are on the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment). Microsoft Premium connector licensing applies separately.

## Support

**Credit Hold/Release Decision - Saifs AI** is published by Saifs AI.

- Website: [https://saifs.ai](https://saifs.ai)
- Pricing: [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Contact and help: [https://saifs.ai/contact-us](https://saifs.ai/contact-us)
- Privacy: [https://saifs.ai/privacy_policy/credit-hold-release-decision](https://saifs.ai/privacy_policy/credit-hold-release-decision)
- Terms: [https://saifs.ai/eula](https://saifs.ai/eula)
- Sign-in: Microsoft single sign-on (OAuth 2.0). No API keys.
- MCP endpoint: set in the package manifest.

<!-- TODO Saifs AI: there is no live product page at https://saifs.ai/credit-hold-release-decision (404 on 27 Nov 2026). Add a Learn more link here only after that page exists. Add the MCP endpoint URL on the line above when it is filled in the manifest. -->
