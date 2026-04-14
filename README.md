# Tradeclaw

Tradeclaw is an OpenClaw scaffold for foreign trade and cross-border product selection.

It is for operators who want an AI agent that behaves like a sharp trade teammate, not a generic chatbot.

Use it to set up an agent for:
- product opportunity scanning
- supplier and factory triage
- marketplace / retailer assortment watching
- shortlist review and kill decisions
- sample tracking and follow-up prep
- buyer / account research prep
- recurring operating rhythm around sourcing and selection

This repo is a scaffold, not a finished SaaS product.

## Why this exists

Most AI agent examples are built for coding.
Very few are built for the actual work of cross-border product selection:
- too many raw product ideas
- weak shortlist discipline
- supplier data mixed with assumptions
- sample follow-ups slipping
- noisy market signals with no decision framework

Tradeclaw fixes that by giving the agent a structure:
- interview first
- enable only the modules that fit
- separate setup from the live workspace
- keep durable memory lightweight
- use heartbeat + optional cron to create operating rhythm

## Core judgment

The Tradeclaw household repo is the wrong domain for trade.
But its scaffold pattern is right.

That pattern adapts extremely well to:
- foreign trade B2B
- cross-border ecommerce selection
- sourcing agency workflows
- mixed models where supplier triage and product selection overlap

## What makes Tradeclaw different

Tradeclaw is opinionated.

It assumes:
- bad data is expensive
- “interesting” is not the same as “worth pursuing”
- a shortlist is more valuable than a giant spreadsheet
- supplier facts must be verified
- outbound messages should not be sent without approval
- the agent should help kill weak ideas early

## Public-safe by default

This repo is designed to be safe to publish.

It should contain:
- templates
- process
- example job shapes
- public-safe placeholders

It should not contain:
- credentials
- private supplier data
- customer lists
- pricing secrets
- internal margin logic
- live API tokens

Read:
- `PUBLIC-REPO-SAFETY.md`
- `workspace/SOUL.md`
- `workspace/TOOLS.md`

## Repo structure

| Path | Purpose |
|------|---------|
| `tradeclaw/` | Setup layer: bootstrap, interview, module selection, apply-results |
| `workspace/` | Copyable OpenClaw workspace files |
| `skills/` | Optional skills to add later |
| `cron/` | Example schedule shapes only |
| `SETUP-CHECKLIST.md` | Human setup checklist |

## Best starter modules

For most trade workflows, start with:
- market radar
- supplier triage
- product shortlist review
- sample tracker

Add later if clearly needed:
- competitor assortment watch
- outreach prep
- customer signal capture
- account memory

## Example prompts

- "Give me 5 categories worth watching this week."
- "Summarize what changed in this competitor's assortment."
- "Rank these suppliers by fit for our MOQ and lead time constraints."
- "Turn these 18 raw ideas into a shortlist with reasons."
- "What samples are stuck and who needs follow-up?"
- "What should we kill this week?"
- "Write a first-pass outreach angle for this buyer. Do not send it."

## How to use it

Send this to your OpenClaw:

```text
Read the Tradeclaw scaffold in this repository and use it to set up my workspace.

Start with tradeclaw/BOOTSTRAP.md — follow the read order, interview me, recommend modules, and tailor workspace/ files. Do not enable everything by default. Clone the repo if you need local file access.
```

## What happens after the interview

1. The assistant tailors `workspace/` to the real business model, markets, channels, and operating rhythm.
2. You copy the contents of `workspace/` into your real OpenClaw workspace root.
3. You install only the optional skills you actually want.
4. You adapt cron examples into your own schedules, IDs, and timezone.

## Design principles

Tradeclaw is built around a few hard rules:
- no fake market data
- no invented supplier facts
- no pretending weak evidence is proof
- no sending supplier or buyer communication without approval
- no enabling every module by default
- no confusing motion with progress

## Starter setup order

1. Read `SETUP-CHECKLIST.md`
2. Run `tradeclaw/BOOTSTRAP.md`
3. Answer the onboarding interview
4. Review module recommendations
5. Tailor `workspace/`
6. Add optional skills
7. Add optional cron jobs

## Recommended first customizations

Before serious use, fill in:
- `workspace/USER.md`
- `workspace/TOOLS.md`
- `workspace/HEARTBEAT.md`
- `workspace/MEMORY.md`

Then add trade-specific files under `workspace/resources/`, for example:
- shortlist sheets
- supplier comparison tables
- sample trackers
- account notes

## Who this is for

Best fit:
- solo operators
- sourcing teams
- product scouts
- foreign-trade teams
- cross-border ecommerce teams that need discipline around product selection

Not for:
- people wanting push-button guaranteed winning products
- workflows built on fake data or hype screenshots
- fully autonomous outbound sending without review

## Roadmap ideas

Good next additions:
- supplier-comparison skill
- product-shortlist-review skill
- buyer-research skill
- sample-followup skill
- competitor assortment watch skill

## License

MIT
