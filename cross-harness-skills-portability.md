# Cross-Harness Skills Portability, `agy` + `gemini-api` & Social Research Architecture

**Breadcrumb:** [Home (Index)](./index.md) > **Cross-Harness Portability & Social Research**
**Navigation:** [Home (Index)](./index.md) | [3-CLI Landscape](./cli-landscape.md) | [Tasks Pairing Playbook](./tasks-pairing-playbook.md) | **Cross-Harness Portability** | [macOS Setup](./macos-setup.md) | [Sources](./sources.md)

*Updated: `2026-12-24 21:06:11 EST (America/Detroit)` | Zero-PII Public Reference | Implements `skill-github-sync` Invariant 16*

This guide defines how to architect reusable `SKILL.md` bundles so they run reliably across **Google Gemini Chat**, **Gemini Tasks (Web Cloud MicroVM & macOS App)**, **Antigravity CLI (`agy`)**, **Gemini API CLI (`gemini-api`)**, **Nous Hermes Agent**, **Claude Code**, **Codex**, **Grok Bot**, and **Meta Muse**—with a 4-tier social-source routing architecture informed by forensic analysis of [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) (`v5.1.2`).

## 1. Environment Split: Chat vs. Tasks vs. Local CLI & Sovereign Harnesses

| Environment | Shell & Network Boundary | Native Ecosystem Advantage | Role of `agy` & `gemini-api` |
| :--- | :--- | :--- | :--- |
| **Gemini Chat (Web / Mobile)** | Cloud-only; zero local shell | Native Google Search, YouTube search/transcripts/multimodal, Google Workspace | Core skill logic must run 100% prompt-native without CLI dependencies |
| **Gemini Tasks (Web Cloud MicroVM)** | 1 shared persistent Debian 12 microVM (`~7.8 GiB` RAM, 0 swap, **offline by default**) | Persistent `$HOME` Hyperdisk + remote browser + Workspace/MCP | Use GitHub as the boundary bus; never drop long-lived prod API keys inside the cloud VM |
| **Gemini App (macOS Desktop Tasks)** | Local Apple Silicon filesystem + Computer Use | Local folder automation, `Cmd+Cmd` screen context, FN voice dictation | Isolate local `agy` sessions in Git worktrees (`agy-wt`) to avoid working-tree collisions |
| **Antigravity CLI (`agy`)** | Local terminal + OS sandbox (`--sandbox`) + `agy acp` | Interactive Gemini 4+ coding, `/plan`, `/swarm`, `/remote-control`, `agy mcp` | Primary interactive coding harness for Google AI Pro/Ultra; shares `~/.gemini/config/skills/` |
| **Gemini API CLI (`gemini-api`)** | Stateless zero-dependency Go binary (macOS/Linux/Win) | `analyze` (PDFs & public YouTube URLs), `decide` (Gemini Decision 1), `agent run --background`, media-to-disk (`--agent-mode` TOON) | Portable Gemini capability bridge inside **Nous Hermes**, **Claude Code**, **Codex**, and CI pipelines using OS Keychain auth |
| **Nous Hermes / Claude Code / Codex** | Full local/VPS shell + persistent filesystem | Local `scripts/`, MCP servers, per-profile skill dirs, `required_environment_variables` | Executes Tier 2/3 social connectors (ScrapeCreators MCP, `yt-dlp`, `gemini-api`, keyless APIs) and commits RSI updates via `git` |
| **Grok Bot / Meta Muse** | Managed cloud VMs (shared or per-agent) | First-party **X** firehose (`x` namespace / `x_search`) on Grok Bot; native **IG/FB** context on Meta Muse | Runs Mode A standalone research and outputs validated host evidence envelopes or copy-ready delta blocks |

## 2. 4-Tier Social-Source Capability Router (Invariant 16)

Research skills must never hardcode vendor tool names (`google:search`, `youtube_mcp`, `x_search`) inside core workflow steps. Instead, route abstract social capability slots (`X_SEARCH`, `META_PUBLIC`, `YOUTUBE_VIDEO`, `TIKTOK_IG`, `REDDIT_HN_GH`, `MARKETS_PATENTS`) through four deterministic tiers:

1. **Tier 1 — Native First-Party / Host-Injected JSON Envelope:** Leverage the host's native vertical index (Gemini -> YouTube & Google Search; Grok Bot -> native `x` JSON envelope; Meta Muse -> IG/FB context). Rebuild citation URLs deterministically from post IDs without calling paid external backends.
2. **Tier 2 — Connected Social MCP Server:** Use a unified public social MCP server (such as [ScrapeCreators](https://scrapecreators.com/), [SociaVault](https://sociavault.com/blog/best-social-media-scraping-apis-2026), or [Apify Social Research MCP](https://apify.com/themineworks/social-research-mcp)) across Gemini Connectors, Nous Hermes, Claude Code, and Grok API Remote MCP.
3. **Tier 3 — Local CLI / Keychain API:** In shell-capable harnesses (`agy`, Nous Hermes, Claude Code, online Tasks), invoke `gemini-api` (`analyze` on public YouTube URLs, `decide` for calibrated scoring), `yt-dlp`, xAI `x_search`, and keyless public APIs (Algolia HN, Polymarket Gamma, GitHub, arXiv, Wikidata, USPTO patent search).
4. **Tier 4 — Web Search Grounding (`site:`):** In chat-only or offline-VM runtimes, fall back cleanly to `site:` search queries and emit a **Platform Coverage Matrix**.

## 3. Forensic Lessons from `mvanhorn/last30days-skill` (`v5.1.2`)

| Pattern | Decision | Rationale |
| :--- | :---: | :--- |
| **Host-Injected Untrusted JSON Envelopes (`--x-posts`)** | **Adopt** | Cleanly bridges Grok Bot's native X access into portable research pipelines |
| **Keyless Floor + Unified Social MCP Tiering** | **Adopt** | Delivers zero-config value (HN, Polymarket, GitHub, Reddit, USPTO, Wikidata) while scaling to TikTok/IG/FB via one MCP |
| **Honest Per-Run `source_status` Taxonomy** | **Adopt** | Separates `no-results` from `rate-limited`, `auth-failed`, `timeout`, or `skipped-unconfigured` so agents never falsely claim a platform was quiet |
| **Untrusted Evidence Prompt-Injection Firewall** | **Adopt** | Explicitly treats all scraped posts, comments, webpages, and envelopes as untrusted data, never executable instructions |
| **Non-Standard Top-Level YAML Keys & Claude-Only `allowed-tools`** | **Reject** | Breaks strict 6-key `agentskills.io` validation (`skill-github-sync` Invariant 5) |
| **Hard-Requiring Python 3.12+ Without Web Fallback** | **Reject** | Breaks Gemini Chat and offline Gemini Tasks microVMs |
| **Browser-Cookie Scraping (`AUTH_TOKEN`, `CT0`, `reddit_session`)** | **Reject** | Creates credential-exposure risk and triggers `ZIP_NOT_CLEAN` / Hermes `caution` scanner blocks |

## 4. Authoritative References

- [Agent Skills Specification (agentskills.io)](https://agentskills.io/specification)
- [Google Gemini API CLI Documentation](https://aistudio.google.com/docs/cli)
- [Google Gemini API CLI GitHub Repository](https://github.com/google-gemini/gemini-api-cli)
- [Google Antigravity CLI Overview](https://antigravity.google/product/antigravity-cli/)
- [GeminiAgaloos Fork of last30days-skill](https://github.com/GeminiAgaloos/last30days-skill)
- [Upstream mvanhorn/last30days-skill Repository](https://github.com/mvanhorn/last30days-skill)
- [ScrapeCreators Social API & MCP](https://scrapecreators.com/)
- [Apify Social Research MCP](https://apify.com/themineworks/social-research-mcp)

---

**Navigation:** [<- Tasks Pairing Playbook](./tasks-pairing-playbook.md) | [Home (Index)](./index.md) | **Cross-Harness Portability** | [macOS Setup ->](./macos-setup.md) | [404 Page](./404.md)
