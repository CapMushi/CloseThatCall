### Project Blueprint: the AI Platform at Calder Brooks Construction

1. **Where I was.** I was the AI engineer at **Calder Brooks Construction**, a mid-size builder with about 900 people, building hospitals, schools and data centers. We called the project **Blueprint**. Our teams were **estimators** (who price jobs before we bid), **site crews** and their **crew leads**, project managers, and a **workshop** that builds parts ahead of time so crews just fit them on site.

2. **What I walked into.** People were pasting bids into free chatbots, and nobody knew what was allowed. Lots of work was also slow and manual.

3. **First, I just watched.** I spent two weeks with each team, timing the slow parts. Four stood out:
   - **Estimators** spent about 6 hours per bid digging through old jobs.
   - **Crew leads** logged almost half of all hours as "general work", so we never knew which tasks went over.
   - **The workshop** retyped about 40 emailed orders a week.
   - **A won job** was typed into three systems by hand, which took about 3 days.

   I ranked these by **hours saved × people helped**.

4. **Then I set up the foundation with Greg Patel, our IT director.**
   - **Claude Enterprise** became our one approved AI tool. People sign in with their **Microsoft login**, and **team groups** decide who sees what, so crew leads never see bid prices.
   - **LiteLLM**, an open-source **gateway**, is one door for every AI call my tools make. It picks the model (cheap for simple jobs, stronger for long documents), switches to **Azure OpenAI** if Claude is down, and shows the cost per team.
   - **n8n** runs automations. It catches **webhooks** (instant "this just happened" messages), calls APIs and runs small **Python** steps.

5. **Build 1: the bid review tool.**
   - Every night, n8n copies job costs from **Vista** (our finance system), and paid changes and daily site notes from **Procore** (our project tool), into **Snowflake**. **dbt** builds one clean table of how each finished job did.
   - **Priya Nair**, a senior estimator, asks: *"We're bidding the Riverside Medical Office Building, four floors. How did jobs like this go?"*
   - An **agent** finds the 8 most similar jobs with **SQL**. It then sends a **subagent** to each job, all at once, to read its notes and explain why it made or lost money.
   - Back comes one page: *"6 of 8 lost money. On Oakmont Medical Pavilion and four others, concrete took 25–30% more hours than planned."* Every line links to its proof.
   - **Priya sets the price, never the AI.** Research time went from 6 hours to about 1.

6. **Build 2: the company assistant.**
   - It answers from **our own documents** in SharePoint (safety manual, specs, workshop catalog) and from **Procore** (designer questions, schedules).
   - Procore had no official AI connector, so I built one using **MCP** (Model Context Protocol, a standard plug that lets AI use another system). It's read-only and follows each person's own Procore access.
   - **Marcus Bell**, a crew lead on job 24-118 (the Mercy Valley Hospital expansion), asks, *"Did the designer answer our question about the generator base?"*, and gets the answer with a link. Safety answers **only quote the manual**.

7. **Build 3: workshop orders.** **Luis Herrera**, a crew lead on Westlake Elementary, emails a drawing with notes. n8n has the AI draft the order, and **Dana Kowalski, our workshop coordinator, approves it in Teams**. Once, it read a 3-foot door as 30 feet, so now every size is **checked against our catalog**. Each order went from 10 minutes to 2.

8. **Build 4: the won-job handoff.** When sales marks a bid **won in Salesforce**, a webhook goes to n8n.
   - A Python step checks the data. If anything's missing, **Kevin Ortiz** in sales is told to **fix it in Salesforce, at the source**.
   - If it's clean, n8n creates the job in Vista and Procore and writes the job number back.

   Job setup went from 3 days to the same day.

9. **Build 5: a small model of my own.** To fix the "general work" hours, I trained a **simple classifier** on 3 years of well-labelled timesheets. Each evening, it reads crew leads' notes, like Ray Delgado's *"formed and poured level 2 slab edge"*, and asks in Teams, *"Did you mean concrete work?"* A fine-tuned BERT model was barely better and needed a GPU, so **simple won**. "General work" dropped from 45% to 12%.

10. **Rules, set with Greg and Sarah Lindqvist from compliance.**
    - **Data levels:** safety documents can go into any approved tool; bid prices only to estimating and leadership. **HR and payroll data never touches AI**, and clients' confidential drawings only go to **our own model**.
    - **AI drafts, people decide:** no AI sends a bid or changes the finance system unless someone clicks yes.
    - Every answer **cites its source**, everything is **logged**, and each new tool gets a **review and a 30-day trial**.

11. **Keeping it healthy, and getting it used.**
    - Every AI call shows in **Datadog**, with its cost, speed and errors.
    - I rerun **60 test questions** whenever a model or prompt changes.
    - One-off fixes become **shared skills** everyone can reuse.
    - A **champion** in each team and a question card in every site office spread the word, and I trained **Aisha Rahman and Tom Becker** from IT to build their own workflows. Aisha later built our safety-incident report workflow herself.

    Weekly use went from **30% to 70%**.

12. **Choosing what's next.** Two data-center clients, including the one behind our Northgate Data Campus job, banned outside AI, so we **run an open model ourselves**: gpt-oss-120b on vLLM, with one GPU in our Azure account. I also **retired** a meeting-notes tool the usage data showed nobody used.

13. **How I explain it.**
    - **To a crew lead:** "Log your hours right, and the next job like yours gets priced right."
    - **To an estimator:** "Before you price the concrete, see how the last 8 similar jobs went."
    - **To Linda Marsh, our head of operations:** "Estimators got back about 125 hours a month, jobs are set up the same day, and we can see AI spend by team."
