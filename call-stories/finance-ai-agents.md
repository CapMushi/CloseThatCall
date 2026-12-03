### Project Ledgerline: AI in Finance at Harbor Lane Software

*Names and numbers are illustrative.*

1. **Where I was.** I was the AI engineer in the finance transformation team at **Harbor Lane Software**, a SaaS company (we sell software as a yearly subscription) with about 2,000 people. We're public, so **SOX** (Sarbanes-Oxley Act, the US law that makes companies prove their numbers) covers everything finance touches. We called the project **Ledgerline**. I worked with five teams: **controllership** (closing the books each month), **FP&A** (Financial Planning and Analysis: budgets and forecasts), **revenue**, **tax** and **treasury** (cash).

2. **First, I sat with them.** I spent a week with each team, timing the manual work. Three things stood out:
   - **Month-end close** took 8 days, and two of them went on writing why each account moved since last month.
   - **FP&A** spent about 3 days a month explaining budget versus actual for every department.
   - **ARR** (Annual Recurring Revenue: what our subscriptions bring in per year) said one thing in Salesforce and another in NetSuite, and someone fixed it in Excel every month.

3. **Picking the right tool for each job.** For every request I asked: how much judgment does this need? That gave three patterns:
   - **Assist:** AI helps a person answer a question.
   - **Automate:** a fixed workflow where AI does one step and a person approves.
   - **Agentic:** AI chooses its own steps, for messy, open-ended digging.

   Sometimes the answer was **no AI at all**. Victor Alvarez in tax asked for an agent to check sales tax on every invoice. Those are fixed rules that **Avalara** already applies, so I wrote a plain SQL check that flags mismatches. Cheaper, faster, and easy for auditors to trust.

4. **The foundation, with Daniel Osei from Corporate Technology.**
   - **Databricks** became finance's one data platform. Every night, **Lakeflow Jobs** pull NetSuite (accounting) through **SuiteQL**, plus Salesforce (sales) and Pigment (planning), over **REST APIs** with **OAuth** logins. They page through results, slow down when an API says "too many requests", and load with **MERGE**, so a rerun never adds a row twice. I'd built that same pattern at my last company.
   - **Unity Catalog** decides who sees what, so an FP&A analyst never sees payroll lines.
   - Every Claude call goes through **Databricks AI Gateway**, which logs each request and shows token cost per team.

5. **Build 1 (Assist): ARR you can trust, in plain English.**
   - A nightly job matches every contract in Salesforce against NetSuite billing and lists each gap, so the two systems finally agree on ARR.
   - On top, I set up a **Databricks Genie** space over those certified tables, with example queries finance signed off as **trusted answers**. "ARR by region last quarter" uses the approved SQL and is marked Trusted.
   - Chloe Bennett in revenue now answers sales leaders in minutes instead of a day.

6. **Build 2 (Agentic): the variance agent.** Arjun Mehta in FP&A asks, *"Why is Marketing $400K over budget in Q3?"*
   - The agent, built with the **Claude Agent SDK**, pulls actuals and budget with **SQL**, then sends a **subagent** to each big cost line to read the invoices and purchase orders behind it.
   - It returns a **structured output** (a fixed JSON shape): *"$310K is the Las Vegas conference, paid in Q3 but budgeted in Q4."*
   - **Every number comes from SQL, never from the model.** A Python check matches each figure in the text against the query results and blocks anything that doesn't match.
   - Variance work went from 3 days a month to about half a day.

7. **Build 3 (Automate): help with the close, and a small forecast.**
   - **Catching mistakes:** a small **anomaly model** (Isolation Forest) checks every entry in the books and flags anything unusual. Once, it caught the same $90K expense entered twice.
   - **Drafting the "why":** when an account changes more than 10% from last month, the AI writes a first draft of the reason. **Megan Torres's accounting team** reads and approves each one. The AI never changes anything in NetSuite.
   - **Cash forecast:** for treasury, I built a simple model that predicts our cash for the next 13 weeks, using three years of customer payments. Hannah Brooks used to do this in a spreadsheet every week.

   Close went from 8 days to 5.

8. **Proving it works.**
   - A **golden test set**: 120 real questions with known answers from closed months.
   - An **LLM-as-judge** (a second model scoring answers against a checklist), plus a weekly review by an accountant.
   - All of it runs in **MLflow**. Every prompt or model change must pass in **CI/CD** (automatic checks before release) or it doesn't ship. That's our **regression gate**, and it catches drift too.

9. **Running it like real software.** Typed, tested Python in **Git**, deployed with **Declarative Automation Bundles**. Jobs retry, failures alert in Slack, and every agent step is traced in MLflow. Prompts are versioned, so **rollback** is one click.

10. **SOX and trust, set with Paul Nakamura from internal audit.**
    - **AI drafts, people decide:** nothing reaches the books without a named approver.
    - Every answer links to its source rows, and every run is logged, so audit sees what the AI said and who approved it.

11. **Handing it over.** I ran hands-on sessions and wrote a **playbook** and **runbooks** (step-by-step fix-it guides). Prompts live as **skills** (folders of plain instructions), so power users like Jasmine Wright in FP&A update them through a reviewed change. Revenue now runs the ARR tools day to day.

12. **Measuring it.** About 160 hours a month returned, close 3 days shorter, and 34% of finance processes with AI support, tracked monthly by the transformation office.

13. **How I explain it.**
    - **To an accountant:** "It writes the first draft. You're still the one who signs."
    - **To an FP&A analyst:** "Ask why a department is over budget, and get the answer with the invoices behind it."
    - **To Rachel Kim, our CFO:** "Close is 3 days faster, every AI number traces back to the ledger, and we can see AI spend per team."
