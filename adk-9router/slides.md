---
theme: seriph
colorSchema: light
title: Calling Models Through 9Router with Google ADK
info: |
  ## Calling Models Through 9Router with Google ADK
  Route your ADK agents through 9Router's local OpenAI-compatible endpoint using the LiteLlm wrapper, with the openai/ prefix rule, environment variable setup, and tool-calling caveats.
fonts:
  sans: Inter
  serif: Space Grotesk
  mono: JetBrains Mono
  weights: '400,500,600,700'
drawings:
  persist: false
transition: fade-out
mdc: true
duration: 15min
layout: cover
class: dark-bookend bookend-left
---

<div class="bookend-eyebrow">Google ADK × 9Router</div>

# Calling Models Through<br />9Router with Google ADK

<p class="bookend-subtitle">
Route Google ADK agents through 9Router's local OpenAI-compatible endpoint using the LiteLlm wrapper
</p>

<div class="bookend-bar"></div>

<!--
Today we'll walk through how to connect Google ADK agents to 9Router's local OpenAI-compatible endpoint. We'll cover the LiteLlm wrapper, the openai/ prefix rule, environment variables, and the two key gotchas that cause first-run failures.
-->

---

<div class="kicker">01 / Problem Statement</div>

# Why Route ADK Through 9Router?

<div class="grid grid-cols-[1fr_1px_1fr] gap-8 items-stretch mt-5">
  <div v-click class="pdf-card flex flex-col justify-center gap-3.5">
    <h2 class="!m-0 !text-[1.12rem] text-accent-slate">Hardcoded Vendor Lock-In</h2>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Multiple SDKs:</strong> Each provider requires its own SDK and API key.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Manual Switching:</strong> Changing providers means editing agent code.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Scattered Credentials:</strong> Keys spread across every agent definition.
    </p>
  </div>
  <div class="pdf-divider-v"></div>
  <div v-click class="pdf-card-blue flex flex-col justify-center gap-3.5">
    <h2 class="!m-0 !text-[1.12rem] text-accent-blue">9Router Proxy</h2>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Single Endpoint:</strong> One OpenAI-compatible URL for all providers.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Provider Prefixes:</strong> Route via <code>kr/claude-sonnet-4.5</code> or <code>oc/gpt-4o</code>.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Dashboard Management:</strong> Swap providers without touching code.
    </p>
  </div>
</div>

<!--
9Router exposes a single OpenAI-compatible endpoint in front of many upstream providers. Instead of hardcoding one vendor's SDK into every agent, point everything at the proxy and let it handle routing and fallback.
-->

---

<div class="kicker">02 / Prerequisites</div>

# Install & Configure

<div class="grid grid-cols-2 gap-8 items-center mt-4">
  <div>

```bash
pip install google-adk "litellm>=1.84"
```

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card-white flex items-center gap-4 !py-3">
      <div class="step-num !mb-0 shrink-0">01</div>
      <div>
        <h3 class="!m-0 !mb-0.5 !text-[0.9rem]">Install Packages</h3>
        <p class="!m-0 !text-[0.8rem]">ADK does not pull LiteLLM in by itself—specify both.</p>
      </div>
    </div>
    <div v-click class="pdf-card-white flex items-center gap-4 !py-3">
      <div class="step-num !mb-0 shrink-0">02</div>
      <div>
        <h3 class="!m-0 !mb-0.5 !text-[0.9rem]">Run 9Router</h3>
        <p class="!m-0 !text-[0.8rem]">Ensure your instance is running at <code>localhost:20128</code>.</p>
      </div>
    </div>
    <div v-click class="pdf-card-white flex items-center gap-4 !py-3">
      <div class="step-num !mb-0 shrink-0">03</div>
      <div>
        <h3 class="!m-0 !mb-0.5 !text-[0.9rem]">Get API Key</h3>
        <p class="!m-0 !text-[0.8rem]">Copy from <code>http://localhost:20128/dashboard</code>.</p>
      </div>
    </div>
  </div>
</div>

<!--
First, install both packages together. Then make sure 9Router is running and grab an API key from its dashboard.
-->

---

<div class="kicker">03 / Core Implementation</div>

# Three Lines of Python

<div class="grid grid-cols-[1.05fr_1fr] gap-8 items-center mt-3">
  <div>

```python
from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm

NINEROUTER_BASE_URL = "http://localhost:20128/v1"
NINEROUTER_API_KEY = "sk-your-9router-key"

# Note the "openai/" prefix required by LiteLLM
model = LiteLlm(
    model="openai/kr/claude-sonnet-4.5",
    api_base=NINEROUTER_BASE_URL,
    api_key=NINEROUTER_API_KEY,
)

root_agent = LlmAgent(
    name="ninerouter_agent",
    model=model,
    instruction="You are a helpful assistant.",
)
```

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card">
      <h3 class="!text-[1rem] !mb-2 text-accent-blue">api_base</h3>
      <p class="!m-0 !text-[0.84rem]">Points to 9Router's OpenAI-compatible endpoint. Always include trailing <code>/v1</code>.</p>
    </div>
    <div v-click class="pdf-card">
      <h3 class="!text-[1rem] !mb-2 text-accent-teal">api_key</h3>
      <p class="!m-0 !text-[0.84rem]">Your 9Router dashboard key. Never commit this to source.</p>
    </div>
    <div v-click class="pdf-card-blue">
      <h3 class="!text-[1rem] !mb-2 text-accent-blue">model string</h3>
      <p class="!m-0 !text-[0.84rem]">Format: <code>openai/&lt;routing-prefix&gt;/&lt;model&gt;</code>. The <code>openai/</code> prefix is mandatory.</p>
    </div>
  </div>
</div>

<!--
The core integration is just three lines: api_base, api_key, and a model string starting with openai/. The root_agent from here on is a normal ADK agent—runs with adk web, composes into hierarchies, uses tools.
-->

---

<div class="kicker kicker-teal">04 / Environment Variables</div>

# Credential-Free Alternative

<div class="grid grid-cols-2 gap-8 items-center mt-4">
  <div>

```bash
OPENAI_API_BASE=http://localhost:20128/v1
OPENAI_API_KEY=sk-your-9router-key
```

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card-white">
      <h3 class="!m-0 !mb-1 text-accent-blue">How It Works</h3>
      <p class="!m-0 !text-[0.84rem]">LiteLLM picks up two well-known environment variables automatically. Set them via <code>.env</code>, your shell, or your deployment platform.</p>
    </div>
    <div v-click class="pdf-card-white">
      <h3 class="!m-0 !mb-1 text-accent-teal">Collapsed Instantiation</h3>
      <p class="!m-0 !text-[0.84rem]">Model setup becomes a single argument: <code>LiteLlm(model="openai/kr/claude-sonnet-4.5")</code>.</p>
    </div>
    <div v-click class="pdf-card-white">
      <h3 class="!m-0 !mb-1 text-accent-blue">Production Benefit</h3>
      <p class="!m-0 !text-[0.84rem]">Cleaner for anything leaving your machine—the key never appears in source code.</p>
    </div>
  </div>
</div>

<!--
Prefer not to hardcode? Set OPENAI_API_BASE and OPENAI_API_KEY environment variables. LiteLLM picks them up automatically, and your model instantiation collapses to a single argument. This is the cleaner option for production.
-->

---

<div class="kicker">05 / The Double Prefix</div>

# openai/kr/claude-sonnet-4.5

<div class="grid grid-cols-[1fr_1px_1fr] gap-8 items-stretch mt-5">
  <div v-click class="pdf-card flex flex-col justify-center gap-3.5">
    <h2 class="!m-0 !text-[1.12rem] text-accent-slate">Breakdown</h2>
    <p class="!m-0 !text-[0.88rem]">
      <code>openai/</code> — LiteLLM provider selector
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <code>kr/claude-sonnet-4.5</code> — 9Router's routing prefix + model ID
    </p>
    <p class="!m-0 !text-[0.88rem]">
      LiteLLM <strong>strips</strong> the leading <code>openai/</code> to choose the client, then forwards the remainder verbatim to the proxy.
    </p>
  </div>
  <div class="pdf-divider-v"></div>
  <div v-click class="pdf-card-blue flex flex-col justify-center gap-3.5">
    <h2 class="!m-0 !text-[1.12rem] text-accent-blue">Common Failures</h2>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Omit <code>openai/</code>:</strong> LiteLLM tries to interpret <code>kr/...</code> as its own provider name → fails.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Include 9Router prefix without <code>openai/</code>:</strong> Same failure.
    </p>
    <p class="!m-0 !text-[0.88rem]">
      <strong>Correct form:</strong> <code>openai/&lt;routing-prefix&gt;/&lt;model&gt;</code>
    </p>
  </div>
</div>

<!--
This is the part that confuses everyone the first time. The model string has two segments: LiteLLM's provider selector and 9Router's routing prefix. If you omit openai/, LiteLLM fails. If you include 9Router's prefix without openai/, you get the same failure.
-->

---

<div class="kicker">06 / Trailing /v1</div>

# The Most Common 404

<div class="grid grid-cols-2 gap-8 items-center mt-4">
  <div>

```python
# ✗ Wrong — LiteLLM appends /chat/completions to this
api_base = "http://localhost:20128"

# ✓ Correct
api_base = "http://localhost:20128/v1"
```

  </div>
  <div class="flex flex-col gap-3">
    <div v-click class="pdf-card-white">
      <h3 class="!m-0 !mb-1 text-accent-blue">What Happens</h3>
      <p class="!m-0 !text-[0.84rem]">Without <code>/v1</code>, LiteLLM appends paths like <code>/chat/completions</code> to the wrong route → <code>404 Not Found</code>.</p>
    </div>
    <div v-click class="pdf-card-white">
      <h3 class="!m-0 !mb-1 text-accent-teal">The Symptom</h3>
      <p class="!m-0 !text-[0.84rem]">"It works with curl but not with ADK"—the most common first-run report.</p>
    </div>
    <div v-click class="pdf-card-white">
      <h3 class="!m-0 !mb-1 text-accent-blue">Rule of Thumb</h3>
      <p class="!m-0 !text-[0.84rem]">Always set <code>api_base</code> to <code>http://localhost:20128/v1</code>.</p>
    </div>
  </div>
</div>

<!--
Always include the trailing /v1. LiteLLM appends paths like /chat/completions to the base, so without /v1 the request lands on the wrong route. This single character is the most common cause of "it works with curl but not with ADK."
-->

---

<div class="kicker kicker-teal">07 / Tool Calling</div>

# Upstream Model Dependency

<div class="flex flex-col gap-3.5 mt-5">
  <div v-click class="pdf-card-white flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm-1 15-4-4 1.41-1.41L11 13.17l5.59-5.59L18 9l-7 7z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Function Calling Required</h3>
      <p class="!m-0 !text-[0.84rem]">If your agent defines tools, the model behind 9Router's chosen route must support OpenAI-style function calling.</p>
    </div>
  </div>
  <div v-click class="pdf-card-white flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-teal shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M1 21h22L12 2 1 21zm12-3h-2v-2h2v2zm0-4h-2v-4h2v4z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Fallback Tier Risk</h3>
      <p class="!m-0 !text-[0.84rem]">9Router's fallback tiers can move traffic between providers. A fallback landing on a non-function-calling model silently breaks tool use.</p>
    </div>
  </div>
  <div v-click class="pdf-card-white flex items-center gap-5 !py-3.5 !px-5">
    <svg class="w-7 h-7 text-accent-blue shrink-0" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
    <div>
      <h3 class="!m-0 !mb-0.5">Verify Your Chain</h3>
      <p class="!m-0 !text-[0.84rem]">Check that every model in your fallback chain declares function-calling support before relying on it in production.</p>
    </div>
  </div>
</div>

<!--
Tool calling depends on the upstream model. If your agent defines tools, the model behind 9Router's chosen route must support OpenAI-style function calling. Fallback tiers can silently break this—verify every model in your chain.
-->

---

<div class="kicker">08 / Quick Checklist</div>

# Production Readiness

<div class="mt-4">

| Checkpoint | Requirement |
| --- | --- |
| Packages | `google-adk` and `litellm>=1.84` installed |
| 9Router | Running at `http://localhost:20128` with a valid key |
| Model string | Uses the `openai/<routing-prefix>/<model>` form |
| Base URL | `api_base` ends with `/v1` |
| Tool calling | Every fallback-tier model supports function calling (if you use tools) |

</div>

<!--
Quick checklist before production: verify packages installed, 9Router running, model string format correct, base URL includes /v1, and all fallback models support function calling if you use tools.
-->

---
layout: center
class: dark-bookend bookend-center
---

<div class="bookend-eyebrow">Google ADK ≥ LiteLlm &nbsp;•&nbsp; 9Router Local Proxy &nbsp;•&nbsp; OpenAI-Compatible</div>

# One Proxy, Any Provider

<p class="bookend-subtitle">
Install two packages, wrap your model in LiteLlm, get the prefix and base URL right. Swap providers in 9Router's dashboard without touching agent code.
</p>

<div class="bookend-bar"></div>

<!--
The whole integration is: install two packages, wrap your model in LiteLlm, and get the prefix and base URL right. Once that's done you get a single, swappable routing layer in front of your ADK agents.
-->