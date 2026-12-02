---
name: "handover-prompt-builder"
description: "Use only when work is being handed to another Claude session or agent to carry out (\"hand this over\", \"write the handover\", \"prompt for Claude Code to build X\"). Not for prompts for other AI tools or plans read in chat."
---

# Handover Prompt Builder: how to write the perfect handover prompt

**What this skill is.** A fixed method for writing a handover prompt (an `.md` file) that another Claude session, usually Claude Code, can pick up and finish without asking questions. Use it for any project: an app, a data pipeline, an internal tool, research, a business plan, an operations task.

**When to use it.** Only when work is being **passed to another Claude session or agent to carry out**: "hand this over", "write the handover", "build a prompt for Claude Code to do X", "give me the plan as an md file for the next session".

**When NOT to use it.**
- Prompts for other AI tools (ChatGPT, image or video generators) or a one-off prompt the owner will paste somewhere.
- A plan the owner just wants to read or discuss in this chat ("what's the plan for Vessla?", "plan my trip").
- Emails, messages, docs, or anything not addressed to another Claude session.
- When this session will keep doing the work itself.
If it's unclear whether the work is leaving this session, ask one short question before using the skill. Follow **Part 1 (the method)**, write the handover in the shape of **Part 2 (the template)**, design the agents with **Part 3**, check it with **Part 4**, and deliver it as an `.md` file.

**Keeping every environment on the newest version (required on every change).** The master copy is the owner's account skill in claude.ai. Each of the owner's repos also holds a copy that its Claude Code environment uses: `.claude/skills/handover-prompt-builder/SKILL.md` (in `nfm-work-skills` it sits at `handover-prompt-builder/SKILL.md`). Every copy must always match the master.
- **Whenever any session changes this skill**, that same session finishes the job before it stops: as soon as the owner saves the change, it writes the full new SKILL.md into every copy, commits only that file straight to `main` with a message naming the change, and pushes. No PRs and no waiting: the change must be live everywhere by the end of the session.
- **Which repos:** every repo from `list_repos` that has a copy, plus any new repo the owner builds apps in (add a copy there too). Check the list each time; don't rely on a remembered one.
- **Done only when every copy matches.** List each repo as updated, already current, or failed with the reason (e.g. no push access). Tell the owner about any failure; never report the job as finished while a copy is behind.
- **Before using this skill in a repo,** compare the repo copy with the account skill. If the repo copy is behind, update it first (same steps), then carry on.

**Every handover built with this skill has the same shape**, so whoever receives it always knows where to find the goal, the scope, the current state, the plan, the agents, the rules and the finish line.

---

## Part 1. The method (do these in order)

### Step 0. Pick the size first
Size decides how much of this skill to use. Default to the smallest that fits; every extra section and agent costs the receiving session tokens and context.

| Size | Looks like | What the handover gets |
|---|---|---|
| **S** | One file area or task, a few hours | Start-here box, sections 1, 3, 7, 8, 9, 11. No agent chart: one line saying "do it yourself, then one fresh agent checks it". Aim for 1–2 pages. |
| **M** | Several pieces, one workstream, a day or two | Full template. Light team: Lead + 1–3 workers + Verifier. No Heads. |
| **L** | Several workstreams, parallel builds, days+ | Full template and the full Part 3 agent structure. |

Write the size at the top of the handover with one line of reason.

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
- **No access to the real system?** (e.g. writing from chat without the repo): don't write remembered state as fact. Mark it `UNCHECKED`, and make "check the real state and report differences" the receiving session's first move.

### Step 4. Research the facts that can change
Anything about the world *now* (dates, prices, rules, versions, who runs what, what competitors do) gets looked up, even if it feels familiar.
- Put the **date you checked** next to time-sensitive facts.
- Give a **source link** for every fact you include.
- Where sources **disagree**, show both and say which one to trust (official source over aggregators) or that it must be confirmed.
- **Default: research up front, so the receiving session can build.** The owner wants the next session to spend its effort on building, not researching. Do the research now and put it in the **Research pack** (template section 12). Leave research to the receiving session only when it truly can't be done here (needs repo access, private accounts, or is too large), and then say exactly what's missing and why.

**New idea (nothing built yet): the Research pack must cover, as far as it applies:**
- **The problem and who it's for:** the user, the job they're trying to do, how they do it today.
- **What already exists:** competitors or similar products, what they do well, gaps the idea fills, prices if relevant. Facts only, no copied text or designs.
- **Tech choices, decided:** stack, libraries, hosting, database, auth, with one line of reason each. Prefer what the owner already uses (check memory / past chats). Note versions, checked on <date>.
- **External services and data:** every API, data source, map or feed the build needs: what it gives, cost / free tier, limits, sign-up needed, docs link. Flag anything that needs the owner to create an account or pay.
- **Rules and limits:** legal, licensing, privacy, platform rules (app stores, data use) that affect the build.
- **MVP scope:** the smallest version worth building, as screens / features, and what waits for later.
- **Open questions:** only what genuinely can't be settled without the owner, each with a recommended answer.

Aim: the receiving session reads the pack, checks the few `confirm` items, and starts building. Keep it to facts and decisions, not essays.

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
Use Part 3, scaled to the size from Step 0. **S**: no team, just one independent check. **M**: Lead + a few workers + Verifier, each with a job card. **L**: full structure, with a **head agent per workstream**, a **Lead** that reviews the heads, and an **independent Verifier**. Never add agents just to fill the template.

### Step 7b. Decide whether it needs more than one session
If the work won't fit in one session's context (usually size L, or anything with several big workstreams or long data/research runs), split it into **sessions** and add template section 13. Each session gets one goal and a clear end condition. The plan file plus a `SESSION-STATE.md` in the repo must be enough for a fresh session to continue; never rely on chat history. At each end condition the session commits, updates `SESSION-STATE.md` (including the exact start prompt for the next session), tells the owner in 3–5 lines, then **starts the next session itself if the environment allows it** (e.g. a `claude` command it may run); if it can't, it says so and gives the owner the start prompt as one line to paste. Workstreams that touch different files may run as parallel sessions. Size S and most M plans stay one session; say so in one line.

### Step 7c. Pick the model and effort for every session and agent
Before any work starts, the handover says which model and effort level each session and each agent runs on. The aim: use Opus where it changes the result, and nowhere else. The receiving session reads this first and only then starts working.

**Allowed:** Opus, Sonnet, Haiku (latest versions; 5.5 as of Dec 2026). Effort: **low, medium or high only**. **Never Fable. Never above high** (no xhigh, no max).

**Decide per session and per job card. Ask four questions:**
1. **Judgment:** does it make design calls, resolve ambiguity, or decide what "right" looks like?
2. **Cost of a mistake:** does it touch shared foundations, production data, money, migrations, auth/security, or anything hard to undo?
3. **Reasoning depth:** must it hold many files or systems in mind at once, or find a cause nobody knows yet?
4. **Spec:** is the job clearly written, with a known pattern and an output someone can check?

| Pick | When | Typical jobs |
|---|---|---|
| **Opus, high** | Yes to 2, plus yes to 1 or 3 | Phase 0 / foundation changes, schema migrations, money, auth or security logic, debugging with an unknown cause, Lead of an L plan |
| **Opus, medium** | Yes to 1 or 3, stakes moderate | Designing a new feature's structure, Lead reviewing Heads, Verifier on high-stakes work |
| **Sonnet, high** | Clear goal, but tricky | External API integrations, data pipelines with edge cases, a bounded but stubborn bug, Lead of an M plan that is mostly building |
| **Sonnet, medium** | Default for building to a clear spec | Screens, endpoints, tests, per-topic research, docs, Workstream Heads, most Verifiers |
| **Sonnet, low** | Small, low-risk, follows a pattern already in the code | Copying an existing screen or endpoint pattern, small text or config changes |
| **Haiku, medium** | Mechanical, needs some care | Scout (read-only mapping), extracting data into a fixed format, running tests/QA and reporting |
| **Haiku, low** | Pure mechanics | Renames, formatting, moving files, simple lookups, bulk copies of data in a known shape |

**Rules for choosing:**
- **Be realistic, not cheap.** If a piece needs Opus high, give it Opus high. A cheap model that gets it wrong costs more in rework than it saved.
- **The model is the big saving; effort is the smaller one.** Effort changes how much the model thinks per step. Low effort on a hard job causes mistakes, so use low only where the steps are spelled out.
- **The main session costs the most**, because it carries the longest context. Don't run a whole session on Opus because one step needs it: give that step to an Opus agent, or put it in its own session.
- **Agents inherit the session's model unless told otherwise.** The Lead passes the model and effort from each job card every time it starts an agent (the Agent tool's `model` and `effort`). If it doesn't, every Scout and worker quietly runs on the session's model.
- **Verifiers:** on judgment-heavy work, never weaker than the agent they check. On mechanical work, Sonnet medium is enough.
- **Escalate, don't loop.** If an agent fails its "done when" twice, or says it's stuck, the Lead reruns that card one step up (raise effort first, then Haiku→Sonnet→Opus) and notes it in STATUS.md. Never drop a level mid-task to save tokens.
- **Sessions (Step 7b):** group work of similar difficulty so whole sessions can run on Sonnet. Don't split tightly linked work just to switch models; the lost context costs more than it saves.
- **A session can't pick its own model.** The owner (or the command that starts it) sets it. So the Start-here box, the reply, and every session start prompt say which model and effort to start on. If a session finds it's running on something else, it says so in its first message before working.
- **Size S:** one line: "Run on <model>, <effort>, because <reason>."

Write the result into the Start-here box, the job cards, the session table, and section 14 (Model plan).

### Step 8. Ask only what you must
Ask the owner a question **only** when a wrong guess would be expensive and the request genuinely allows two readings. Otherwise make the call, write it into the handover as a decision, and move on. Never ask about something the code, the chats or the memory already answer.

### Step 9. Write the handover
Follow the Part 2 template exactly, in plain words (Part 5).

### Step 10. Check it, then deliver
- Run the Part 4 checklist. Fix anything that fails.
- Save as an `.md` file whose name says what the plan is, with **no number**: `<project>-<what-the-plan-is>.md` in lowercase with hyphens (e.g. `ski-app-five-new-areas.md`, `vessla-invoice-sync.md`). Refer to earlier handovers by what they are ("the marketing plan"), not by number.
- Send the file. In the reply: 3–6 lines on what's in it, the choices you made, anything the owner must confirm, and **which model and effort to open the first session on** (the owner sets this before pasting the prompt). Don't repeat the file's content.

### Step 11. When the owner asks for changes
Edit the same file (don't start a new one), keep it consistent everywhere the change touches (tables, order of work, first moves, agent cards), and send it again with a one-line note of what changed.

---

## Part 2. The handover template

Copy this structure. Keep the section numbers and headings so every handover looks the same. For size M and L, delete a section only if it truly doesn't apply, and say "n/a" rather than leaving the reader to wonder. For size S, use only the sections Step 0 lists and skip the rest without "n/a" lines.

```markdown
# <Phase name>: <one-line goal>

Read <README / earlier handover files> first. This file plans <what>.
Plan written <date>, from <repo @ commit / system state it's based on>.
Size: <S / M / L> — <one-line reason>.

> **Start here**
> - Goal: <one sentence>
> - First 3 moves: <1>, <2>, <3>
> - Done when: <one testable sentence>
> - Start this session on: <Opus / Sonnet / Haiku>, <low / medium / high> effort (full model plan: section 14)
> - Ask the owner before: spending, publishing, contacting outside people, deleting data, changing scope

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
Research: already done, see section 12. Only research still left: <what, where, why it couldn't be done up front>.

## 7. Rules
- Carried over from earlier work (rules the owner has set)
- Never do: <legal, copyright, data, safety limits>
- Ask the owner first: spending money, publishing / submitting, sending
  anything to outside people, deleting or overwriting data, changing scope
- How the owner wants updates: <e.g. short, plain, screenshots>
- Git: branches + PRs, never push to main without review
- Standing rules live in the repo's `CLAUDE.md`; point to it rather than copying it. If a rule here should become standing, say so.
- Never put secrets (API keys, passwords, tokens) in this file; say where they are kept.

## 8. Definition of done (whole phase)
Bullet list; every bullet testable.

## 9. First moves
Numbered, 4–6 steps, starting with "pull latest and confirm nothing changed
since <commit/state>".

## 10. Agents and sub-agents
(Part 3 of this skill: chain of command, team table, rules for every
agent, one job card per agent, the order with agents, the review trail.
Size S: one line only.)

## 11. Handback (when you finish or stop)
Write `<same name as this file>-handback.md` next to this file:
- What was done (with commit / PR links)
- What's left, and why
- Decisions made along the way, and anything the owner must confirm
- What differed from this plan's "current state"
The next handover starts from this file.

## 12. Research pack (done before handover)
Everything researched so the receiving session can build without starting over.
For a new idea, cover the headings in Part 1, Step 4. For existing projects,
include only what this phase needs.
| Topic | Finding / decision | Source | Checked on | Confirm? |
|---|---|---|---|---|
Then short notes per topic where a table isn't enough.

## 13. Sessions (only when one session isn't enough)
| Session | Goal | Model | Effort | Ends when |
|---|---|---|---|---|
- `SESSION-STATE.md`: current session, branches/commits, done/left/blocked, decisions, running workers, any escalated models, next start prompt (with its model and effort)
- The session switch: commit → update SESSION-STATE → short update to the owner → start the next session automatically if possible, else give the one-line start prompt → stop
- Start prompt: "[Start on <model>, <effort> effort.] Continue <plan>. Read <plan file> and SESSION-STATE.md. You are Session N. Confirm state and that you're on the model in section 14, do only Session N's work, finish with the session switch."

## 14. Model plan (read before any work starts)
| Session / agent | Model | Effort | Why (one line) |
|---|---|---|---|
- Allowed: Opus, Sonnet, Haiku. Effort: low, medium or high only. Never Fable, never above high.
- The Lead passes `model` and `effort` exactly as listed every time it starts an agent; agents otherwise inherit the session's model.
- Anything not listed: Sonnet, medium. Use Opus only if it touches shared foundations, money, production data or security.
- Escalation: fails its "done when" twice or is stuck → one step up (effort first, then model), noted in STATUS.md. Never step down mid-task.
- First message of each session: confirm it is on the model and effort listed here; if not, tell the owner before working.
```

---

## Part 3. The agent team

### 3.1 The standard roles
Pick only the roles the work needs, scaled to size (Step 0). Size L uses most of them; size M rarely needs Heads, Scout or QA as separate agents.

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
- **Model / effort:** <Opus / Sonnet / Haiku>, <low / medium / high>. <one-line reason>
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
- **Team table:** ID, agent, type, model, effort, how many, runs when, writes code or not.
- **The order, with agents:** numbered steps showing who runs when and who signs off (Head signs off → Verifier → fixes → QA → Lead reviews the Head's work → merge → update to the owner).
- **Leave a trail for later review:** everything decided goes into the repo or shared files, not only chat: research files, `NOTES.md` (sources, decisions, gaps), each Head's `STATUS.md` (what passed, what was sent back and why), each Verifier's `VERIFY.md`, one PR per workstream linking them. Commit as you go. The work will be reviewed later by someone who wasn't there.

### 3.7 Small and medium tasks
- **S:** no team. The receiving session does the work, then starts one fresh agent to check it. State the model and effort for both.
- **M:** Lead + 1–3 workers + one Verifier, each with a short job card. No Heads, no chain-of-command chart.
- Don't invent agents to fill the template, but always keep an independent check.

---

## Part 4. Quality checklist (run before delivering)

**Request**
- [ ] The request is quoted word for word.
- [ ] Every explicit demand in it maps to a concrete part of the plan.
- [ ] Every choice left to me is made, and the reason is written down.

**Facts**
- [ ] The current state was checked in the real system, with the commit/date it's based on.
- [ ] Every time-sensitive fact has a check date and a source; conflicts are shown.
- [ ] The research needed to build is done and in the Research pack; anything left to the receiving session says why it couldn't be done up front.
- [ ] For a new idea: problem, existing products, tech choices, services/APIs (cost, limits, sign-ups), rules, MVP scope and open questions are all covered.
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

**Models**
- [ ] Every session and every agent has a model and effort, with a one-line reason.
- [ ] No Fable anywhere; no effort above high.
- [ ] Opus is used only where judgment, stakes or reasoning depth call for it, and is used wherever they do.
- [ ] The Start-here box and every session start prompt say which model and effort to start on.
- [ ] The Lead is told to pass model and effort on every agent it starts, plus the escalation rule.

**Consistency and readability**
- [ ] Tables, order of work, first moves and agent cards all agree with each other.
- [ ] A new session could start work from this file alone, with no questions.
- [ ] Plain words, short sentences, no filler (Part 5).

**Size and safety**
- [ ] Size is stated, and the file isn't heavier than that size needs.
- [ ] The Start-here box is filled in.
- [ ] Section 11 (handback) is included.
- [ ] If the work is too big for one session, section 13 splits it into sessions with end conditions, a SESSION-STATE file and the session switch.
- [ ] The file name says what the plan is and has no number.
- [ ] Anything not checked in the real system is marked `UNCHECKED`.
- [ ] No secrets in the file.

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