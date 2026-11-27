---
type: note
agent: hermes
created: 2026-11-27
tags:
  - infrastructure
  - cron
  - scripts
  - zero-token
---

# VPS Scripts & Cron Inventory

## Summary (BLUF)
Complete inventory of all deterministic (0-LLM-token) backup, monitoring, security, housekeeping, and briefing scripts running on `instance-oci-aria` (`/home/ubuntu/scripts/`).

## Scheduled Cron Jobs (`Asia/Jakarta / WIB`)

| Schedule | Script | Purpose | Log / State / Output | Telegram Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `*/2 * * * *` | `/home/ubuntu/scripts/ssh_login_watch.py` | Monitor `journalctl -u ssh` for successful SSH logins | `state/ssh_cursor.txt`, `ssh_watch.log` | Instant alert per accepted login |
| `*/5 * * * *` | `/home/ubuntu/scripts/vps_watchdog.py` | Watch `hermes-gateway.service`, `syncthing.service`, disk `/`, RAM, & `*.sync-conflict-*` | `state/watchdog_state.json`, `watchdog.log` | Stateful edge-trigger (`ALERT` / `RESOLVED`, 6h cooldown) |
| `0 5 * * *` | `/home/ubuntu/scripts/daily_vps_report.sh` | Summarize overnight backups + VPS metrics | `daily_report.log` + weekly MD in `01-Logs/YYYY-MM/YYYY-W##.md` | Daily summary at 05:00 WIB |
| `55 5 * * *` | `/home/ubuntu/scripts/daily_weather_report.sh` | Gather Open-Meteo 19h forecast (Gambir & Pancoran) + `USD/IDR` rate | `weather_report.log`, `state/last_usd_idr.json` | Daily briefing at 05:55 WIB |
| `50 23 * * *` | `/home/ubuntu/scripts/backup_vault.sh` | Auto-commit & push `HomeMainVault` (`myobsidian.git`) | `backup.log`, `state/home_backup.json` | Silent unless `FAILED` (instant alert) |
| `51 23 * * *` | `/home/ubuntu/scripts/backup_bot_vault.sh` | Snapshot safe `~/.hermes/` files, guard secrets, commit & push `BotMainVault` (`myobsidianbot.git`) | `backup_bot.log`, `state/bot_backup.json` | Silent unless `FAILED` (instant alert) |
| `0 18 * * 0` | `/home/ubuntu/scripts/weekly_vault_audit.py` | Audit `00-Inbox/` aging (`> 7d`), missing YAML frontmatter, & broken wikilinks | `vault_audit.log` | Weekly Sunday digest only if issues found |
| `0 9 * * 1` | `/home/ubuntu/scripts/weekly_hermes_housekeeping.py` | Check `hermes-agent` GitHub releases, cache/logs size, & rotate `*.log` (`> 512KB`) | `housekeeping.log` | Weekly Monday alert only if update/threshold hit |

## Shared Helpers (Not Scheduled Directly)
- `/home/ubuntu/scripts/telegram_notify.py` — Shared Telegram Bot API sender reading `TELEGRAM_BOT_TOKEN` & `TELEGRAM_HOME_CHANNEL` from `/home/ubuntu/.hermes/.env`.
- `/home/ubuntu/scripts/record_backup_state.py` — Shared structured JSON status writer used by both vault backup scripts.

## Related Notes
- [[Daily Weather Forecast Cron]]
- [[Home]]
