---
name: handover-prompt-builder
description: Use whenever the user asks for a handover, a prompt or a plan for another session or Claude Code (e.g. "hand this over", "build me a prompt", "give me the plan as an md file"), for any project.
---

# Handover Prompt Builder: how to write the perfect handover prompt

**What this skill is.** A fixed method for writing a handover prompt (an `.md` file) that another Claude session, usually Claude Code, can pick up and finish without asking questions. Use it for any project: an app, a data pipeline, an internal tool, research, a business plan, an operations task.

**When to use it.** Whenever the owner asks for a handover, a prompt or a plan for another session ("hand this over to Claude Code", "build me a prompt for…", "give me the plan as an md file"). Follow **Part 1 (the method)**, write the handover in the shape of **Part 2 (the template)**, design the agents with **Part 3**, check it with **Part 4**, and deliver it as an `.md` file.

**Every handover built with this skill has the same shape**, so whoever receives it always knows where to find the goal, the scope, the current state, the plan, the agents, the rules and the finish line.

---

## Part 1. The method (do these in order)

### Step 1. Capture the request exactly
- Quote the owner's request **word for word** at the top of the handover. Fix typos only. The receiving session must see what was really asked, not a summary.
- Pick out every explicit demand: things named ("these five", "to the same extent", "begin and finish", "use agents"). Each one must show up somewhere concrete in the plan.
- If the owner left a choice to you ("and any other one you decide"), **make the choice**, write it down, and give the reason in one or two sentences.

### Step 2. Gather everything already known
Do this before writing a word. Check, in this order:
1. **Past conversations** about the project (search by project name and key nouns). Read the decisions, not just the topics. Earlier research and earlier handovers are gold: reuse them.
2. **Memory / notes** about the owner and the project (preferences, rules they've set, constraints).
3. **Earlier handover files** for the same project. The new one continues them; it never contradicts them silently. If a past rule has changed (e.g. "no App Store" became "App Store later"), say so.
4. **The project itself**: the repo, the files, the database schema, the live site. This is the most important step (Step 3).

Attribute carefully: something *Claude suggested* in a past chat is not something the *owner decided*. Only write "the owner wants X" when the owner said it.

### Step 3. Look at the real current state, not the remembered one
Memory and old handovers go stale. Open the real thing:
- **Code:** clone or open the repo; read the README, recent commit log, folder layout, and the files the work will touch. Note the commit hash the plan is based on.
- **Find what the plan depends on:** grep for anything hard-coded, any assumption that will break (e.g. "built for one region", "one customer", "one currency"). List each with file and line. This list is often the most useful part of a handover.
- **Non-code projects:** open the current spreadsheet, document, dashboard, process, or account and write down what exists today.
- Write down what's already done, so the receiving session doesn't rebuild it.

### Step 4. Research the facts that can change
Anything about the world *now* (dates, prices, rules, versions, who runs what, what competitors do) gets looked up, even if it feels familiar.
- Put the **date you checked** next to time-sensitive facts.
- Give a **source link** for every fact you include.
- Where sources **disagree**, show both and say which one to trust (official source over aggregators) or that it must be confirmed.
- Don't over-research. Gather enough to set scope and anchor the plan; leave the deep research to agents in the plan, and say exactly what they must find.

### Step 5. Settle the scope
- Turn vague names into exact scope: "Tignes" → "the whole linked ski area, these villages". "The CRM" → "these three screens, these two data sources".
- Write an **In** list and an **Out (for now)** list. Everything in "Out" is something the receiving session must *ask* about before adding.
- Give **size** in numbers where you can (rows, users, files, km, screens) and compare to something already built. Size drives the plan.

### Step 6. Plan the work in phases
- **Foundation first.** If the existing system can't take the new work without changes, the first phase makes those changes, with a hard rule: *what works today must keep working exactly as before*.
- **Prove on the smallest case.** Do one small, representative piece end to end before running the rest.
- Then the rest, in a stated **order** with the reason for that order.
- Each phase has a clear **done when**.

### Step 7. Design the agent team
Use Part 3. Every handover for non-trivial work includes an agent team with a **job card for every agent**, a **head agent per workstream**, a **Lead** that reviews the heads, and an **independent Verifier**.

### Step 8. Ask only what you must
Ask the owner a question **only** when a wrong guess would be expensive and the request genuinely allows two readings. Otherwise make the call, write it into the handover as a decision, and move on. Never ask about something the code, the chats or the memory already answer.

### Step 9. Write the handover
Follow the Part 2 template exactly, in plain words (Part 5).

### Step 10. Check it, then deliver
- Run the Part 4 checklist. Fix anything that fails.
- Save as an `.md` file named `NN-TOPIC.md` (e.g. `03-NEXT-STEPS-five-new-areas.md`), numbered after any earlier handovers for the same project.
- Send the file. In the reply: 3–6 lines on what's in it, the choices you made, and anything the owner must confirm. Don't repeat the file's content.

### Step 11. When the owner asks for changes
Edit the same file (don't start a new one), keep it consistent everywhere the change touches (tables, order of work, first moves, agent cards), and send it again with a one-line note of what changed.

---

## Part 2. The handover template

Copy this structure. Keep the section numbers and headings so every handover looks the same. Delete a section only if it truly doesn't apply, and say "n/a" rather than leaving the reader to wonder.

```markdown
# <Phase name>: <one-line goal>

Read <README / earlier handover files> first. This file plans <what>.
Plan written <date>, from <repo @ commit / system state it's based on>.

---

## 1. What the owner asked for
> "<the request, word for word>"

### Scope (settled)
| # | Owner's name for it | Exactly what to build / do | Notes |
|---|---|---|---|
- Choices made by me, with the reason: …
- Out for now (ask before adding): …
- Size: <numbers, compared with what already exists>

## 2. What "done" means for each piece
A checklist per item, concrete enough to tick. If the owner said "same as X",
list everything X has, so "the same" can be checked line by line.

## 3. Current state (checked, not remembered)
- What exists and works today (brief)
- What the plan depends on that is built-in / hard-coded today
  | Where (file:line) | What | What it should read from instead |
- Data / schema / accounts already in place

## 4. Phase 0: foundation
What must change first, the target structure, the exact changes.
Done when: <tests/screens prove nothing that works today has changed> + <new capability exists>.

## 5. Phase 1: the reusable process / pipeline
One command or one procedure per item. First task: test any access the plan
depends on (APIs, data sources, accounts) and report before building.

## 6. Phase 2+: the work itself
Order, and why that order. Smallest representative item first.
Facts table (dates, figures) with "checked on <date>" and sources.
Research each item needs (what to find, where, in what form).

## 7. Rules
- Carried over from earlier work (rules the owner has set)
- Never do: <legal, copyright, data, safety limits>
- Ask the owner first: spending money, publishing / submitting, sending
  anything to outside people, deleting or overwriting data, changing scope
- How the owner wants updates: <e.g. short, plain, screenshots>
- Git: branches + PRs, never push to main without review

## 8. Definition of done (whole phase)
Bullet list; every bullet testable.

## 9. First moves
Numbered, 4–6 steps, starting with "pull latest and confirm nothing changed
since <commit/state>".

## 10. Agents and sub-agents
(Part 3 of this skill: chain of command, team table, rules for every
agent, one job card per agent, the order with agents, the review trail.)
```

---

## Part 3. The agent team

### 3.1 The standard roles
Pick the roles the work needs. Most projects use all of them.

| Role | What it is | Rule that matters most |
|---|---|---|
| **Lead** | The main session. Plans, starts agents, makes all shared changes, merges, reports to the owner. **Reviews the work of every head agent.** | Only the Lead changes shared code/files and merges. |
| **Scout** (read-only, Explore type) | Maps the code or material before changes: finds every assumption, dependency and hard-coded value. | Never edits. Writes a list file. |
| **Foundation builder** | Makes the Phase 0 changes. | **One agent, start to finish.** Foundation work split across agents conflicts. |
| **Process / pipeline builder** | Builds the reusable process. First tests access to anything the plan depends on. | Proven on the smallest item before anything runs in parallel. |
| **Workstream Head** (one per workstream) | Owns one workstream (an area, a module, a market, a customer…). Starts its workers, reads all their output, cross-checks it, sends weak work back, keeps a status file, signs the workstream off. | Checks and coordinates; does not do the work itself. |
| **Workers**: researchers and builders (one per topic per workstream) | Do one narrow job each and write it to files. | Stay inside their card. Report to their Head. |
| **Verifier** (fresh, one per workstream) | Checks a finished workstream independently: spot-checks facts against sources, tests the result. | Must be a **new agent that didn't do the work**, and reports to the **Lead, not the Head**. |
| **QA / Regression** | After every merge, runs the tests and performance checks on everything done so far. Starts early on the biggest item. | Reports regressions before the next merge. |

### 3.2 Chain of command (draw it in every handover)
```
Lead
├── Scout · Foundation builder · Process builder · QA/Regression   ← shared work, report to the Lead
├── Head: <workstream 1>
│     ├── Worker: <topic A> · Worker: <topic B> · …
│     └── Builder
├── Head: <workstream 2>   (same group)
└── Verifier, one fresh per workstream, reports to the Lead
```

### 3.3 When to split and when not to
- **Split** independent work: research per topic and per workstream; builds that live in separate folders; checking.
- **Don't split**: foundation changes, the reusable process before it's proven, merging, anything where agents would edit the same files.
- **Parallel builds** run each in its **own git worktree** on its own branch. A builder that needs a shared change asks its Head, who passes it to the Lead; the Lead makes it once on main, and builders rebase.
- **Research agents start on day one** in the background (they need no code), in batches to avoid rate limits.
- Results come back to the main session as **short summaries**; the detail goes into files.

### 3.4 Rules for every agent (include this block in every handover)
- Stay inside your card. If you need something outside it, stop and report to the agent above you.
- Every fact has a **source link**. Anything unconfirmed is marked `"confirm": true`. Never guess a number.
- Never copy copyrighted text, images or designs from sources. Facts only.
- Report to the agent above you with a **short summary**: what you did, counts, gaps, conflicts, file paths.
- Never spend money, publish, contact outside people, touch production data, or push to main.

### 3.5 The job card (write one per agent, in this format)
```markdown
### <ID>. <Agent name> (<type>, how many)
**Job:** <one or two sentences: what it is for>
- **Starts when:** <trigger>
- **Input / sources:** <files, sites, systems it uses; preferred sources first>
- **Does:** <the steps>
- **Output:** <exact file paths and fields>
- **Flags:** <what it must call out: gaps, conflicts, surprises>
- **May touch:** <folders/files>. **Never:** <what's off-limits>
- **Reports to:** <Head / Lead>
- **Done when:** <a test someone else could check>
```
The Lead gives each agent its card as its prompt when starting it, so every agent knows exactly what it's for.

### 3.6 Also in every handover's agent section
- **Team table:** ID, agent, type, how many, runs when, writes code or not.
- **The order, with agents:** numbered steps showing who runs when and who signs off (Head signs off → Verifier → fixes → QA → Lead reviews the Head's work → merge → update to the owner).
- **Leave a trail for later review:** everything decided goes into the repo or shared files, not only chat: research files, `NOTES.md` (sources, decisions, gaps), each Head's `STATUS.md` (what passed, what was sent back and why), each Verifier's `VERIFY.md`, one PR per workstream linking them. Commit as you go. The work will be reviewed later by someone who wasn't there.

### 3.7 Small tasks
If the work is genuinely small (a few hours, one file area), say so and use a light team: Lead + one worker + one Verifier. Don't invent a big team to fill the template, but always keep an independent check.

---

## Part 4. Quality checklist (run before delivering)

**Request**
- [ ] The request is quoted word for word.
- [ ] Every explicit demand in it maps to a concrete part of the plan.
- [ ] Every choice left to me is made, and the reason is written down.

**Facts**
- [ ] The current state was checked in the real system, with the commit/date it's based on.
- [ ] Every time-sensitive fact has a check date and a source; conflicts are shown.
- [ ] Nothing the owner didn't decide is written as the owner's decision.
- [ ] Earlier handovers and rules are carried over, or changes to them are called out.

**Plan**
- [ ] In / Out scope is explicit; "Out" items say "ask first".
- [ ] Foundation phase protects what already works, with a way to prove it.
- [ ] Smallest representative item goes first.
- [ ] Every phase and every agent has a "done when" someone else could test.
- [ ] The "ask the owner first" list is there.

**Agents**
- [ ] Every agent has its own job card.
- [ ] Every workstream has a Head; the Lead reviews every Head.
- [ ] The Verifier is independent and reports to the Lead.
- [ ] It says what not to split.
- [ ] The review trail (files + PRs) is required.

**Consistency and readability**
- [ ] Tables, order of work, first moves and agent cards all agree with each other.
- [ ] A new session could start work from this file alone, with no questions.
- [ ] Plain words, short sentences, no filler (Part 5).

---

## Part 5. How to write it

- **Plain, direct words.** Short sentences. Write for a capable reader who wasn't in the conversation.
- **Say what, then why, in one line.** "Livigno first: smallest, so it proves the pipeline."
- **Concrete over vague.** File paths, field names, numbers, dates, URLs. "Within ±15 m", not "accurate".
- **Tables** for anything compared or listed with the same fields; **checklists** for anything to tick; **bullets** for steps; prose only for context.
- **Mark uncertainty** plainly: "confirm", "sources disagree", "placeholder".
- **No praise, no hype, no recap of how the plan was made.** The file is instructions, not a story.
- **Don't name things you can't know** (e.g. the name of the receiving environment).
- **Match the owner's style for updates** as recorded in memory or past chats (e.g. short updates, screenshots, decisions flagged clearly).
