---
theme: seriph
colorSchema: light
title: Building Collaborative Agentic Workflows in Publishing
info: |
  ## Building Collaborative Agentic Workflows in Publishing
  Self-publishing lifecycle, AI-assisted authoring, and multi-agent orchestration on Google ADK.
author: Anuchit Chalothorn
fonts:
  sans:
    - Inter
    - Noto Sans Thai
  serif: Space Grotesk
  mono: JetBrains Mono
  weights: '400,500,600,700'
drawings:
  persist: false
transition: fade-out
mdc: true
duration: 20min
remoteAssets: true
layout: cover
class: dark-bookend bookend-left
---

<div class="bookend-eyebrow">Publishing × Agentic Workflows</div>

# Building Collaborative<br />Agentic Workflows in Publishing

<p class="bookend-subtitle">
Anuchit Chalothorn — Technology Consultant
</p>

<div class="bookend-bar"></div>

<!--
Welcome. Today we'll walk through how collaborative agentic workflows transform self-publishing — from the raw writing lifecycle to a full multi-agent publishing studio built on Google ADK.
-->

---

<div class="kicker">01 / About</div>

# About Me

<div class="grid grid-cols-2 gap-4 mt-5">
  <div v-click class="pdf-card-white flex items-start gap-4 !py-3.5 !px-5">
    <svg class="w-6 h-6 text-accent-blue shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Technology Consultant</h3>
      <p class="!m-0 !text-[0.82rem]">Self-employed</p>
    </div>
  </div>
  <div v-click class="pdf-card-white flex items-start gap-4 !py-3.5 !px-5">
    <svg class="w-6 h-6 text-accent-teal shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 7V3H2v18h20V7H12zM6 19H4v-2h2v2zm0-4H4v-2h2v2zm0-4H4V9h2v2zm0-4H4V5h2v2zm4 12H8v-2h2v2zm0-4H8v-2h2v2zm0-4H8V9h2v2zm0-4H8V5h2v2zm10 12h-8v-2h2v-2h-2v-2h2v-2h-2V9h8v10zm-2-8h-2v2h2v-2zm0 4h-2v2h2v-2z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Former Tech Lead</h3>
      <p class="!m-0 !text-[0.82rem]">IoT and Digital Innovation Institute, depa</p>
    </div>
  </div>
  <div v-click class="pdf-card-white flex items-start gap-4 !py-3.5 !px-5">
    <svg class="w-6 h-6 text-accent-blue shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9.4 16.6 4.8 12l4.6-4.6L8 6l-6 6 6 6 1.4-1.4zm5.2 0 4.6-4.6-4.6-4.6L16 6l6 6-6 6-1.4-1.4z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Former Senior Software Engineer</h3>
      <p class="!m-0 !text-[0.82rem]">SIPA — Lead Developer Suriyan &amp; Content writer ThaiOpenSource.org</p>
    </div>
  </div>
  <div v-click class="pdf-card-blue flex items-start gap-4 !py-3.5 !px-5">
    <svg class="w-6 h-6 text-accent-blue shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2 2 7l10 5 10-5-10-5zm0 9L4.5 7.5 2 8.75l10 5 10-5-2.5-1.25L12 11zm0 4L4.5 11.5 2 12.75l10 5 10-5-2.5-1.25L12 15z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Founder</h3>
      <p class="!m-0 !text-[0.82rem]">RedLine Software (merged with Trilex Labs)</p>
    </div>
  </div>
</div>

<!--
Four quick facts: independent tech consultant, former tech lead at depa's IoT institute, former senior engineer at SIPA leading Suriyan and ThaiOpenSource.org, and founder of RedLine Software.
-->

---

<div class="kicker">02 / Publishing</div>

# The Self-Publishing Lifecycle

<div class="grid grid-cols-5 gap-3 items-stretch mt-7">
  <div v-click class="pdf-card !p-3.5 flex flex-col">
    <div class="step-num">01</div>
    <h3 class="!text-[0.9rem]">Research &amp; Ideation</h3>
    <p class="!m-0 !text-[0.78rem]">Finding market gaps and planning content.</p>
  </div>
  <div v-click class="pdf-card !p-3.5 flex flex-col">
    <div class="step-num">02</div>
    <h3 class="!text-[0.9rem]">Drafting &amp; Outlining</h3>
    <p class="!m-0 !text-[0.78rem]">Structuring chapters and core ideas.</p>
  </div>
  <div v-click class="pdf-card !p-3.5 flex flex-col">
    <div class="step-num step-num-teal">03</div>
    <h3 class="!text-[0.9rem]">Writing &amp; Ghostwriting</h3>
    <p class="!m-0 !text-[0.78rem]">Translating concepts into rich prose.</p>
  </div>
  <div v-click class="pdf-card !p-3.5 flex flex-col">
    <div class="step-num">04</div>
    <h3 class="!text-[0.9rem]">Design &amp; Compilation</h3>
    <p class="!m-0 !text-[0.78rem]">Crafting layouts (e.g., EPUB, PDF).</p>
  </div>
  <div v-click class="pdf-card-blue !p-3.5 flex flex-col">
    <div class="step-num step-num-teal">05</div>
    <h3 class="!text-[0.9rem]">Distribution &amp; Marketing</h3>
    <p class="!m-0 !text-[0.78rem]">Reaching readers via paperback and eBook stores.</p>
  </div>
</div>

<!--
Every self-published author walks five stages: research, outlining, writing, design and compilation, then distribution and marketing. Each stage is a candidate for automation.
-->

---

<div class="kicker">02 / Publishing</div>

# What AI Can Do in Authoring

<div class="grid grid-cols-4 gap-4 mt-7">
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-blue mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M15.5 14h-.79l-.28-.27A6.471 6.471 0 0 0 16 9.5 6.5 6.5 0 1 0 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/>
    </svg>
    <h3 class="!m-0">Research</h3>
    <p class="!m-0 !text-[0.82rem]">Survey markets, competitors, and reader demand.</p>
  </div>
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-teal mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 17h-2v-2h2v2zm2.07-7.75-.9.92C13.45 12.9 13 13.5 13 15h-2v-.5c0-1.1.45-2.1 1.17-2.83l1.24-1.26c.37-.36.59-.86.59-1.41 0-1.1-.9-2-2-2s-2 .9-2 2H8c0-2.21 1.79-4 4-4s4 1.79 4 4c0 .88-.36 1.68-.93 2.25z"/>
    </svg>
    <h3 class="!m-0">Brainstorming</h3>
    <p class="!m-0 !text-[0.82rem]">Generate angles, titles, and structural ideas.</p>
  </div>
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-blue mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M3 17.25V21h3.75L17.81 9.94l-3.75-3.75L3 17.25zM20.71 7.04c.39-.39.39-1.02 0-1.41l-2.34-2.34a.9959.9959 0 0 0-1.41 0l-1.83 1.83 3.75 3.75 1.83-1.83z"/>
    </svg>
    <h3 class="!m-0">Drafting</h3>
    <p class="!m-0 !text-[0.82rem]">Produce first passes of chapters and sections.</p>
  </div>
  <div v-click class="pdf-card-blue flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-teal mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 4V1L8 5l4 4V6c3.31 0 6 2.69 6 6 0 1.01-.25 1.97-.7 2.8l1.46 1.46A7.93 7.93 0 0 0 20 12c0-4.42-3.58-8-8-8zm0 14c-3.31 0-6-2.69-6-6 0-1.01.25-1.97.7-2.8L5.24 7.74A7.93 7.93 0 0 0 4 12c0 4.42 3.58 8 8 8v3l4-4-4-4v3z"/>
    </svg>
    <h3 class="!m-0">Extend Your Plot</h3>
    <p class="!m-0 !text-[0.82rem]">Develop and enrich existing story threads.</p>
  </div>
</div>

<!--
AI shines at four authoring tasks: research, brainstorming, drafting, and extending an existing plot. Let's see it in action.
-->

---

<div class="kicker kicker-teal">03 / Case Study</div>

# “The Lavendear Project”

<div class="grid grid-cols-3 gap-5 mt-6">
  <div v-click class="pdf-card flex flex-col justify-between">
    <div>
      <div class="step-num">The Challenge</div>
      <h3 class="!text-[1rem] !mb-2 text-accent-blue">Polish a romance novel</h3>
      <p class="!m-0 !text-[0.84rem]">
        Writing and polishing an NC 18+ romance novel sourced from readAwrite — voice, pacing, and stylization all had to stay consistent.
      </p>
    </div>
  </div>
  <div v-click class="pdf-card flex flex-col justify-between">
    <div>
      <div class="step-num step-num-teal">The Solution</div>
      <h3 class="!text-[1rem] !mb-2 text-accent-teal">Automated rewriting workflows</h3>
      <p class="!m-0 !text-[0.84rem]">
        Leverage automated workflows for rewriting and polishing — humans steer, agents execute the repetitive passes.
      </p>
    </div>
  </div>
  <div v-click class="pdf-card-blue flex flex-col justify-between">
    <div>
      <div class="step-num">The Result</div>
      <h3 class="!text-[1rem] !mb-2 text-accent-blue">Fluent, stylized storytelling</h3>
      <p class="!m-0 !text-[0.84rem]">
        Fluent, engaging, and highly stylized storytelling produced collaboratively with AI.
      </p>
    </div>
  </div>
</div>

<!--
The Lavendear Project is our case study: a romance novel polished through automated rewrite workflows, produced collaboratively with AI. Here's a before-and-after.
-->

---

<div class="kicker kicker-teal">03 / Case Study · Before &amp; After</div>

# Plot → Generative AI

<div class="grid grid-cols-2 gap-5 mt-4">
  <div class="thai-panel">
    <span class="panel-label">Original Plot</span>
    <p>โนเอลตอบ "หิวมากเลย" แต่กระชับกอดให้แน่นขึ้นอีกนิด</p>
    <p>"เอ๊... หิวหรือไม่หิวคะ" แนนถามหยอก</p>
    <p>โนเอลตอบ "หิวแนนมากเลย"</p>
  </div>
  <div v-click class="thai-panel thai-panel-thai">
    <span class="panel-label">Generative AI Rewrite</span>
    <p>โนเอลกระชับอ้อมกอดให้แน่นขึ้นอีกนิด "หิวมากเลย..."</p>
    <p>"เอ๊... หิวหรือไม่หิวคะ?" แนนถามอย่างขี้เล่น</p>
    <p>โนเอลตอบด้วยน้ำเสียงกระซิบ "หิวแนน...มากกว่า"</p>
  </div>
</div>

<!--
Compare the raw plot on the left with the AI rewrite on the right: the rewrite keeps the dialogue intact but adds gesture, tone, and playful detail — style enrichment without changing the story.
-->

---

<div class="kicker kicker-teal">03 / Case Study · Before &amp; After</div>

# Plot → Generative AI

<div class="grid grid-cols-2 gap-5 mt-4">
  <div class="thai-panel">
    <span class="panel-label">Original Plot</span>
    <p>ทอยถอนริมฝีปากออก กระซิบข้างหูเจน "ตื่นหรือยัง"</p>
    <p>เจนหัวเราะคิกแล้วกระซิบตอบเบาๆ "ปลุกอีกหน่อยก็ได้นะ..."</p>
  </div>
  <div v-click class="thai-panel thai-panel-thai">
    <span class="panel-label">Generative AI Rewrite</span>
    <p>ทอยถอนริมฝีปากออกช้าๆ ก่อนจะกระซิบข้างหูเธอ "ตื่นได้หรือยัง? หรืออยากให้ปลุกอีก?"</p>
    <p>เจนหัวเราะคิกก่อนจะซุกหน้ากับไหล่ของทอย แล้วกระซิบตอบเบาๆ "ปลุกอีกหน่อยก็ได้นะ..."</p>
  </div>
</div>

<!--
Second pair: the rewrite slows the action down and layers in physical detail — the same technique applied to a different scene.
-->

---

<div class="kicker">04 / Automation</div>

# The Automation

<div class="grid grid-cols-2 gap-6 mt-6">
  <div v-click class="pdf-card-white flex flex-col gap-3">
    <svg class="w-7 h-7 text-accent-blue" viewBox="0 0 24 24" fill="currentColor">
      <path d="M19.14 12.94c.04-.31.06-.63.06-.94s-.02-.63-.06-.94l2.03-1.58a.49.49 0 0 0 .12-.61l-1.92-3.32a.49.49 0 0 0-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54a.48.48 0 0 0-.48-.41h-3.84a.48.48 0 0 0-.48.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96a.49.49 0 0 0-.59.22L2.74 8.87a.48.48 0 0 0 .12.61l2.03 1.58c-.04.31-.06.63-.06.94s.02.63.06.94l-2.03 1.58a.49.49 0 0 0-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.48-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32a.49.49 0 0 0-.12-.61l-2.01-1.58zM12 15.6A3.6 3.6 0 1 1 12 8.4a3.6 3.6 0 0 1 0 7.2z"/>
    </svg>
    <h3 class="!m-0">Workflow Automation</h3>
    <p class="!m-0 !text-[0.86rem]">
      Seamlessly integrate services using platforms like <strong>n8n</strong> to orchestrate end-to-end processes.
    </p>
  </div>
  <div v-click class="pdf-card-blue flex flex-col gap-3">
    <svg class="w-7 h-7 text-accent-teal" viewBox="0 0 24 24" fill="currentColor">
      <path d="M16 6l2.29 2.29-4.88 4.88-4-4L2 16.59 3.41 18l6-6 4 4 6.3-6.29L22 12V6z"/>
    </svg>
    <h3 class="!m-0">Scalable Content Generation</h3>
    <p class="!m-0 !text-[0.86rem]">
      Leverage <em>AI-powered SaaS</em> tools to produce high-quality eBooks at scale, adapting tone and style on demand.
    </p>
  </div>
</div>

<!--
Two pillars make it work: workflow automation with tools like n8n for orchestration, and scalable AI-powered content generation that adapts tone and style on demand.
-->

---

<div class="kicker">05 / Agents</div>

# The Basic Agent

<div class="visual-frame mt-4" style="max-height: 340px;">

```mermaid {scale: 0.85}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart LR
  subgraph Agent ["Agent"]
    direction LR
    M["Model"] ~~~ T["Tools"] ~~~ P["MCP"] ~~~ S["Skills"] ~~~ X["..."]
  end
```

</div>

<p class="!text-center !text-[0.85rem] mt-3 text-accent-slate">
An agent is a model wrapped with <strong>tools</strong>, <strong>MCP</strong> servers, and <strong>skills</strong>.
</p>

<!--
At its core, an agent is a model equipped with tools, MCP servers, and skills — everything else is orchestration around that unit.
-->

---

<div class="kicker">05 / Agents</div>

# Agent Workflows

<div class="flex flex-wrap gap-2.5 mt-6 mb-5">
  <span class="roster-pill roster-pill-primary">Sequential</span>
  <span class="roster-pill">Loop</span>
  <span class="roster-pill">Parallel</span>
  <span class="roster-pill">Combined → Hierarchy</span>
</div>

<div class="grid grid-cols-2 gap-5">
  <div v-click class="pdf-card-white !py-3.5 !px-5">
    <h3 class="!m-0 !mb-1 text-accent-blue">Four composition patterns</h3>
    <p class="!m-0 !text-[0.84rem]">Agents combine in four deterministic ways — sequential, loop, parallel, and hierarchical.</p>
  </div>
  <div v-click class="pdf-card-blue !py-3.5 !px-5">
    <h3 class="!m-0 !mb-1 text-accent-teal">Combinable by design</h3>
    <p class="!m-0 !text-[0.84rem]">Patterns nest into each other to form complex, hierarchical workflows.</p>
  </div>
</div>

<!--
Workflows compose in four patterns: sequential, loop, parallel — and those combine into hierarchies. Let's walk through each.
-->

---

<div class="kicker">05 / Agents · Workflow</div>

# Sequential

<div class="visual-frame mt-4">

```mermaid {scale: 0.7}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart LR

  subgraph "Sequential Agent Workflow"
    A["Agent A"]
    B["Agent B"]
    C["Agent C"]
  end

  S(["Start"]) --> A
  A --> B
  B --> C
  C --> Exit(["End"])
```

</div>

<!--
The simplest pattern: agents run one after another, each picking up where the last left off.
-->

---

<div class="kicker">05 / Agents · Workflow</div>

# Loop

<div class="visual-frame mt-4">

```mermaid {scale: 0.7}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart LR
    subgraph Loop ["Loop Agent Workflow"]
        A["Agent A"] --> B["Agent B"]
        B --> Decision{"Loop >= 3 Times OR<br>Requirement Met?"}
        Decision -- No --> B
    end

    S(["Start"]) --> A
    Decision -- Yes --> Exit(["End"])
```

</div>

<!--
A loop repeats a step until a requirement is met or a retry cap is hit — essential for iterative refinement like our rewrite passes.
-->

---

<div class="kicker">05 / Agents · Workflow</div>

# Parallel

<div class="visual-frame mt-4">

```mermaid {scale: 0.7}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart LR

  subgraph "Parallel Agent"
    B["Agent B"]
    C["Agent C"]
    D["Agent D"]
  end

  S(["Start"]) --> A["Agent A"]
  A --> B --> E["Agent E"]
  A --> C --> E
  A --> D --> E
  E --> End(["End"])
```

</div>

<!--
Parallel branches fan out from one agent and rejoin at a joiner — ideal for independent research or multi-channel drafting.
-->

---

<div class="kicker kicker-teal">05 / Agents · Workflow</div>

# Hierarchy

<div class="visual-frame mt-4">

```mermaid {scale: 0.5}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart TD
    Start([Start]) --> Supervisor

    subgraph Hierarchy ["Hierarchical System"]
        Supervisor{"Supervisor<br>Agent"}
        A["Agent A"]
        B["Agent B"]
        C["Agent C"]
        Supervisor <--> A
        Supervisor <--> B
        Supervisor <--> C
    end

    Supervisor -- "Goal Met OR Loop > 3" --> Exit([Exit])
```

</div>

<!--
The richest pattern: a supervisor delegates to a team of sub-agents, coordinating until the goal is met — this is the shape of a full publishing studio.
-->

---

<div class="kicker kicker-teal">06 / Framework</div>

# Google Agent Development Kit (ADK)

<p class="!mt-0 !mb-4 !text-[0.95rem] italic text-accent-slate">
A framework for building reliable, production-grade, and observable AI agents.
</p>

<div class="grid grid-cols-2 gap-4 mt-3">
  <div v-click class="pdf-card-white flex items-start gap-4 !py-3.5 !px-5">
    <svg class="w-6 h-6 text-accent-blue shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor">
      <path d="M3 13h2v-2H3v2zm0 4h2v-2H3v2zm0-8h2V7H3v2zm4 4h14v-2H7v2zm0 4h14v-2H7v2zM7 7v2h14V7H7z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Structured Orchestration</h3>
      <p class="!m-0 !text-[0.82rem]">Native support for deterministic agent workflows (Sequential, Loop, Parallel, Hierarchy).</p>
    </div>
  </div>
  <div v-click class="pdf-card-white flex items-start gap-4 !py-3.5 !px-5">
    <svg class="w-6 h-6 text-accent-teal shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 1 3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm-1.5 15L6 11.5 7.41 10l3.09 3.09L16.59 7 18 8.5 10.5 16z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Robust Tooling &amp; State</h3>
      <p class="!m-0 !text-[0.82rem]">Declarative tool definitions with strict schema validation and managed execution state.</p>
    </div>
  </div>
  <div v-click class="pdf-card-white flex items-start gap-4 !py-3.5 !px-5">
    <svg class="w-6 h-6 text-accent-blue shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor">
      <path d="M3.5 18.49l6-6.01 4 4L22 6.92l-1.41-1.41-7.09 7.99-4-4L2 16.99z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Built-in Observability</h3>
      <p class="!m-0 !text-[0.82rem]">End-to-end tracing, prompt-response logging, and evaluation metrics for quality control.</p>
    </div>
  </div>
  <div v-click class="pdf-card-blue flex items-start gap-4 !py-3.5 !px-5">
    <svg class="w-6 h-6 text-accent-teal shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor">
      <path d="M19.35 10.04C18.67 6.59 15.64 4 12 4 9.11 4 6.6 5.64 5.35 8.04 2.34 8.36 0 10.91 0 14c0 3.31 2.69 6 6 6h13c2.76 0 5-2.24 5-5 0-2.64-2.05-4.78-4.65-4.96z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Enterprise-Ready Runtime</h3>
      <p class="!m-0 !text-[0.82rem]">Deploys effortlessly as secure, scalable microservices (Cloud Run / GKE).</p>
    </div>
  </div>
</div>

<!--
ADK gives us the four workflow patterns natively, plus declarative tooling, full observability, and an enterprise runtime — everything a production publishing pipeline needs.
-->

---

<div class="kicker kicker-teal">06 / Framework · In Action</div>

# Publishing Studio

<div class="shot-frame mt-4">
  <img src="https://github.com/anoochit/publishing_studio/raw/master/screenshots/screenshot01.jpg" alt="Publishing Studio Screenshot" />
</div>

<p class="!text-center !text-[0.82rem] mt-3 text-accent-slate">
ADK-driven multi-agent studio — research, outline, draft, edit, market, analyze.
</p>

<!--
This is the Publishing Studio in action: an ADK-driven multi-agent platform covering the full book lifecycle.
-->

---

<div class="kicker">07 / Studio Prompts</div>

# Full Lifecycle

<div class="prompt-card mt-5">
  <span class="prompt-label">Prompt</span>
  <p class="prompt-quote">“I want to publish a technical book about ‘Building AI Agents with ADK’. Run the full studio lifecycle.”</p>
</div>

<p class="!text-center !text-[0.85rem] mt-4 text-accent-slate">
One instruction → research → outline → draft → edit → package → market.
</p>

<!--
The power of the studio: a single prompt runs the entire lifecycle end to end.
-->

---

<div class="kicker">07 / Studio Prompts</div>

# Research Only

<div class="prompt-card mt-5">
  <span class="prompt-label">Prompt</span>
  <p class="prompt-quote">“Research the ‘Rust for WebAssembly’ market and generate a 10-chapter technical outline in research/outline.md.”</p>
</div>

<p class="!text-center !text-[0.85rem] mt-4 text-accent-slate">
Scope to a single stage — targeted delegation instead of the full pipeline.
</p>

<!--
Or narrow the scope: run research only, producing a market analysis and a ten-chapter outline as a markdown artifact.
-->

---

<div class="kicker">07 / Studio Prompts</div>

# Targeted Drafting

<div class="prompt-card mt-5">
  <span class="prompt-label">Prompt</span>
  <p class="prompt-quote">“Based on the existing research/outline.md, draft Chapter 1 and Chapter 2 using the writing sub-agents.”</p>
</div>

<p class="!text-center !text-[0.85rem] mt-4 text-accent-slate">
Artifacts flow between stages — <code>outline.md</code> feeds the writing sub-agents.
</p>

<!--
Stages compose: the outline artifact from research becomes input for the drafting sub-agents — human-defined checkpoints throughout.
-->

---

<div class="kicker">07 / Studio</div>

# Core Tools

<div class="grid grid-cols-3 gap-5 mt-6">
  <div v-click class="pdf-card flex flex-col gap-2">
    <div class="step-num">Plot / Draft</div>
    <h3 class="!text-[1rem] !mb-1 text-accent-blue">Authoring Agent</h3>
    <p class="!m-0 !text-[0.84rem]">Agent for plot/draft content in markdown format.</p>
  </div>
  <div v-click class="pdf-card flex flex-col gap-2">
    <div class="step-num step-num-teal">Authoring</div>
    <h3 class="!text-[1rem] !mb-1 text-accent-teal">Full-Spectrum Agent</h3>
    <p class="!m-0 !text-[0.84rem]">Research, drafting, image creation, writing, and marketing.</p>
  </div>
  <div v-click class="pdf-card-blue flex flex-col gap-2">
    <div class="step-num">CLI</div>
    <h3 class="!text-[1rem] !mb-1 text-accent-blue">Cookbook Generator</h3>
    <p class="!m-0 !text-[0.84rem]">CLI that converts markdown to EPUB/PDF.</p>
  </div>
</div>

<!--
Three core tools power the studio: a plot/draft agent, a full-spectrum authoring agent, and the cookbook generator CLI that packages markdown into EPUB and PDF.
-->

---

<div class="kicker kicker-teal">08 / Impact</div>

# Human–AI Collaboration

<div class="grid grid-cols-3 gap-5 mt-6">
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-blue mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15-6-6 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
    </svg>
    <h3 class="!m-0">Seamless Integration</h3>
    <p class="!m-0 !text-[0.82rem]">Embedding AI into standard writing workflows.</p>
  </div>
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-teal mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 4V1L8 5l4 4V6c3.31 0 6 2.69 6 6 0 1.01-.25 1.97-.7 2.8l1.46 1.46A7.93 7.93 0 0 0 20 12c0-4.42-3.58-8-8-8zm0 14c-3.31 0-6-2.69-6-6 0-1.01.25-1.97.7-2.8L5.24 7.74A7.93 7.93 0 0 0 4 12c0 4.42 3.58 8 8 8v3l4-4-4-4v3z"/>
    </svg>
    <h3 class="!m-0">Iterative Drafting</h3>
    <p class="!m-0 !text-[0.82rem]">Collaborating on drafts to polish prose and style.</p>
  </div>
  <div v-click class="pdf-card-blue flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-blue mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/>
    </svg>
    <h3 class="!m-0">Continuous Feedback</h3>
    <p class="!m-0 !text-[0.82rem]">Keeping the human in control as the creative director.</p>
  </div>
</div>

<!--
The collaboration model stays human-centric: AI integrates into existing workflows, drafts iterate, and the human remains the creative director throughout.
-->

---

<div class="kicker kicker-teal">08 / Impact</div>

# Transformation

<div class="flex flex-col gap-3.5 mt-5">
  <div v-click class="pdf-card-white flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M3 17.25V21h3.75L17.81 9.94l-3.75-3.75L3 17.25zM20.71 7.04c.39-.39.39-1.02 0-1.41l-2.34-2.34a.9959.9959 0 0 0-1.41 0l-1.83 1.83 3.75 3.75 1.83-1.83z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Authoring Tools</h3>
      <p class="!m-0 !text-[0.84rem]">Streamlined content refinement, note-taking, image generation, and marketing support.</p>
    </div>
  </div>
  <div v-click class="pdf-card-white flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-teal shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M16 6l2.29 2.29-4.88 4.88-4-4L2 16.59 3.41 18l6-6 4 4 6.3-6.29L22 12V6z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Publishing Studio</h3>
      <p class="!m-0 !text-[0.84rem]">ADK-driven multi-agent platform that automates research, outlining, drafting, editing, marketing, and analytics.</p>
    </div>
  </div>
  <div v-click class="pdf-card-blue flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M4 6h16v2H4zm0 5h16v2H4zm0 5h16v2H4z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Agent &amp; Specialized Skills</h3>
      <p class="!m-0 !text-[0.84rem]">Modular sub-agents equipped with custom skills for dynamic task execution.</p>
    </div>
  </div>
</div>

<!--
Three transformations: streamlined authoring tools, a full publishing studio, and modular specialized agents — together they reshape the whole pipeline.
-->

---

<div class="kicker">09 / Resources</div>

# Links

<div class="flex flex-col gap-3.5 mt-6">
  <div v-click class="pdf-card-white flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2A10 10 0 0 0 8.84 21.5c.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34-.45-1.16-1.11-1.47-1.11-1.47-.91-.62.07-.6.07-.6 1 .07 1.53 1.03 1.53 1.03.89 1.52 2.34 1.08 2.91.83.09-.65.35-1.09.63-1.34-2.22-.25-4.55-1.11-4.55-4.94 0-1.09.39-1.98 1.03-2.68-.1-.25-.45-1.27.1-2.65 0 0 .84-.27 2.75 1.02A9.58 9.58 0 0 1 12 6.84c.85.004 1.71.115 2.51.337 1.91-1.29 2.75-1.02 2.75-1.02.55 1.38.2 2.4.1 2.65.64.7 1.03 1.59 1.03 2.68 0 3.84-2.34 4.68-4.57 4.93.36.31.68.92.68 1.85V21c0 .27.16.59.67.5A10 10 0 0 0 12 2z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Publishing Studio</h3>
      <p class="!m-0 !text-[0.84rem]"><a href="https://github.com/anoochit/publishing_studio">github.com/anoochit/publishing_studio</a></p>
    </div>
  </div>
  <div v-click class="pdf-card-white flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-teal shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2 2 7l10 5 10-5-10-5zm0 9L4.5 7.5 2 8.75l10 5 10-5-2.5-1.25L12 11zm0 4L4.5 11.5 2 12.75l10 5 10-5-2.5-1.25L12 15z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Cookbook Generator</h3>
      <p class="!m-0 !text-[0.84rem]"><a href="https://github.com/anoochit/cookbook_generator">github.com/anoochit/cookbook_generator</a></p>
    </div>
  </div>
  <div v-click class="pdf-card-blue flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M3.9 12c0-1.71 1.39-3.1 3.1-3.1h4V7H7c-2.76 0-5 2.24-5 5s2.24 5 5 5h4v-1.9H7c-1.71 0-3.1-1.39-3.1-3.1zM8 13h8v-2H8v2zm9-6h-4v1.9h4c1.71 0 3.1 1.39 3.1 3.1s-1.39 3.1-3.1 3.1h-4V17h4c2.76 0 5-2.24 5-5s-2.24-5-5-5z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Linktree</h3>
      <p class="!m-0 !text-[0.84rem]"><a href="https://linktr.ee/darthdart">linktr.ee/darthdart</a></p>
    </div>
  </div>
</div>

<!--
All the repos and links are up — Publishing Studio, Cookbook Generator, and my linktree.
-->

---
layout: center
class: dark-bookend bookend-center
---

<div class="bookend-eyebrow">Thank You</div>

# Let's Build Collaborative<br />Agentic Workflows

<center><img src="./images/2s3kp777-qr.png" alt="QRcode" style="max-height: 240px; margin-top: 1.25rem;" /></center>

<p class="bookend-subtitle" style="margin-top: 1.25rem;">
Anuchit Chalothorn — Technology Consultant
</p>

<div class="bookend-bar"></div>

<!--
Thank you! Scan for contact details, and let's talk about your agentic publishing workflows.
-->
