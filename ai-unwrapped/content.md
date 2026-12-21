# Your 2026 AI, Unwrapped

A year-in-review for your company’s AI tools. What you paid for. What got used. What actually changed.

Every vendor will send you a usage recap. Here's the one that asks what it was worth.

Unwrap my AI year · Book a 15-min workflow review

## The Unwrapped tool

**Private by design.** Everything runs in your browser. This tool never sends, saves or stores your entries. Refresh the page to clear them. Clipboard copies and downloaded images stay with you.

Allow about five minutes if the numbers are handy. Use a rough inventory or load fictional Example Co. Leave any number you don’t know blank. Enter zero only when you know the value is zero.

### Inputs

- Company basics. Number of employees. Teams using AI (ops, finance, RevOps/sales, customer support, marketing, engineering, other).
- Tools. Tool name (required only for an entered row), category (chat assistant, copilot/coding, meeting notes, writing/marketing, support/CX, automation/agents, analytics, other), seats paid, active paid seats in a typical month, annual cost in USD, total pilots or projects using this tool, and of those, number now scaled. Assign each pilot to one tool so it counts once. Scaled means in regular use beyond the pilot.
- Is there a business metric tied to this tool? Yes, with metric and baseline; yes, no baseline; no. The metric and baseline fields can describe the evidence. Choose the first option only if both are known.
- Results. Up to three workflows, with a workflow name, optional tool and optional notes about what changed. Did you measure before and after? Yes, sort of, no. Use “Yes” for a before-and-after comparison you could show someone else.
- Shadow AI. Do people use AI tools the company doesn't pay for? Yes, probably, no, don’t know.
- Load example. “Example Co., 340 people (fictional).” Clear all.

### The nine story cards

1. **Tools and spend.** Show the number of named tools entered and annual spend from supplied values. State how many costs are known.
2. **Paid-seat use.** Active paid seats divided by paid seats, using only tools with both figures and a positive paid-seat count. Unused seats are paid minus active. The annual cost allocated to those seats is unused seats × annual cost ÷ paid seats for each tool with full data. Contracts and minimums can limit actual savings.
3. **Cost per active user.** Rank tools by annual cost per active paid seat, highest first. The per-tool seat count is a proxy for users. A zero or missing denominator gives no ratio.
4. **Usage versus measured results.** Rank usage by active paid seats. Rank measured results by the count of linked workflows with a reported before-and-after comparison and a baselined tool metric. Show ties. The count describes how much evidence exists, without comparing the size or direction of different results.
5. **Tools with a baselined metric.** Only explicit “Yes, with metric and baseline” answers count. Show answer coverage and qualify partial totals when answers are missing.
6. **Pilots and rollouts.** Sum entered counts and show their coverage. An omitted count is unknown. Only projects reported as in regular use count as scaled.
7. **Shadow AI.** Yes or probably suggests an anonymous inventory by workflow. No still leaves room to ask again at renewal. Unknown calls for a short, no-blame survey.
8. **Your 2026 AI personality.** Show one primary match and a runner-up if another rule matches.
9. **Your 2027 resolutions.** Three actions generated from the strongest available signals. Examples include reviewing the largest known allocation to unused seats, measuring one named workflow before renewal, and pricing or scoping one recurring workflow. Finish with the summary and the option to book a workflow review.

### Personality rules

First match wins. When multiple rules apply, also show the second match. Leave the archetype undetermined when the inputs support none.

- **The Measurer.** At least half of all named tools have a baselined metric. Your team has something to compare against. With the same cases and quality bar, you can check what moved. Strength: a starting point. Blind spot: a baseline alone leaves impact unanswered. 2027 fix: review one before-and-after result before renewal.
- **Pilot Purgatory.** Three or more pilots, at most one scaled, and scale counts supplied wherever pilots may exist. Your team keeps trying things. The next step is choosing which test earns a rollout. Strength: experimentation. Blind spot: pilots can hang around without a decision. 2027 fix: choose one pilot, owner and go-or-stop date.
- **The Shadow Stack.** Yes or probably on shadow AI and paid-seat utilization below 50%. Some activity may be outside the paid inventory. Find out which jobs people use those tools for before changing access. Strength: teams seek practical fixes. Blind spot: costs and use may be hard to see. 2027 fix: run a no-blame workflow survey.
- **The Seat Collector.** Paid-seat utilization below 50%. You’re carrying seats that people rarely use. Check seasonal demand and contract minimums before changing the count. Strength: adoption has room to grow. Blind spot: an unused seat’s allocated cost may be different from cash you can save. 2027 fix: check the renewal terms for the largest pool of ghost seats.
- **The Power Pocket.** At least three tools have seat data, at least two-thirds of named tools have seat data, no more than a third of those tools are at 75% or higher, and more than half are below 40%. Adoption is concentrated in a few tools. Look at the work those teams do differently. Strength: useful examples already exist. Blind spot: success in one team may not transfer. 2027 fix: document one proven use before buying seats for other teams.
- **The Vibes Measurer.** Paid-seat utilization is at least 70%, metric answers cover at least 75% of named tools, and fewer than 25% of all named tools have a baseline. People use the tools regularly. It’s harder to say what changed in the work. Strength: active use. Blind spot: renewal decisions can lean on activity reports. 2027 fix: baseline one workflow before the next renewal.

### Summary and share card

Show tools, spend, paid and active seats, utilization, ghost seats and their estimated annual allocation, each tool’s cost per active user, both tool rankings, baselined and measured results, pilot and scale totals, shadow AI, the personality and resolutions. Include an optional “Name on card” field. The 1080 × 1350 share card shows the organizational archetype, utilization, ghost-seat cost and tools with a measured result, with the Autostep mark and autostep.ai.

The private text summary also shows any baseline notes and workflow observations you entered. The share graphic contains only the archetype and the three aggregate measures.

Small print. Estimates from your inputs. Usage isn't value: the only way to know what changed is to measure the work before and after.

## 10 Claude prompts to unwrap it properly

Use approved data and remove identifying details before pasting anything into an AI tool. Keep usage, freed capacity, avoided cost and realized savings separate.

### 01 Build the AI Tool Inventory

**Use it to:** Match invoices and expenses to one inventory before looking at the budget.

```text
Use [VENDOR INVOICES], [EXPENSE EXPORT], [CONTRACT TERMS], [TOOL OWNERS] and [REPORTING YEAR] to build a single inventory of AI tools. Match duplicate vendor names, reseller bills and employee reimbursements. Mark whether each cost is committed, usage-based or a one-time charge. Keep original currency and billing dates, and convert only when an exchange-rate rule is supplied. Return a table with tool, category, owner, paid seats, annual cost, renewal date, cancellation notice and source. List suspected duplicates or costs the team needs to verify. State your assumptions, ask for missing data and leave unsupported values blank instead of inventing them.
```

### 02 Seat Utilization from Admin Exports

**Use it to:** Match active paid seats to the right billing period.

```text
Use [PAID SEAT EXPORT], [ADMIN ACTIVITY EXPORT], [TYPICAL MONTH] and [MEANINGFUL ACTIVITY DEFINITION] to calculate seat utilization by tool. Match the billing scope and activity window. Exclude trial users, guests, duplicate accounts and service accounts unless they occupy an in-scope paid seat. If meaningful activity differs by tool, record the rule for each. Return a table with paid seats, active paid seats, unused seats, utilization, account exclusions and the evidence behind each count. Flag any tool where active paid seats exceed the number paid. State your assumptions and ask for missing dates, scope or activity details instead of guessing.
```

### 03 Ghost Seat Cleanup Plan

**Use it to:** Check what you could right-size before renewal.

```text
Use [TOOL INVENTORY], [SEAT ACTIVITY], [ANNUAL COST], [CONTRACT MINIMUMS], [RENEWAL DATES] and [TEAM NEEDS] to estimate how much annual spend is allocated to unused paid seats. For each tool, calculate unused seats as paid seats minus active paid seats. Estimate their allocated cost as unused seats multiplied by annual cost divided by paid seats. Separate this allocation from contractually avoidable cost and realized savings. Check seasonal usage, planned hires and minimum license counts. Return a ranked table with tool, unused seats, estimated allocation, confirmed avoidable cost, deadline, owner and next verification. State assumptions and ask for missing terms or numbers instead of inventing them.
```

### 04 Usage vs. Results Gap

**Use it to:** Find which popular tools lack a baseline for the work.

```text
Compare [TOOL INVENTORY], [ACTIVITY EXPORTS], [WORKFLOW MAP], [METRICS] and [BASELINES]. Keep adoption indicators such as active seats and logins separate from measures such as completion time, accepted output, correction rate or service quality. Match each tool to a recurring workflow and an accountable owner where the evidence allows it. Return a table with tool, active paid seats, workflow, business measure, baseline period, after period and evidence status. Rank gaps that matter to a renewal decision and suggest one smallest data check per gap. State your assumptions and ask for missing data. Leave unknown fields blank instead of inferring impact from adoption.
```

### 05 Pilot Post-Mortem

**Use it to:** Work out why a pilot stalled and what would justify a rollout.

```text
Review [PILOT CHARTER], [BASELINE], [PILOT RESULTS], [REVIEW LOG], [ROLL-OUT CRITERIA] and [WORKFLOW OWNER]. Reconstruct the goal, intended users and decision date. Compare eligible cases and quality requirements before and after. Check adoption, missing data, staff review, exceptions, downstream rework and ownership before you attribute a change to AI. Return a table with each barrier, supporting evidence, consequence, owner and next check. End with one proposed decision: continue, redesign, roll out or stop, each tied to a criterion the team can verify. State assumptions and ask what’s missing instead of inventing a result or assuming the pilot failed.
```

### 06 Find the Shadow AI

**Use it to:** Ask how teams use unapproved tools without singling anyone out.

```text
Use [TEAMS], [APPROVED TOOL LIST], [PRIVACY GUIDANCE] and [WORKFLOW EXAMPLES] to draft a short anonymous survey about AI tools people use that the company does not pay for. Ask what job the tools help with, where approved alternatives fall short, what type of input people use at a category level and what they would change. Avoid names, individual activity logs, copied prompts and identifying examples. Include a no-blame introduction and a table for aggregating workflow, tool category, frequency band, unmet need and owner for follow-up. State assumptions and ask for missing policy context rather than making up permissions or conclusions.
```

### 07 Cost One Workflow Before AI Touches It

**Use it to:** Price one recurring process, including review and rework.

```text
Use [WORKFLOW], [MONTHLY EXECUTIONS], [ROLE TIMINGS], [LOADED HOURLY COSTS], [EXCEPTION RATES] and [CURRENT TOOL COSTS]. Define an execution from intake to an accepted output. For each role, calculate labor cost as executions × active hours × fully loaded hourly cost, weighting exception-only work by its observed frequency. Include checking and corrections while showing queue time separately. Return a table by step and role with executions, frequency, active minutes, hourly cost, calculated labor and source. Add tool costs once and summarize the monthly baseline. State assumptions, ask for missing data and avoid estimating savings from time the sample hasn’t measured.
```

### 08 Baseline Before Renewal

**Use it to:** Pick one reliable measure you can check over the next 30 days.

```text
Use [RENEWAL DATE], [WORKFLOW], [AVAILABLE LOGS], [CURRENT TOOL USE], [QUALITY STANDARD] and [PILOT IDEA] to design a 30-day measurement plan. Choose one outcome, such as time to an accepted case, and one quality check. Define case eligibility, workload volume, the owner and the before-and-after windows. Keep hands-on time separate from elapsed time, and record any review or correction work added by the tool. Return a table with metric, calculation, source, owner, baseline date, check-in and decision threshold. State assumptions, ask for missing data and say when the schedule makes a comparable read impossible instead of filling in the blanks.
```

### 09 Renewal Decision

**Use it to:** Decide whether to keep, cut, right-size or replace each tool.

```text
Use [TOOL INVENTORY], [SEAT DATA], [WORKFLOW BASELINES], [ATTRIBUTABLE BENEFITS], [CHANGE COSTS] and [RENEWAL TERMS]. Compare keep, cut, right-size and replace using equivalent workflow scope and quality requirements. Compute financial ROI as (attributable benefit − total cost of change) ÷ total cost of change × 100% when total cost is positive and periods match. Keep usage, freed capacity, avoided cost and realized savings separate. Include review, support and transition costs where they are known. Return a table with tool, decision, cost, evidence, switching risk, owner and deadline. State assumptions and ask for missing data instead of inventing ROI or promised savings.
```

### 10 One-Page 2027 AI Plan

**Use it to:** Walk into planning with three bets or fewer, each with an owner and a stop rule.

```text
Use [COSTED WORKFLOWS], [BASELINES], [TEAM CAPACITY], [RENEWAL DATES], [BUDGET LIMIT] and [KNOWN PILOT RESULTS] to choose up to three AI-related bets for 2027. For each, write the workflow, smallest test, owner, budget, baseline, outcome, quality check and stop date. Separate usage targets from workflow outcomes. Include a short hold list for ideas that lack evidence, along with the missing fact that would move each one forward. Return a one-page ranked table and a review cadence. State assumptions, ask for missing constraints or numbers and leave uncertain costs and potential benefits blank instead of inventing them.
```

## Why usage isn't value

A seat count can tell you whether people have access. Logins can tell you whether they opened the tool. Say your customer ops team used AI on most of its onboarding files. Did more files clear review, or did reviewers spend their mornings correcting the new drafts? You can answer that with a before-and-after comparison of accepted files, hands-on time and corrections.

Start with one recurring workflow. Choose comparable cases, write down the baseline and keep the same quality bar during the test. If a change gives the team time back, track where that time goes before calling it a financial benefit.

Autostep uses authorized observation of real workflows to see how work moves across applications. We look at what the work costs, including handoffs and rework, and help teams decide where AI could help and where another change fits better. The baseline gives you something to check after the change.

In one assessment covering just 10 people, Autostep identified $125,000–$200,000 in annualized process and automation opportunities.

Identified opportunities, not guaranteed or realized results. Every business is evaluated on its own work, volumes and costs.

Book a 15-min workflow review → https://calendly.com/aidan_/autostep?utm_source=linkedin&utm_medium=social&utm_campaign=ai_unwrapped&utm_content=lead_magnet

## Footer

Autostep, a product of Accrued, Inc. · autostep.ai · Planning aid, not financial advice. · Not affiliated with Spotify, Anthropic or any AI vendor mentioned. Claude is a product of Anthropic.
