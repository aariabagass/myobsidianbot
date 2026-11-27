---
type: note
agent: hermes
created: 2026-11-27
tags:
  - feature
  - cron
  - weather
  - fx
  - telegram
---

# Daily Weather & USD/IDR Morning Briefing Cron

## Summary (BLUF)
Automated daily briefing script running at **05:55 WIB** that gathers **Open-Meteo** hourly forecasts (`06:00`–`24:00`) for **Gambir** & **Pancoran** plus the **USD/IDR** exchange rate in one execution and sends a unified Telegram message with 0 LLM tokens.

## Implementation Details
- **Script:** `/home/ubuntu/scripts/daily_weather_report.sh` (uses `/home/ubuntu/scripts/telegram_notify.py`)
- **Schedule:** `55 5 * * *` (05:55 WIB, logged to `/home/ubuntu/scripts/weather_report.log`)
- **Weather Source:** Open-Meteo (`api.open-meteo.com/v1/forecast`, `timezone=Asia/Jakarta`, `forecast_days=2`, Gambir `-6.1754, 106.8272` & Pancoran `-6.2486, 106.8475`)
- **FX Source:** `open.er-api.com/v6/latest/USD` (fallback `api.frankfurter.dev/v1/latest?base=USD&symbols=IDR`), tracking previous rate in `/home/ubuntu/scripts/state/last_usd_idr.json` for daily delta.
- **Formatting:** English PA opening (`Day, DD Month YYYY` bold italic + `Good morning, Sir...`), USD/IDR line, 2-line weather summary, and 19-row `<pre>` side-by-side emoji table aligned with figure spaces (`U+2007`).
- **Logging Policy:** Sent to Telegram only (not appended to `01-Logs/`).
