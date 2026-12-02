# Interview Story Bank

User-supplied practice story. Use as a source for tailored answers; confirm personal involvement and factual details before presenting it as lived experience.

## 01 — Who is Blank? (cross-team story)

Priya, a backend engineer on the payments team, was tidying up old code and found a column called `merchant_ref`, which records which merchant each payment went to. It looked unused, so Priya searched the payments code for anything reading it. Zero results. They renamed it to `merchant_reference` inside a 40-file cleanup pull request. A teammate approved it at 4:55 on a Friday, the official time for approving 40-file pull requests.

The search was right: the payments app didn't use that column. Our pipeline did, and our code lives in a different repository, so the search could never find it.

Then came the sneaky part: nothing broke. To the schema registry, a rename looks like “remove one column, add another”, and both are allowed in this scenario. Our Silver job read a fixed list of columns, so it ignored the new one while the old one arrived empty. Every job finished green, and every new payment went into one growing group on the merchant report: “(blank)”.

A week later, on finance's weekly call, someone read out our top merchant: “Blank.” Everyone assumed they meant Café Blanc, a tiny French café run by its owner, Jean-Luc Blanc. Its account manager started taking credit for the fastest-growing client in the company. The only problem: Café Blanc had been closed all week, with a sign on the door saying “Fermé pour vacances”. A closed café can't have a record week. Then finance asked the real question: “Who is Blank?”

The fix was coffee with the payments tech lead, not blame, because nobody had done anything wrong individually. We agreed on three things, and added a fourth on our side:

- A list of the tables and columns the data platform depends on, kept in their repository, where their search finds it.
- An automatic reviewer: any pull request touching `transactions`, `refunds` or `chargebacks` adds a data engineer.
- A polite way to rename: add the new column, fill both for one sprint while we update our side, then drop the old one.
- On our side: the Silver job now reads every column. This alone was not enough; the source references a later story (03), not yet supplied.

The next quarter, six schema changes came through and nothing broke. The payments team started messaging us before opening the pull request. Café Blanc reopened the following Monday, back to its usual 40 croissants a day.

### Reuse angles

- Team mistake: blameless response; invisible cross-repository dependency.
- Production incident: green jobs can still produce incorrect data; schema compatibility is not semantic correctness.
- Collaboration: coffee with the payments tech lead; shared dependency documentation and review.
- Stakeholders: finance's misleading merchant report and business impact.
- Mentoring: share lessons and preventive practices; do not invent individual coaching sessions.
- Leadership and ownership: drive cross-team preventive changes and explain personal contribution only as supported.
- Technical depth: fixed Silver projection, nullable/missing field, schema evolution, dual-write migration and review controls.
- Outcome: six schema changes next quarter without breakage; proactive communication.

### Answering guidance

Choose the relevant slice of the story rather than retelling the entire incident. Open with a playful detail, transition to root cause and business impact, explain the candidate's confirmed contribution, and finish with the outcome. Do not invent tools, incident recovery/backfill steps, or personal actions that were not supplied. Reading every column is not sufficient to guarantee semantic correctness; avoid claiming otherwise.
