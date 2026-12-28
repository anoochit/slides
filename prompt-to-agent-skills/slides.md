---
theme: default
title: From Prompts to Agent Skills and Multi-Agent Teams
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
---

# From Prompts to Agent Skills and Multi-Agent Teams

A technical walkthrough using the Marketing Cookbook's `example/` directory

<div class="pt-12">
  <span class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press <kbd>Space</kbd> to start →
  </span>
</div>

<!--
Opening: the talk is about a repeatable conversion path, all examples are real files in example/.
-->

---
layout: two-cols
---

# The prompt treadmill

You write good prompts. You have a folder full of them. But every new session:

- Copy-paste the same prompt
- Re-fill the same business details
- Hope the model behaves like last week

::right::

<div class="ml-8 mt-12">

```text
session 1:  paste prompt → 🤷
session 2:  paste prompt → 🤷
session 3:  paste prompt → 🤷
...
```

**The human is the orchestrator.**

Every run starts from zero. Nothing compounds.

</div>

<!--
The problem: reuse lives in your clipboard, not in the system.
-->

---

# The path out

<br>

```text {lines:true}
12 raw prompts   →   6 reusable skills   →   4 composed agents
     example/prompts/      example/skills/        example/agents/
```

<br>

- **Prompts** — instructions for a single invocation
- **Skills** — named, discoverable workflows that re-invoke prompts
- **Agents** — roles that compose skills with guardrails

Every file shown today is a real file in `example/` — open each one as we go.

---

# 1 · The four parts of a good prompt

````markdown {lines:1-4|6-16|18-27|29-36|all}
## Business Profile Builder

```text
You are a marketing consultant for SME businesses.

My Business Information:
1. Business Name: [Business Name]
2. Business Category: [Product/Service Category]
...
11. Business Goals: [Goals]

What I want you to analyze:
1. Summarize the business overview
2. Analyze the target customer segments
...
7. Identify important missing information that should be gathered

Requirements:
- Do not fabricate business information.
- If information is insufficient, ask follow-up questions.
- Separate facts from assumptions.
...

Format the output as a Business Profile
so it can be used as baseline context
for future AI-assisted marketing work.
```
````

<!--
Click through: role → input template → task → guardrails + output shape.
-->

---

# The four parts, in order

| Part | Job | Example line |
| :--- | :--- | :--- |
| **Role** | Sets expertise and tone | `You are a marketing consultant for SME businesses.` |
| **Input template** | Defines what the model must receive | The numbered `Business Information` list |
| **Task** | Defines what to produce | `What I want you to analyze:` |
| **Guardrails + output shape** | Prevents failure, fixes the format | `Do not fabricate...`, `Format the output as...` |

<br>

> ⚠️ Missing one? **Fix the prompt first** — a skill cannot rescue a broken prompt.

The last guardrail is the seed of everything: the output is explicitly designed to be **consumed by something else** — *"baseline context for future AI-assisted marketing work."*

---

# 2 · Prompt → Skill: the conversion rules

**Before** — `example/prompts/facebook-copywriting.md`: one file, four prompts

```text
Facebook Sales Post Generator · Facebook Hook Generator
Facebook Post Rewriter · Problem-Based Content Writer
```

Paste-in-the-box means *you* decide which of the four to use — every time.

<br>

**After** — `example/skills/sme-facebook-copywriter/SKILL.md`

```markdown
---
name: sme-facebook-copywriter
description: Writes, hooks, and rewrites Facebook sales posts... Use when creating Facebook copy...
---
```

---

# Conversion rules

<br>

1. **Move, don't delete.** The four original prompts live untouched in `references/facebook-copywriting.md`. The skill points at them *by name*.
2. **SKILL.md is thin.** Workflow steps, prerequisites, a review check — no prompt bodies. Readable in under a minute.
3. **Add what prompts can't have.** `Prerequisites` (before) and `Review` (after) are orchestration logic — raw prompts have nowhere to put them.
4. **Frontmatter = trigger.** The `description` is not decoration.

---

# The skill in full

```markdown {lines:7-10|12-21|23-25|all}
# SME Facebook Copywriter

## Prerequisites

- Business Profile, Customer Personas, and product benefits/messaging.

## Workflow

1. **Choose Content Mode**
   - **New Sales Post:** Run `Facebook Sales Post Generator` from `references/facebook-copywriting.md`.
   - **Problem-Based Educational Post:** Run `Problem-Based Content Writer`...
   - **Improve Existing Post:** Run `Facebook Post Rewriter`...

2. **Optimize the Hook**
   - Run `Facebook Hook Generator`... for A/B testing.

3. **Review**
   - Verify the post has a clear hook, customer-centric benefit,
     social proof or example, and a single clear CTA.
```

<!-- Prerequisites, workflow, post-condition review — none of this exists in a raw prompt. -->

---

# 3 · The frontmatter is the discovery mechanism

```yaml
name: sme-facebook-copywriter
description: Writes, hooks, and rewrites Facebook sales posts ...
             Use when creating Facebook copy, improving post engagement,
             or writing conversion-focused social posts.
```

<br>

- **`name`** — stable identifier: agents list it under `skills:`, workflow steps reference it
- **`description`** — the *only* thing read when deciding whether this skill applies

Write it as **what it does + when to use it**. *"Use when..."* is the load-bearing phrase — it maps a user's phrasing to the skill.

---

# Lazy-loading: why skills, not one big system prompt

```text {lines:true}
Instead of:  12 prompts stuffed into the system prompt, every turn

The model sees:  6 one-line descriptions
                      ↓ triggered?
                 full SKILL.md
                      ↓ needs detail?
                 references/ prompts  (on demand only)
```

<br>

Context stays small. Capability stays broad. Nothing loads until it earns its place.

---

# 4 · Why 12 prompts became 6 skills

The naive mapping — **1 prompt = 1 skill** — fails. These four prompts share one pipeline:

```text
Business Profile Builder → Business Profile
Target Customer Analyzer → Customer segments
Customer Persona Builder  → 1–3 Personas
AI Marketing Team Setup   → reusable AI Marketing Context
```

Useless in isolation: each requires the previous one's output.

---

# The grouping test

<br>

> ### One skill = one coherent workflow with a single output contract.

<br>

- Two prompts always run **back-to-back for the same goal** → same skill
- A prompt's output feeds a **different goal** → different skill

<br>

Applied: 12 prompts → 6 skills

```text {lines:true}
sme-business-foundation · sme-brand-positioning · sme-content-planner
sme-facebook-copywriter  · sme-short-video-creator · sme-sales-and-growth
```

---

# 5 · Skill → Agent: composition over duplication

A **skill** knows one workflow. An **agent** = role + skills + operating rules — a thin file that composes without copying.

```yaml {lines:4-8}
name: content-creator
description: SME Content Creator agent that plans 30-day content calendars,
  writes high-converting Facebook posts, and scripts short-form videos...
skills:
  - sme-content-planner
  - sme-facebook-copywriter
  - sme-short-video-creator
```

Capability list **by reference** — change the skill once, every agent using it improves.

---

# Three layers, zero duplication

<br>

- **Frontmatter `skills:`** — capability by reference, never copied text
- **Role paragraph** — one sentence of identity the skills don't provide
- **Operating Guidelines** — guardrails scoped to the *role*, not the task

<br>

```markdown {lines:4}
## Operating Guidelines
1. Request or load the Business Profile, Customer Personas, and Brand Voice...
...
4. Never invent product features, prices, or promotions.
```

The skill's `Review` checks a hook and CTA. The agent's rule constrains **everything it ever writes**.

---

# 6 · Multi-agent: a small team, not a swarm

| Agent | Skills | Pattern |
| :--- | :--- | :--- |
| `marketing-strategist` | foundation + positioning | **Specialist** — before content exists |
| `content-creator` | planner + copywriter + video | **Specialist** — production |
| `growth-and-sales-agent` | sales-and-growth | **Specialist** — conversion & measurement |
| `sme-marketing-orchestrator` | all 6 | **Orchestrator** — end-to-end sequencing |

---

# Principle 1 · The shared artifact is the contract

Agents don't chat — they **pass files**:

```text {lines:true}
1. Foundation  (sme-business-foundation)        → Business Profile, Personas
2. Positioning (sme-brand-positioning)         → USP, Brand Messaging
3. Planning    (sme-content-planner)           → 30-day calendar
4. Execution   (facebook-copywriter, video)    → posts, scripts
5. Conversion  (sme-sales-and-growth)          → promotions, KPIs
```

Each step consumes the previous step's documented output.

Can't find the Business Profile? **Ask.** The guardrail `Never fabricate business data` forbids papering over the gap.

---

# Principle 2 · Orchestrators are just agents

No pipeline engine. The orchestrator's frontmatter is a `skills:` list like everyone else — plus **one guideline** carrying all routing logic:

<br>

> *Run steps in order when onboarding a new business, or jump directly to the requested stage if the Business Profile is already provided.*

<br>

One line lets the agent decide: **full run** or **partial run**.

---

# 7 · Failure modes

| Failure | Symptom | Fix |
| :--- | :--- | :--- |
| Fat SKILL.md | Prompt bodies pasted into the skill | Prompts → `references/`, keep workflow only |
| Missing trigger | Skill never activates — or always | Rewrite `description` with "Use when..." |
| 1 prompt = 1 skill | Repeated prerequisites everywhere | Apply the output-contract test |
| No Prerequisites | Skill runs empty, invents data | Declare artifacts; `ask if missing` |
| No guardrails | Fabricated prices, reviews, claims | `Do not fabricate` → agent guidelines |
| Orchestrator w/o contract | Step N+1 can't read step N's output | Define each stage's artifact |

---

# 8 · Migration checklist

- Every prompt has: role · input template · task · guardrails + output shape
- Output explicitly labeled as input for a later step
- Original prompts preserved under `references/`, referenced by name
- `SKILL.md` = frontmatter + prerequisites + workflow + review
- `description` states *what it does* and *when to use it*
- Prompts sharing a pipeline → one skill per output contract
- Agents list skills by reference — no copied prompt text
- Agents carry role-level guardrails
- One orchestrator defines stage order + handed artifact

---

# Closing

<br>

> The unit of reuse was never the prompt —
> it's the **workflow with an output contract**.

<br>

- **Prompts** — the instructions inside it
- **Skills** — the discoverable packaging
- **Agents** — the roles that compose them

<br>

Start: label the four parts of your best prompt → group prompts that always run together → let one thin orchestrator file carry the sequence.

---
layout: center
class: text-center
---

# Thank you

All files live in `example/` — `prompts/` (12) · `skills/` (6) · `agents/` (4)

The directory `README.md` maps each one.
