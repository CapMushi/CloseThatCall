# Data Engineer — Behavioral Interview Cheat Sheet

## Q1. How did you handle a situation where someone on your team made a mistake?

Well, we're engineers. If nobody's making mistakes, we're probably not deploying enough! (laughs)

We had this interesting situation where a backend engineer renamed a column called `merchant_ref` during a Friday code cleanup.

A week later, according to our finance dashboard, our fastest-growing merchant was someone called **Blank**. The funny thing was that all our pipelines were running successfully.

I looked into it and realized our **Silver-layer pipeline** was still expecting the old column. The schema registry accepted the change, so nothing technically failed, but we were silently losing merchant references.

Now, I could have pointed fingers, but how was the backend engineer supposed to know about a dependency sitting in an entirely different repository?

So I grabbed a coffee with their tech lead, and we worked out a few changes:

- Documented our downstream dependencies in their repository.
- Automatically added data engineers as reviewers for relevant pull requests.
- Introduced a transition period where both columns would coexist during a rename.

The following quarter, we went through six schema changes without any issues. Their team even started reaching out to us before opening pull requests.

I think that's what good engineering culture looks like. **You fix the process, not the person.**

## Q2. Tell me about a complex task you worked on and really enjoyed.

I'm a bit of a nerd when it comes to performance optimization. Give me a slow pipeline and a cup of coffee, and I'm pretty much entertained for the day! (laughs)

One example I'd use is a pipeline processing millions of records that was becoming increasingly expensive and slow as the data grew.

Rather than just throwing more resources at it, I wanted to understand **where we were actually wasting computing power**.

I went through the Spark execution plans and identified unnecessary shuffling, uneven data distribution, and repeated processing of historical records.

I focused on three major improvements:

- Introduced **incremental processing** so we only processed new or updated records.
- Optimized **partitioning and joins** to reduce unnecessary data movement.
- Added **monitoring and data quality checks** to make sure improving performance didn't compromise accuracy.

What I really enjoyed was balancing performance, cost, and reliability. Making something faster is great, but making it faster without making it somebody else's problem six months down the road is even better. (laughs)

That's the kind of engineering work I genuinely enjoy.

## Q3. How do you explain complex technical scenarios to non-technical people?

I've learned that if I start explaining Spark partitioning to someone from finance, I've probably already lost the meeting! (laughs)

I think we use a lot of communication strategies in everyday life without even realizing it. I've just learned to take a more structured approach to them.

- **BLUF — Bottom Line Up Front:** I start with the business impact. What's happening, why it matters, and what we're doing about it.
- **Progressive Disclosure:** I start simple and gradually introduce technical details depending on the audience.
- **Given-When-Then:** I walk people through scenarios. Given a certain condition, when something happens, then this is the expected outcome.
- **Visual Prototyping:** I'm a big fan of diagrams and tools like Claude Artifacts for quick interactive demonstrations. Sometimes a 30-second visual can save you a 20-minute explanation.

For example, if I'm explaining duplicate transactions to finance, instead of discussing idempotency and retry mechanisms, I'll visually demonstrate how one payment can accidentally be counted twice and how our solution prevents that.

At the end of the day, my job isn't to make everyone a data engineer. We've got enough of those running around! (laughs)

**It's to give people enough understanding and confidence to make the right business decisions.**

## Q4. Which has been one of your favorite companies to work for so far, and why?

That's a tough one! Every company has taught me something different, and probably contributed a little to my coffee addiction! (laughs)

I'd probably say **[Company Name]**, mainly because of the level of ownership I had there.

I wasn't just handed a ticket and told to build a pipeline. I was involved in understanding the actual business problem, discussing different approaches, and making architectural decisions.

- **Engineering culture:** We could challenge each other's ideas without making it personal. The best solution won, regardless of who suggested it.
- **Ownership and autonomy:** I had the freedom to identify bottlenecks, propose improvements, and drive those changes.
- **Cross-team collaboration:** Working directly with product, finance, and engineering helped me understand the business beyond just the data.

I also enjoyed mentoring other engineers and having people challenge my own approaches. You never want to be the smartest person in every room. That's probably a sign you're in the wrong rooms! (laughs)

For me, the best environment is where **I'm trusted to make decisions, encouraged to keep learning, and can actually see the impact of my work.**

## Q5. Tell me about a time something went wrong in production.

The scary thing about data engineering is that sometimes the worst problems are the ones that don't throw an error. Everything's green, you're having a lovely morning, and then finance calls! (laughs)

We had a situation where a backend schema change caused merchant references to disappear from our reporting pipeline. Every job was successful, but our finance dashboard was grouping payments under a merchant called **Blank**.

I'd break down the incident into four stages:

- **Containment:** Identify affected reports and warn stakeholders about unreliable data.
- **Root Cause Analysis (RCA):** Trace the data backward through Gold, Silver, and raw layers to identify the column rename that schema compatibility checks didn't catch.
- **Recovery:** Update the column mapping, backfill the affected data, and reconcile results against source transactions.
- **Prevention:** Introduce cross-team PR reviews, document downstream dependencies, and establish a transition period for schema changes.

The key lesson was the difference between **pipeline health and data health**. Just because a job runs successfully doesn't mean its output is correct.

That's why monitoring should go beyond execution failures and include null rates, freshness, and business-level reconciliation.

A green dashboard is lovely, but I'd much rather have **an accurate dashboard than a reassuring one!** (laughs)

## Q6. Tell me about a time you disagreed with someone on your team.

Put two engineers in a room and you'll probably get three opinions! (laughs) I actually think that's healthy, as long as we're arguing about the solution and not the person.

One example would be a disagreement about whether to rebuild a slow pipeline completely or improve what we already had. I favored optimizing the existing pipeline first, while a teammate preferred a redesign.

Rather than turning it into a debate, I'd establish some **decision criteria**: runtime, cost, reliability, and migration risk. I'd use Spark execution plans and a small proof of concept to compare the options against the same workload.

I'd also document the trade-offs in an **Architecture Decision Record (ADR)** so the team understood why we chose a particular approach.

If the evidence favored their solution, I'd happily go with it. My goal isn't to win an argument. It's to make the right engineering decision together.

## Q7. Tell me about a time you took ownership beyond your responsibilities.

I'm not very good at walking past a problem and pretending I didn't see it. Sometimes that's a useful quality, sometimes it just means more tickets! (laughs)

The merchant reporting incident is a good example. My immediate responsibility was the data pipeline, but I realized that fixing our column mapping alone wouldn't solve the underlying cross-team problem.

I worked with the payments tech lead to make our dependencies visible in their repository, introduce automatic data engineering reviewers for sensitive tables, and agree on a phased approach to column renames.

That went beyond simply fixing our own code. It meant creating a **shared process** that both teams could follow without constantly chasing each other.

The next quarter, six schema changes went through without breaking anything, and the payments team began reaching out proactively.

For me, ownership means leaving the system and the way people work together better than you found them.

## Q8. How do you manage multiple priorities and tight deadlines?

Well, in engineering, everything seems to be a high priority until you put everyone in the same room and ask them to actually prioritize! (laughs)

I take a fairly structured approach rather than just working through tickets as they come in.

- **MoSCoW Prioritization:** I establish what's absolutely necessary for delivery and what can wait, usually with stakeholders.
- **CPM — Critical Path Method:** I identify dependencies and which tasks could delay the entire project. There's no point optimizing a dashboard if the ingestion pipeline isn't ready.
- **PERT — Program Evaluation and Review Technique:** For uncertain tasks, I consider optimistic, most likely, and pessimistic estimates rather than committing to a single deadline blindly.
- **Jira:** I track dependencies, blockers, ownership, and progress so everyone has visibility.

I don't necessarily pull out a PERT chart every time someone asks me to fix a SQL query! (laughs) I adapt these strategies depending on the size and complexity of the project.

I also communicate potential delays early rather than surprising stakeholders on delivery day.

**Managing priorities isn't about getting everything done at once. It's about making sure the right things get done in the right order.**

## Q9. Tell me about a mistake you made and what you learned from it.

I've learned that a green pipeline can give you a very false sense of accomplishment! (laughs)

One lesson from the merchant reporting incident was that our monitoring was too focused on whether jobs completed, rather than whether the data was actually correct. Our Silver job used a fixed list of columns, so a rename upstream silently left the merchant reference empty.

As a data engineer, I think it's important to own our side of that problem rather than just blame the upstream change.

We changed the Silver job to read every column, but that alone wasn't enough. I'd also introduce **data contracts**, checks for unexpected null rates, and source-to-target reconciliation for critical business fields. Those checks would help catch a silent failure before finance sees it.

The lesson for me is that **successful execution isn't the same as successful delivery**. I want to know that the business can actually trust the output, not just that the code ran.

## Q10. Tell me about a time you collaborated with different teams to achieve something.

One of the more memorable cross-team situations started with a merchant called Blank becoming our fastest-growing customer. Not quite the growth story finance was hoping for! (laughs)

The payments team had renamed a column they believed was unused, but our reporting pipeline depended on it. Neither team had visibility into the other's code, and finance was the first to notice the impact.

I worked with the payments tech lead to bridge that gap. We agreed on **documented downstream dependencies**, automatic PR reviewers for sensitive payment tables, and a transition period where both old and new columns would coexist during renames.

The important part was explaining why these changes mattered to the business, without making the payments team feel like we were putting unnecessary roadblocks in their way.

The following quarter, six schema changes went through without issues, and the payments team started reaching out before opening PRs.

That's what I enjoy about cross-team work. Sometimes the best technical improvement is simply getting the right people talking to each other earlier.

---

## Practice notes — not part of the spoken answers

- Q1, Q5, Q7, Q9 and Q10 draw on the supplied **Who is Blank?** story. Verify that the story and individual contributions reflect your actual experience before using them in an interview.
- Q2 and Q6 are illustrative scenarios; replace them with verified projects, decisions and outcomes where available. Q3 and Q8 describe recommended strategies; claim only techniques you have actually used.
- Q4 requires a real company name and confirmation of the stated experience.
- Q5 containment and recovery steps and Q9 additional data quality controls are recommended technical actions, not confirmed historical achievements.
- Avoid repeating the same story multiple times in one interview where a different genuine example is available.

