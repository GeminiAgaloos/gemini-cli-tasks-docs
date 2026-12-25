# Pairing CLI Tools with Gemini Tasks (Web & macOS App)

**Breadcrumb:** [Home (Index)](./index.md) > **Tasks Pairing Playbook**  
**Navigation:** [Home (Index)](./index.md) | [3-CLI Landscape & Security](./cli-landscape.md) | **Tasks Pairing Playbook** | [macOS Setup Guide](./macos-setup.md) | [Scripts](./scripts/index.md) | [Sources](./sources.md)

*Updated: `2026-12-24 19:50:27 EST (America/Detroit)`*

## 1. Execution & Isolation Boundaries

Preventing filesystem collisions, quota exhaustion, and secret leakage starts with respecting where each surface actually executes:

| Surface | Execution Environment | Filesystem & Secrets Boundary | Best-Fit Workload |
| :--- | :--- | :--- | :--- |
| **Gemini Tasks (Web)** | **1 shared persistent cloud Debian 12 microVM** (2 vCPU, ~7.8 GiB RAM, 0 swap, 20 GB `$HOME` Hyperdisk) | Offline by default; **zero-secrets proxy** via Agent Gateway; 1 shared remote browser cookie store | Multi-step web research, Google Workspace synthesis, scheduled monitors (up to 50 on AI Pro) |
| **Gemini App (macOS)** | **Local on Apple Silicon Mac** (native app + local Computer Use) | Direct access to local desktop folders & front-window screen context (`Cmd+Cmd`, `Opt+Space`) | Desktop folder automation, local PDF-to-spreadsheet conversion, cross-app reasoning, FN voice dictation |
| **Local CLI (`agy` / `gemini` / `gemini-api`)** | **Local macOS terminal** (or Docker/CI container) | Full local repo, Git, Docker, macOS Keychain, and MCP server access | Deep code refactoring, test/build loops, multi-repo diffs, IaC/GitOps, scripted pipelines |

## 2. Six Operational Best Practices

1. **Match the CLI to the Account & Workload**
   - Use **Antigravity CLI (`agy`)** for interactive terminal coding on **Google AI Pro / Ultra** (migrates legacy `~/.gemini/` configs automatically; update legacy MCP `httpUrl`/`sseUrl` keys to Streamable HTTP `serverUrl` in `~/.gemini/config/mcp_config.json`).
   - Use **`gemini-api`** (authenticated via macOS Keychain) for shell scripts, CI jobs, and host agents such as **Nous Hermes Agent** or **Claude Code**.
   - Use **`gemini`** exclusively for enterprise Google Cloud Code Assist or Vertex AI projects.

2. **Use Git / GitHub as the Clean Handoff Bus (Web Tasks <-> Local CLI)**
   - Web Gemini Tasks runs in a cloud microVM and cannot see your Mac's filesystem.
   - Run research, Workspace synthesis, and architecture drafting in **Web Gemini Tasks**, commit Markdown specs or draft PRs via GitHub MCP, then run `git pull` and execute builds, tests, and refactors locally in **`agy`**.

3. **Prevent Local Collisions Between macOS Gemini App & Local CLI**
   - Both **macOS Gemini App Task Mode** and local **`agy`/`gemini`** operate on your Mac's filesystem and share the account-level **15 concurrent tasks** cap and shared 5h/weekly compute pool.
   - **Never point both at the same Git working tree simultaneously.** Launch CLI sessions in dedicated **Git worktrees** (using the `agy-wt` helper in [macOS Setup Guide](./macos-setup.md)), and keep macOS Gemini App focused on desktop folder automation, PDF conversions, and cross-window screen context (`Cmd+Cmd`).

4. **Maintain One Canonical Instruction & Skill Spine**
   - Keep `GEMINI.md` and `AGENTS.md` at repo root **under ~200 lines** with `@path` imports and explicit negative boundaries (e.g., never read `.env` or mutate production IaC without approval).
   - Store shared local skills in `~/.gemini/config/skills/<skill-name>/SKILL.md` so both Antigravity App and `agy` discover them automatically, and keep Gemini Web active skills within the **15–30 skill** sweet spot (100-active cap).

5. **Cloud MicroVM Guardrails (If Installing `gemini-api` Inside Web Tasks)**
   - **Never toggle Network Access OFF** (or disable Task Mode) in any tab while tasks are active — it immediately disconnects the VM and wipes `$HOME` and `/usr/local` across all tasks.
   - Isolate per-thread artifacts in `$HOME/tasks/<thread-slug>/` and keep aggregate RAM across concurrent web tasks **below ~6.5 GiB** (0 swap = OOM kill risk).
   - Never store long-lived production `GEMINI_API_KEY` values in plaintext inside the cloud VM; prefer scoped, quota-capped keys or keep API-keyed CLIs on macOS Keychain.

6. **Post-ForkJack DevSecOps & CI Hardening**
   - Start exploratory sessions in read-only **Plan Mode** (`Shift+Tab -> plan` in `agy`; `gemini --approval-mode=plan` in `gemini`).
   - Enable **Trusted Folders** and never use `--yolo` / `--dangerously-skip-permissions` outside an ephemeral sandbox.
   - In GitHub Actions, **never** check out untrusted fork code inside a `workflow_run` or preview-build job that has `GEMINI_API_KEY` or cloud secrets in scope; require maintainer environment approval before secrets mount.

---

**Navigation:** [<- 3-CLI Landscape & Security](./cli-landscape.md) | [Home (Index)](./index.md) | **Tasks Pairing Playbook** | [macOS Setup Guide ->](./macos-setup.md) | [404 Page](./404.md)
