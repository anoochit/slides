---
theme: seriph
colorSchema: light
title: Book & Sales OKF-OpenAPI
info: |
  ## Book & Sales OKF-OpenAPI
  An Open Knowledge Format (OKF v0.2) knowledge bundle connected to the Book and Sales Data API (OpenAPI 3.1.0).
fonts:
  sans: Inter
  serif: Space Grotesk
  mono: JetBrains Mono
  weights: '400,500,600,700'
drawings:
  persist: false
transition: fade-out
mdc: true
duration: 12min
layout: cover
class: dark-bookend bookend-left
---

<div class="bookend-eyebrow">Open Knowledge Format v0.2 · OpenAPI 3.1.0</div>

# Book & Sales<br />OKF-OpenAPI

<p class="bookend-subtitle">
Teaching AI agents how to discover, query, and interpret book catalog, sales transaction, and summary endpoints
</p>

<div class="bookend-bar"></div>

<!--
Welcome to Book & Sales OKF-OpenAPI. Today we'll walk through how an Open Knowledge Format (OKF v0.2) bundle bridges an OpenAPI 3.1.0 service for AI agents.
-->

---

<div class="kicker">01 / Problem Statement</div>

# Why Raw OpenAPI Specs Aren't Enough

<div class="grid grid-cols-[1fr_1px_1fr] gap-8 items-stretch mt-5">
  <div v-click class="pdf-card flex flex-col justify-center gap-3.5">
    <h2 class="!m-0 !text-[1.12rem] text-accent-slate">Raw OpenAPI 3.1.0 Alone</h2>
    <p class="!m-0 !text-[0.88rem]">
      <strong>No Routing Guidance:</strong> Agents pull raw <code>/sales</code> rows instead of pre-computed summaries.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Schema Ambiguity:</strong> Nullable fields (<code>ISBN</code>, <code>Exchange_Rate</code>) cause brittle analysis.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Missing KPI Context:</strong> Endpoints expose fields without analytical rules or domain semantics.
    </p>
  </div>
  <div class="pdf-divider-v"></div>
  <div v-click class="pdf-card-blue flex flex-col justify-center gap-3.5">
    <h2 class="!m-0 !text-[1.12rem] text-accent-blue">OKF v0.2 + OpenAPI</h2>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Agent Routing Rules:</strong> Prefer <code>/summary/*</code> endpoints before raw transactions.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Explicit Contracts:</strong> Documents <code>BookBase</code>, <code>SaleDetailBase</code>, and KPI rules.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Spec-Linked Knowledge:</strong> Frontmatter binds directly to the OpenAPI 3.1.0 spec.
    </p>
  </div>
</div>

<!--
Raw OpenAPI specs describe syntax, not analytical intent. OKF v0.2 adds semantic routing, dataset contracts, and KPI definitions on top of OpenAPI 3.1.0.
-->

---

<div class="kicker">02 / Engineering Philosophy</div>

# Four Core Design Decisions

<div class="grid grid-cols-4 gap-4 mt-7">
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-blue mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8l-6-6zm-3.5 14.5-2.5-2.5 2.5-2.5 1.06 1.06L10.12 14l1.44 1.44-1.06 1.06zm3 0-1.06-1.06L13.88 14l-1.44-1.44 1.06-1.06L16 14l-2.5 2.5zM13 9V3.5L18.5 9H13z"/>
    </svg>
    <h3 class="!m-0">OKF v0.2 Bundle</h3>
    <p class="!m-0 !text-[0.82rem]">Structured Markdown + YAML frontmatter for agents.</p>
  </div>
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-teal mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M16 7V3h-2v4h-4V3H8v4H6v5.5C6 15.43 8.15 17.85 11 18.38V21h2v-2.62c2.85-.53 5-2.95 5-5.88V7h-2z"/>
    </svg>
    <h3 class="!m-0">Summary-First</h3>
    <p class="!m-0 !text-[0.82rem]">Use <code>/summary/*</code> before pulling raw <code>/sales</code>.</p>
  </div>
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-blue mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9.5 2A3.5 3.5 0 0 0 6 5.5c0 .38.06.74.17 1.08A3.5 3.5 0 0 0 4 9.75c0 1.24.64 2.33 1.61 2.95A3.49 3.49 0 0 0 5 14.75c0 1.66 1.15 3.05 2.7 3.41A3.5 3.5 0 0 0 11 21h.5V2.25A3.49 3.49 0 0 0 9.5 2zm5 0c-.72 0-1.4.22-1.96.6V21H13a3.5 3.5 0 0 0 3.3-2.84 3.5 3.5 0 0 0 2.7-3.41c0-.76-.24-1.46-.61-2.05A3.49 3.49 0 0 0 20 9.75c0-1.43-.86-2.66-2.17-3.17.11-.34.17-.7.17-1.08A3.5 3.5 0 0 0 14.5 2z"/>
    </svg>
    <h3 class="!m-0">Nullable-Safe</h3>
    <p class="!m-0 !text-[0.82rem]">Explicit handling for optional FX, ISBN, and YoY fields.</p>
  </div>
  <div v-click class="pdf-card-white flex flex-col gap-2">
    <svg class="w-6 h-6 text-accent-teal mb-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 3C7.58 3 4 4.79 4 7v10c0 2.21 3.58 4 8 4s8-1.79 8-4V7c0-2.21-3.58-4-8-4zm0 2c3.87 0 6 1.5 6 2s-2.13 2-6 2-6-1.5-6-2 2.13-2 6-2zm0 14c-3.87 0-6-1.5-6-2v-2.23c1.61.78 3.72 1.23 6 1.23s4.39-.45 6-1.23V17c0 .5-2.13 2-6 2zm0-5c-3.87 0-6-1.5-6-2V9.77c1.61.78 3.72 1.23 6 1.23s4.39-.45 6-1.23V12c0 .5-2.13 2-6 2z"/>
    </svg>
    <h3 class="!m-0">OpenAPI 3.1.0</h3>
    <p class="!m-0 !text-[0.82rem]">Direct endpoint &amp; schema alignment with <code>openapi.json</code>.</p>
  </div>
</div>

<!--
These four principles make the OpenAPI 3.1.0 service immediately legible and reliable for AI agents.
-->

---

<div class="kicker">03 / System Topology</div>

# Connecting OKF v0.2 to OpenAPI 3.1.0

<div class="mt-4"><center>

```mermaid {scale: 0.8}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart LR
  SPEC["OpenAPI Spec<br/>(Book & Sales Data API)"] --> OKF["bundle/<br/>(OKF Bundle)"]
  OKF --> AGENT["AI Agents<br/>(Routing + Schemas + KPIs)"]
  OKF --> REP["bundle/reports/<br/>(OKF type: report)"]
```
</center>
</div>

<div class="grid grid-cols-3 gap-4 mt-5">
  <div class="pdf-card">
    <h3 class="!m-0 text-accent-blue">1. OpenAPI 3.1.0 Spec</h3>
    <p class="!m-0 !text-[0.82rem] mt-1">Defines endpoints, parameters, and <code>BookBase</code> / <code>SaleDetailBase</code> schemas.</p>
  </div>
  <div class="pdf-card">
    <h3 class="!m-0 text-accent-teal">2. OKF v0.2 Bundle</h3>
    <p class="!m-0 !text-[0.82rem] mt-1">Adds routing rules, dataset semantics, and KPI definitions.</p>
  </div>
  <div class="pdf-card">
    <h3 class="!m-0 text-accent-slate">3. Agent Consumption</h3>
    <p class="!m-0 !text-[0.82rem] mt-1">Agents query the right endpoint first and interpret nullable fields safely.</p>
  </div>
</div>

<!--
OKF v0.2 sits on top of the OpenAPI 3.1.0 specification, giving AI agents structured routing, dataset schemas, and KPI rules.
-->

---

<div class="kicker">04 / Knowledge Bundle</div>

# Inside `bundle/`

<div class="grid grid-cols-2 gap-6 mt-5">
  <div class="pdf-card-white">
    <h3 class="!m-0 text-accent-blue">Bundle Structure</h3>

```text
bundle/
├── index.md                 # Entry point & routing guide
├── apis/
│   └── book-sales-api.md    # OpenAPI 3.1.0 endpoint map
├── datasets/
│   ├── books.md             # BookBase catalog schema
│   └── sales.md             # SaleDetailBase transaction schema
├── metrics/
│   └── sales-summaries.md   # Summary endpoints & KPI rules
└── reports/                 # YYYY-MM / YYYY-QN / YYYY-sales-summary.{md,json}
```

  </div>
  <div class="flex flex-col gap-3 justify-center">
    <div v-click class="pdf-card">
      <h3 class="!m-0"><code>index.md</code> (<code>type: index</code>)</h3>
      <p class="!m-0 !text-[0.84rem] mt-1">Links the OpenAPI 3.1.0 spec and defines quick rules for agents.</p>
    </div>
    <div v-click class="pdf-card">
      <h3 class="!m-0"><code>apis/</code> &amp; <code>datasets/</code></h3>
      <p class="!m-0 !text-[0.84rem] mt-1">Maps OpenAPI endpoints to <code>BookBase</code> and <code>SaleDetailBase</code>.</p>
    </div>
    <div v-click class="pdf-card-blue">
      <h3 class="!m-0 text-accent-blue"><code>metrics/</code> &amp; <code>reports/</code></h3>
      <p class="!m-0 !text-[0.84rem] mt-1">Defines summary KPIs and stores <code>type: report</code> snapshots (monthly, quarterly, annual; Markdown &amp; JSON).</p>
    </div>
  </div>
</div>

<!--
Each folder in bundle has a clear role: routing, OpenAPI mapping, dataset schemas, metrics, and OKF reports.
-->

---

<div class="kicker">05 / Agent Routing</div>

# Quick Rules for AI Agents

<div class="grid grid-cols-2 gap-6 mt-5">
  <div v-click class="pdf-card-blue flex flex-col gap-2.5">
    <h3 class="!m-0 text-accent-blue">1. Prefer <code>/summary/*</code> Endpoints</h3>
    <p class="!m-0 !text-[0.86rem]">
      Use <code>/summary/book_author</code>, <code>/summary/author</code>, <code>/summary/monthly_growth_rate</code>, and <code>/summary/year_over_year</code> for totals, rankings, and growth rates before pulling raw rows.
    </p>
  </div>
  <div v-click class="pdf-card-white flex flex-col gap-2.5">
    <h3 class="!m-0 text-accent-teal">2. Slice Raw <code>/sales</code> Sparingly</h3>
    <p class="!m-0 !text-[0.86rem]">
      Call <code>GET /sales?year=YYYY&amp;month=M</code> only when inspecting individual transactions, discounts/FX rates (<code>Original_Price</code>, <code>Exchange_Rate</code>, <code>Actual_Revenue_THB</code>), or custom slices.
    </p>
  </div>
</div>

<div v-click class="pdf-card mt-5">
  <h3 class="!m-0">3. Handle Nullable Fields Safely</h3>
  <p class="!m-0 !text-[0.84rem] mt-1">
    <code>ISBN</code>, <code>ISBN_Ebook</code>, <code>Reference_Number</code>, <code>Original_Price</code>, <code>Exchange_Rate</code>, <code>Currency_Code</code>, <code>Payment_Method</code>, <code>Previous_Month_Revenue</code>, <code>Growth_Rate_Percent</code>, <code>Previous_Year_Revenue</code>, <code>YoY_Growth_Percent</code>
  </p>
</div>

<!--
These three rules from bundle/index.md prevent unnecessary full-table scans and null-handling errors.
-->

---
layout: end
class: dark-bookend bookend-center
---

<div class="bookend-eyebrow">Book &amp; Sales OKF-OpenAPI</div>

# OKF v0.2 + OpenAPI 3.1.0

<p class="bookend-subtitle">
Structured knowledge, explicit schemas, and agent-ready API routing
</p>

<div class="bookend-bar"></div>

<!--
Thank you!
-->
