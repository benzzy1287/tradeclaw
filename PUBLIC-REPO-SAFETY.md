# Public Repo Safety

Tradeclaw is meant to be publishable.

## Never commit

- API keys
- tokens
- session cookies
- CRM exports with real customer data
- supplier spreadsheets with private pricing
- internal negotiation notes
- customer contact lists
- private margin models
- invoices, contracts, or bank details

## Safe to commit

- templates
- placeholder examples
- public-safe sample prompts
- generic workflows
- module selection logic
- empty trackers and tables

## Operating rule

If a file contains live business data, it does not belong in the public repo.
Move it to the private workspace, not this scaffold.

## Before every push

Check for:
- names
- emails
- phone numbers
- credentials
- private URLs
- commercial secrets

## Default posture

When unsure, keep it out of the public repo.
