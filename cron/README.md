# Cron jobs (optional)

`jobs.template.json` contains example job shapes only.

Do not use it as production config directly. Copy and customize for your own timezone, IDs, and schedule.

## Job fields

| Field | Description |
|-------|-------------|
| `id` | Unique identifier. Use a short descriptive slug (e.g., `daily-radar-us`). Must be unique across all jobs. |
| `enabled` | Set `true` to activate. All examples ship as `false`. |
| `schedule` | Standard cron expression: `minute hour day-of-month month day-of-week`. |
| `timezone` | IANA timezone string. Examples: `Asia/Shanghai`, `America/New_York`, `Europe/London`. Change from `UTC` to your local zone. |
| `goal` | Human-readable description. For documentation only. |
| `prompt` | The prompt sent to the agent when the job runs. One goal per job. |

## Cron expression reference

| Schedule | Expression |
|----------|-----------|
| Weekdays at 09:00 | `0 9 * * 1-5` |
| Every Monday at 08:00 | `0 8 * * 1` |
| Every Friday at 17:00 | `0 17 * * 5` |
| Every 2 days at 11:00 | `0 11 */2 * *` |
| First day of month at 09:00 | `0 9 1 * *` |

## Setup steps

1. Copy `jobs.template.json` to your private workspace (not the public scaffold repo).
2. Rename to `jobs.json` or integrate with your cron runner's config format.
3. Update `timezone` to your IANA timezone string.
4. Update each `id` to something unique and meaningful.
5. Edit `prompt` values to reference your actual workspace files.
6. Set `enabled: true` only for jobs you are ready to run.
7. Test each job manually before enabling on a schedule.

## Good job ideas

- daily market radar (weekday mornings)
- every-2-day sample follow-up check
- weekly shortlist review (Friday afternoon)
- weekly competitor assortment sweep (Monday morning)
- monthly supplier hygiene review (first of month)

Use cron for exact timing. Use heartbeat for lighter rotating checks.

## Prompt writing tips

Good cron prompts are specific about what to check and explicit about the "nothing to report" case.

**Good:**
```
Review the sample tracker. Surface only samples that are overdue or need a user decision.
If nothing is blocked, reply: SAMPLE_TRACKER_OK
```

**Bad:**
```
Check everything and give me a full update.
```

## Safety

- Cron jobs run unattended. Never include prompts that trigger outbound messages without a separate user approval step.
- Do not store credentials, API keys, or private URLs in this file.
- Keep the production copy in your private workspace, not the public scaffold repo.
