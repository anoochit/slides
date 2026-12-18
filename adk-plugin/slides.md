---
theme: seriph
colorSchema: light
title: Agent Plugins and Google ADK
info: |
  ## Agent Plugins and Google ADK
  Understanding the difference between the Packaging Layer and Runtime Plugin, with guidance for connecting them to ADK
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

<div class="bookend-eyebrow">Technical Presentation</div>

# Agent Plugins<br />and Google ADK

<p class="bookend-subtitle">
Understanding the difference between the Packaging Layer and Runtime Plugin, with guidance for connecting them to ADK
</p>

<div class="bookend-bar"></div>

<p class="bookend-subtitle" style="margin-top: 1.25rem; font-size: 0.85rem;">
Agent Plugins Specification · Model Context Protocol (MCP) · Google Agent Development Kit (ADK)
</p>

<!--
Welcome. Today we'll separate two things that share the word "plugin": the Agent Plugins packaging format and ADK's runtime BasePlugin — then bridge them together.
-->

---

<div class="kicker">01 / Key Distinction</div>

# The Key Distinction to Keep Separate

<div class="grid-divider">
  <div v-click class="pdf-card card-stack-center">
    <h2 class="card-title text-accent-slate">Agent Plugins <span style="font-size: 0.8rem; font-family: var(--slidev-font-mono), monospace;">agent-plugins.org</span></h2>
    <p><strong>Packaging Layer:</strong> An open package format for distributing Skills and MCP configuration</p>
    <p><strong>Portable:</strong> Shareable across supported Agent Clients</p>
    <p><strong>Not a runtime:</strong> Does not run directly while the app executes</p>
  </div>
  <div class="pdf-divider-v"></div>
  <div v-click class="pdf-card-blue card-stack-center">
    <h2 class="card-title text-accent-blue">Google ADK <span style="font-size: 0.8rem; font-family: var(--slidev-font-mono), monospace;">BasePlugin</span></h2>
    <p><strong>Runtime Layer:</strong> An internal mechanism for injecting behavior throughout the <code>Runner</code> / <code>App</code> lifecycle</p>
    <p><strong>Lifecycle hooks:</strong> Controls behavior at runtime</p>
    <p><strong>Not a package:</strong> A code class registered with ADK</p>
  </div>
</div>

<div class="pdf-card pdf-card-tight" style="margin-top: 1.25rem;">
  <p style="margin: 0; font-size: 0.85rem;"><strong>The right approach is to use both:</strong> Packaging Layer for distributing capabilities · Runtime Layer for runtime behavior</p>
</div>

<!--
"Plugin" means two different layers. The agent-plugins.org package distributes skills and MCP config; ADK BasePlugin intercepts the runtime. Use both — don't substitute one for the other.
-->

---

<div class="kicker">02 / Packaging Layer</div>

# What Are Agent Plugins?

<div class="grid-split">
  <div class="card-stack">
    <p><strong>Portable Packaging Format</strong> — an open standard directory, not tied to any single provider, used to bundle related components so supported Agent Clients can discover and load them</p>
    <div class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue"><code>plugin.json</code></h3>
      <p>Required manifest: name, version, description, and schema</p>
    </div>
    <div class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal"><code>skills/</code></h3>
      <p>Agent Skills, which may include <code>SKILL.md</code>, scripts, and references</p>
    </div>
    <div class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue"><code>mcp.json</code></h3>
      <p>MCP server configuration</p>
    </div>
    <div class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal"><code>com.example.client/</code></h3>
      <p>Client-specific extensions in reverse-domain namespace form</p>
    </div>
  </div>

  <div>

```text
my-plugin/
├── plugin.json          # Required manifest
├── skills/              # Optional Agent Skills
│   └── <skill-name>/
│       └── SKILL.md
├── mcp.json             # Optional MCP server definitions
└── com.example.client/  # Optional client-specific
                         #   extensions
```

  </div>
</div>

<!--
An Agent Plugin is an open directory layout: one required manifest plus optional skills, MCP config, and reverse-domain client extensions.
-->

---

<div class="kicker kicker-teal">03 / Spec Rules</div>

# Key Rules of the Package Structure

<div class="grid-4">
  <div v-click class="pdf-card-white card-stack">
    <svg class="svg-icon text-accent-blue" viewBox="0 0 24 24" fill="currentColor">
      <path d="M4 6h16v2H4zm0 5h16v2H4zm0 5h16v2H4z"/>
    </svg>
    <h3>Fixed Locations</h3>
    <p>Use standard locations such as <code>plugin.json</code>, <code>skills/</code>, and <code>mcp.json</code> without defining your own path mappings</p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <svg class="svg-icon text-accent-teal" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2 4 5v6c0 5 3.4 9.7 8 11 4.6-1.3 8-6 8-11V5l-8-3zm-1 15-4-4 1.4-1.4L11 14.2l5.6-5.6L18 10l-7 7z"/>
    </svg>
    <h3>Fault Isolation</h3>
    <p>If some MCP Servers fail to start, Skills in <code>skills/</code> can still load independently</p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <svg class="svg-icon text-accent-blue" viewBox="0 0 24 24" fill="currentColor">
      <path d="M14 6v1.55A6 6 0 0 1 20 13.5 6 6 0 0 1 14 19.5h-1v2h1a8 8 0 0 0 0-16v1.5H8A6 6 0 0 0 2 13.5 6 6 0 0 0 8 19.5v.5h2v-1H8A4 4 0 0 1 4 15a4 4 0 0 1 4-4h2v-2H8a6 6 0 0 0-6 6 6 6 0 0 0 6 6h1v2H8A8 8 0 0 0 0 15a8 8 0 0 0 8-8h6z"/>
    </svg>
    <h3>Client Escape Hatch</h3>
    <p>Client-specific extensions live in a reverse-domain folder such as <code>com.example.client/</code></p>
  </div>
  <div v-click class="pdf-card-white card-stack">
    <svg class="svg-icon text-accent-teal" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20zm1 15h-2v-2h2v2zm0-4h-2V7h2v6z"/>
    </svg>
    <h3>Ignore by Default</h3>
    <p>Clients that do not know such extensions can ignore that folder</p>
  </div>
</div>

<!--
Fixed locations, fault isolation, and a reverse-domain escape hatch let every client interpret the package the same way — and ignore what it doesn't understand.
-->

---

<div class="kicker">04 / Layer Comparison</div>

# Agent Plugin Package ≠ ADK Runtime Plugin

<div class="grid-divider">
  <div v-click class="pdf-card card-stack-center">
    <div class="kicker">Agent Plugins Package</div>
    <h2 class="card-title text-accent-slate">Packaging &amp; Distribution</h2>
    <p>A folder on disk or in a repository</p>
    <p>Comprises <code>plugin.json</code>, <code>skills/</code>, and <code>mcp.json</code></p>
    <p>Loaded by supported Agent Clients, CLIs, or IDEs</p>
    <p>Focuses on portable, reusable capabilities</p>
  </div>
  <div class="pdf-divider-v"></div>
  <div v-click class="pdf-card-blue card-stack-center">
    <div class="kicker kicker-teal">Google ADK Runtime Plugin</div>
    <h2 class="card-title text-accent-blue"><code>BasePlugin</code> — Runtime Interception</h2>
    <p>A code class that inherits from <code>BasePlugin</code></p>
    <p>Registered with <code>Runner</code> or <code>App</code></p>
    <p>Runs through lifecycle hooks</p>
    <p>Focuses on observability, guardrails, and runtime control</p>
  </div>
</div>

<!--
Same word, different jobs: a package is a folder consumed by clients; BasePlugin is a class intercepting the Runner/App lifecycle.
-->

---

<div class="kicker kicker-teal">05 / Division of Labor</div>

# The Role of Agent Plugins in ADK Work

<div class="grid-split">
  <div class="card-stack">
    <div class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue">Used during development, not as a replacement for runtime mechanisms</h3>
      <p>Use ADK-focused packages such as <code>google-agents-cli</code> to give Coding Agents guidance for building, evaluating, and deploying ADK Agents</p>
    </div>
    <div class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal">Apply components in workflows</h3>
      <p>Supported clients or CLIs can use Skills and MCP configuration during development</p>
    </div>
    <div class="pdf-card-blue pdf-card-tight">
      <h3 class="text-accent-blue">Keep responsibilities clearly separated</h3>
      <p>Development tooling lives at the Packaging Layer · App behavior lives at the Runtime Layer</p>
    </div>
  </div>

  <div class="stack-compact">
    <div class="pdf-card-white feature-row">
      <div>
        <h3>Use <code>BasePlugin</code> hooks for cross-cutting behavior</h3>
        <p>Runs inside the ADK application during execution</p>
      </div>
    </div>
    <div class="pill-wrap">
      <span class="roster-pill">Logging</span>
      <span class="roster-pill">Caching</span>
      <span class="roster-pill roster-pill-primary">Guardrails</span>
      <span class="roster-pill">Retries</span>
      <span class="roster-pill">Analytics</span>
    </div>
    <div class="pdf-card-white feature-row">
      <div>
        <h3>Use Agent Plugins packages for development tooling</h3>
        <p>Portable Skills and MCP configuration across clients</p>
      </div>
    </div>
    <div class="pill-wrap">
      <span class="roster-pill">google-agents-cli</span>
      <span class="roster-pill">SKILL.md</span>
      <span class="roster-pill">mcp.json</span>
    </div>
  </div>
</div>

<!--
Packages help you build; BasePlugin hooks govern runtime behavior. Keep the responsibilities apart.
-->

---

<div class="kicker">06 / Bridge Strategy</div>

# Bridge Strategy into the ADK App

<div class="stack-list">
  <div v-click class="pdf-card-white feature-row">
    <div class="step-num">01</div>
    <div>
      <h3>Read the manifest</h3>
      <p>Inspect <code>plugin.json</code> and package metadata</p>
    </div>
  </div>
  <div v-click class="pdf-card-white feature-row">
    <div class="step-num step-num-teal">02</div>
    <div>
      <h3>Load skills</h3>
      <p>Read <code>skills/*/SKILL.md</code> into the agent's workflow</p>
    </div>
  </div>
  <div v-click class="pdf-card-white feature-row">
    <div class="step-num">03</div>
    <div>
      <h3>Convert MCP config</h3>
      <p>Map entries in <code>mcp.json</code> to ADK <code>McpToolset</code></p>
    </div>
  </div>
  <div v-click class="pdf-card-blue feature-row">
    <div class="step-num step-num-teal">04</div>
    <div>
      <h3>Isolate errors</h3>
      <p>If any server fails to configure, skip only that entry</p>
    </div>
  </div>
</div>

<div class="pdf-card pdf-card-tight" style="margin-top: 0.875rem;">
  <p style="margin: 0; font-size: 0.85rem;"><strong>Result:</strong> an ADK agent that adopts Skills and MCP Servers from standard packages</p>
</div>

<!--
Four steps: read the manifest, load skills as instructions, map mcp.json into McpToolset, and isolate failures per server.
-->

---

<div class="kicker kicker-teal">07 / Example Package</div>

# Example: release-notes-plugin

<div class="grid-split">
  <div>

```text
release-notes-plugin/
├── plugin.json
├── mcp.json
└── skills/
    └── changelog-writer/
        └── SKILL.md
```

  </div>
  <div class="stack-compact">
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue"><code>plugin.json</code></h3>
      <p>Declares name, version, description, and schema</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal"><code>SKILL.md</code></h3>
      <p>Defines how to group Features, Fixes, and Breaking Changes</p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue"><code>mcp.json</code></h3>
      <p>Declares MCP Servers and the transports used to connect</p>
    </div>
  </div>
</div>

<p style="margin-top: 1rem;">Example plugin structure for generating release notes from repository activity</p>

<!--
A minimal real package: manifest, MCP config, and one skill that drafts release notes from repo activity.
-->

---

<div class="kicker">08 / Manifest &amp; Skill</div>

# Example Manifest and Skill

<div class="grid-split">
  <div>
    <div class="kicker"><code>plugin.json</code></div>

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "release-notes-plugin",
  "version": "1.0.0",
  "description": "Generates structured release notes."
}
```

  </div>
  <div>
    <div class="kicker kicker-teal"><code>skills/changelog-writer/SKILL.md</code></div>

```markdown
---
name: changelog-writer
description: Draft concise release notes.
---

# Changelog Writer

1. Group changes: Features, Fixes,
   Breaking Changes.
2. Focus each bullet on user impact.
3. Use repository MCP tools first.
```

  </div>
</div>

<div class="pdf-card pdf-card-tight" style="margin-top: 1rem;">
  <p style="margin: 0; font-size: 0.85rem;">This skill guides the agent to generate release notes using repository tool data instead of guessing commit details</p>
</div>

<!--
The manifest declares identity against the agent-plugins.org schema; the skill instructs the agent to group changes and trust MCP repo tools over guessing.
-->

---

<div class="kicker kicker-teal">09 / MCP Configuration</div>

# Example mcp.json

<div class="grid-split">
  <div>

```json
{
  "mcpServers": {
    "git-inspector": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "mcp-server-git",
        "--repository",
        "${PLUGIN_DATA}/repo"
      ],
      "cwd": "${PLUGIN_ROOT}"
    },
    "docs-api": {
      "type": "streamable-http",
      "url": "https://mcp.example.internal/docs"
    }
  }
}
```

  </div>
  <div class="stack-compact">
    <p>MCP servers can be defined over multiple transports</p>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-blue"><code>stdio</code></h3>
      <p>Invokes a local process via <code>command</code> and <code>args</code></p>
    </div>
    <div v-click class="pdf-card pdf-card-tight">
      <h3 class="text-accent-teal"><code>streamable-http</code></h3>
      <p>Connects to an MCP server via URL</p>
    </div>
    <div class="pdf-card-blue pdf-card-tight">
      <p style="margin: 0;"><strong>Placeholders:</strong> <code>${PLUGIN_ROOT}</code> and <code>${PLUGIN_DATA}</code></p>
    </div>
  </div>
</div>

<!--
mcp.json declares servers over stdio or streamable-http, with placeholders the loader expands.
-->

---

<div class="kicker">10 / Loader Sequence</div>

# The ADK Loader: Execution Sequence

<div class="grid-3">
  <div v-click class="pdf-card card-col">
    <div class="step-num">01</div>
    <h3>Read the manifest</h3>
    <p>Read <code>plugin.json</code> to identify the package</p>
  </div>
  <div v-click class="pdf-card card-col">
    <div class="step-num step-num-teal">02</div>
    <h3>Assemble skills</h3>
    <p>Read <code>SKILL.md</code> from <code>skills/*/SKILL.md</code> and compose them into agent instruction text</p>
  </div>
  <div v-click class="pdf-card card-col">
    <div class="step-num">03</div>
    <h3>Iterate mcpServers</h3>
    <p>Read <code>mcp.json</code> and iterate over each <code>mcpServers</code> entry</p>
  </div>
  <div v-click class="pdf-card card-col">
    <div class="step-num step-num-teal">04</div>
    <h3>Convert stdio</h3>
    <p>Convert <code>stdio</code> into <code>StdioConnectionParams</code> and <code>StdioServerParameters</code></p>
  </div>
  <div v-click class="pdf-card card-col">
    <div class="step-num">05</div>
    <h3>Convert streamable-http</h3>
    <p>Convert <code>streamable-http</code> into <code>StreamableHTTPConnectionParams</code></p>
  </div>
  <div v-click class="pdf-card-blue card-col">
    <div class="step-num step-num-teal">06</div>
    <h3>Build the LlmAgent</h3>
    <p>Combine <code>instruction</code> and configured MCP toolsets</p>
  </div>
</div>

<p style="margin-top: 0.875rem;">Example wiring using Python and ADK <code>McpToolset</code></p>

<!--
Six steps from manifest to a built LlmAgent, using ADK McpToolset connection params per transport.
-->

---

<div class="kicker kicker-teal">11 / Loader Structure</div>

# Loader Structure: Split into 3 Functions

<div class="grid-3">
  <div v-click class="pdf-card-white card-col">
    <div class="kicker">Function 1</div>
    <h3 class="text-accent-blue"><code>load_skills(plugin_dir)</code></h3>
    <p>Finds and reads <code>SKILL.md</code>, then merges content into instruction text</p>
  </div>
  <div v-click class="pdf-card-white card-col">
    <div class="kicker kicker-teal">Function 2</div>
    <h3 class="text-accent-teal"><code>load_mcp_toolsets(plugin_dir, plugin_data_dir)</code></h3>
    <p>Reads <code>mcp.json</code>, expands placeholders, and creates <code>McpToolset</code></p>
  </div>
  <div v-click class="pdf-card-white card-col">
    <div class="kicker">Function 3</div>
    <h3 class="text-accent-blue"><code>build_agent_from_plugin(plugin_dir, plugin_data_dir)</code></h3>
    <p>Reads the manifest, merges skills and toolsets, then builds <code>LlmAgent</code></p>
  </div>
</div>

<p style="margin-top: 1.25rem;">Split loader responsibilities into three core functions</p>

<!--
Three functions keep responsibilities clean: skills to text, mcp.json to toolsets, and a builder that assembles the LlmAgent.
-->

---

<div class="kicker">12 / Best Practices</div>

# Caveats and Best Practices

<div class="grid-4">
  <div v-click class="pdf-card card-col">
    <h3 class="text-accent-blue">Placeholder Scope</h3>
    <p><code>${PLUGIN_ROOT}</code> and <code>${PLUGIN_DATA}</code> apply to <code>stdio</code> <code>args</code>, <code>env</code>, and <code>cwd</code> within their documented scope — not to <code>command</code>, remote URLs, or HTTP headers</p>
  </div>
  <div v-click class="pdf-card card-col">
    <h3 class="text-accent-teal">Secrets &amp; Authentication</h3>
    <p><code>mcp.json</code> does not define a portable OAuth or secret format; pass tokens or API keys via environment variables or application configuration</p>
  </div>
  <div v-click class="pdf-card card-col">
    <h3 class="text-accent-blue">Progressive Skill Loading</h3>
    <p>This example merges all <code>SKILL.md</code> files into <code>instruction</code> for simplicity, but large packages should load summaries first and read details on demand</p>
  </div>
  <div v-click class="pdf-card card-col">
    <h3 class="text-accent-teal">Fault Isolation</h3>
    <p>Handle errors per MCP Server so one failed entry does not block others</p>
  </div>
</div>

<!--
Four caveats: respect placeholder scope, keep secrets out of mcp.json, load skills progressively, and isolate per-server failures.
-->

---
layout: center
class: dark-bookend bookend-center
---

<div class="bookend-eyebrow">Packaging Layer · Runtime Layer · Bridge</div>

# Keep the Layers Distinct, Then Use Both

<center>
<p class="bookend-subtitle">
Agent Plugins for distributing Skills and MCP Config · ADK BasePlugin for Runtime Control
</p>


<div class="bookend-bar"></div>
</center>

<div class="pill-wrap" style="justify-content: center; margin-top: 1.5rem;">
  <span class="roster-pill">plugin.json</span>
  <span class="roster-pill">skills/</span>
  <span class="roster-pill">mcp.json</span>
  <span class="roster-pill roster-pill-primary">McpToolset</span>
  <span class="roster-pill">LlmAgent</span>
</div>

<!--
Recap: Agent Plugins distribute skills and MCP config; BasePlugin governs runtime; bridge by reading skills and converting mcp.json into ADK toolsets. Keep dev tooling and runtime mechanisms separate.
-->
