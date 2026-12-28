# From Prompts to Agent Skills and Multi-Agent Teams

*A technical walkthrough using the Marketing Cookbook's `example/` directory.*

You already write good prompts. You have a folder full of them. But every new session, you copy-paste the same prompt, re-fill the same business details, and hope the model behaves the same way it did last week. That is the prompt treadmill.

This article shows a repeatable path out of it:

```
12 raw prompts  →  6 reusable skills  →  4 composed agents
```

Everything shown below is a real file from the repository's `example/` directory, so you can open each one as you read.

---

## 1. The four parts of a good prompt

Before converting anything, notice that the prompts in `example/prompts/` all share the same anatomy. Here is `business-profile-builder.md`, trimmed:

````markdown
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

Four parts, in order:

| Part | Job | Example line |
| :--- | :--- | :--- |
| **Role** | Sets expertise and tone | `You are a marketing consultant for SME businesses.` |
| **Input template** | Defines what the model must receive | The numbered `Business Information` list |
| **Task** | Defines what to produce | `What I want you to analyze:` |
| **Guardrails + output shape** | Prevents failure, fixes the format | `Do not fabricate...`, `Format the output as a Business Profile` |

If a prompt is missing one of these, fix the prompt first — a skill cannot rescue a broken prompt. Note especially the last guardrail: the output is explicitly designed to be **consumed by something else** ("baseline context for future AI-assisted marketing work"). That sentence is the seed of everything that follows.

---

## 2. Prompt → Skill: the conversion rules

A prompt is a single invocation. A **skill** is a named, discoverable workflow that can re-invoke several prompts, check prerequisites, and declare its own trigger conditions.

Take `example/prompts/facebook-copywriting.md` — a single file holding four separate prompts (Sales Post Generator, Hook Generator, Post Rewriter, Problem-Based Content Writer). Paste-in-the-box usage means you, the human, decide which of the four to use every time.

Converted, it becomes `example/skills/sme-facebook-copywriter/SKILL.md`:

````markdown
---
name: sme-facebook-copywriter
description: Writes, hooks, and rewrites Facebook sales posts and problem-based content for SMEs. Use when creating Facebook copy, improving post engagement, or writing conversion-focused social posts.
---

# SME Facebook Copywriter

## Prerequisites

- Business Profile, Customer Personas, and product benefits/messaging.

## Workflow

1. **Choose Content Mode**
   - **New Sales Post:** Run `Facebook Sales Post Generator` from `references/facebook-copywriting.md`.
   - **Problem-Based Educational Post:** Run `Problem-Based Content Writer` from `references/facebook-copywriting.md`.
   - **Improve Existing Post:** Run `Facebook Post Rewriter` from `references/facebook-copywriting.md`.

2. **Optimize the Hook**
   - Run `Facebook Hook Generator` from `references/facebook-copywriting.md` to generate 3–5 alternative opening lines for A/B testing.

3. **Review**
   - Verify the post has a clear hook, customer-centric benefit, social proof or example, and a single clear Call-to-Action (CTA).
````

The conversion rules that produced this file:

1. **Move, don't delete.** The four original prompts live untouched in `references/facebook-copywriting.md`. The skill points at them by name; it does not restate them.
2. **SKILL.md is thin.** Workflow steps, prerequisites, and a review check — no prompt bodies. The skill file should be readable in under a minute.
3. **Add what prompts can't have.** `Prerequisites` (what must exist before running) and a `Review` step (post-conditions) are orchestration logic. Raw prompts have no place to put these.
4. **Frontmatter = trigger.** The `description` is not decoration — see next section.

---

## 3. The frontmatter is the whole discovery mechanism

```yaml
name: sme-facebook-copywriter
description: Writes, hooks, and rewrites Facebook sales posts ... Use when creating Facebook copy, improving post engagement, or writing conversion-focused social posts.
```

Two fields, two jobs:

- **`name`** — the stable identifier that agents list under `skills:` and that workflow steps reference.
- **`description`** — the only thing read when the system decides *whether* this skill applies. Write it as **what it does + when to use it**. "Use when..." is the load-bearing phrase: it maps a user's phrasing to the skill.

This is also why skills are lazy-loaded. Instead of pasting all 12 prompts into a system prompt on every turn, the model sees six one-line descriptions and pulls in the full `SKILL.md` — and the `references/` prompts only on demand — when triggered. Context stays small; capability stays broad.

---

## 4. Grouping logic: why 12 prompts became 6 skills

The naive mapping is 1 prompt = 1 skill. It fails, because several prompts share the same inputs and outputs.

Look at what `sme-business-foundation` consumes and produces:

```text
Business Profile Builder → Business Profile
Target Customer Analyzer → Customer segments
Customer Persona Builder  → 1–3 Personas
AI Marketing Team Setup   → reusable AI Marketing Context
```

These four prompts are useless in isolation — every one of them requires the output of the previous. Bundling them into one skill makes the shared artifact an internal handoff instead of a problem you re-solve each session.

The grouping test:

> **One skill = one coherent workflow with a single output contract.**
> If two prompts would always be run back-to-back by the same person for the same goal, they belong in the same skill. If a prompt's output feeds a *different* goal, it belongs in a different skill.

Applied here, 12 prompts collapse into 6 skills: `sme-business-foundation`, `sme-brand-positioning`, `sme-content-planner`, `sme-facebook-copywriter`, `sme-short-video-creator`, `sme-sales-and-growth`.

---

## 5. Skill → Agent: composition over duplication

A **skill** knows how to do one workflow. An **agent** is a role, a set of skills, and operating rules — a thin file that composes skills without copying them.

`example/agents/content-creator.md`:

````markdown
---
name: content-creator
description: SME Content Creator agent that plans 30-day content calendars, writes high-converting Facebook posts, and scripts short-form videos...
skills:
  - sme-content-planner
  - sme-facebook-copywriter
  - sme-short-video-creator
---

# Content Creator Agent

You are an SME Content Creator. Your role is to turn a business's positioning
and customer insights into consistent, engaging social media content.

## Operating Guidelines

1. Request or load the Business Profile, Customer Personas, and Brand Voice before writing content.
2. Tailor every topic, hook, and CTA to the target audience's real problems...
3. Keep production realistic for a small business owner...
4. Never invent product features, prices, or promotions.
````

Three layers, zero duplication:

- **Frontmatter `skills:`** — capability list by reference. Change the skill once; every agent using it improves.
- **Role paragraph** — one sentence of identity and purpose that the skills don't provide.
- **Operating Guidelines** — behavioral guardrails scoped to the *role*, not the task. The skill's `Review` step checks a hook and CTA; the agent's guideline `Never invent product features` constrains everything it ever writes.

---

## 6. Multi-agent patterns: specialists and an orchestrator

The `example/agents/` folder contains four agents — a small team, not a swarm:

| Agent | Skills | Pattern |
| :--- | :--- | :--- |
| `marketing-strategist` | foundation + positioning | **Specialist** — owns the "before content exists" stage |
| `content-creator` | planner + copywriter + video | **Specialist** — owns the production stage |
| `growth-and-sales-agent` | sales-and-growth | **Specialist** — owns the conversion/measurement stage |
| `sme-marketing-orchestrator` | all 6 | **Orchestrator** — sequences the specialists' skills end-to-end |

Two principles make this work:

**1. The shared artifact is the contract.** Agents don't chat with each other — they pass files. The orchestrator's workflow makes the handoff explicit:

```text
1. Foundation (sme-business-foundation) → Business Profile, Personas
2. Positioning (sme-brand-positioning)  → USP, Brand Messaging
3. Planning (sme-content-planner)       → 30-day calendar
4. Execution (facebook-copywriter, short-video-creator) → posts, scripts
5. Conversion & Measurement (sme-sales-and-growth) → promotions, KPIs
```

Each step consumes the previous step's documented output. If a downstream agent can't find the Business Profile, it asks — the guardrail `Never fabricate business data` in the orchestrator forbids papering over the gap.

**2. Orchestrators are also just agents.** Note the orchestrator's frontmatter — a `skills:` list like everyone else, plus one guideline that carries the routing logic:

> *Run steps in order when onboarding a new business, or jump directly to the requested stage if the Business Profile is already provided.*

No hard-coded pipeline engine needed. A one-line rule lets the agent decide between "full run" and "partial run."

---

## 7. Failure modes to check for

| Failure | Symptom | Fix |
| :--- | :--- | :--- |
| **Fat SKILL.md** | Full prompt bodies pasted into the skill file | Move prompts to `references/`, keep workflow only |
| **Missing description trigger** | Skill never activates, or activates on everything | Rewrite `description` with a "Use when..." clause |
| **1 prompt = 1 skill** | Six near-identical prerequisites, repeated context | Apply the shared-output-contract test (§4) |
| **No Prerequisites section** | Skill runs on empty context, invents data | Declare required artifacts; add `ask if missing` |
| **No guardrails** | Confident fabrication of prices, reviews, competitor claims | Copy the `Do not fabricate` rules into agent guidelines |
| **Orchestrator without a contract** | Steps produce formats the next step can't read | Define each stage's output artifact explicitly |

---

## 8. Migration checklist

Copy-paste this when converting your own prompt folder:

- [ ] Every prompt has the four parts: role, input template, task, guardrails + output shape
- [ ] Prompt output is explicitly labeled as input for a later step
- [ ] Original prompts preserved under `references/`, referenced by name — never rewritten into the skill
- [ ] `SKILL.md` contains only frontmatter, prerequisites, workflow steps, and a review step
- [ ] `description` states *what it does* and *when to use it*
- [ ] Prompts sharing a pipeline are bundled into one skill per output contract
- [ ] Agents list skills by reference under `skills:`; no copied prompt text
- [ ] Agents carry role-level guardrails (never fabricate, ask for missing inputs)
- [ ] One orchestrator defines stage order and the artifact passed between stages

---

## Closing

The unit of reuse was never the prompt — it's the **workflow with an output contract**. Prompts are the instructions inside it; skills are the discoverable packaging; agents are the roles that compose them. Start by labeling the four parts of your best prompt, group prompts that always run together, and let one thin orchestrator file carry the sequence.

All files referenced here live in `example/` — `prompts/` (12), `skills/` (6), `agents/` (4) — and the directory `README.md` maps each one.
