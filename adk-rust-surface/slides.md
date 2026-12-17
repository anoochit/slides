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

<div class="bookend-eyebrow">adk-surface 3.0.0 &nbsp;•&nbsp; ADK-Rust Spec 3.3</div>

# Agent Surfaces<br />for ADK-Rust

<p class="bookend-subtitle">
Wire your kernel once — the web home, the terminal, chat, the phone and voice all show the same decision, in the same words, with the same audit.
</p>

<div class="bookend-bar"></div>

<!--
For anyone building an agent on ADK-Rust: you decide once, from anywhere, and every window a person opens onto your agent shows who made it.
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
      <strong>Decide once:</strong> A decision is made once, from any surface, audited with its caller.
    </p>
    <p>
      <strong>Same projection:</strong> Every surface draws the same cards, rows, status and briefing.
    </p>
    <p>
      <strong>Rules in the engine:</strong> What a surface may decide is enforced, not rendered.
    </p>
  </div>
</div>

<!--
Every window you would otherwise hand-roll — renderer logic, ordering, wording, audit — is the engine's job. You ship the agent; the windows come with it.
-->

---

<div class="kicker">02 / What You Wire</div>

# Your Engine Hands Every Window Three Things

<div class="table-wrap">

| Part | What | Where |
| --- | --- | --- |
| **Feed** | A session's events numbered by position in the session store — snapshot then live tail, resumable after the last `seq` seen | `SurfaceEngine::feed`, `SurfaceEngine::thread` |
| **Projection** | Decision cards, thread items, agent rows, the status line and the "While you were away" briefing, in the words of spec §8 | `model`, `words` |
| **Commands** | Decide at the version seen, send, queue, stop all, resume all, change the mode — each with its caller's `Subject` and `Origin`, audited | `SurfaceEngine::execute`, `Command` |

</div>

<div v-click class="pdf-card-blue" style="margin-top: 1rem;">
  <p style="margin: 0;">
    <strong>Always compiled.</strong> What each surface may decide (§7.2) and the rules on every surface (§7.4) are enforced by the engine in <code>rules</code>, not left to renderers.
  </p>
</div>

<!--
SurfaceEngine is always compiled — it is not behind a feature flag. Feed, Projection, Commands: the same three things for every surface, per spec 3.3 section 6.
-->

---

<div class="kicker kicker-teal">03 / System Topology</div>

# The Source Seam

<div class="grid-topology">
  <div class="topology-list">
    <div v-click>
      <h3 class="text-accent-blue">1. Source Trait</h3>
      <p>What your agent plugs into — the seam between the engine and what it shows: session store, approval service, kernel, harness or runner (spec 3.3 §6).</p>
    </div>
    <div v-click>
      <h3 class="text-accent-teal">2. LocalSource</h3>
      <p>Surfaces in the same process as the agents: session store, approval service, and whichever of an in-process <code>Kernel</code>, <code>Harness</code> or <code>Runner</code> runs the turns.</p>
    </div>
    <div v-click>
      <h3 class="text-accent-blue">3. ControlSource</h3>
      <p>A terminal or a home attached to a kernel elsewhere — over its socket, named pipe or HTTP (spec 3.2 §7.11).</p>
    </div>
  </div>
  <div class="visual-frame">

```mermaid {scale: 0.54}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart TB
    subgraph src ["Source (the seam)"]
        LS["LocalSource<br/>kernel / harness / runner"]
        CS["ControlSource<br/>socket · pipe · HTTP"]
    end
    SE["SurfaceEngine<br/>feed · projection · commands"]
    LS --> SE
    CS --> SE
    SE --> Rules["rules<br/>§7.2 · §7.4"]
    SE --> SURF["web · tui · channels<br/>mobile · voice · workflow · genui"]
    Rules --> SURF
```

  </div>
</div>

<!--
Two sources, one engine. LocalSource for in-process agents, ControlSource when the kernel lives elsewhere. Both feed the same SurfaceEngine, which enforces the rules before anything reaches a renderer.
-->

---

<div class="kicker">04 / Feed</div>

# Snapshot, Then Live Tail

<div class="grid-3">
  <div v-click class="pdf-card card-col">
    <div class="step-num">01</div>
    <h3 class="text-accent-blue">Numbered Events</h3>
    <p>A session's events are numbered by their position in the session store — ordering comes from the store, not the renderer.</p>
  </div>
  <div v-click class="pdf-card card-col">
    <div class="step-num step-num-teal">02</div>
    <h3 class="text-accent-teal">Resumable</h3>
    <p>Each frame resumes after the last <code>seq</code> seen. A reconnect or a second window picks up exactly where it left off.</p>
  </div>
  <div v-click class="pdf-card-blue card-col">
    <div class="step-num">03</div>
    <h3 class="text-accent-blue">Poll Fallback</h3>
    <p><code>DEFAULT_POLL_INTERVAL</code> sets how often the feed reads the session store when the source has nothing faster.</p>
  </div>
</div>

<div v-click class="pdf-card" style="margin-top: 1.5rem;">
  <p style="margin: 0;">
    <strong><code>FeedFrame</code></strong> carries one frame of a session's feed: the snapshot, then the live tail. A turn that ended in an error arrives as a <code>TurnFailure</code>, shown where the agent's reply would have been.
  </p>
</div>

<!--
The feed is a numbered, resumable stream: snapshot first, live tail after. Turn failures render in the thread as the reply would have, so a broken turn is visible, not silent.
-->

---

<div class="kicker kicker-teal">05 / Projection</div>

# Cards, Threads, Rows, Status, Briefing

<div class="grid-4">
  <div v-click class="pdf-card-white card-stack">
    <h3 class="text-accent-blue">Decision Cards</h3>
    <p><code>DecisionCard</code>, <code>CardDetail</code>, <code>CardHint</code> — the definition on the decision, every field from the kernel's inbox entry, never from the model.</p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <h3 class="text-accent-teal">Thread Items</h3>
    <p><code>ThreadItem</code>, <code>FeedEntry</code>, <code>Speaker</code>, <code>ModeView</code> — the conversation as it is numbered by the store.</p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <h3 class="text-accent-blue">Agent Rows</h3>
    <p><code>AgentRow</code>, <code>AgentStatus</code>, <code>AgentLife</code>, <code>Avatar</code> — the roster, projected from <code>AgentState</code>.</p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <h3 class="text-accent-teal">Status &amp; Briefing</h3>
    <p><code>StatusLine</code>, <code>Briefing</code>, <code>BriefingLine</code>, <code>SpendView</code> — including the "While you were away" briefing.</p>
  </div>
</div>

<div v-click class="pdf-card-blue" style="margin-top: 1.5rem;">
  <p style="margin: 0;">
    <strong><code>model</code> draws, <code>words</code> says.</strong> <code>words</code> holds the words every surface shows (spec 3.3 §8) — the same sentence in the browser, the terminal and the phone.
  </p>
</div>

<!--
Projection is split in two: model holds the types every surface draws from, words holds the exact phrasing from spec section 8. One wording, every surface.
-->

---

<div class="kicker">06 / Commands &amp; Audit</div>

# Decide at the Version Seen

<div class="grid-split">
  <div>

```rust
let me = Caller::human("ana", SurfaceKind::Phone, Origin::Touch);

// Decide at the version seen, send, queue,
// stop all, resume all, change the mode —
// each with its caller's subject and Origin.
let outcome = engine.execute(&me, command).await?;
```

  </div>
  <div class="stack-compact">
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">Caller + Origin</h3>
      <p>Every command runs as an authenticated <code>Caller</code>; its subject, surface and <code>Origin</code> reach the audit record, so "What your agents did" can say "from Telegram".</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal">Audit Actions</h3>
      <p><code>SURFACE_AUDIT_SEND</code>, <code>STOP_ALL</code>, <code>RESUME_ALL</code>, <code>SET_MODE</code>, <code>STEER</code>, <code>STOP_TURN</code> — written before the action takes effect.</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">Answers &amp; Rules</h3>
      <p><code>AnswerLog</code> records how each answer was given; <code>rules</code> enforces what each surface may decide (§7.2) and the rules on every surface (§7.4).</p>
    </div>
  </div>
</div>

<!--
Nothing is decided by a renderer. Commands go through execute with an authenticated caller, the audit action is written before the action takes effect, and the rules module decides what that surface is allowed to do at all.
-->

---

<div class="kicker kicker-teal">07 / Surfaces</div>

# Where Your Agent Shows Up (Beta)

<div class="table-wrap">

| Feature | Surface | Notes |
| --- | --- | --- |
| `web` | The web home — HTTP API under `/api/surface` + OpenAPI document, page at `/ui/` | Mounted with `ServerBuilder::add_api_routes` / `add_root_routes` |
| `tui` | The terminal: full screen, inline and JSON lines, decisions answered by key, light and dark | The `adk-rust` binary's `tui` feature |
| `channels` | Chat: the Telegram adapter over the kernel's channel contract | `channels::TelegramAdapter` |
| `mobile` | The phone: web home installed, Web Push from the person's own kernel, pairing QR, "Confirm it's you" | Implies `web` |
| `voice` / `voice-live` | Spoken "allow once" / "deny" with a cancel window; `voice-live` compiles Gemini Live + OpenAI Realtime | View's socket served with `web` |
| `workflow` | The workflow observer: a graph agent's runs, steps and forks, card hints for governed nodes | Runs tab routes with `web` |
| `genui` / `genui-apps` | Agent-drawn UI: A2UI v0.9.1, the `forms` 1.0 catalog, validator that keeps approval controls out of drawings; MCP apps framed on their own origin | `genui-apps` implies `genui` + `web` |

</div>

<!--
Beta surfaces: web, tui, Telegram chat, mobile, voice, workflow observer and genui. Each is one cargo feature flag on the same engine — your agent gains a window, not a code path.
-->

---

<div class="kicker">08 / Surfaces</div>

# More Windows for Your Agent (Experimental)

<div class="grid-workforce">
  <div class="pdf-card pdf-card-compact">
    <div class="kicker kicker-teal">Chat Adapters</div>
    <div class="pill-wrap">
      <span class="roster-pill">whatsapp</span>
      <span class="roster-pill">slack</span>
      <span class="roster-pill">discord</span>
      <span class="roster-pill">matrix</span>
      <span class="roster-pill">teams</span>
    </div>
  </div>
  <div class="pdf-card pdf-card-compact">
    <div class="kicker">Screen &amp; Vision</div>
    <div class="pill-wrap">
      <span class="roster-pill">computer-use</span>
      <span class="roster-pill">vision-camera</span>
    </div>
  </div>
  <div class="pdf-card pdf-card-compact">
    <div class="kicker kicker-teal">Site &amp; Shared Actions</div>
    <div class="pill-wrap">
      <span class="roster-pill">website</span>
      <span class="roster-pill">verb-ui</span>
    </div>
  </div>
</div>

<div class="stack-list">
  <div v-click class="pdf-card-white feature-row">
    <div>
      <h3 class="text-accent-blue">computer-use — Screen Plans on Decision Cards</h3>
      <p>A previewed plan of desktop actions parks as one card, decided with one answer through <code>Harness::decide_held_screen_plan</code>, with the plan's binding on every step.</p>
    </div>
  </div>
  <div v-click class="pdf-card-white feature-row">
    <div>
      <h3 class="text-accent-teal">verb-ui — One Governed Path</h3>
      <p><code>verbs::VerbRegistry</code>: snoozing something in Coming up from the home, the terminal, voice and an agent — always through the governed path.</p>
    </div>
  </div>
  <div v-click class="pdf-card-white feature-row">
    <div>
      <h3 class="text-accent-blue">website — The Site's Views</h3>
      <p>Web editor, onboarding, charter cards, site view and weekly review over <code>adk-website</code>'s desk, at <code>web::website::router</code>. Implies <code>web</code>.</p>
    </div>
  </div>
</div>

<!--
Experimental flags: five more chat adapters over the same channel contract, computer-use screen plans, the live camera pipeline, the website's views, and shared screen verbs.
-->

---

<div class="kicker kicker-teal">09 / Live Camera</div>

# The Camera Surface (spec 3.7 §8.2)

<div class="grid-3">
  <div v-click class="pdf-card card-col">
    <div class="step-num">01</div>
    <h3 class="text-accent-blue">Facts, Hub, View Model</h3>
    <p><code>camera</code>: a camera source's facts, the hub that drops every frame of a camera switched off or paused by Stop all, and the view model.</p>
  </div>
  <div v-click class="pdf-card card-col">
    <div class="step-num step-num-teal">02</div>
    <h3 class="text-accent-teal">Built with `cameras`</h3>
    <p>Routes are served with <code>web</code> once the engine is built with <code>SurfaceEngineBuilder::cameras</code>.</p>
  </div>
  <div v-click class="pdf-card-blue card-col">
    <div class="step-num">03</div>
    <h3 class="text-accent-blue">Frame Pipeline</h3>
    <p>With <code>vision-camera</code>, <code>camera::PipelineCameras</code> runs each camera through adk-vision's <code>StreamPipeline</code> and reports what it measured.</p>
  </div>
</div>

<div v-click class="pdf-card" style="margin-top: 1.5rem;">
  <p style="margin: 0;">
    <strong>Evidence on the card.</strong> <code>CardMedia</code> and <code>EvidenceImage</code> show what would leave after redaction: what was covered, where it goes, what it costs, how long it is kept — and <code>short_digest</code> renders <code>sha256:c52ca5…ce7550</code>.
  </p>
</div>

<!--
The camera surface is spec 3.7's: facts, a hub that respects Stop all, and a view model. On the vision-camera flag it runs on adk-vision's frame pipeline.
-->

---

<div class="kicker">10 / Feature Flags</div>

# What Implies What

<div class="table-wrap">

| Feature | Implies | Served together with |
| --- | --- | --- |
| `mobile` | `web` | Web Push from the person's own kernel, pairing QR codes |
| `website` | `web` | `web::website::router` |
| `genui-apps` | `genui`, `web` | Framed sandboxed apps on their own origin |
| `whatsapp` `slack` `discord` `matrix` `teams` | `channels` | Same kernel channel contract as Telegram |
| `voice-live` | `voice` | Gemini Live + OpenAI Realtime compiled in |
| `verb-ui` | — | With `web`: `web::verbs::router` |
| `workflow` | — | With `web`: the Runs tab's routes |
| `camera` | — | With `web`: `SurfaceEngineBuilder::cameras` |

</div>

<!--
Feature flags compose: the phone and the site imply the web home, the five new chat adapters imply channels, and voice-live adds the live providers on top of voice.
-->

---

<div class="kicker kicker-teal">11 / Enabling Surfaces</div>

# Turning the Windows On

<div class="grid-split grid-split-tight">
  <div>

```toml
# Cargo.toml — pick the windows you open
[dependencies]
adk-surface = { version = "3.0.0", features = [
    "web",       # HTTP API + page
    "tui",       # terminal
    "mobile",    # phone (implies web)
    "voice",     # spoken allow / deny
    "channels",  # Telegram doorbell
] }
```

  </div>
  <div>

```rust
// One engine — every window serves from it
let engine = SurfaceEngine::builder(Arc::new(source)).build();

// web: HTTP API under /api/surface + OpenAPI,
//      page at /ui/
let server = ServerBuilder::new(engine)
    .add_api_routes()   // mounted, not hand-rolled
    .add_root_routes()
    .build()?;
```

  </div>
</div>

<div class="grid-3" style="margin-top: 1.25rem;">
  <div v-click class="pdf-card pdf-card-tight">
    <h3 class="text-accent-blue">tui</h3>
    <p>Full screen, inline or JSON lines, decisions answered by key — the <code>adk-rust</code> binary's <code>tui</code> feature. No server to mount.</p>
  </div>
  <div v-click class="pdf-card pdf-card-tight">
    <h3 class="text-accent-teal">mobile</h3>
    <p>Implies <code>web</code>; <code>mobile::router</code> adds pairing QR codes, Web Push from the person's own kernel and "Confirm it's you".</p>
  </div>
  <div v-click class="pdf-card pdf-card-tight">
    <h3 class="text-accent-blue">voice</h3>
    <p>With <code>web</code>: <code>voice::router</code> and <code>voice::socket_routes</code> serve the view's socket for spoken answers.</p>
  </div>
</div>

<!--
Features are cargo flags. Web mounts through ServerBuilder, the terminal needs no server, mobile and voice plug their routers in next to the web home.
-->

---

<div class="kicker kicker-teal">12 / Quickstart</div>

# Drop It Into Your Agent

<div class="grid-split grid-split-tight">
  <div>

```rust
use std::sync::Arc;
use adk_core::{InMemoryApprovalStore, StoreApprovalService};
use adk_session::InMemorySessionService;
use adk_surface::{Caller, LocalSource, Origin, SurfaceEngine, SurfaceKind};

let source = LocalSource::builder("adk-rust")
    .sessions(Arc::new(InMemorySessionService::new()))
    .approvals(Arc::new(StoreApprovalService::new(Arc::new(InMemoryApprovalStore::new()))))
    .build()?;
let engine = SurfaceEngine::builder(Arc::new(source)).build();

let me = Caller::human("ana", SurfaceKind::Phone, Origin::Touch);
let status = engine.status(&me, None).await?;
assert_eq!(status.decisions, 0);
```

  </div>
  <div class="stack-compact">
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">1. Build a Source</h3>
      <p><code>LocalSource::builder</code> takes the session store the feed numbers events from, and the approval service decisions go through.</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal">2. Build the Engine</h3>
      <p><code>SurfaceEngine::builder(source).build()</code> — no feature flag needed, the engine is always compiled.</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">3. Read as a Caller</h3>
      <p>Every read and command carries a <code>Caller</code>: subject, <code>SurfaceKind</code> and <code>Origin</code> — all the way to the audit record.</p>
    </div>
  </div>
</div>

<!--
Your agent's harness stays as it is: wrap it in a LocalSource, build the engine, read status as an authenticated caller. Ten lines, no renderer in sight.
-->

---

<div class="kicker">13 / Sample</div>

# Your Agent, Answered From Anywhere

<div class="grid-split grid-split-tight">
  <div>

```rust
// 1. Your harness runs the turns — wire it in
let source = LocalSource::builder("adk-rust")
    .sessions(Arc::new(InMemorySessionService::new()))
    .approvals(Arc::new(StoreApprovalService::new(
        Arc::new(InMemoryApprovalStore::new()))))
    .harness(Arc::new(harness))   // or .kernel(..) / .runner(..)
    .build()?;
let engine = SurfaceEngine::builder(Arc::new(source)).build();
engine.serve(Served::Website);    // name mounted parts

// 2. A person opens the web home
let me = Caller::human("ana", SurfaceKind::Web, Origin::Pointer);

// 3. What waits for them — decision cards, oldest first
for card in engine.decisions(&me).await? {
    println!("{} · {}", card.heading, card.status_text);
}
```

  </div>
  <div class="stack-compact">
    <div>

```rust
// 4. Answer at the version seen
let out = engine.execute(&me, Command::Decide {
    decision_id: id,
    version,                    // as the card showed it
    answer: Answer::AllowOnce,
    edited_args: None,
    reason: None,
    expanded: true,             // call shown in full
    evidence: vec![],           // digests shown
}).await?;
```

    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">Same card, any window</h3>
      <p>The Telegram doorbell, the terminal or the phone answers the same decision — the version seen, the rules of §7.2, and <code>SURFACE_AUDIT_ANSWER</code> written before it takes effect.</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal">A running turn takes Send</h3>
      <p><code>Command::Send</code> reaches a running turn as a steer; <code>Queue</code> waits for the session to be free. Oldest first, exactly once.</p>
    </div>
  </div>
</div>

<!--
End to end: wire your harness into LocalSource, build one engine, read the decision cards as an authenticated caller, answer at the version seen. Everything after that — ordering, rules, audit, every renderer — is the engine's.
-->

---
layout: cover
class: dark-bookend bookend-left
---

<div class="bookend-eyebrow">Beta since 3.0.0 &nbsp;•&nbsp; docs.rs/adk-surface</div>

# Decide Once.<br />Show It Everywhere.

<p class="bookend-subtitle">
Your agent decides once — feed, projection and commands reach every window, rules enforced by the engine, every answer in the audit.
</p>

<div class="bookend-bar"></div>

<!--
Beta is new in 3.0.0. verb-ui and the WhatsApp, Slack, Discord, Matrix and Teams adapters are Experimental. Details in STABILITY.md on the adk-rust repo.
-->
