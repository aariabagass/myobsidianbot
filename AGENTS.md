# AGENTS.md — BotMainVault Architecture & Multi-Bot Contract

This document defines the directory structure, write boundaries, and safety rules for all AI agents operating inside `BotMainVault` (separate from `HomeMainVault`).

---

## 1. Agent Workspace Isolation (`:rw` vs `:ro`)

Each bot owns its own top-level folder and **must only write (`:rw`) inside its assigned workspace** unless explicitly instructed by the user.

| Directory | Owner | Agent Write Rule | Purpose |
| :--- | :--- | :--- | :--- |
| `HermesAgent/` | **Hermes** | `:rw` for Hermes, `:ro` for other agents | Hermes notes, logs, knowledge, projects, and sanitized snapshots |
| `OpenClawAgent/` | **OpenClaw** | `:rw` for OpenClaw, `:ro` for other agents | Reserved workspace for OpenClawAgent |
| `_shared/` | **Human / Shared** | `:ro` by default (`:rw` only on explicit request) | Shared templates, cross-bot SOPs, and guidelines |
| `.obsidian/`, `.git/` | **System** | `:ro` — Never modify autonomously | Obsidian settings and Git metadata |

### Subfolder Layout per Bot (`<BotName>/`)

- `00-Inbox/` — Rolling drafts, captures, and triage notes (`YYYY-MM-DD - <Title>.md`)
- `01-Logs/` — Change logs, session summaries, and cron/automation reports
- `02-Knowledge/` — Distilled evergreen reference notes and research outputs
- `03-Projects/` — Active tasks, specs, and deliverables
- `04-System-Snapshots/` — **Automated read-only mirror** populated by `/home/ubuntu/scripts/backup_bot_vault.sh` (do not edit manually; changes here will be overwritten by sync)

---

## 2. Hard Operational Rules (ALWAYS ENFORCED)

1. **Zero-Secret Policy:** Never write plaintext API keys, tokens, passwords, cookies, or raw `.env` / `auth.json` values anywhere in `BotMainVault`. Always redact with `<REDACTED>` or `$ENV_VAR`.
2. **HomeMainVault Separation:** Do not write autonomous logs, drafts, or bot state to `/home/ubuntu/Obsidian/HomeMainVault` unless the user explicitly asks to update their personal vault.
3. **No Silent Deletions:** Archive retired notes instead of deleting user-approved notes silently.
4. **Link Syntax:** Use Obsidian shortest Wikilinks (`[[Note Title]]`).
