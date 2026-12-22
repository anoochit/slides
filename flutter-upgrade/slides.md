---
theme: seriph
colorSchema: light
title: Flutter App Upgrade Playbook
info: |
  ## Flutter App Upgrade Playbook
  Safe upgrade flow for Flutter apps: update toolchain first, then dependencies, then platform diffs.
fonts:
  sans: Inter
  serif: Space Grotesk
  mono: JetBrains Mono
  weights: '400,500,600,700'
drawings:
  persist: false
transition: fade-out
mdc: true
duration: 8min
layout: cover
class: dark-bookend bookend-left
---

<div class="bookend-eyebrow">Flutter App Upgrade</div>

# Flutter App Upgrade<br />Playbook

<p class="bookend-subtitle">
Safe upgrade flow for Flutter apps: toolchain first, dependencies second, platform diffs last.
</p>

<div class="bookend-bar"></div>

---

<div class="kicker">01 / Rule</div>

# Upgrade Order

<div class="grid-divider">
  <div class="pdf-card card-stack-center">
    <h2 class="card-title text-accent-slate">Do</h2>
    <p><strong>Toolchain first:</strong> upgrade Flutter and Dart before code changes.</p>
    <p><strong>Constraints second:</strong> align `environment.sdk` after SDK is installed.</p>
    <p><strong>Diff last:</strong> port platform changes with review, not overwrite.</p>
  </div>
  <div class="pdf-divider-v"></div>
  <div class="pdf-card-blue card-stack-center">
    <h2 class="card-title text-accent-blue">Do Not</h2>
    <p><strong>Do not</strong> treat `pubspec.yaml` as SDK installer.</p>
    <p><strong>Do not</strong> rebuild `android/`, `ios/`, or `web/` over live config.</p>
    <p><strong>Do not</strong> skip analyze and test after upgrade.</p>
  </div>
</div>

<!--
Safe upgrade order: toolchain, constraints, code, then platform diff.
-->

---

<div class="kicker">02 / Workflow</div>

# Safe Upgrade Flow

<div class="grid-4">
  <div class="pdf-card-white card-stack">
    <div class="step-num">01</div>
    <h3>Lock State</h3>
    <p>Commit current work and open branch for rollback.</p>
  </div>
  <div class="pdf-card-white card-stack">
    <div class="step-num">02</div>
    <h3>Upgrade SDK</h3>
    <p>Run <code>flutter App upgrade</code> or FVM, then check <code>flutter doctor</code>.</p>
  </div>
  <div class="pdf-card-white card-stack">
    <div class="step-num">03</div>
    <h3>Update Constraints</h3>
    <p>Adjust <code>environment.sdk</code> and run <code>flutter pub upgrade</code>.</p>
  </div>
  <div class="pdf-card-blue card-stack">
    <div class="step-num step-num-teal">04</div>
    <h3>Verify</h3>
    <p>Run <code>dart fix --apply</code>, <code>flutter analyze</code>, and tests.</p>
  </div>
</div>

<!--
Four-step flow: lock, upgrade, align, verify.
-->

---

<div class="kicker kicker-teal">03 / Platform Safety</div>

# Protect Native Config

<div class="grid-split">
  <div>

```text
Safe path
1. Create clean temp project outside repo
2. Compare generated files with git diff
3. Copy only needed boilerplate
4. Keep signing, bundle ID, and permissions intact
```

<!--
Platform diff only: preserve native config, import only needed boilerplate.
-->

  </div>
  <div>

| Platform | Risk if overwrite | Safe move |
| --- | --- | --- |
| `android/` | signing, Gradle, package name | diff only |
| `ios/` | provisioning, entitlements | diff only |
| `web/` | config, assets, bootstrap | diff only |
| `macos/` `linux/` `windows/` | native setup drift | diff only |

  </div>
</div>

---

<div class="kicker kicker-teal">04 / Short Rules</div>

# Remember This

<div class="grid-5">
  <div class="pdf-card pdf-card-compact card-col">
    <div class="step-num">01</div>
    <h3>SDK First</h3>
    <p>Install toolchain before constraint edits.</p>
  </div>
  <div class="pdf-card pdf-card-compact card-col">
    <div class="step-num">02</div>
    <h3>Lockfile Later</h3>
    <p>Let pub resolve after SDK matches.</p>
  </div>
  <div class="pdf-card pdf-card-compact card-col">
    <div class="step-num">03</div>
    <h3>Diff First</h3>
    <p>Compare generated files before porting changes.</p>
  </div>
  <div class="pdf-card pdf-card-compact card-col">
    <div class="step-num step-num-teal">04</div>
    <h3>No Overwrite</h3>
    <p>Never clobber native folders on live app.</p>
  </div>
  <div class="pdf-card-blue pdf-card-compact card-col">
    <div class="step-num">05</div>
    <h3>Verify End</h3>
    <p>Analyze and test before merge.</p>
  </div>
</div>

<!--
Five rules: SDK first, lockfile later, diff first, no overwrite, verify end.
-->
