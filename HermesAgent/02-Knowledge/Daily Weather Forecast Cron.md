---
type: note
agent: hermes
created: 2026-11-27
tags:
  - feature
  - cron
  - weather
  - telegram
---

# Daily Weather Forecast Cron (Gambir & Pancoran)

## Summary (BLUF)
Automated daily weather forecast script that fetches hourly Open-Meteo forecasts for **Gambir** (Central Jakarta) and **Pancoran** (South Jakarta) at **05:55 WIB** and sends a 19-row (`06:00`–`24:00`) side-by-side table to Telegram without consuming LLM tokens.

## Implementation Details
- **Script:** `/home/ubuntu/scripts/daily_weather_report.sh`
- **Schedule:** `55 5 * * *` (05:55 WIB, logged to `/home/ubuntu/scripts/weather_report.log`)
- **Data Source:** Open-Meteo (`api.open-meteo.com/v1/forecast`, `timezone=Asia/Jakarta`, `forecast_days=2`, single batched request for `lat=-6.1754,-6.2486`, `lon=106.8272,106.8475`)
- **Delivery:** Direct Telegram Bot API (`TELEGRAM_BOT_TOKEN` & `TELEGRAM_HOME_CHANNEL` from `~/.hermes/.env`), formatted with a 2-line BLUF summary and a compact `<pre>` side-by-side emoji table (`06:00`–`24:00`).
- **Logging Policy:** Output is sent to Telegram only (not appended to `01-Logs/` daily/weekly notes).
