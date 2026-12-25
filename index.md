# Gemini CLI, Antigravity CLI (`agy`) & Gemini Tasks Playbook

**Navigation:** **Home (Index)** | [3-CLI Landscape & Security](./cli-landscape.md) | [Tasks Pairing Playbook](./tasks-pairing-playbook.md) | [macOS Setup Guide](./macos-setup.md) | [Scripts](./scripts/index.md) | [Sources](./sources.md)

*Updated: `2026-12-24 19:50:27 EST (America/Detroit)` | Zero-PII Public Reference | GitHub Pages Ready*

This documentation hub provides an operational, field-verified engineering guide to Google's three terminal CLIs (**Gemini CLI**, **Antigravity CLI**, and **Gemini API CLI**) and best practices for pairing them safely with **Gemini Tasks on the Web** (cloud Debian 12 microVM) and the **macOS Gemini Desktop App** (local Apple Silicon execution).

## Documentation Index

| Page | Focus |
| :--- | :--- |
| [3-CLI Landscape & ForkJack Security Audit](./cli-landscape.md) | The June 18, 2026 enterprise shift, `gemini` vs. `agy` vs. `gemini-api`, and December 2026 `@last30days` intelligence (including the ForkJack CI supply-chain attack) |
| [Gemini Tasks Pairing Playbook (Web & macOS)](./tasks-pairing-playbook.md) | Execution boundaries, collision matrix, GitHub handoff bus, Git worktree isolation, cloud microVM guardrails, and shared instruction spines |
| [macOS Apple Silicon Setup Guide (`agy` + `gemini-api`)](./macos-setup.md) | Idempotent installation, macOS Keychain credential hygiene, shared global skills across `agy` and Hermes Agent, and `agy-wt` worktree launcher |
| [Scripts Directory (`scripts/`)](./scripts/index.md) | Curated allowlist index for the downloadable `setup-agy-gemini-api.sh` automation script |
| [Authoritative Sources & Links](./sources.md) | Verified official documentation, GitHub repositories, security advisories, and field reports |

## Quick Decision Matrix: Which Tool Should You Run?

| Workload | Recommended Tool | Why |
| :--- | :--- | :--- |
| Interactive terminal coding on **Google AI Pro / Ultra** or Free tier | **Antigravity CLI (`agy`)** | Single compiled binary, native Gemini 4+ & Claude 5.5 support, `/plan`, `/swarm`, `/remote-control` |
| Scripts, CI pipelines, or giving **Hermes Agent / Claude Code / Codex** Gemini capabilities | **Gemini API CLI (`gemini-api`)** | Stateless Go binary, macOS Keychain auth, `decide` (Gemini Decision 1), media files written to disk with paths on `stdout` |
| Enterprise Google Cloud **Code Assist Standard/Enterprise** or Vertex AI | **Gemini CLI (`gemini`)** | Apache 2.0 TypeScript CLI maintained specifically for enterprise GCP Code Assist & legacy API keys |
| Multi-step web research, Workspace synthesis, & scheduled monitors | **Gemini Tasks (Web)** | Runs in a shared persistent cloud Debian 12 microVM with zero-secrets Agent Gateway |
| Local desktop folder automation, PDF-to-Sheets, & front-window reasoning | **Gemini App (macOS)** | Native Apple Silicon app with local Computer Use, `Cmd+Cmd` screen context, and FN voice dictation |

---

**Navigation:** **Home (Index)** | [3-CLI Landscape & Security ->](./cli-landscape.md) | [Tasks Pairing Playbook](./tasks-pairing-playbook.md) | [macOS Setup Guide](./macos-setup.md) | [404 Page](./404.md)
