# Skill: Product Shortlist Review

Take a raw list of product ideas and reduce it to a ranked shortlist with clear kill decisions.

## When to use

Invoke this skill when the user has:
- too many ideas and no clear ranking
- a shortlist that hasn't been updated in a while
- a batch of new signals to evaluate against existing opportunities
- a scheduled weekly review

## Input

Provide any combination of:
- raw idea list (names, categories, links, notes)
- existing shortlist file from `workspace/resources/`
- updated market signals or demand context
- the user's current opportunity criteria from `USER.md`

## What the agent does

1. Applies the opportunity criteria from `USER.md` to each item.
2. Scores each item on: margin potential, supply feasibility, competition level, evidence quality.
3. Assigns a status: `shortlist` / `watch` / `sample` / `kill`.
4. Writes a one-line kill reason for everything removed.
5. Surfaces the top 3–5 items worth deeper work.
6. Recommends next actions only for the shortlisted items.

## Output format

Use `workspace/resources/templates/product-shortlist-template.md` for each item, or produce a ranked summary table:

| Product | Category | Status | Key reason | Next action |
|---------|----------|--------|------------|-------------|

Follow with a short paragraph on what was killed and why.

## Rules

- Every kill needs a reason. "Not interesting" is not a reason.
- Do not promote an item to `sample` without verifying MOQ, lead time, and compliance fit.
- Do not invent demand data. Label weak evidence clearly.
- If a pattern keeps producing kills (e.g., a category, a channel), flag it to the user.
- Keep the shortlist short. More than 10 active items is usually a shortlist discipline failure.
