# Skill: Supplier Comparison

Compare a set of suppliers for a specific product or category and produce a structured recommendation.

## When to use

Invoke this skill when the user wants to:
- choose between multiple factories or trading companies
- rank suppliers by operational fit before shortlisting
- standardize a messy set of supplier notes into a decision

## Input

Provide any combination of:
- raw supplier notes or quotes
- names and known details (MOQ, lead time, price, certificates)
- the product and target market context
- any non-negotiable constraints (MOQ cap, lead time, certification)

## What the agent does

1. Extracts facts from the input. Labels invented or unverified fields clearly.
2. Normalizes suppliers into the comparison table format.
3. Flags missing required verification fields.
4. Identifies the strongest fit and explains why.
5. Surfaces risks or disqualifying gaps.
6. Recommends next steps: request more info, request sample, or eliminate.

## Output format

Use `workspace/resources/templates/supplier-comparison-template.md`.

Add a brief summary after the table:
- top pick and reason
- any supplier that should be eliminated now
- what verification is needed before proceeding

## Rules

- Do not invent price, MOQ, lead time, or certification data.
- If a field is empty or unconfirmed, mark it as `—` or `unverified`.
- Evidence quality must be rated honestly: verified / stated / assumed.
- Do not recommend sampling until MOQ, lead time, and at least one compliance check are confirmed.
- Ask the user before contacting any supplier.
