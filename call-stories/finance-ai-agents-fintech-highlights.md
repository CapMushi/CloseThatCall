### From My Fintech Story: What to Bring Up

*Pulled from `project-stories/fintech/` (file numbers in brackets). Names and numbers are illustrative.*

1. **The one-line setup.** Before the AI work, I was the lead data engineer at a mid-size fintech with card payments and loans. Our numbers lived in six systems that didn't agree, so I built one data platform: **Databricks** to clean the data, **Snowflake + dbt** for the certified tables, and **Tableau** on top (01).

2. **Three "revenues", one answer.** Product, finance and risk each called a different number "revenue": \$4.9B of payment volume, \$74M we actually keep, and \$32M of loan interest. I worked with finance to agree **one certified definition**. Example: a customer pays Jane's Bakery \$100 by card, our fee is \$3, our card processor takes \$2.10, so we earned **\$0.90** (01, 05).
   - **Why it matters here:** it shows I know revenue isn't one number, the same way ARR and billings aren't.

3. **Month-end close: 10 days down to 3.** An analyst used to line up NetSuite, our lending system and our card processor in Excel. Now a nightly check compares our revenue with the **NetSuite ledger**, and any gap without a known reason fails the build (05, 06).
   - **Example:** lending was \$475 off. A fee refund was booked at 23:30 on 28 Feb in the lending system, but NetSuite's daily summary entry dated it 1 March. Neither system was wrong; it was a timing difference, so finance noted it and signed off.
   - **Why it matters here:** close, reconciliation and variance analysis are core to this JD.

4. **SOX: prove every number** (08). An auditor asks four things, and I had an answer for each:
   - *Where did it come from?* Any dashboard figure drills down to its rows, and dbt records which table feeds which.
   - *Could anyone change it?* Raw files are locked so nobody can edit them, and only reviewed Git changes can update certified tables.
   - *What did it say back then?* On close day we keep a frozen copy of the month.
   - *Did the checks run?* Run history, test results and alert history are all stored.
   - **Why it matters here:** the same thinking drives "AI drafts, people decide" with a logged approver.

5. **APIs done properly: pagination, rate limits, idempotency** (02, 04).
   - **Pagination:** NetSuite's SuiteQL returns 1,000 rows per page. A code change made our pull stop after page one, with no error. Finance found missing ledger lines three days later. **Fix:** every pull compares its row count with the last 30 runs and fails if it's far off.
   - **Rate limits:** when an API says "too many requests", we wait and retry with growing gaps.
   - **Idempotency** (a rerun never double-loads): every pull lands in its own folder, and `MERGE` only replaces a row with a newer copy.

6. **Databricks hands-on** (03).
   - **Auto Loader** reads only new files. **Delta `MERGE`** keeps one row per payment as it moves from pending to settled.
   - **Unity Catalog column masks** hide identity data from everyone except compliance, even through a join.
   - **The missing tips:** a new `tip_amount` column was silently dropped by `MERGE`, and every job stayed green. **Fix:** schema evolution, plus an alert on any new column.

7. **Tests that block bad numbers** (04, 05). dbt tests run on every build: no duplicate payments, valid statuses, and revenue matching NetSuite. If one fails, dashboards keep yesterday's correct numbers. Every change runs these tests on a pull request before merging.
   - **Why it matters here:** it's the same idea as the AI **regression gate**: nothing ships unless the checks pass.

8. **The bug only verification caught** (05). Our card processor's fee arrives a day after the payment, but my first model picked rows by payment date, so fees were missed and revenue came out too high. The **NetSuite reconciliation caught it at close**, not an auditor.
   - **Why it matters here:** green jobs aren't proof. You need an independent check, for AI output as much as for data.

9. **Observability** (07). **Datadog** watches two kinds of health: *did it run* and *is the data right*.
   - **Three alert levels:** page now, fix today, daily summary.
   - **Too many alerts:** early on, 300 Slack messages a day meant a real failure sat unread for 2 hours. We cut alerts to final-retry only and grouped repeats.
   - **Cost dashboards** for Snowflake and Databricks spend, the same habit as tracking AI token cost.

10. **Partnering with other teams** (02). A payments engineer renamed a column our pipeline used, and our top merchant became **"(blank)"**. The fix was coffee, not blame: a list of columns we depend on in *their* repo, an automatic reviewer, and a polite rename process. Nothing broke the next quarter.
    - **Why it matters here:** the JD wants someone who works closely with Corporate Technology.

11. **Bridge lines to use on the call.**
    - "AI in finance is only as good as the certified data under it, and that's the part I built first."
    - "I've sat through close with accountants, so I know which numbers have to tie out exactly."
    - "I treat AI output like a pipeline: test it, reconcile it, and alert when it drifts."
