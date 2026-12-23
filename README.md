<p align="center">
  <img src="assets/branding/banner.svg" alt="CAPSULE â€” LOCAL-FIRST BROWSER EXTENSION" width="100%"/>
</p>

<p align="center">
  <a href="#problem-statement">Problem</a> Â·
  <a href="#proposed-solution">Solution</a> Â·
  <a href="#core-capabilities">Capabilities</a> Â·
  <a href="#system-architecture">Architecture</a> Â·
  <a href="#installation">Installation</a> Â·
  <a href="#testing--evaluation">Testing</a> Â·
  <a href="#security-considerations">Security</a>
</p>

---

**CAPSULE** â€” Manifest V3 extension for seamless cross-AI conversation context transfer.

## Working Product Showcase

<p align="center">
  <img src="assets/demos/demo.gif" alt="CAPSULE Live Demonstration" width="92%"/>
</p>

| Adapter Fixture | Extension Popup |
| :---: | :---: |
| ![Adapter Fixture](assets/screenshots/adapter-fixture.png) | ![Extension Popup](assets/screenshots/extension-popup.png) |

---

## Problem Statement

Moving rich technical conversations between AI assistants requires manual copy-pasting that loses turn structure and formatting.

## Proposed Solution

Capsule injects scoped DOM adapters for ChatGPT, Claude, Gemini, and Perplexity, storing extracted capsules locally in `chrome.storage.local` for one-click cross-platform injection.

---

## Core Capabilities

- Platform-specific adapters for `chatgpt.com`, `claude.ai`, `gemini.google.com`, and `perplexity.ai`
- 100% local-first conversation persistence in `chrome.storage.local` with zero external tracking
- Verified across 9 automated Playwright DOM injection and persistence tests

---

## System Architecture

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="CAPSULE System Architecture" width="100%"/>
</p>

```mermaid
flowchart LR
  Src[Source AI DOM] --> Adp[Platform Adapter]
  Adp --> Store[(chrome.storage.local)]
  Store --> Inj[Target Input Event Dispatch]
```

---

## Technology Stack

Chrome Manifest V3, JavaScript (ES6+), HTML/CSS, Node.js, Playwright

---

## Installation

```bash
git clone https://github.com/nayefsiddique-eng/Capsule.git
# Open chrome://extensions -> Developer mode -> Load unpacked -> select Capsule/
```

See [`.env.example`](backend/.env.example) for required environment variables and [`CONTRIBUTING.md`](CONTRIBUTING.md) for development guidelines.

## Testing & Evaluation

- **Playwright Suite:** `9/9` automated adapter and floating-widget tests (`npx playwright test`) against HTML fixtures.

---

## Security Considerations

Host permissions are strictly scoped to the 4 supported AI domains; conversation payloads never leave the browser.

See [`SECURITY.md`](SECURITY.md) for vulnerability reporting and disclosure practices.

## Known Limitations

Upstream DOM updates on third-party AI web apps require periodic selector updates in `content/adapters/`.

## Roadmap

- Markdown & JSON capsule export/import bundles
