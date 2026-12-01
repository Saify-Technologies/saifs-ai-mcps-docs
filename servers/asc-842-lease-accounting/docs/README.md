# ASC 842 Lease Accounting - Saifs AI

**ASC 842 Lease Accounting - Saifs AI** helps controllers and accounting managers decide **what to put on the balance sheet for each lease, and what to book each period**. You send one lease, or a lease register. It returns the lease liability, the right-of-use asset, an amortization schedule, classification, and the journal entries.

It is built for US mid-market companies reporting under ASC 842, for IFRS 16 reporters, and for companies reporting under Ind AS 116. CA firms, CPA firms, and finance-agent builders use the same calculation.

**Publisher:** Saifs AI
**Website:** [https://saifs.ai/](https://saifs.ai/)
**Learn more:** [https://saifs.ai/](https://saifs.ai/)
**Pricing:** [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
**Contact and help:** [https://saifs.ai/contact-us](https://saifs.ai/contact-us)
**Privacy:** [https://saifs.ai/privacy_policy/asc-842-lease-accounting](https://saifs.ai/privacy_policy/asc-842-lease-accounting)
**Terms:** [https://saifs.ai/eula](https://saifs.ai/eula)
**Sign-in:** Microsoft single sign-on (OAuth 2.0). No API keys.

<!-- TODO Saifs AI: replace Learn more with a product page once one is published. No lease product URL was supplied with this listing. -->

| If you are | Start with |
| --- | --- |
| A business owner, controller, or accounting manager | [The problem it solves](#the-problem-it-solves), [Who should use this](#who-should-use-this), [Use cases](#use-cases) |
| An agent maker deciding what to build | [Agents you can build](#agents-you-can-build), [Where the data comes from](#where-the-data-comes-from) |
| An administrator or security reviewer | [Data handling and security](#data-handling-and-security), [Security and compliance](#security-and-compliance), [For administrators](#for-administrators) |
| A maker or developer | [How it works](#how-it-works), [Where the data comes from](#where-the-data-comes-from), [For developers](#for-developers) |
| A technical accounting or audit reviewer | [Inside the calculation](#inside-the-calculation), [Responsible use](#responsible-use) |

## The problem it solves

Since ASC 842, IFRS 16, and Ind AS 116, a lessee puts leases on the balance sheet. Offices, warehouses, vehicles, equipment, and IT all need a measurement. Teams still build that measurement in a spreadsheet. A wrong period on the discount rate, a payment treated as in arrears when it is in advance, a missed remeasurement, or a wrong straight-line lease cost becomes an audit adjustment. An agent asked to "do the lease schedule" can return a table that looks finished and does not foot.

People looking for lease accounting software for this close need a working they can rerun. Someone who asks what to put on the balance sheet for each lease, and what to book each period, needs the same numbers next month.

ASC 842 Lease Accounting gives that calculation to any agent:

- **What the lease liability is:** the present value of the remaining payments, at the rate implicit in the lease or at the incremental borrowing rate.
- **What the right-of-use asset is:** the liability, adjusted for the initial amounts you supply.
- **How to classify it:** finance or operating under ASC 842. IFRS 16 and Ind AS 116 use a single lessee model.
- **What the amortization schedule does each period:** interest, principal, and right-of-use amortization. An ASC 842 operating lease uses one straight-line lease cost.
- **What a change does:** a modification or a remeasurement, from the facts you supply.
- **What to disclose:** a maturity analysis and portfolio totals when you send a reporting date.

## Why choose it: the same schedule every time

The same lease, the same policy, and the same settings return the same numbers. The amortization schedule is calculated. It is not rewritten by a language model on each ask. That matters because controllers, auditors, and FP&A compare one close with the next. The agent's wording around the numbers may vary. The numbers do not.

As lease accounting software, it is there so a team can rerun the lease liability, the right-of-use asset, and the journal entries and get the same tie-out. The standard can be ASC 842, IFRS 16, or Ind AS 116. You name it. The engine does not pick it for you.

| What it does | Established method |
| --- | --- |
| Measures the lease liability | Present value of unpaid lease payments. Ordinary annuity when payments are in arrears. Annuity due when payments are in advance. |
| Measures the right-of-use asset | Liability, plus initial direct costs and prepaid rent, less incentives received. Other initial amounts only as you supply them. |
| Classifies an ASC 842 lease | The tests in ASC 842-10-25-2, using your policy thresholds |
| Accounts for IFRS 16 and Ind AS 116 | Single lessee model |
| Rolls the liability forward | Effective-interest method |
| Costs an ASC 842 operating lease | Single straight-line lease cost. Right-of-use amortization is that cost minus interest. |
| Amortizes a finance lease, or an IFRS 16 or Ind AS 116 lease | Straight-line over the shorter of the lease term and the useful life, when a useful life is supplied |
| Remeasures a change | Separate-contract test from flags you set, then remeasurement at the discount rate you send |
| Summarizes a register | Maturity analysis and portfolio totals |

**It does not guess.** A missing discount rate is refused. The lease term, which renewal options are reasonably certain, and the incremental borrowing rate are inputs. The engine does not fill them in. Non-lease components stay separated only if you send them that way.

**It calculates and does not post.** It never writes a journal to a ledger. It never updates an ERP, a lease register, or Dataverse. The preparer and the auditor keep the accounting judgment.

## Who should use this

| Role | How it helps |
| --- | --- |
| **Controllers and accounting managers** at US mid-market companies | The lease liability, the right-of-use asset, classification, and the journal entries for each ASC 842 lease |
| **IFRS reporting managers** | The same commencement measurement and effective-interest amortization schedule under IFRS 16, on the single lessee model |
| **Accountants at Ind AS companies** | The same measurement under Ind AS 116, for a lease or a register |
| **CA firms** | Client amortization schedules and journal entries at year end, with the policy saved for the next run |
| **CPA firms** | The same working for US GAAP clients, including finance and operating classification |
| **FP&A and treasury** | The lease cost of a proposed lease, from the same schedule, before the contract is signed |
| **Agent makers and developers** | Lease accounting software inside an agent, so the agent calls the schedule instead of building one |

**Best fit:** companies that lease offices, warehouses, vehicles, equipment, or IT and must measure those leases under ASC 842, IFRS 16, or Ind AS 116. CA firms and CPA firms preparing the working fit as well.

**Not required:** a lease subledger module, a technical-accounting team to maintain the formulas, or an ERP. One lease is enough to start. A register makes the portfolio and the disclosures possible.

## Use cases

Each use case below can be built as an agent. The agent types are listed in [Agents you can build](#agents-you-can-build).

**1. Commencement measurement**
Scenario: a warehouse lease starts, with rent, a term, and an incremental borrowing rate.
Outcome: the lease liability and the right-of-use asset at commencement, and the amortization schedule.
Ask: "Build the ASC 842 schedule for this warehouse lease: 250,000 a month in advance, 5 years, 3 percent annual escalation, incremental borrowing rate 9 percent."

**2. Finance or operating**
Scenario: an equipment lease might be finance or operating under ASC 842.
Outcome: classification against the five tests, using your fair value, economic life, and policy thresholds.
Ask: "Is this equipment lease finance or operating under ASC 842? Fair value 45,000, five payments of 10,000."

**3. Operating lease cost**
Scenario: the lease is an ASC 842 operating lease, and the team needs one lease cost each year.
Outcome: a single straight-line lease cost, and right-of-use amortization equal to that cost minus interest.
Ask: "Give me the straight-line lease cost and the right-of-use amortization for this operating lease."

**4. Journal entries for the period**
Scenario: the close needs the entries for commencement, or for one period.
Outcome: journal entries for the right-of-use asset, the lease liability, interest, amortization or single lease cost, and cash.
Ask: "Journal entries for year 1 of this lease."

**5. A change to the lease**
Scenario: the office lease is extended, or the rent changes, from a stated date.
Outcome: a remeasured lease liability and the right-of-use adjustment, from the modification facts you send, plus the journal entries.
Ask: "We extended the office lease by 2 years at a higher rent from 1 April. Remeasure it and give me the journal entries."

**6. Year-end disclosures**
Scenario: the register and a reporting date are ready for the close.
Outcome: a maturity analysis and portfolio totals for that date.
Ask: "Give me the IFRS 16 maturity analysis for all 37 leases at year end."

**7. Exemptions you elect**
Scenario: a lease may be short-term, or you are considering a low-value election.
Outcome: the election is applied only when you set it. The tool does not elect for you.
Ask: "If we elect the short-term exemption, what stays off the balance sheet?"

**8. Advance payments, escalation, and free rent**
Scenario: rent is paid in advance, steps up each year, or the first months are free.
Outcome: a payment stream and a present value that follow those terms, instead of a flat annuity in arrears.
Ask: "Recalculate this lease with payments in advance and 3 percent annual escalation."

**9. A register larger than 1,000 leases**
Scenario: the file has more than 1,000 leases, or the rows must stay in your environment.
Outcome: the same engine runs in the agent's own sandbox. The lease rows stay there.
Ask: "Run the lease accounting on this full lease register."

## Agents you can build

Each agent is one agent in your agent host with this connector added as a tool. The last column shows what else to add.

| Agent type | What it does | Add alongside this connector | Use case |
| --- | --- | --- | --- |
| Commencement agent | Returns the lease liability, the right-of-use asset, and the amortization schedule | A lease file, or a data source from [Where the data comes from](#where-the-data-comes-from) | 1, 8 |
| Classification agent | Applies the ASC 842 tests, or the single model under IFRS 16 and Ind AS 116 | Fair value, economic life, and the ownership and purchase-option facts | 2 |
| Operating-cost agent | Builds the straight-line lease cost and the right-of-use plug | Classification set to operating, or the facts that support that class | 3 |
| Journal-entry agent | Drafts commencement and periodic entries for a person to review | The period you want posted in the working papers | 4 |
| Modification agent | Remeasures from the change date and the new terms you send | The separate-contract flags the accountant sets | 5 |
| Disclosure agent | Returns the maturity analysis and portfolio totals at a reporting date | The register and `reporting_date` | 6 |
| Election review agent | Applies a short-term or low-value election only when you set it | `short_term_election` or `low_value_election`, and `asset_value_new` when you use the threshold | 7 |
| Large-register agent | Runs the local engine on a register of more than 1,000 leases | Code execution on the agent host, and `numpy` | 9 |
| ERP close agent | Reads leases from the system of record, calculates, and hands the working back for a person to approve | That system's own MCP server | 1, 4, 6 |
| Scheduled close agent | Produces the schedule at month or quarter end without a person asking | A flow with a recurrence trigger, and email or Teams | 4, 6 |

The tools run on request. Scheduling comes from the flow, not from the connector. Nothing in these agents posts a journal.

## At a glance

| Item | Detail |
| --- | --- |
| Tools | `lease_accounting` (hosted calculation) and `lease_accounting_get_engine` (local engine) |
| What you can ask for | Classification, commencement measurement, amortization schedule, journal entries, modification, portfolio summary, disclosures |
| Standards | ASC 842, IFRS 16, Ind AS 116. Lessee only. |
| Minimum input | A lease with its payments, term, and discount rate. One field is not enough. A missing discount rate is refused. |
| Hosted tool size | 1,000 leases or fewer |
| Larger files | Local engine, runs in your agent's code sandbox, needs `numpy` only |
| Writes to your systems | None |
| Engine version | Named by the tool as `lease-accounting/1.0.0` |

<!-- TODO Saifs AI: confirm the response field that carries model_version. The tool text names lease-accounting/1.0.0. The JSON path was not captured. -->

## Where the data comes from

ASC 842 Lease Accounting does not connect to your systems. The agent brings the data to it, from any source that can supply lease rows.

| Data source | How the agent gets the data | Best route |
| --- | --- | --- |
| Spreadsheet or CSV export from a lease register, from Excel, or from accounting software | The user uploads the file to the agent | Local engine for more than 1,000 leases, hosted tool for a smaller register |
| An ERP that has its own MCP server (for example Dynamics 365 Finance, Business Central, NetSuite, Sage, or SAP) | The agent calls that MCP to read lease records, then passes the rows on | Hosted tool up to 1,000 leases. Above that, export a file and use the local engine. |
| Dataverse tables | The Dataverse MCP server or the Dataverse connector | Same as above |
| SQL database, Excel workbook online, or SharePoint list | A connector added to the same agent or flow | Same as above |
| A scheduled flow | A flow reads the source on a schedule and calls this connector | Hosted tool, within 1,000 leases |

The connector needs only rows of data. It has not been certified against each system named above. Any other tool that returns lease records can feed it in the same way.

**Works alongside your ERP's MCP server.** An ERP's MCP server gives the agent the ERP's records and functions. This connector adds the lease measurement, with no lease subledger to configure. The ERP supplies the leases. ASC 842 Lease Accounting calculates the lease liability, the right-of-use asset, and the journal entries. A person, or the ERP, posts them.

**What to pull from the source**

| Data in your system | Field it fills | Why it matters |
| --- | --- | --- |
| Lease identifier | `lease_id` | Ties the schedule to the contract |
| Start and term | `commencement_date`, `term_months`, `term_years`, or `end_date` | Sets the payment window. The tool does not guess the term. |
| Rent | `payment_amount` and `payment_frequency`, or `monthly_rent`, `quarterly_rent`, `annual_rent`, or `payments` | The amounts to discount |
| Timing | `payment_timing` (`advance` or `arrears`) | Advance and arrears do not share a present value |
| Discount rate | `discount_rate` and `rate_type` (`implicit` or `IBR`) | Required. A missing rate is refused. |
| Classification facts | `fair_value`, economic life, `transfer_of_ownership`, `purchase_option_reasonably_certain`, `specialised_asset` | The ASC 842 tests |
| Initial amounts | `initial_direct_costs`, `prepaid_rent`, `incentives_received`, `restoration_costs` | Change the right-of-use asset from the liability |
| Register dimensions | `entity`, `asset_class`, `currency`, `standard` | Portfolio totals, and which standard to apply |

**Column names are recognized when the register already uses them.** You do not have to rename every header. The tool description gives these examples: Lease No, Start Date, Term (months), Monthly Rent, IBR. Send `mapping` when a header is not recognized.

<!-- TODO Saifs AI: publish the full header-to-field list from the engine. Only the examples above are in the tool description. Do not invent the rest. -->

**File formats for the local engine.** CSV, TSV, JSON, and JSON Lines. One row per lease. Save an Excel sheet as CSV first, or ask the agent to convert it in the sandbox. The script reads `leases_path`, or `lease_path` for a single lease JSON object.

## How it works

The connector offers two routes to the same calculation. The agent picks the route by the size of the register, and by whether the rows may leave your environment.

| | Hosted tool | Local engine |
| --- | --- | --- |
| Tool name | `lease_accounting` | `lease_accounting_get_engine` |
| Use when | 1,000 leases or fewer | More than 1,000 leases, or when lease data must stay in your environment |
| What the agent sends | The lease object or the leases array, plus any job, policy, or modification | File paths and settings only. Not the register. |
| What comes back | The calculation | A ready-to-run Python script |
| Where the calculation runs | Saifs AI endpoint | Your agent's code-execution sandbox |
| Where your lease data goes | To the Saifs AI endpoint for calculation | Nowhere. It stays in the sandbox. |
| Requires | Nothing extra | An agent host with code execution, and `numpy` |

**Local engine, step by step**

1. The user uploads or points the agent to a lease register.
2. The agent calls `lease_accounting_get_engine` with `leases_path` and any settings in `params`.
3. The connector returns the calculation script. Save it as `lease.py`. Change only the path and option lines at the bottom.
4. The agent runs that script in its sandbox against the file.
5. The script prints the decision cards and writes `lease_result.json` and `lease_policy.json` beside the inputs.
6. On the next run, send `lease_policy.json` back as `rules_snapshot` so the thresholds, the rate convention, and the account names stay the same.
7. The agent reports the decisions to the user.

### Inside the connector

1. The user asks the agent a lease question.
2. The agent chooses a tool and calls the connector, which passes the call to the Saifs AI MCP server over HTTPS at `https://lease-accounting-mcp-microsoft.saifs.ai/mcp`.
3. The server checks the signed-in account.
4. The hosted tool runs the engine on the rows and returns the result. The engine tool returns the same engine as a script, for the agent to run in its sandbox.
5. The agent reads the result and explains it in plain language. The numbers come from the engine. The wording comes from the agent.

<!-- TODO Saifs AI: the host name lease-accounting-mcp-microsoft.saifs.ai did not resolve on 30 Nov 2026, so this path is the URL supplied for the package, not a call that was completed. -->

### Inside the calculation

Both routes run the same engine. Omit `job` and the inputs choose the work. One lease returns the amortization schedule, classification, and journal entries. A lease plus a `modification` returns the remeasurement. A register plus `reporting_date` returns the portfolio summary and the disclosures.

| Step | What the engine does | Method |
| --- | --- | --- |
| 1. Read the lease | Maps register headers. Refuses a missing discount rate. Does not invent the term, a renewal, or the incremental borrowing rate. | Input check |
| 2. Build the payments | Uses the amount and frequency you send, or an explicit `payments` list. Applies `payment_timing`, `escalation_pct`, `escalation_every_months`, and `free_rent_months` when you send them. | Payment schedule |
| 3. Choose the period rate | Uses the convention you set. Nominal means the annual rate divided by the number of periods in a year. Effective means (1 + annual rate) raised to 1/periods, minus 1. | `rate_convention`: `nominal` or `effective` |
| 4. Measure the lease liability | Present value of the unpaid payments. In arrears, that is an ordinary annuity. In advance, that is an annuity due. | Discount at the implicit rate or the incremental borrowing rate |
| 5. Measure the right-of-use asset | Starts from the liability. Adds initial direct costs and prepaid rent. Subtracts incentives received. Uses restoration costs only when you supply them. | Initial measurement. The base case with none of those amounts sets the asset equal to the liability. |
| 6. Classify | Under ASC 842, applies transfer of ownership, a purchase option you mark reasonably certain, a major part of economic life, substantially all of fair value, and a specialized asset. Under IFRS 16 and Ind AS 116, uses the single lessee model. | ASC 842-10-25-2. Defaults: major part 0.75, substantially all 0.90. |
| 7. Apply an election | Applies `short_term_election` or `low_value_election` only when you set it. Compares `asset_value_new` with `low_value_threshold` when that election is in use. | Your election. Default threshold 5,000. |
| 8. Roll the schedule | Interest on the opening liability. Principal is the payment minus interest. A finance lease, and an IFRS 16 or Ind AS 116 lease, amortize the right-of-use asset on a straight line. | Effective-interest method |
| 9. Cost an operating lease | One straight-line lease cost for an ASC 842 operating lease. Right-of-use amortization is that cost minus interest for the period. | Single lease cost |
| 10. Draft the entries | Day-one and periodic journal entries for the period you ask for: right-of-use asset, liability, interest, amortization or single lease cost, and cash. | `lease_journal_entries` |
| 11. Remeasure a change | Reads `change_type`, the new payments or term, `new_discount_rate`, and any scope reduction. The separate-contract test uses `adds_right_of_use` and `price_commensurate_with_standalone` as you set them. | Modification and remeasurement |
| 12. Summarize the register | At `reporting_date`, returns a maturity analysis and portfolio totals. | `lease_disclosures` and `lease_portfolio_summary` |
| 13. Decisions | Turns the results into ranked cards. | BOOK, CLASSIFY, POST, REMEASURE, DISCLOSE, EXPENSE, ELECT?, CONFIRM, ADD DATA, CHECK INPUT |

**Why the answer does not change.** Each step is a fixed formula. No language model writes the schedule. Keep `lease_policy.json` and send it back as `rules_snapshot` so the next run uses the same thresholds, rate convention, and account names.

**What happens when data is missing.** A missing discount rate is refused. The term, renewal options, and the incremental borrowing rate are not guessed. If you omit `rate_convention`, this page does not state which convention runs. Set it. Policy defaults that the tool description does publish: `major_part_threshold` 0.75, `substantially_all_threshold` 0.90, `low_value_threshold` 5,000. `period_start` defaults to 12 months before `reporting_date`. `max_listed` defaults to 500.

<!-- TODO Saifs AI: confirm the default for rate_convention, payment_timing, date_order, and the unit of discount_rate (decimal or percent). The schema names the choices and does not state those defaults. Also confirm the currency unit of low_value_threshold 5,000. -->

**A published check, not a captured response.** Engine `lease-accounting/1.0.0` was tested on 26 Nov 2026 with five annual payments of 10,000 in arrears, a 6 percent discount rate, and no initial direct costs or incentives. The endpoint was not called for this listing, so the table is the published arithmetic, not a JSON payload.

| Check | Result |
| --- | --- |
| Lease liability and right-of-use asset at commencement | 42,123.64 |
| Year 1, finance lease, IFRS 16, or Ind AS 116 | Interest 2,527.42, principal 7,472.58, closing liability 34,651.06 |
| Finance-lease cost, year 1 | Right-of-use amortization 8,424.73 plus interest 2,527.42 equals 10,952.15 |
| ASC 842 operating lease, year 1 | Single straight-line lease cost 10,000.00. Right-of-use amortization 7,472.58. Closing right-of-use asset equals closing liability, 34,651.06 |
| Same lease, payments in advance | Present value 44,651.06 |
| Closing liability by year, default per-period rounding | 34,651.06, then 26,730.12, then 18,333.93, then 9,433.97, then 0.00 |
| Modification at the end of year 2 | Remaining three payments raised to 12,000 and the rate to 7 percent. Liability moves from 26,730.12 to 31,491.79. Right-of-use asset increases by 4,761.67 |
| Classification | Fair value 45,000. Present value 42,123.64 is 93.6 percent of fair value, which meets the 90 percent threshold, so the lease is finance unless policy overrides |

**Each result is a working, not an opinion.** The decision cards say what to do next, including ADD DATA and CHECK INPUT when an input is missing. The preparer still decides the term, the rate, and whether a renewal is reasonably certain.

## Data handling and security

| Question | Local engine | Hosted tool |
| --- | --- | --- |
| Does lease data reach Saifs AI? | No. The tool states that no lease data reaches the server on this path. | Yes. The rows passed in the call are sent for calculation. |
| Where is it processed? | Your agent host's code sandbox | `lease-accounting-mcp-microsoft.saifs.ai`, over HTTPS |
| What happens to the data after the call? | It stayed in your sandbox | <!-- TODO Saifs AI: confirm retention. Do not publish "discarded" or "stored" until the facts sheet confirms it. --> Not stated on this page until confirmed. |
| What does Saifs AI record? | That the script was requested, at minimum | <!-- TODO Saifs AI: confirm whether the hosted call logs only account, time, tool name, and a hash, or also the lease rows. --> Not stated on this page until confirmed. |

**What "sandbox" means.** The sandbox is the code-execution environment of your own agent host, such as Copilot Studio or Azure AI Foundry. It belongs to your tenant, not to Saifs AI. Your host's data policies continue to apply to it.

**Use the local engine only.** If your policy requires that lease data never leaves your environment, turn off the hosted tool. In Copilot Studio, open the agent's **Tools** tab, select the ASC 842 Lease Accounting server, turn off **Allow all**, and switch off `lease_accounting`. Leave `lease_accounting_get_engine` on. The agent can then use only the local engine, and any tool added to the server later stays off by default. This setting is per agent.

**Sign-in.** Users sign in with Microsoft single sign-on. Saifs AI holds only the account details needed for sign-in and billing. No API key is created, shared, or stored.

**No write access.** The connector has no action that creates, changes, or deletes records in any ERP, lease register, or Dataverse. Both tools are marked read-only.

**The script is open to review.** The local engine script is plain Python with a single dependency, `numpy`. It does not need `scipy`. Your security team can read it before allowing it to run.

## Security and compliance

This section separates what an independent party has reviewed from what Saifs AI states about itself.

**Reviewed by Microsoft**

| Item | What it covers |
| --- | --- |
| Microsoft connector certification | Microsoft reviews and tests this connector before listing it as a certified connector. The review covers the connector's function and packaging, not Saifs AI's internal systems. |

**Self-assessed by Saifs AI**

Self-assessments are statements Saifs AI makes about its own practices. They are published so that you can check them, and they are not independent audits.

<!-- PUBLISH EACH ROW ONLY AFTER IT IS COMPLETED. Until then, keep the row inside this comment. Add the public link when you have it.

| Self-assessment | What it is | Where to read it |
| --- | --- | --- |
| Microsoft Publisher Attestation | Saifs AI's answers to Microsoft's questionnaire on security, data handling, and compliance. Microsoft publishes the answers and does not verify them. Renewed every year. | [link to the Microsoft app compliance page for this offer] |
| CSA STAR Level 1 | Saifs AI's completed Cloud Security Alliance questionnaire (CAIQ), published on the public STAR Registry. Updated every year. | [link to the STAR Registry entry] |
| CSA STAR for AI Level 1 | Saifs AI's completed AI questionnaire (AI-CAIQ) on the same registry. | [link to the STAR Registry entry] |

-->

| Design fact | Detail |
| --- | --- |
| Customer data stored | Not stated for the hosted tool until retention is confirmed. The local engine keeps rows in your sandbox. |
| Passwords held | None. Sign-in is Microsoft single sign-on. |
| Write access to your systems | None |
| Local engine | Plain Python, `numpy` only, script returned for review |

**Independent audits.** Saifs AI does not yet hold an independently audited certificate such as SOC 2 or ISO 27001. If your review needs a completed security questionnaire, request it through the [contact page](https://saifs.ai/contact-us).

<!-- TODO Saifs AI: reconfirm the SOC 2 / ISO 27001 sentence before submission. It matches the live Inventory Intelligence listing. -->

## Responsible use

This connector calculates. It does not make the accounting judgment, and it is not accounting advice, audit advice, or a legal opinion.

- The lease term, which renewals are reasonably certain, the incremental borrowing rate, and the split between lease and non-lease components are yours. The tool does not decide them.
- A missing discount rate stops the measurement. The tool does not borrow a rate from another lease.
- Classification thresholds are policy. The defaults are 75 percent of economic life and 90 percent of fair value. Change them in `policy` if your policy differs. They are not a rule that the standard writes as a fixed percentage.
- Short-term and low-value treatment are elections you set. The tool does not elect them because a lease looks small.
- The separate-contract test on a modification uses the flags you set. The tool does not decide that a change is a separate contract.
- Lessee accounting only. There is no lessor accounting, no impairment, no sale-and-leaseback, and no sublease.
- Do not present the schedule as a finished audit, or as a substitute for your accounting policy.
- A person reviews the result before anything is booked.

## Token usage and cost

With the hosted tool, token use grows with the register, because those rows are sent in the call. With the local engine, the rows do not pass through the model. The agent reads a script, runs it in the sandbox, and reads the printed decisions. That cost does not grow with the file in the same way.

<!-- TODO Saifs AI: measure tokens before publishing numbers. Need a table of three sizes (one lease, the hosted cap of 1,000 leases, and a register above the cap), tokens per lease, the fixed script cost, a dated reference price per million input and output tokens, where the hosted tool uses fewer tokens, and the note for hosts that bill per action. Do not invent the figures. Do not copy the Inventory Intelligence token table. -->

No token counts or money estimates are published here until those measurements exist.

**Which route to choose, from the caps and from privacy**

- **One lease, or a register of 1,000 leases or fewer**, and sending the rows is acceptable: the hosted tool. It is one call.
- **More than 1,000 leases:** the local engine. It is the only route.
- **Lease data must stay in your environment:** the local engine, with the hosted tool switched off.
- **The same register each close:** the local engine, and keep `lease_policy.json`.

**Hosts that bill per action.** Some agent hosts charge a fixed amount for each tool call and do not bill by token. On those hosts, a token saving does not change the bill. The local engine may use one extra action to run the script. Choose it there for file size and for where the data stays, not for a token saving.

## Prerequisites

- A Saifs AI account, created by signing in with Microsoft single sign-on
- A plan from the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Access to Copilot Studio, Microsoft 365 Copilot, Azure AI Foundry, Power Automate, Power Apps, or Azure Logic Apps
- Lease data with payments, a term, and a discount rate. Classification facts and initial direct costs make the amortization schedule more complete.
- For the local engine: code execution enabled on the agent host, and `numpy` available there

## How to get credentials

No keys or secrets are needed. When you create a connection, you are redirected to sign in with your Microsoft account and approve access. If the connection later expires, sign in again from the connection page.

## Get started with your connector

1. In Copilot Studio, open your agent and go to **Tools**, then **Add a tool**.
2. Search for **ASC 842 Lease Accounting** and select it.
3. Create a connection and sign in.
4. Add this to the agent's instructions: "For any question about a lease liability, a right-of-use asset, lease classification, an amortization schedule, journal entries, a modification, or lease disclosures under ASC 842, IFRS 16, or Ind AS 116, call ASC 842 Lease Accounting. Do not present-value the payments or build the schedule yourself. Do not post a journal."
5. Provide one lease or a register, by pasting it or by pointing the agent at a file. Include the discount rate. Set the lease term and any renewal yourself. Set `rate_convention` so the period rate is the one in your policy.
6. Ask in plain language. For example: "What is the lease liability and the right-of-use asset at commencement?" or "Journal entries for year 1 of this lease."

Treat the result as a calculation under your accounting policy. A person reviews it before booking.

## For administrators

Enabling this connector gives the organization one approved way to answer what to put on the balance sheet for each lease, and what to book each period, inside the agents your makers already build.

**Why this is an administrator decision.** Without a calculation tool, makers ask an agent to build an amortization schedule from a spreadsheet. A language model can return a different table on each run, and the rows may not foot. A governed connector uses one method for every agent and team. The method can be rerun.

- **You choose who can connect it.** Tenant and environment permissions apply. Only users who can create a connection can call the tools.
- **You keep the ledger.** The connector calculates and explains. It does not post journal entries or write back to any system.
- **You can check the number.** The same input returns the same lease liability and the same amortization schedule. A missing discount rate is refused. The term and the incremental borrowing rate are not invented.
- **You control where lease data goes.** Turn off the hosted tool per agent so rows stay in your environment.
- **You set data policy as usual.** Place the connector in the Business, Non-business, or Blocked group with Power Platform data loss prevention policies.
- **There are no secrets to rotate.** Expired connections are renewed by signing in again.

**Review checklist**

- Decide whether the hosted tool is allowed, or local engine only
- Assign the connector to the correct data policy group
- Confirm who may set the discount rate, the lease term, and the elections, and that a person reviews results before booking
- Review the privacy policy and terms
- Read any self-assessments listed under Security and compliance, once they are published
- Review the local engine script if your policy requires it

## For developers

Only a lease that can be measured is required. A missing discount rate is refused. Send the judgments yourself. The response withholds a figure it cannot support.

The six names below are jobs of `lease_accounting`, not separate tools. `lease_accounting_get_engine` is the second tool. Omit `job` and the inputs choose the work.

| `job` | When it runs if you omit `job` | What you get |
| --- | --- | --- |
| `lease_schedule` | One lease | Lease liability, right-of-use asset, and the amortization schedule |
| `lease_classification` | One lease | ASC 842 finance or operating, or the single model under IFRS 16 and Ind AS 116, plus any election you set |
| `lease_journal_entries` | One lease | Commencement and periodic journal entries. Narrow them with `period`. |
| `lease_modification` | A lease plus `modification` | Remeasured liability and the right-of-use adjustment |
| `lease_portfolio_summary` | `leases` plus `reporting_date` | Portfolio totals |
| `lease_disclosures` | `leases` plus `reporting_date` | Disclosures, including the maturity analysis |

### Lease fields

| Field | Meaning | Needed for |
| --- | --- | --- |
| `lease_id` | Your id for the lease | The schedule and the register |
| `commencement_date` | Start date | The schedule |
| `term_months`, `term_years`, `end_date` | The term you have concluded. Not guessed. | How many payments |
| `payment_amount`, `payment_frequency` | Rent and how often it is paid (`monthly`, `quarterly`, `semiannual`, `annual`) | The payment stream |
| `monthly_rent`, `quarterly_rent`, `annual_rent` | Rent when the register uses those headers | The same stream |
| `payments` | `{date or month, amount}` when the stream is not a level annuity | An explicit stream |
| `payment_timing` | `advance` or `arrears` | Which present value |
| `escalation_pct`, `escalation_every_months`, `free_rent_months` | Steps and free rent | The payment stream |
| `discount_rate` | Rate implicit in the lease, or the incremental borrowing rate. Required. | Present value. Refused when missing. |
| `rate_type` | `implicit` or `IBR` | Label for the rate you sent |
| `standard` | `ASC 842`, `IFRS 16`, or `Ind AS 116` | Which model to apply. Also accepted at the top level for leases that do not say. |
| `currency` | Display label. No foreign-exchange conversion. | Labeling. Do not mix currencies inside one lease. |
| `entity`, `asset_class` | Register dimensions | Portfolio totals |
| `initial_direct_costs`, `incentives_received`, `prepaid_rent`, `restoration_costs` | Initial amounts you have measured | Right-of-use asset |
| `residual_value_guarantee`, `purchase_option_price` | Amounts you include in the payments | Lease liability, when you have concluded they are owed |
| `purchase_option_reasonably_certain`, `transfer_of_ownership`, `specialised_asset` | Classification facts you set | ASC 842 tests |
| `fair_value`, `economic_life_months`, `economic_life_years`, `useful_life_months`, `useful_life_years` | Value and life | Classification, and the amortization period |
| `classification` | `finance` or `operating`, when you have already concluded | The class you send |
| `short_term_election`, `low_value_election`, `asset_value_new` | Elections and the asset's value when new | Exemption treatment you choose |
| `non_lease_components` | Components you have already separated | Keeps non-lease amounts out of the liability |
| `renewal_options` | `{months, reasonably_certain}` for options you have assessed | The term, only for options you mark |

### Modification

| Field | Meaning | Needed for |
| --- | --- | --- |
| `date` or `month` | When the change takes effect | Which balances to remeasure |
| `change_type` | `modification`, `index_change`, `term_reassessment`, `purchase_option_reassessment`, or `rvg_change` | Which remeasurement path |
| `payment_amount`, `payments`, `extend_months`, `new_term_months`, `new_end_date` | The new deal | The new payment stream |
| `new_discount_rate` | The revised rate you have determined | Remeasurement. Not guessed. |
| `scope_reduction_pct`, `termination_payment` | A partial termination | The right-of-use adjustment |
| `adds_right_of_use`, `price_commensurate_with_standalone` | Your answers on the separate-contract test | Whether the change is a separate contract |

### Policy, options, and defaults

| Option | Default | Purpose |
| --- | --- | --- |
| `standard` | None at the top level. Set it, or set it on each lease. | ASC 842, IFRS 16, or Ind AS 116 |
| `reporting_date` | None. Required for portfolio and disclosures. | Balance-sheet date (`YYYY-MM-DD`) |
| `period_start` | 12 months before `reporting_date` | First day of the disclosure window |
| `period` | None until you set a job that needs it | A period number from 1, `{from, to}`, `{year}`, `commencement`, or `all` |
| `policy.major_part_threshold` | 0.75 | "Major part" of economic life for ASC 842 |
| `policy.substantially_all_threshold` | 0.90 | "Substantially all" of fair value for ASC 842 |
| `policy.low_value_threshold` | 5000 | Compared with `asset_value_new` when a low-value election is in use |
| `policy.rate_convention` | Not stated in the schema. Set it. | `nominal` (rate divided by periods) or `effective` |
| `policy.short_term_election` | Not stated. Set the election on the lease or here. | Short-term exemption |
| `policy.fiscal_year_end_month` | Not stated in the schema | Your year end, when the engine needs it |
| `policy.account_names` | Not stated in the schema | Names on the drafted journal entries |
| `rules_snapshot` | None. Send `lease_policy.json` from the last run. | Keeps thresholds, rate convention, and account names |
| `mapping` | None | Header-to-field overrides |
| `date_order` | Not stated in the schema. Set `DMY` or `MDY` when dates are ambiguous. | How the register dates are read |
| `max_listed` | 500 | Cap on schedule rows and lease lines in the response. Maximum 1,000,000. |

<!-- TODO Saifs AI: confirm defaults for rate_convention, short_term_election, fiscal_year_end_month, account_names, and date_order. The schema lists them and does not state defaults. -->

### Sample request

This is the shape of a request for the published check above. It is not a call captured from the endpoint. The schema does not state whether `discount_rate` is a decimal or a percent. Confirm the unit before you copy the number.

<!-- TODO Saifs AI: replace this sample after a real call. Confirm discount_rate unit. The host did not resolve on 30 Nov 2026. -->

```json
{
  "lease": {
    "lease_id": "EQ-100",
    "commencement_date": "2026-01-01",
    "term_years": 5,
    "payment_amount": 10000,
    "payment_frequency": "annual",
    "payment_timing": "arrears",
    "discount_rate": 0.06,
    "rate_type": "IBR",
    "standard": "ASC 842",
    "fair_value": 45000,
    "economic_life_years": 8,
    "currency": "USD"
  },
  "policy": {
    "major_part_threshold": 0.75,
    "substantially_all_threshold": 0.9,
    "rate_convention": "effective"
  },
  "job": ["lease_classification", "lease_schedule", "lease_journal_entries"]
}
```

For annual payments, nominal and effective are the same rate. Set `rate_convention` anyway so a later monthly lease does not change the convention in silence.

### Sample response (shortened)

A shortened JSON body is not printed here. The endpoint did not resolve when this page was written, and the response keys are not invented.

Use the published check in [Inside the calculation](#inside-the-calculation) for the arithmetic on this input. The primary output the tool describes is a set of decision cards: BOOK, CLASSIFY, POST, REMEASURE, DISCLOSE, EXPENSE, ELECT?, CONFIRM, ADD DATA, and CHECK INPUT.

<!-- TODO Saifs AI: paste a shortened payload from a real call to https://lease-accounting-mcp-microsoft.saifs.ai/mcp. Do not invent JSON keys. -->

### Response sections

| What the tool describes | Use it for |
| --- | --- |
| Decision cards | The next action, ranked. ADD DATA and CHECK INPUT mean an input is missing. |
| Amortization schedule | Opening liability, interest, payment, principal, closing liability, and right-of-use amortization |
| Classification | Finance or operating under ASC 842, or the single lessee model under IFRS 16 and Ind AS 116 |
| Journal entries | The draft entries for commencement or for the period you asked for |
| Modification | The remeasured lease liability and the right-of-use adjustment |
| Portfolio summary and disclosures | Portfolio totals and the maturity analysis at `reporting_date` |
| `lease_policy.json` | The policy to send back as `rules_snapshot` on the local-engine path |

## Known issues and limitations

- **Calculation aid only.** It does not post journal entries, and it is not an accounting opinion or an audit opinion.
- **Judgments stay with you.** The lease term, renewal options, the incremental borrowing rate, and non-lease components are not guessed.
- **Lessee only.** No lessor accounting, impairment, sale-and-leaseback, or sublease.
- **Hosted tool size.** 1,000 leases or fewer. Use the local engine above that.
- **One currency per lease.** A register may hold many currencies. There is no foreign-exchange conversion. A currency code is a label.
- **Rate convention.** Set `rate_convention`. This page does not state a default.
- **Thresholds are policy.** Major part defaults to 0.75 and substantially all defaults to 0.90. They are practical benchmarks, not a bright line the standard writes as a fixed percentage.
- **Low-value amount.** The default threshold is 5,000. The schema does not state the currency. The election still has to be set by you.
- **Listed rows.** `max_listed` defaults to 500. Raise it if the schedule or the register is cut off in the response.
- **Regions.** Not available in US Government (GCC, GCC High, DoD) or China (21Vianet) clouds.

## Common errors and remedies

| What you see | Cause | Remedy |
| --- | --- | --- |
| The tool cannot run, or asks you to sign in again | The connection has expired | Open the connection and sign in again |
| The measurement is refused | `discount_rate` was not sent | Send the rate implicit in the lease or the incremental borrowing rate. Do not ask the agent to invent one. |
| ADD DATA or CHECK INPUT on the term or a renewal | The term or "reasonably certain" was left blank | Set the term and mark each renewal. The tool will not choose them. |
| The present value looks like an arrears annuity on an advance lease | `payment_timing` was omitted or set to `arrears` | Set `payment_timing` to `advance` |
| The hosted call will not take the file | The register has more than 1,000 leases | Call `lease_accounting_get_engine` and run the script in the sandbox |
| The local engine does not run | Code execution is off, or `numpy` is missing | Enable code execution and install `numpy`, or use the hosted tool for 1,000 leases or fewer |
| Two currencies were refused inside one lease | A single lease mixed currencies | Keep one currency on that lease. A register may still hold many leases in different currencies. |
| The agent returns a schedule without calling the tool | The agent instructions do not require the tool | Add the instruction in Get started |

## FAQ

**Do I need a technical accountant to run this?**
No. A user asks in plain language and the agent returns a schedule. The formulas run inside the tool. The lease term, the incremental borrowing rate, and the elections are still accounting judgments, and a person reviews them.

**What is the least data I need?**
Payments, a term, and a discount rate. Fair value, economic life, and the ownership and purchase-option facts are what classification needs. Initial direct costs, incentives, and prepaid rent change the right-of-use asset.

**Does my data leave my environment?**
Not with the local engine. With the hosted tool, the rows in the call are sent to Saifs AI for calculation. You can turn the hosted tool off.

**Will it change anything in my systems?**
No. It does not post journal entries and it does not write to an ERP, a lease register, or Dataverse.

**I already have an ERP with its own MCP server. Why add this?**
That server gives the agent your records and functions. This connector gives the agent the lease measurement, with no lease subledger to configure, and it works on a file as well as on rows from that server.

**Why do I get the same amortization schedule every time?**
The schedule is a fixed calculation. The same lease and the same policy return the same lease liability, the same right-of-use asset, and the same journal entries. The agent's wording around the numbers may vary.

**What happens if my data is incomplete?**
The tool still answers what it can. It refuses a missing discount rate. It does not guess the term, a renewal, or the incremental borrowing rate. Those gaps come back as ADD DATA or CHECK INPUT.

**Can I check how a result was produced?**
Yes. The published method is in Inside the calculation, and the local engine script is plain Python you can read. Keep `lease_policy.json` so the thresholds and the rate convention on the next run are the same ones.

**How large a file can it handle?**
The hosted tool accepts 1,000 leases or fewer. Above that, use the local engine.

**Can it run on a schedule?**
Yes, by calling it from a scheduled flow. The tools themselves run on request. The flow supplies the recurrence.

**What does it cost?**
Plans and prices are on the [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment).

## Support

**ASC 842 Lease Accounting - Saifs AI** is published by Saifs AI.

- Contact and help: [https://saifs.ai/contact-us](https://saifs.ai/contact-us)
- Learn more: [https://saifs.ai/](https://saifs.ai/)
- Pricing: [Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/saifeesoftwaresolutions1773311173044.saifsai-remote-mcps-payment)
- Privacy: [https://saifs.ai/privacy_policy/asc-842-lease-accounting](https://saifs.ai/privacy_policy/asc-842-lease-accounting)
- Terms: [https://saifs.ai/eula](https://saifs.ai/eula)
- MCP endpoint: `https://lease-accounting-mcp-microsoft.saifs.ai/mcp`
- Sign-in: Microsoft single sign-on (OAuth 2.0). No API keys.
