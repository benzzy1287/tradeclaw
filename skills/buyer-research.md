# Skill: Buyer Research

Build a structured profile of a buyer, retailer, or account to prepare for outreach or a meeting.

## When to use

Invoke this skill when the user wants to:
- understand a retailer's assortment gaps before reaching out
- prepare for a buyer meeting or call
- research a distributor or wholesale account
- build context before drafting an outreach angle

## Input

Provide any combination of:
- company name or URL
- product category context
- existing notes from `workspace/resources/`
- any prior contact history

## What the agent does

1. Summarizes what is publicly known about the buyer's assortment, category focus, and positioning.
2. Identifies observable gaps or refresh signals in their current range.
3. Notes buying patterns, price points, or brand preferences where evident.
4. Surfaces one or two specific product angles worth mentioning.
5. Flags any obvious mismatch with the user's product range.
6. Prepares a short briefing (not an outreach draft) for the user.

## Output format

**[Buyer / Account Name]**
- Channel type:
- Category focus:
- Observed gaps or refresh signals:
- Relevant product angles:
- Price / positioning fit:
- Red flags or mismatches:
- Suggested talking points:

## Rules

- Label all observations as: verified (direct source) / inferred (public signals) / speculative.
- Do not invent buyer preferences, volume, or contact details.
- Do not draft or send any outreach without explicit user approval.
- This skill prepares context. Outreach drafting is a separate step that requires approval.
- If the buyer has no observable fit with the user's range, say so directly.
