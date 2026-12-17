---
theme: seriph
colorSchema: light
title: Agent Surfaces for ADK-Rust
info: |
  ## Agent Surfaces for ADK-Rust
  One engine under every window a person opens onto their agents — adk-surface 3.0.0, spec 3.3.
fonts:
  sans: Inter
  serif: Space Grotesk
  mono: JetBrains Mono
  weights: '400,500,600,700'
drawings:
  persist: false
transition: fade-out
mdc: true
duration: 20min
layout: cover
class: dark-bookend bookend-left
---

<div class="bookend-eyebrow">adk-surface 3.0.0 &nbsp;•&nbsp; Beta &nbsp;•&nbsp; Apache-2.0</div>

# Agent Surfaces<br />for ADK-Rust

<p class="bookend-subtitle">
One engine under every window a person opens onto their agents — the web home, the terminal, chat, the phone, the desktop tray, voice. Nothing lives in a surface.
</p>

<div class="bookend-bar"></div>

<!--
adk-surface, spec 3.3. A decision is made once, from anywhere, and every other window shows who made it.
-->

---

<div class="kicker">01 / For Agent Developers</div>

# You Write the Agent, Not the Windows

<div class="grid-divider">
  <div v-click class="pdf-card card-stack-center">
    <h2 class="card-title text-accent-slate">Windows on Their Own</h2>
    <p>
      <strong>Per-surface logic:</strong> Each renderer decides, stores and audits for itself.
    </p>
    <p>
      <strong>Divergent views:</strong> Phone and terminal disagree about what happened.
    </p>
    <p>
      <strong>Loose audit:</strong> "From Telegram" is unrecoverable after the fact.
    </p>
  </div>
  <div class="pdf-divider-v"></div>
  <div v-click class="pdf-card-blue card-stack-center">
    <h2 class="card-title text-accent-blue">One Engine, Every Window</h2>
    <p>
      <strong>Decide once:</strong> One decision, from any surface — every other window shows who made it.
    </p>
    <p>
      <strong>Same projection:</strong> Cards, threads, rows, status and briefing — the plain words of §8.
    </p>
    <p>
      <strong>Rules in the engine:</strong> What each surface may decide (§7.2), enforced — not rendered.
    </p>
  </div>
</div>

<!--
Every window you would otherwise hand-roll — renderer logic, ordering, wording, audit — is the engine's job. You ship the agent; the windows come with it.
-->

---

<div class="kicker">02 / What It Is</div>

# Four Parts Under Every Window

<div class="table-wrap">

| Part | What it does | Where |
| --- | --- | --- |
| **Feed** | A session's events, numbered by their place in the store: a snapshot, then a live tail. Reconnect after the last `seq` — nothing is skipped or repeated. | `SurfaceEngine::feed`, `SurfaceEngine::thread` |
| **Projection** | Decision cards, thread items, agent rows, the status line and the "While you were away" briefing — in the plain words of §8. | `model`, `words` |
| **Commands** | Decide, send, steer, queue, stop all, resume all, change the mode. Every command carries who sent it and how — written to the audit log. | `SurfaceEngine::execute`, `Command` |
| **Rules** | What each surface may decide (§7.2), and the rules on every surface (§7.4) — enforced by the engine, not the renderer. | `rules` |

</div>

<div v-click class="pdf-card-blue" style="margin-top: 1rem;">
  <p style="margin: 0;">
    <code>default = []</code> — the engine itself always compiles. <code>adk-cli</code> adds <code>web</code> by default, so the <code>adk-rust</code> binary serves the home out of the box.
  </p>
</div>

<!--
Four parts: feed, projection, commands — and rules, enforced by the engine rather than left to renderers. No default features: the engine itself always compiles.
-->

---

<div class="kicker kicker-teal">03 / Sources</div>

# Two Sources, One Engine

<div class="grid-topology">
  <div class="topology-list">
    <div v-click>
      <h3 class="text-accent-blue">LocalSource</h3>
      <p>Your agents run in this process. Bring the session store, the approval service, and an in-process <code>Kernel</code>, <code>Harness</code> or <code>Runner</code>.</p>
    </div>
    <div v-click>
      <h3 class="text-accent-teal">ControlSource</h3>
      <p>The kernel lives elsewhere — another process or machine. Reached through <code>ControlClient</code> over HTTP or a Unix socket; the engine's records land on the kernel's signed log.</p>
    </div>
  </div>
  <div class="visual-frame">

```mermaid {scale: 0.54}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart TB
    subgraph src ["Source (the seam)"]
        LS["LocalSource<br/>session store · approvals<br/>kernel / harness / runner"]
        CS["ControlSource<br/>ControlClient over<br/>HTTP · Unix socket"]
    end
    SE["SurfaceEngine<br/>feed · projection · commands · rules"]
    LS --> SE
    CS --> SE
    SE --> SURF["web · tui · channels<br/>mobile · voice · workflow · genui"]
```

  </div>
</div>

<!--
LocalSource for agents in your process; ControlSource when the kernel lives elsewhere — its records still land on the kernel's signed log. Both feed the same engine.
-->

---

<div class="kicker">04 / Feed</div>

# Snapshot, Then Live Tail

<div class="grid-3">
  <div v-click class="pdf-card card-col">
    <div class="step-num">01</div>
    <h3 class="text-accent-blue">Never Skips, Never Repeats</h3>
    <p>Events are numbered by position. Resume after the last <code>seq</code> and you pick up exactly where you left off. The web feed is SSE, resumable with <code>Last-Event-ID</code>.</p>
  </div>
  <div v-click class="pdf-card card-col">
    <div class="step-num step-num-teal">02</div>
    <h3 class="text-accent-teal">Queued, Oldest First</h3>
    <p>Typed while a decision is open or a turn runs? It waits as the next message — never an answer — and goes once the session is free (S-I4).</p>
  </div>
  <div v-click class="pdf-card-blue card-col">
    <div class="step-num">03</div>
    <h3 class="text-accent-blue">Steer the Running Turn</h3>
    <p>A message behind a running turn is offered to it. The agent takes it at its next step — or the turn ends first and hands it back. Once, either way.</p>
  </div>
</div>

<!--
The feed is numbered and resumable. Typing while a decision is open queues a message, never an answer; a running turn can be steered and hands the message back if it ends first — exactly once.
-->

---

<div class="kicker kicker-teal">05 / Projection</div>

# Cards, Threads, Rows, Status, Briefing

<div class="grid-4">
  <div v-click class="pdf-card-white card-stack">
    <h3 class="text-accent-blue">Decision Cards</h3>
    <p>Every field comes from the kernel's inbox entry — never from the model. Card hints add wording, mark money, or take <strong>Always allow</strong> away. They never change the risk.</p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <h3 class="text-accent-teal">Thread Items</h3>
    <p>The conversation as the store numbers it — plus anything queued, waiting its turn.</p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <h3 class="text-accent-blue">Agent Rows</h3>
    <p>The roster. What a host grants every agent shows under "On this home it can also:".</p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <h3 class="text-accent-teal">Status &amp; Briefing</h3>
    <p>Mode word, spend against the daily limit, and "While you were away".</p>
  </div>
</div>

<div v-click class="pdf-card-blue" style="margin-top: 1.5rem;">
  <p style="margin: 0;">
    <strong><code>model</code> draws, <code>words</code> says.</strong> One wording from spec §8 — the same sentence in the browser, the terminal and the phone.
  </p>
</div>

<!--
Projection splits in two: model holds the types every surface draws from, words holds the exact phrasing. Card hints and host grants extend the picture — never the rules.
-->

---

<div class="kicker">06 / Commands &amp; Audit</div>

# Decide at the Version Seen

<div class="grid-split">
  <div>

```rust
let me = Caller::human(
    "ana",
    SurfaceKind::Chat,
    Origin::Chat { channel: "Telegram".into() },
);

// Decide at the version seen, send, steer,
// queue, stop all, resume all, set mode —
// each written to the audit log.
let out = engine.execute(&me, command).await?;
```

  </div>
  <div class="stack-compact">
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">Answered Once, Shown Everywhere</h3>
      <p>"Decided — You said yes in Telegram at 07:31." A second answer hits <code>approval.version_conflict</code> and is never retried (S-I2).</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal">Who and How</h3>
      <p>Each command carries the caller's subject and how the input was given — so the audit can say "from Telegram".</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">Stop All, Resume All</h3>
      <p>Stop all works from every surface; Resume all only from the home or a paired terminal (S-I10). No agent answers a decision (§7.4).</p>
    </div>
  </div>
</div>

<!--
Decide at the version the surface saw — a conflict renders as already decided, never a double answer. Every command is audited with its subject and origin.
-->

---

<div class="kicker kicker-teal">07 / Decision Rules</div>

# What Each Surface May Decide (§7.2)

<div class="table-wrap">

| Surface | Allow once | Always allow | Edit | Deny | High risk |
| --- | --- | --- | --- | --- | --- |
| **Web home** | Yes | Yes | Yes | Yes | Yes, after confirming it is you |
| **Terminal** | Yes | Yes | Yes | Yes | Yes, on a paired local terminal |
| **Phone** | Yes | Yes | Yes | Yes | Yes, after confirming it is you |
| **Desktop tray** | Yes | No (opens the home) | No | Yes | No (opens the home) |
| **Chat** | Yes, low and medium risk | No | No | Yes | No (links to the home) |
| **Voice** | Yes, low and medium risk, with a cancel window | No | No | Yes | No |

</div>

<div v-click class="pdf-card" style="margin-top: 1rem;">
  <p style="margin: 0;">
    A chat card shows the agent, the risk and a short summary — <strong>never the call's arguments</strong> (S-I5). Only a pressed button answers; typed text is a message.
  </p>
</div>

<!--
The matrix is enforced by the engine, not the renderer: chat can only allow once at low and medium risk, the tray hands off to the home, voice gets a cancel window.
-->

---

<div class="kicker">08 / The Web Home</div>

# One Page, No State a Reload Can't Rebuild

<div class="grid-3">
  <div v-click class="pdf-card card-col">
    <div class="step-num">01</div>
    <h3 class="text-accent-blue">Embedded React App</h3>
    <p>React + Vite + TypeScript, built into <code>assets/web</code> and embedded by the <code>web</code> feature. <code>adk-rust serve</code> and <code>adk-rust up</code> mount it.</p>
  </div>
  <div v-click class="pdf-card card-col">
    <div class="step-num step-num-teal">02</div>
    <h3 class="text-accent-teal">Threads, Today, Memory &amp; Rules</h3>
    <p>Reads and acts only through the HTTP API. Every answer carries the version the card showed; Enter and Esc never decide.</p>
  </div>
  <div v-click class="pdf-card-blue card-col">
    <div class="step-num">03</div>
    <h3 class="text-accent-blue">Generated Types, Checked in CI</h3>
    <p>OpenAPI document and TypeScript types are generated from the Rust types — CI fails when they drift. A developer-panel-only mode ships as <code>HomeOptions::inspect_only</code>.</p>
  </div>
</div>

<div v-click class="pdf-card" style="margin-top: 1.5rem;">
  <p style="margin: 0;">
    <strong>No state a reload can't rebuild.</strong> Today and the morning briefing read "While you were away"; settings, spend and the record each read through a typed seam — and show what exists where the server serves less.
  </p>
</div>

<!--
The home holds no state a reload cannot rebuild. It reads only through the HTTP API — and the generated types keep Rust and TypeScript honest in CI.
-->

---

<div class="kicker kicker-teal">09 / The Web API</div>

# Routes Under /api/surface

<div class="grid-split">
  <div>

| Route | Answer |
| --- | --- |
| `GET /surface/decisions` | Open decisions as cards; `?session=` for one |
| `GET /surface/sessions/{id}/thread` | The session's entries |
| `GET /surface/sessions/{id}/feed` | SSE, resumable with `Last-Event-ID` |
| `GET /surface/agents`, `/status`, `/briefing` | Roster, status line, "While you were away" |
| `POST /surface/commands` | A command with its surface and origin |
| `GET /surface/openapi.json` | The OpenAPI 3.1 document |

  </div>
  <div class="stack-compact">
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">Mounted, Not Hand-Rolled</h3>
      <p><code>add_api_routes(web::router(engine))</code> beside your kernel's own routes, behind your auth middleware — then the page at <code>add_root_routes(web::home())</code>.</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal">Owner Checked on Every Route</h3>
      <p>Each route checks the caller against the session owner (S-I8). Evidence images are served only when their bytes match the card's digest.</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">Feature-Gated Endpoints</h3>
      <p>Phone: push, passkeys, pairing. Genui: forms and MCP apps. Workflow: the Runs tab. Each behind its own flag.</p>
    </div>
  </div>
</div>

<!--
The API is the seam the home itself uses — decisions, feed, roster, status, briefing, commands. Session ownership is checked on every route.
-->

---

<div class="kicker">10 / Features</div>

# The Beta Surfaces

<div class="table-wrap">

| Feature | Surface | Notes |
| --- | --- | --- |
| `web` | The web home: page + HTTP API | `web::router`, `web::home` |
| `tui` | The terminal: full screen, inline, JSON lines; decisions answered by key | The `adk-rust` binary |
| `channels` | Chat: the Telegram adapter, by long polling | `channels::TelegramAdapter` |
| `mobile` | The phone: Web Push, "Confirm it's you" with a passkey | Implies `web` |
| `voice` | Spoken allow / deny with a cancel window; transcript digest on record, never the recording | `SurfaceEngine::decide_spoken` |
| `workflow` | The workflow observer: runs, steps, forks | Runs tab with `web` |
| `genui` / `genui-apps` | Agent-drawn forms that never contain approval controls; MCP apps framed on their own origin | `genui-apps` implies `genui` + `web` |

</div>

<!--
Beta since 3.0.0: web, terminal, Telegram, phone, voice, workflow and genui. Each is one cargo flag on the same engine — your agent gains a window, not a code path.
-->

---

<div class="kicker kicker-teal">11 / Experimental</div>

# More Windows, One Contract

<div class="grid-workforce">
  <div class="pdf-card pdf-card-compact">
    <div class="kicker kicker-teal">Chat Adapters (imply `channels`)</div>
    <div class="pill-wrap">
      <span class="roster-pill">whatsapp</span>
      <span class="roster-pill">slack</span>
      <span class="roster-pill">discord</span>
      <span class="roster-pill">matrix</span>
      <span class="roster-pill">teams</span>
    </div>
  </div>
  <div class="pdf-card pdf-card-compact">
    <div class="kicker">Screen &amp; Site</div>
    <div class="pill-wrap">
      <span class="roster-pill">computer-use</span>
      <span class="roster-pill">website</span>
      <span class="roster-pill">verb-ui</span>
    </div>
  </div>
  <div class="pdf-card-blue pdf-card-compact">
    <div class="kicker">Desktop Tray — not a feature</div>
    <div class="pill-wrap">
      <span class="roster-pill roster-pill-primary">desktop/ · Tauri 2</span>
    </div>
  </div>
</div>

<div class="stack-list">
  <div v-click class="pdf-card-white feature-row">
    <div>
      <h3 class="text-accent-blue">Five Transports, the Same Rules</h3>
      <p>WhatsApp, Slack, Discord, Matrix, Teams — each with its own transport and buttons, the same cards: masked arguments, Allow once / Deny at low and medium risk only.</p>
    </div>
  </div>
  <div v-click class="pdf-card-white feature-row">
    <div>
      <h3 class="text-accent-teal">computer-use — Screen Plans on Cards</h3>
      <p>A previewed plan of desktop actions parks as one card — decided with one answer. A deviation holds again on a fresh card; Stop all closes it.</p>
    </div>
  </div>
  <div v-click class="pdf-card-white feature-row">
    <div>
      <h3 class="text-accent-blue">verb-ui &amp; website</h3>
      <p>Snooze in Coming up from any surface — always through the governed path. The website's setup, onboarding and weekly review at <code>/ui/website</code>.</p>
    </div>
  </div>
</div>

<!--
Experimental: five more chat adapters on the same contract, screen plans, shared screen verbs, the website's views — plus the desktop tray, an unpublished Tauri 2 app in desktop/, not a feature.
-->

---

<div class="kicker">12 / Quick Start</div>

# Wire It In

<div class="grid-split grid-split-tight">
  <div>

```toml
[dependencies]
adk-surface = { version = "3.0.0", features = ["web"] }
```

```rust
let source = LocalSource::builder("adk-rust")
    .sessions(sessions)
    .approvals(approvals)
    .kernel(kernel.clone(), "adk-rust")
    .build()?;
let engine = SurfaceEngine::builder(Arc::new(source))
    .places([Place::phone(), Place::chat("Telegram")])
    .build();
```

  </div>
  <div>

```rust
// The web home's API beside the kernel's own
// routes, behind the server's auth middleware,
// and its page at /ui/.
let builder = builder
    .add_api_routes(adk_kernel::control::router(kernel))
    .add_api_routes(adk_surface::web::router(engine.clone()))
    .add_root_routes(adk_surface::web::home());

// A chat adapter answers in process, with its
// channel as the origin.
let me = Caller::human("ana", SurfaceKind::Chat,
    Origin::Chat { channel: "Telegram".into() });
for card in engine.decisions(&me).await? {
    println!("{} · {} · {}", card.heading,
        card.agent.display_name, card.risk_text);
}
```

  </div>
</div>

<div v-click class="pdf-card-blue" style="margin-top: 1rem;">
  <p style="margin: 0;">
    <strong>Three moves:</strong> build a <code>LocalSource</code> around your kernel, build one engine with the places you answer from, mount <code>web::router</code> and <code>web::home()</code> on your <code>ServerBuilder</code>.
  </p>
</div>

<!--
The real quick start: features web, a LocalSource over your kernel, one engine, routes mounted behind your auth middleware — then decisions as cards, in process.
-->

---

<div class="kicker kicker-teal">13 / Chat</div>

# The Telegram Doorbell

<div class="grid-split grid-split-tight">
  <div>

```rust
let telegram = TelegramAdapter::builder(
    std::env::var("TELEGRAM_BOT_TOKEN")?,
).build()?;
let gateway = ChannelGateway::builder(
        Arc::new(kernel),
        Arc::new(InMemoryChannelBindingStore::new()),
    )
    .sink(Arc::new(telegram.clone()))
    .home_url("http://127.0.0.1:8080/ui/")
    .doorbell(doorbell)
    .build();
gateway.start().await?;
telegram.start(gateway).join().await?;
```

  </div>
  <div class="stack-compact">
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">The Card</h3>
      <p>"Waiting for you · since 18:00", the call in plain words ("Write file"), agent and risk, <strong>Allow once</strong> / <strong>Deny</strong> — low and medium risk only, never the call's arguments (S-I5).</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal">Only a Pressed Button Answers</h3>
      <p>Typed text is a message. Groups, bots, edits and media are ignored; <code>/start</code> loses a deep link's payload (S-I6).</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">One Answer, Every Window</h3>
      <p>The answer log tells every other surface "You said yes in Telegram". <code>adk-rust up</code> starts it when <code>TELEGRAM_BOT_TOKEN</code> is set.</p>
    </div>
  </div>
</div>

<!--
TelegramAdapter is the kernel's ChannelSink for the telegram channel, reading updates by long polling. The gateway pairs accounts, starts turns, answers decisions and stops everything — and the answer log tells every other window where it was given.
-->

---
layout: cover
class: dark-bookend bookend-left
---

<div class="bookend-eyebrow">Beta since 3.0.0 &nbsp;•&nbsp; STABILITY.md &nbsp;•&nbsp; docs.rs/adk-surface</div>

# Decide Once.<br />Show It Everywhere.

<p class="bookend-subtitle">
Feed, projection, commands and rules under every window — with an audit record behind every answer, and the version seen on every decision.
</p>

<div class="bookend-bar"></div>

<!--
Beta is new in 3.0.0; verb-ui and the WhatsApp, Slack, Discord, Matrix and Teams adapters are Experimental. Apache-2.0. Details in STABILITY.md on the adk-rust repo.
-->
