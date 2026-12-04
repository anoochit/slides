---
theme: seriph
colorSchema: light
title: "Google ADK Artifacts: Applying Binary Blobs in AI Agents"
info: |
  ## Google ADK Artifacts: Applying Binary Blobs in AI Agents
  What artifacts are, how to wire them into a Runner, and seven real patterns for putting them to work in production agents.
fonts:
  sans: Inter
  serif: Space Grotesk
  mono: JetBrains Mono
  weights: '400,500,600,700'
drawings:
  persist: false
transition: fade-out
mdc: true
duration: 25min
layout: cover
class: dark-bookend bookend-left
---

<div class="bookend-eyebrow">Google Agent Development Kit · ArtifactService</div>

# Google ADK Artifacts:<br />Bytes Out of the Prompt

<p class="bookend-subtitle">
Named, versioned binary blobs managed by an ArtifactService — and seven real patterns for applying them in AI agents.
</p>

<div class="bookend-bar"></div>

<!--
Welcome. Today we look at ADK's ArtifactService: what artifacts are, the one wiring step that makes them work, and seven distinct ways to apply them — from pipeline handoffs to GDPR erasure.
-->

---

<div class="kicker">01 / The Problem</div>

# Bytes That Don't Fit in a Chat Message

<div class="grid grid-cols-3 gap-4 mt-6">
  <div v-click class="pdf-card flex flex-col gap-3">
    <h3 class="!m-0 text-accent-blue">The Usual Wall</h3>
    <p class="!m-0 !text-[0.85rem]">
      A 900 KB chart. A 4 MB uploaded PDF. A generated report. An intermediate table a later pipeline stage needs.
    </p>
  </div>
  <div v-click class="pdf-card flex flex-col gap-3">
    <h3 class="!m-0 text-accent-slate">The Instinct</h3>
    <p class="!m-0 !text-[0.85rem]">
      Base64 it into <code>session.state</code>, or paste it into the next prompt. It always “works” — exactly once.
    </p>
  </div>
  <div v-click class="pdf-card-blue flex flex-col gap-3">
    <h3 class="!m-0 text-accent-blue">The Cost</h3>
    <p class="!m-0 !text-[0.85rem]">
      A bloated session document, a token bill that scales with file sizes, and a model trying to reason about a data URI.
    </p>
  </div>
</div>

<div v-click class="pdf-card-white mt-5 flex items-center gap-4 !py-3.5 !px-5">
  <svg class="w-6 h-6 text-accent-teal shrink-0" viewBox="0 0 24 24" fill="currentColor">
    <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
  </svg>
  <p class="!m-0 !text-[0.88rem]">
    ADK has a dedicated primitive for this: <strong>Artifacts</strong> — named, versioned binary blobs referenced from state as plain strings.
  </p>
</div>

<!--
Every agent project hits the same wall: the output is too big for a chat message. The usual workarounds all bloat state and tokens. ADK's answer is a separate primitive — artifacts — referenced by pointer.
-->

---

<div class="kicker kicker-teal">02 / The Mechanism</div>

# Two Channels, Two Kinds of Data

<div class="grid grid-cols-2 gap-6 items-stretch mt-4">
  <div v-click class="pdf-card flex flex-col gap-2.5">
    <div class="kicker !mb-1">session.state</div>
    <h2 class="!m-0 !text-[1.05rem]">Holds pointers</h2>
    <p class="!m-0 !text-[0.85rem]">
      A filename, a version number, a caption, a size. Small, serializable, cheap to send to a model — about 40 characters instead of 900 KB.
    </p>
  </div>
  <div v-click class="pdf-card-blue flex flex-col gap-2.5">
    <div class="kicker kicker-teal !mb-1">ArtifactService</div>
    <h2 class="!m-0 !text-[1.05rem]">Holds bytes</h2>
    <p class="!m-0 !text-[0.85rem]">
      Images, PDFs, audio, CSV exports, generated reports. Loaded only when something explicitly asks for them — never by accident.
    </p>
  </div>
</div>

<div v-click class="pdf-card-white mt-5 flex items-center gap-4 !py-3.5 !px-5">
  <svg class="w-6 h-6 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8l-6-6zm-3.5 14.5-2.5-2.5 2.5-2.5 1.06 1.06L10.12 14l1.44 1.44-1.06 1.06zm3 0-1.06-1.06L13.88 14l-1.44-1.44 1.06-1.06L16 14l-2.5 2.5zM13 9V3.5L18.5 9H13z"/>
  </svg>
  <p class="!m-0 !text-[0.88rem]">
    <strong>Rule of thumb:</strong> if a value would not survive being printed in a log, it belongs in an artifact, not in <code>session.state</code>.
  </p>
</div>

<!--
The artifact/state split is what stops prompt pollution: state says what exists and where; artifacts hold what it weighs. The log test tells you which side a value belongs on.
-->

---

<div class="kicker">03 / Core Mechanics</div>

# Five Facts Worth Knowing

<div class="grid grid-cols-5 gap-3 mt-6">
  <div v-click class="pdf-card !p-3.5 flex flex-col">
    <div class="step-num">01</div>
    <h3 class="!text-[0.9rem]">Delegated storage</h3>
    <p class="!m-0 !text-[0.76rem] break-words"><code>InMemory</code> while iterating; <code>GcsArtifactService</code> in production.</p>
  </div>
  <div v-click class="pdf-card !p-3.5 flex flex-col">
    <div class="step-num step-num-teal">02</div>
    <h3 class="!text-[0.9rem]">Part payloads</h3>
    <p class="!m-0 !text-[0.76rem] break-words">Bytes + MIME type in <code>inline_data</code>. The MIME type — not the extension — is the contract.</p>
  </div>
  <div v-click class="pdf-card !p-3.5 flex flex-col">
    <div class="step-num">03</div>
    <h3 class="!text-[0.9rem]">Fully versioned</h3>
    <p class="!m-0 !text-[0.76rem] break-words">Every save increments. Load the latest, or pin <code>version=N</code> exactly.</p>
  </div>
  <div v-click class="pdf-card !p-3.5 flex flex-col">
    <div class="step-num step-num-teal">04</div>
    <h3 class="!text-[0.9rem]">Namespaced keys</h3>
    <p class="!m-0 !text-[0.76rem] break-words">Scoped to app + user + session; <code>user:</code> prefix widens it to all of a user's sessions.</p>
  </div>
  <div v-click class="pdf-card-blue !p-3.5 flex flex-col">
    <div class="step-num">05</div>
    <h3 class="!text-[0.9rem]">On the event</h3>
    <p class="!m-0 !text-[0.76rem] break-words">Saves land as <code>artifact_delta == {filename: version}</code> — your run log documents it for free.</p>
  </div>
</div>

<div class="grid grid-cols-2 gap-6 mt-5">
  <div v-click class="pdf-card-white !py-3 !px-4">
    <p class="!m-0 !text-[0.82rem]">
      <strong>Storage is delegated:</strong> <code>InMemoryArtifactService</code> for local development, <code>GcsArtifactService</code> for durable Google Cloud Storage.
    </p>
  </div>
  <div v-click class="pdf-card-white !py-3 !px-4">
    <p class="!m-0 !text-[0.82rem]">
      <strong>Re-saving is additive:</strong> saving <code>chart.png</code> again creates version 4 without destroying version 3.
    </p>
  </div>
</div>

<!--
Five mechanics: delegated storage, Part payloads keyed by MIME type, per-file versioning, namespaced filenames, and artifact_delta recorded on every event. Re-saving never destroys history.
-->

---

<div class="kicker kicker-teal">04 / The One Non-Negotiable Step</div>

# Wiring: `artifact_service=` on the Runner

<div class="grid grid-cols-[1.05fr_1fr] gap-8 items-center mt-3">
  <div>

```python
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.adk.artifacts import InMemoryArtifactService  # or GcsArtifactService

session_service = InMemorySessionService()
artifact_service = InMemoryArtifactService()  # swap for Gcs in prod

runner = Runner(
    agent=root_agent,
    app_name="my_agent_app",
    session_service=session_service,
    artifact_service=artifact_service,  # this line is the feature switch
)
```

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.92rem] !mb-1 text-accent-blue">No service, no artifacts</h3>
      <p class="!m-0 !text-[0.8rem]">
        Calling <code>save_artifact</code> / <code>load_artifact</code> / <code>list_artifact_keys</code> without a configured service raises <code>ValueError</code> — often in production, at first use.
      </p>
    </div>
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.92rem] !mb-1 text-accent-teal">InMemory while iterating</h3>
      <p class="!m-0 !text-[0.8rem]">Fast and zero-config — and everything vanishes on restart. Swap before deploy.</p>
    </div>
    <div v-click class="pdf-card-blue !py-3 !px-4">
      <h3 class="!text-[0.92rem] !mb-1 text-accent-blue">GcsArtifactService in production</h3>
      <p class="!m-0 !text-[0.8rem]">
        Required for anything that must survive deploys, share across sessions via <code>user:</code>, or be audited later.
      </p>
    </div>
  </div>
</div>

<!--
One line on the Runner is the feature switch. Forget it and every artifact call raises ValueError — usually discovered in production. Use InMemory while iterating, GCS in production.
-->

---

<div class="kicker">05 / Framework I/O</div>

# Reading &amp; Writing From Inside ADK

<div class="grid grid-cols-[1.15fr_1fr] gap-7 items-start mt-3">
  <div>
    <div class="kicker !mb-2">Write — via injected ToolContext</div>

```python
import google.genai.types as types
from google.adk.tools import ToolContext

async def save_attachment(tool_context: ToolContext, filename: str,
                          content_b64: str, mime_type: str) -> dict:
    """Persist a user-uploaded file as a session artifact."""
    artifact = types.Part.from_bytes(
        data=base64.b64decode(content_b64),
        mime_type=mime_type,   # "application/pdf", "image/png", ...
    )
    version = await tool_context.save_artifact(
        filename=filename, artifact=artifact)

    # Reference, not bytes, so later turns know the file exists.
    tool_context.state["last_attachment"] = {
        "filename": filename, "version": version}
    return {"filename": filename, "version": version}
```

  </div>
  <div class="flex flex-col gap-4">
    <div>
      <div class="kicker kicker-teal !mb-2">Read side</div>

```python
part = await context.load_artifact("report.pdf")          # latest
part = await context.load_artifact("report.pdf",
                                   version=0)             # pinned
keys = await context.list_artifact_keys()
# ["contract.pdf", "user:profile.png"]
```

  </div>
    <div v-click class="pdf-card !py-3 !px-4">
      <p class="!m-0 !text-[0.82rem]">
        Tools and callbacks get the methods through their injected context — <code>ToolContext</code>, <code>CallbackContext</code>. That is the whole primitive.
      </p>
    </div>
    <div v-click class="pdf-card-blue !py-3 !px-4">
      <p class="!m-0 !text-[0.82rem]">
        The state value written alongside is a <strong>pointer</strong> — a filename and version, never the payload.
      </p>
    </div>
  </div>
</div>

<!--
Tools and callbacks receive save_artifact, load_artifact and list_artifact_keys through their injected context. Wrap bytes as a genai Part with a correct MIME type, save it, and store only the reference in state.
-->

---

<div class="kicker kicker-teal">06 / Way 1 · Pipeline Handoffs</div>

# Move Data Between Stages Without Polluting Prompts

<div class="grid grid-cols-[1fr_1fr] gap-7 items-center mt-2">
  <div class="visual-frame">

```mermaid {scale: 0.48}
%%{init: {'theme': 'base', 'themeVariables': { 'background': 'transparent', 'primaryColor': '#eff6ff', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#2563eb', 'lineColor': '#64748b', 'secondaryColor': '#f0fdfa', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#f8fafc', 'fontFamily': 'Inter, sans-serif' }}}%%
flowchart TB
    P["Producer<br/>render_chart()"] -->|"save_artifact"| A[("chart.png v3<br/>900 KB binary")]
    P -->|"state: chart_file · chart_version<br/>chart_caption"| C["Consumer<br/>narrative stage"]
    A -.->|"load_artifact inside a tool"| T["inspect tool"]
    T -->|"text findings only"| C
```

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card-white !py-2.5 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-blue">Option A — talk about it</h3>
      <p class="!m-0 !text-[0.78rem]">Reference the pointer and caption in the instruction. <strong>No bytes are loaded at all</strong> — usually enough.</p>
    </div>
    <div v-click class="pdf-card-white !py-2.5 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-teal">Option B — inject rendered text</h3>
      <p class="!m-0 !text-[0.78rem]"><code>{artifact.chart.png}</code> inserts the artifact's <em>text</em> content — correct for CSV/JSON, noise for a PNG.</p>
    </div>
    <div v-click class="pdf-card-white !py-2.5 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-blue">Option C — load bytes in a tool</h3>
      <p class="!m-0 !text-[0.78rem]">When a stage must genuinely process the file, bytes live in program memory; only the <em>findings</em> come back.</p>
    </div>
    <div v-click class="pdf-card !py-2.5 !px-4">
      <p class="!m-0 !text-[0.78rem]">
        <strong>Pin versions in pipelines:</strong> store <code>chart_version</code> and load with <code>version=…</code> so a re-run cannot change what the next stage analyzed.
      </p>
    </div>
  </div>
</div>

<!--
The canonical multi-agent use case: a chart stage produces a 900 KB PNG the narrative stage must account for but never see as bytes. Three escalating options — pick the cheapest that works — and pin versions in pipelines.
-->

---

<div class="kicker">07 / Way 2 · Attachments</div>

# Store Uploads as Artifacts, Keep Only a Reference

<div class="grid grid-cols-[1.1fr_1fr] gap-8 items-start mt-3">
  <div>
    <div class="kicker !mb-2">Session scope vs user: scope</div>

| Filename | Scope | Accessible from |
| --- | --- | --- |
| `"contract.pdf"` | Session (app + user + session) | Only that conversation |
| `"user:profile.png"` | User (app + user) | **Any** session of that user in the app |

  <div v-click class="pdf-card-white mt-4 !py-3 !px-4">
      <p class="!m-0 !text-[0.82rem]">
        A 4 MB PDF base64'd into state bloats every subsequent turn and can choke the <code>SessionService</code> on serialization. The session keeps only a filename string — the service resolves the namespace.
      </p>
    </div>
  </div>
  <div class="flex flex-col gap-3">
    <div class="kicker kicker-teal !mb-1">Serving bytes to the client</div>
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-blue">App endpoint</h3>
      <p class="!m-0 !text-[0.8rem]">Your API loads the artifact with <code>load_artifact</code> and streams it back — simplest; keep it authenticated per user. <code>adk api_server</code> ships one — next slide.</p>
    </div>
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-teal">Signed URLs (GCS)</h3>
      <p class="!m-0 !text-[0.8rem]">For large files, a short-lived signed URL lets bytes bypass your server entirely.</p>
    </div>
    <div v-click class="pdf-card-blue !py-3 !px-4">
      <p class="!m-0 !text-[0.8rem]">
        <strong>Never inline the blob</strong> into a message or state value for delivery — the model does not need the bytes to know a file exists.
      </p>
    </div>
  </div>
</div>

<!--
Conversation uploads live in artifacts; state keeps a filename. Session scope for per-conversation files, the user: prefix for genuinely cross-session files. The artifact service is your internal store — the browser still needs an authenticated fetch path.
-->

---

<div class="kicker kicker-teal">08 / Serving · ADK API Server</div>

# Show the Artifact, Not the Base64

<div class="grid grid-cols-[1.1fr_1fr] gap-8 items-start mt-3">
  <div>
    <div class="kicker !mb-2">Artifact REST endpoints</div>

| Method | Endpoint | Returns |
| --- | --- | --- |
| `GET` | `/artifacts` | `["chart.png", "user:profile.png"]` |
| `GET` | `/artifacts/chart.png` | latest `Part`, `data` base64 |
| `GET` | `/artifacts/chart.png?version=3` | pinned version |
| `GET` | `/artifacts/chart.png/versions` | `[0, 1, 2, 3]` |
| `POST` | `/artifacts` | save → `ArtifactVersion` |
| `DELETE` | `/artifacts/chart.png` | every version |

  <div v-click class="pdf-card-white mt-4 !py-3 !px-4">
    <p class="!m-0 !text-[0.82rem]">
      All under <code>/apps/{app}/users/{u}/sessions/{s}/artifacts</code>. The body is a <code>google.genai.types.Part</code> — <code>inlineData.data</code> is base64, <code>inlineData.mimeType</code> is the contract.
    </p>
  </div>
  </div>
  <div class="flex flex-col gap-3">
    <div class="kicker kicker-teal !mb-1">Delta → fetch → render</div>
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-blue">1 · Read the pointer</h3>
      <p class="!m-0 !text-[0.8rem]"><code>/run</code> returns <code>actions.artifactDelta == {filename: version}</code>; <code>/run_sse</code> splits it into a content event and a delta-only event.</p>
    </div>
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-teal">2 · Fetch and decode</h3>
      <p class="!m-0 !text-[0.8rem]">One GET per file, <code>?version=3</code> to pin it. <code>user:</code> names still need a session segment but resolve against app + user.</p>
    </div>
    <div v-click class="pdf-card-blue !py-3 !px-4">
      <p class="!m-0 !text-[0.8rem]">
        <strong>No auth on the server.</strong> Every session and artifact endpoint is open to whoever can reach the port — bind to <code>127.0.0.1</code> and put your own layer in front.
      </p>
    </div>
  </div>
</div>

<!--
The run only tells you that a filename and version exist. adk api_server exposes the store under /apps/…/sessions/…/artifacts, so the client fetches once, decodes the base64, and streams it back with the right Content-Type. The server itself has no authentication, so it stays on localhost or behind your own auth.
-->

---

<div class="kicker">09 / Way 3 · Tool Output Channels</div>

# The Three-Way Decision

<div class="mt-4">

| Pattern | Target consumer | Token cost | Max size | Best for |
| --- | --- | --- | --- | --- |
| **Inline multimodal `Part`** | The Gemini model itself | High (vision/audio encoder tokens) | ~20 MB | Charts to interpret, screenshots to inspect |
| **ADK artifact service** | Session user, later stages, sub-agents | **Zero** (out-of-band; ID returned) | 100 MB+ | Generated PDF reports, ZIP archives |
| **Signed Cloud Storage URL** | The end-user's browser | Minimal (a text URL) | Gigabytes | Video exports, large raw datasets |

</div>

<div v-click class="pdf-card-white mt-5 flex items-center gap-4 !py-3.5 !px-5">
  <svg class="w-6 h-6 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
    <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z"/>
  </svg>
  <p class="!m-0 !text-[0.88rem]">
    If the LLM only needs to tell the user a PDF is ready, <strong>return a link</strong>. Never pass PDF bytes into the context window.
  </p>
</div>

<!--
Tools that produce binary are the highest-leverage place to apply artifacts. The decision hinges on who consumes the payload: the model (inline), users and later stages (artifact), or the browser (signed URL).
-->

---

<div class="kicker kicker-teal">10 / Way 4 · Cross-Session Files</div>

# `user:` Artifacts as a Per-User File Store

<div class="grid grid-cols-[1.1fr_1fr] gap-8 items-start mt-3">
  <div>
    <div class="kicker !mb-2">Storage tiering at a glance</div>

| Need | Where |
| --- | --- |
| A flag for this conversation | state, no prefix |
| A preference across all of a user's sessions | state, `user:` prefix |
| A *file* the user owns | artifact, `user:` filename |
| A setting for every user of the app | state, `app:` prefix |
| Scratch for one invocation | state, `temp:` prefix |

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-blue">Write once, read anywhere</h3>
      <p class="!m-0 !text-[0.8rem]">
        A profile image, brand kit, or repeatedly edited contract template — saved in session A, readable from session Z.
      </p>
    </div>
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-teal">One enumeration call</h3>
      <p class="!m-0 !text-[0.8rem]">
        <code>list_artifact_keys()</code> returns session filenames <em>and</em> the user's <code>user:</code> files together.
      </p>
    </div>
    <div v-click class="pdf-card-blue !py-3 !px-4">
      <p class="!m-0 !text-[0.8rem]">
        Needs a durable service — <code>InMemoryArtifactService</code> makes “cross-session” a very short distance.
      </p>
    </div>
  </div>
</div>

<!--
With a durable service, a user-prefixed filename behaves like a small per-user file store. Combined with state prefixes this gives clean tiering: flags, preferences, files, app-wide settings, and per-invocation scratch.
-->

---

<div class="kicker">11 / Way 5 · Agent File Tools</div>

# File Tools Backed by Artifacts

<div class="grid grid-cols-[1.05fr_1fr] gap-8 items-start mt-3">
  <div>

```python
def list_files(ctx: ToolContext) -> dict:
    """List files saved for this session. Takes no arguments."""
    names = sorted(ctx.list_artifact_keys())
    return {"status": "success", "files": names,
            "summary": f"Workspace holds {len(names)} files."}

def read_file(name: str, ctx: ToolContext) -> dict:
    """Read a saved text artifact by name.

    Args:
        name (str): Relative filename, e.g. 'report.md'.
    """
    part = ctx.load_artifact(name)
    if part is None:
        return {"status": "error",
                "error_message": f"{name} not found."}
    text = part.inline_data.data.decode("utf-8")
    return {"status": "success", "name": name, "content": text}
```

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-blue">No path to traverse</h3>
      <p class="!m-0 !text-[0.8rem]">
        A raw-disk file tool must re-solve path confinement, traversal defense, quotas, and cleanup. Here the “path” is a key in a store already namespaced by app, user, and session — and already versioned and tenant-isolated.
      </p>
    </div>
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-teal">Scratch ≠ durable output</h3>
      <p class="!m-0 !text-[0.8rem]">
        Keep scratch directories (files edited and re-read <em>within</em> a session) separate from artifacts (durable, versioned outputs) — mixing them is how one session's data leaks into the next.
      </p>
    </div>
    <div v-click class="pdf-card-blue !py-3 !px-4">
      <p class="!m-0 !text-[0.8rem]">
        The tool returns a clean dictionary; the model never sees a filesystem, only names and text.
      </p>
    </div>
  </div>
</div>

<!--
A file tool that writes to raw disk re-solves isolation from scratch. Artifacts give you namespacing, versioning and tenant isolation for free — and there is no filesystem path to traverse.
-->

---

<div class="kicker kicker-teal">12 / Way 6 · Versioning</div>

# Versioning as Workflow History

<div class="grid grid-cols-[1fr_1.15fr] gap-8 items-center mt-4">
  <div>
    <div class="kicker !mb-2">Append-only draft history</div>

```python
# Three revisions of contract.pdf in one conversation
# produce v0, v1, v2 — all readable:

v2 = await ctx.load_artifact("contract.pdf",
                             version=2)   # earlier draft
latest = await ctx.load_artifact(
    "contract.pdf")                      # what user last saw
```

  <p class="!mt-3 !text-[0.82rem]">
    Interactive flows deliberately read <em>latest</em>; pipelines pin explicitly.
  </p>
  </div>
  <div class="flex flex-col gap-4">
    <div v-click class="pdf-card flex items-center gap-4 !py-3.5 !px-5">
      <svg class="w-7 h-7 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12.5 8c-2.65 0-5.05.99-6.9 2.6L2 7v9h9l-3.62-3.62c1.39-1.16 3.16-1.88 5.12-1.88 3.54 0 6.55 2.31 7.6 5.5l2.37-.78C21.08 11.03 17.15 8 12.5 8z"/>
      </svg>
      <div>
        <h3 class="!m-0 !mb-0.5">Rewind &amp; replay — for free</h3>
        <p class="!m-0 !text-[0.82rem]">After a bad turn, reload the previous version instead of recomputing it.</p>
      </div>
    </div>
    <div v-click class="pdf-card-blue flex items-center gap-4 !py-3.5 !px-5">
      <svg class="w-7 h-7 text-accent-teal shrink-0" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
      </svg>
      <div>
        <h3 class="!m-0 !mb-0.5">Reproducible stage inputs</h3>
        <p class="!m-0 !text-[0.82rem]">Pin <code>version=</code> anywhere a stage must reproduce an exact historical input.</p>
      </div>
    </div>
    <div v-click class="pdf-card !py-3.5 !px-5">
      <p class="!m-0 !text-[0.82rem]">
        A document-generation agent revising <code>contract.pdf</code> three times produces v0, v1, v2 — an audit trail you did not have to build.
      </p>
    </div>
  </div>
</div>

<!--
Because every save increments a version, artifacts double as an append-only draft history: rewind and replay semantics for free, and exact reproducibility wherever a version is pinned.
-->

---

<div class="kicker">13 / Way 7 · Lifecycle &amp; Privacy</div>

# The “Forget Me” Flow

<div class="grid grid-cols-[1.05fr_1fr] gap-8 items-start mt-3">
  <div>

```python
async def erase_user_artifacts(artifact_service,
                               app_name: str,
                               user_id: str) -> dict:
    """Delete every user-scoped artifact for one user."""
    filenames = await artifact_service.list_artifact_keys(
        app_name=app_name, user_id=user_id,
    )
    deleted = []
    for name in filenames:
        if not name.startswith("user:"):
            continue
        await artifact_service.delete_artifact(
            app_name=app_name, user_id=user_id,
            filename=name,
        )
        deleted.append(name)
    return {"deleted": deleted, "count": len(deleted)}
```

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-blue">Deletion exists — use it</h3>
      <p class="!m-0 !text-[0.8rem]">
        Unlike ADK's <code>MemoryService</code> (ingestion + search but <strong>no per-entry delete</strong>), the artifact service exposes deletion including version history.
      </p>
    </div>
    <div v-click class="pdf-card !py-3 !px-4">
      <h3 class="!text-[0.9rem] !mb-0.5 text-accent-teal">Cover all three stores</h3>
      <p class="!m-0 !text-[0.8rem]">
        Pair artifact deletion with session deletion (<code>list_sessions</code> → <code>delete_session</code>) and <code>user:</code>-scoped state clearing — and report an honest per-store status, not one triumphant <code>{"ok": true}</code>.
      </p>
    </div>
    <div v-click class="pdf-card-blue !py-3 !px-4">
      <p class="!m-0 !text-[0.8rem]">
        Align bucket lifecycle/retention rules with your session retention policy, or storage quietly accumulates what your app believes it deleted.
      </p>
    </div>
  </div>
</div>

<!--
Artifacts are long-lived personal data — part of any GDPR or CCPA erasure story. Unlike MemoryService, the artifact service exposes deletion including versions. Pair it with session and state clearing, and keep bucket lifecycle rules aligned.
-->

---

<div class="kicker kicker-teal">14 / Decision Table</div>

# State or Artifact?

<div class="mt-3">

| You need to… | Use |
| --- | --- |
| Track a step, flag, or small value for this conversation | **State**, unprefixed key |
| Share a preference across a user's conversations | **State**, `user:` prefix |
| Pass scratch data between calls in one request | **State**, `temp:` prefix |
| Store a file, image, PDF, or any bulk/binary payload | **Artifact** + reference in state |
| Move a value from one node to its successor | Node `output` (not state at all) |
| Survive an application restart | The *service* decides — not `InMemory*` |

</div>

<div v-click class="pdf-card-white mt-4 flex items-center gap-4 !py-3 !px-5">
  <svg class="w-6 h-6 text-accent-teal shrink-0" viewBox="0 0 24 24" fill="currentColor">
    <path d="M3 13h2v-2H3v2zm0 4h2v-2H3v2zm0-8h2V7H3v2zm4 4h14v-2H7v2zm0 4h14v-2H7v2zM7 7v2h14V7H7z"/>
  </svg>
  <p class="!m-0 !text-[0.84rem]">
    <strong>Conversion discipline:</strong> <em>flatten</em> rich objects to primitives · <em>reference</em> what you can't flatten (store the ID, rebuild on read) · <em>delegate</em> binary payloads to artifacts with a filename/version pointer left behind.
  </p>
</div>

<!--
When in doubt: small serializable values go to state, bulk and binary go to artifacts, and node outputs stay out of state entirely. Flatten, reference, delegate.
-->

---

<div class="kicker">15 / Failure Modes</div>

# Eight Ways This Breaks in Production

<div class="grid grid-cols-4 gap-3 mt-5">
  <div v-click class="pdf-card-white !p-3.5 flex flex-col">
    <div class="step-num">01</div>
    <h3 class="!text-[0.85rem] !mb-1">Forgotten wiring</h3>
    <p class="!m-0 !text-[0.74rem]">No <code>artifact_service=</code> on the Runner — <code>ValueError</code> at first use.</p>
  </div>
  <div v-click class="pdf-card-white !p-3.5 flex flex-col">
    <div class="step-num">02</div>
    <h3 class="!text-[0.85rem] !mb-1">Bytes in state</h3>
    <p class="!m-0 !text-[0.74rem]">Session balloons; every future turn re-reads it; serialization may fail.</p>
  </div>
  <div v-click class="pdf-card-white !p-3.5 flex flex-col">
    <div class="step-num">03</div>
    <h3 class="!text-[0.85rem] !mb-1">Bytes in tool returns</h3>
    <p class="!m-0 !text-[0.74rem]">Storing the artifact doesn't help if the response echoes the payload.</p>
  </div>
  <div v-click class="pdf-card-white !p-3.5 flex flex-col">
    <div class="step-num">04</div>
    <h3 class="!text-[0.85rem] !mb-1">Unpinned reads</h3>
    <p class="!m-0 !text-[0.74rem]">“Latest” is a moving target — pin <code>version=</code> in pipelines.</p>
  </div>
  <div v-click class="pdf-card-white !p-3.5 flex flex-col">
    <div class="step-num step-num-teal">05</div>
    <h3 class="!text-[0.85rem] !mb-1">Binary in instructions</h3>
    <p class="!m-0 !text-[0.74rem]"><code>{artifact.chart.png}</code> on a PNG is noise, not context.</p>
  </div>
  <div v-click class="pdf-card-white !p-3.5 flex flex-col">
    <div class="step-num step-num-teal">06</div>
    <h3 class="!text-[0.85rem] !mb-1">In-memory in prod</h3>
    <p class="!m-0 !text-[0.74rem]">Everything vanishes on restart — swap to GCS before deploy.</p>
  </div>
  <div v-click class="pdf-card-white !p-3.5 flex flex-col">
    <div class="step-num step-num-teal">07</div>
    <h3 class="!text-[0.85rem] !mb-1">Wrong MIME type</h3>
    <p class="!m-0 !text-[0.74rem]">The MIME type, not the extension, is what consumers key off.</p>
  </div>
  <div v-click class="pdf-card-white !p-3.5 flex flex-col">
    <div class="step-num step-num-teal">08</div>
    <h3 class="!text-[0.85rem] !mb-1">History re-sends all</h3>
    <p class="!m-0 !text-[0.74rem]">Stages that only need inputs should run with <code>include_contents="none"</code>.</p>
  </div>
</div>

<div v-click class="pdf-card-blue mt-4 flex items-center gap-4 !py-3 !px-5">
  <svg class="w-6 h-6 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
    <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm1-13h-2v5.5l4.5 2.68.75-1.23-3.25-1.92V7z"/>
  </svg>
  <p class="!m-0 !text-[0.84rem]">
    <strong>The audit:</strong> after a run, print <code>session.state</code> sizes and the artifact list. Healthy shape — state in kilobytes, artifacts in megabytes, and every <code>_file</code> / <code>_version</code> key the only trace of a binary.
  </p>
</div>

<!--
Eight failure modes, from forgotten wiring to history re-sending the world. The quick audit: state sizes vs artifact list — if state is measured in megabytes, bytes have leaked where pointers belong.
-->

---

<div class="kicker kicker-teal">16 / Checklist</div>

# Ship Checklist

<div class="grid grid-cols-2 gap-x-9 gap-y-3 mt-5">
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]"><code>artifact_service=</code> passed to the <code>Runner</code> — otherwise every call raises.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">Production uses <code>GcsArtifactService</code> (bucket + credentials), not <code>InMemory*</code>.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">Files wrapped as <code>types.Part.from_bytes</code> with a correct MIME type.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">State stores <code>{filename, version}</code> references — never raw bytes or base64.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">Producers return pointer metadata from tools, never the payload.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">Pipelines pin <code>version=</code>; interactive flows deliberately use latest.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">Session-scoped filenames for per-run outputs; <code>user:</code> for cross-session files.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">Client fetch paths (endpoint or signed URL) enforce per-user authorization.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">Stages without conversation needs run with <code>include_contents="none"</code>.</p>
  </div>
  <div v-click class="flex items-start gap-3">
    <svg class="w-4 h-4 text-accent-teal shrink-0 mt-1" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <p class="!m-0 !text-[0.85rem]">Deletion covers artifacts (versions included) alongside sessions and <code>user:</code> state.</p>
  </div>
</div>

<!--
Ten things to verify before shipping: wiring, production service, MIME types, pointer-only state, pinning, scoping, authorization, contents policy, and erasure coverage.
-->

---

<div class="kicker">17 / Further Reading</div>

# Sources &amp; Deep Dives

<div class="grid grid-cols-2 gap-x-9 gap-y-2.5 mt-5">
  <div v-click class="pdf-card !py-2.5 !px-4">
    <p class="!m-0 !text-[0.82rem]"><strong>Official docs</strong> — Artifacts<br /><span class="text-accent-blue">adk.dev/artifacts</span></p>
  </div>
  <div v-click class="pdf-card !py-2.5 !px-4">
    <p class="!m-0 !text-[0.82rem]"><strong>Pipeline handoffs</strong> — passing artifacts between stages<br /><span class="text-accent-blue">blog.redlinesoft.net/posts/adk-artifacts-between-pipeline-stages</span></p>
  </div>
  <div v-click class="pdf-card !py-2.5 !px-4">
    <p class="!m-0 !text-[0.82rem]"><strong>Attachments &amp; blobs</strong> — Cloud Storage session linking<br /><span class="text-accent-blue">blog.redlinesoft.net/posts/adk-session-attachments-blobs-cloud-storage</span></p>
  </div>
  <div v-click class="pdf-card !py-2.5 !px-4">
    <p class="!m-0 !text-[0.82rem]"><strong>Binary tool outputs</strong> — images, PDFs, audio<br /><span class="text-accent-blue">blog.redlinesoft.net/posts/binary-payloads-tools-images-pdfs-audio</span></p>
  </div>
  <div v-click class="pdf-card !py-2.5 !px-4">
    <p class="!m-0 !text-[0.82rem]"><strong>Persistence deep dive</strong> — state vs memory vs sessions<br /><span class="text-accent-blue">blog.redlinesoft.net/posts/adk-state-vs-memory-vs-sessions</span></p>
  </div>
  <div v-click class="pdf-card !py-2.5 !px-4">
    <p class="!m-0 !text-[0.82rem]"><strong>Workspace isolation</strong> — file system tools for agents<br /><span class="text-accent-blue">blog.redlinesoft.net/posts/file-system-tools-workspace-isolation</span></p>
  </div>
  <div v-click class="pdf-card !py-2.5 !px-4">
    <p class="!m-0 !text-[0.82rem]"><strong>Compliance</strong> — the GDPR/CCPA forget-me tool<br /><span class="text-accent-blue">blog.redlinesoft.net/posts/adk-forget-me-tool-gdpr-ccpa</span></p>
  </div>
  <div v-click class="pdf-card !py-2.5 !px-4">
    <p class="!m-0 !text-[0.82rem]"><strong>Serialization</strong> — custom objects into session state<br /><span class="text-accent-blue">blog.redlinesoft.net/posts/adk-serializing-custom-objects-state</span></p>
  </div>
</div>

<!--
Each of the seven patterns has a full write-up behind it, plus the official artifact docs — links are in the article and in the deck info.
-->

---
layout: center
class: dark-bookend bookend-center
---

<div class="bookend-eyebrow">save_artifact · load_artifact · list · delete</div>

# A Pipeline of References

<p class="bookend-subtitle">
State says what exists and where. Artifacts hold what it weighs. Prompts receive only the text a model can act on — and your context window stops growing with every byte you produce.
</p>

<div class="bookend-bar"></div>

<!--
Keep the three channels separate and you can add stages, files, and users without the token bill — or the context window — growing with every byte. Thank you.
-->
