# macOS Apple Silicon Setup Guide (`agy` + `gemini-api`)

**Breadcrumb:** [Home (Index)](./index.md) > **macOS Setup Guide**  
**Navigation:** [Home (Index)](./index.md) | [3-CLI Landscape & Security](./cli-landscape.md) | [Tasks Pairing Playbook](./tasks-pairing-playbook.md) | **macOS Setup Guide** | [Scripts](./scripts/index.md) | [Sources](./sources.md)

*Updated: `2026-12-24 19:50:27 EST (America/Detroit)` | Target: macOS 15+ (Apple Silicon M1–M4)*

## 1. What the Setup Script Automates

The idempotent setup script ([`scripts/setup-agy-gemini-api.sh`](./scripts/setup-agy-gemini-api.sh)) configures a clean, zero-plaintext-secret Apple Silicon workstation:

1. Ensures `~/.local/bin` is persisted in `~/.zshrc`.
2. Installs **Antigravity CLI (`agy`)** via Google's official single-binary installer.
3. Installs **Gemini API CLI (`gemini-api`)** via Google's official zero-dependency Go binary installer.
4. Registers the built-in `gemini-api` agent skill globally for Antigravity (`gemini-api install-skill --agent antigravity --global`).
5. Symlinks `~/.gemini/config/skills` into `~/.hermes/skills/gemini-shared-skills` (if **Nous Hermes Agent** is installed) so both local harnesses share one skill spine.
6. Adds the `agy-wt <branch>` Git worktree helper to `~/.zshrc` so local `agy` sessions never collide with macOS Gemini App Task Mode on your main working tree.

## 2. Quick Run

```bash
chmod +x setup-agy-gemini-api.sh
./setup-agy-gemini-api.sh
source ~/.zshrc
```

## 3. Post-Install Interactive Verification

1. **Authenticate Antigravity CLI (Google AI Pro / Ultra OAuth):**
   ```bash
   agy
   agy models
   ```
   *(On first launch, `agy` detects legacy `~/.gemini/` configs and offers interactive migration. Remember to convert legacy MCP `httpUrl`/`sseUrl` entries to Streamable HTTP `serverUrl` in `~/.gemini/config/mcp_config.json`.)*

2. **Store Your Gemini API Key in macOS Keychain (Never Plaintext `.env`):**
   ```bash
   gemini-api auth login
   gemini-api whoami
   gemini-api generate -m gemini-4-hydrogen "Health check" --dry-run
   ```

3. **Start an Isolated Git Worktree Coding Session:**
   ```bash
   agy-wt feat/my-task
   ```

## 4. Full Script Source (`setup-agy-gemini-api.sh`)

Download directly from [Scripts Directory (`scripts/index.md`)](./scripts/index.md) or copy below:

```bash
#!/usr/bin/env bash
# ==============================================================================
# macOS Apple Silicon Setup Script: Antigravity CLI (agy) + Gemini API CLI
# Purpose:
#   1. Install Antigravity CLI (`agy`) single binary (Google AI Pro/Ultra + Gemini 4+)
#   2. Install Gemini API CLI (`gemini-api`) stateless Go binary (scripts/CI/agents)
#   3. Configure ~/.zshrc PATH, global shared skills directory (~/.gemini/config/skills),
#      and an optional Git worktree helper (`agy-wt`) to prevent macOS Gemini App collisions
#   4. Guide macOS Keychain credential storage (zero plaintext API keys on disk)
#
# Target: macOS 15+ (Apple Silicon M1-M4 Pro/Max/Ultra), zsh
# License: Apache 2.0 (Zero-PII, idempotent)
# ==============================================================================
set -euo pipefail

ZSHRC="${HOME}/.zshrc"
LOCAL_BIN="${HOME}/.local/bin"
GEMINI_SKILLS_DIR="${HOME}/.gemini/config/skills"
HERMES_SKILLS_DIR="${HOME}/.hermes/skills"

log()  { printf "\033[1;34m[INFO]\033[0m %s\n" "$1"; }
ok()   { printf "\033[1;32m[ OK ]\033[0m %s\n" "$1"; }
warn() { printf "\033[1;33m[WARN]\033[0m %s\n" "$1"; }

# 1. Preflight checks
if [[ "$(uname -s)" != "Darwin" ]]; then
  warn "This script is tuned for macOS (Apple Silicon). Proceeding anyway..."
fi
mkdir -p "${LOCAL_BIN}" "${GEMINI_SKILLS_DIR}"

# 2. Ensure ~/.local/bin is on PATH in ~/.zshrc
if ! grep -q 'export PATH="$HOME/.local/bin:$PATH"' "${ZSHRC}" 2>/dev/null; then
  log "Adding ~/.local/bin to ${ZSHRC}..."
  {
    echo ""
    echo "# Added by setup-agy-gemini-api.sh"
    echo 'export PATH="$HOME/.local/bin:$PATH"'
  } >> "${ZSHRC}"
fi
export PATH="${LOCAL_BIN}:${PATH}"

# 3. Install Antigravity CLI (`agy`)
if command -v agy >/dev/null 2>&1; then
  ok "Antigravity CLI (agy) already installed: $(command -v agy)"
else
  log "Installing Antigravity CLI (agy)..."
  curl -fsSL https://antigravity.google/cli/install.sh | bash
  ok "Antigravity CLI (agy) installed."
fi

# 4. Install Gemini API CLI (`gemini-api`) stateless Go binary
if command -v gemini-api >/dev/null 2>&1; then
  ok "Gemini API CLI (gemini-api) already installed: $(command -v gemini-api)"
else
  log "Installing Gemini API CLI (gemini-api)..."
  curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash
  ok "Gemini API CLI (gemini-api) installed."
fi

# 5. Wire gemini-api agent skill into Antigravity (and Claude Code if present)
if command -v gemini-api >/dev/null 2>&1; then
  log "Installing built-in gemini-api agent skill globally for Antigravity..."
  gemini-api install-skill --agent antigravity --global || warn "Skill install skipped; run 'gemini-api install-skill --global' manually."
fi

# 6. Optional bridge: symlink shared skills directory for Hermes Agent (if installed)
if [[ -d "${HERMES_SKILLS_DIR}" ]]; then
  if [[ ! -e "${HERMES_SKILLS_DIR}/gemini-shared-skills" ]]; then
    ln -s "${GEMINI_SKILLS_DIR}" "${HERMES_SKILLS_DIR}/gemini-shared-skills"
    ok "Linked ${GEMINI_SKILLS_DIR} -> ${HERMES_SKILLS_DIR}/gemini-shared-skills"
  else
    ok "Hermes shared skills link already exists."
  fi
else
  log "Hermes Agent skills directory (${HERMES_SKILLS_DIR}) not found; skipping optional symlink."
fi

# 7. Add Git Worktree isolation helper (`agy-wt`) to ~/.zshrc
# Prevents filesystem collisions between local `agy` sessions and macOS Gemini App Task Mode
if ! grep -q "agy-wt()" "${ZSHRC}" 2>/dev/null; then
  log "Adding agy-wt Git worktree helper to ${ZSHRC}..."
  cat << 'EOF' >> "${ZSHRC}"

# Isolated Git worktree launcher for Antigravity CLI (prevents macOS Gemini App collisions)
agy-wt() {
  local branch="${1:-agy-work}"
  local repo_root
  repo_root="$(git rev-parse --show-toplevel 2>/dev/null)" || { echo "Run inside a Git repo."; return 1; }
  local repo_name
  repo_name="$(basename "${repo_root}")"
  local wt_dir="${repo_root}/../${repo_name}-${branch//\//-}"
  if [[ ! -d "${wt_dir}" ]]; then
    git worktree add -b "${branch}" "${wt_dir}" 2>/dev/null || git worktree add "${wt_dir}" "${branch}"
  fi
  cd "${wt_dir}" && agy
}
EOF
  ok "Added agy-wt() helper to ${ZSHRC}."
fi

# 8. Post-install verification & interactive auth instructions
echo ""
ok "Installation complete. Run the following interactive steps in a fresh terminal:"
cat << 'STEPS'
  1. Reload shell:
       source ~/.zshrc

  2. Authenticate Antigravity CLI (Google AI Pro/Ultra OAuth; auto-migrates legacy ~/.gemini/):
       agy
     (Tip: Use Shift+Tab to switch to 'plan' mode first; run 'agy models' to inspect Gemini 4 tiers.)

  3. Store your Gemini API key securely in macOS Keychain (never plaintext .env):
       gemini-api auth login
       gemini-api whoami
       gemini-api generate -m gemini-4-hydrogen "Health check" --dry-run

  4. Launch an isolated Git worktree coding session (safe alongside macOS Gemini App):
       agy-wt feat/my-task
STEPS
```

---

**Navigation:** [<- Tasks Pairing Playbook](./tasks-pairing-playbook.md) | [Home (Index)](./index.md) | **macOS Setup Guide** | [Scripts ->](./scripts/index.md) | [404 Page](./404.md)
