# Cron jobs (optional)

This folder contains example scheduled jobs for Tradeclaw.
Do not copy `jobs.template.json` literally into production.
IDs, schedules, and timezones are placeholders.
Use your own timezone.

## Good job ideas
- daily market radar
- every-2-day sample follow-up check
- weekly shortlist review
- weekly competitor assortment sweep
- monthly supplier hygiene review

Use cron for exact timing.
Use heartbeat for lighter rotating checks.
