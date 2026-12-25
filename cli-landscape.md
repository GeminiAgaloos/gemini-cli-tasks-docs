# Google's 3-CLI Landscape & December 2026 Security Intelligence

**Breadcrumb:** [Home (Index)](./index.md) > **3-CLI Landscape & Security**  
**Navigation:** [Home (Index)](./index.md) | **3-CLI Landscape & Security** | [Tasks Pairing Playbook](./tasks-pairing-playbook.md) | [macOS Setup Guide](./macos-setup.md) | [Scripts](./scripts/index.md) | [Sources](./sources.md)

*Updated: `2026-12-24 19:50:27 EST (America/Detroit)` | Temporal Window: `2026-11-24` to `2026-12-24`*

## 1. The June 18, 2026 Architectural Split

On **June 18, 2026**, Google transitioned free individual accounts and **Google AI Pro / Ultra** subscriptions out of **Gemini CLI (`@google/gemini-cli`)** and into **Antigravity CLI (`agy`)**. Google's terminal ecosystem now consists of three distinct tools:

| Attribute | Gemini CLI (`gemini`) | Antigravity CLI (`agy`) | Gemini API CLI (`gemini-api`) |
| :--- | :--- | :--- | :--- |
| **Runtime & License** | Node.js 20+ (TypeScript) · Apache 2.0 | Single compiled binary (no runtime) | Single Go binary · Apache 2.0 |
| **Authentication / Plans** | Gemini Code Assist Std/Ent, Vertex AI, legacy paid API key | Free, Google AI Pro & Ultra, Google Cloud | Gemini API key (OS Keychain or env var) |
| **Model Support** | Legacy Gemini 2.5 / 3.x (explicitly **not tuned for Gemini 4+**) | Gemini 4+ (Hydrogen, Neon, Argon), Claude 5.5, multi-model | Gemini 4 Neon/Hydrogen, Gemini Decision 1, media gen, managed agents |
| **Execution Style** | Single-agent TUI + headless `-p` scripting | Multi-agent TUI (`/plan`, `/swarm`, `/goal`, `/schedule`, `/remote-control`) | Stateless one-shot shell commands (`--dry-run`, `--output-format json`, `--jq`) |
| **Primary Use Case** | Enterprise GCP Code Assist organizations & legacy API workflows | Individual & Pro/Ultra interactive terminal engineering | Tool backend for host agents (`agy`, Hermes, Claude Code, Codex) and CI |

## 2. Primary Uses of Legacy Gemini CLI (`gemini`)

Despite the consumer transition to `agy`, `google-gemini/gemini-cli` (`v0.74.1` stable / `v0.76.0-nightly`) remains actively maintained under Apache 2.0 for enterprise Google Cloud teams:

- **Code Assist Enterprise Governance:** Multi-directory codebase analysis (`gemini --include-directories ../lib,../docs`) bound to `GOOGLE_CLOUD_PROJECT` IAM and Vertex AI billing.
- **Headless CI Automation:** Non-interactive scripting via `gemini -p "<prompt>" --output-format json` or `--output-format stream-json`.
- **MCP & Context Controls:** Inline MCP server config in `~/.gemini/settings.json`, hierarchical `GEMINI.md` files, native read-only Plan Mode (`gemini --approval-mode=plan`), conversation checkpointing (`/restore`), and macOS Seatbelt / Docker sandboxing (`GEMINI_SANDBOX=1`).

## 3. Last 30 Days Intelligence (`2026-11-24` – `2026-12-24`)

- **ForkJack CI Supply-Chain Attack on `google-gemini/gemini-cli` (Dec 18–20, 2026):** Two coordinated attack waves (`massimotest2028`, `nespresso2020`) opened and closed unmerged fork pull requests within seconds across 11+ open-source repositories. In `google-gemini/gemini-cli`, the chained `workflow_run` job (`Testing: E2E (Chained)`) checked out untrusted fork code with `GEMINI_API_KEY` in scope and exfiltrated the 39-character key into an 812-byte RSA-encrypted public artifact (despite PR `#30090` warning of the pattern 46 days earlier). The workflow was manually disabled on Dec 20.
- **Launch of Stateless `google-gemini/gemini-api-cli` (Dec 2026):** Ships as a zero-dependency Go binary exposing `generate`, `image`, `video`, `music`, `tts`, `analyze`, `transcribe`, `decide` (Gemini Decision 1), and `agent` (Deep Research / managed agents). Media commands write files to disk and print only file paths to `stdout` (preventing base64 context bloat), and `gemini-api install-skill` wires agent instructions into Antigravity, Claude Code, Codex, and Cursor automatically.
- **Gemini CLI Sandbox Hardening (`v0.74.1` – `v0.76.0-nightly`):** Enforced folder trust on project sandbox files, stripped global `npm`/`npx` from the default Node 22 Docker sandbox image, and separated fail-fast MCP discovery timeouts.
- **Antigravity CLI (`agy`) Field Reports:** `Shift+Tab` cycles 4 permission modes (`auto`, `plan`, `default`, `accept-edits`). Gemini 4 Hydrogen `high` completes coding tasks >5x faster than 3.8 Flash. `/remote-control` works cleanly 1:1 (one terminal + one browser) but can mix/fork threads when hopping across multiple simultaneous terminals.

---

**Navigation:** [<- Home (Index)](./index.md) | **3-CLI Landscape & Security** | [Tasks Pairing Playbook ->](./tasks-pairing-playbook.md) | [404 Page](./404.md)
