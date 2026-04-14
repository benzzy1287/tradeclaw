# Skill: Sample Follow-up

Review the sample tracker, identify stuck or overdue items, and surface what the user needs to act on.

## When to use

Invoke this skill when:
- the user wants a sample status sweep
- a scheduled cron job triggers a follow-up check
- a supplier has gone quiet after sending samples
- the user needs to decide whether to reorder, reject, or move forward

## Input

Provide any combination of:
- sample tracker file from `workspace/resources/`
- supplier notes or email summaries
- product shortlist context from `USER.md`

## What the agent does

1. Reads the sample tracker.
2. Identifies items that are:
   - overdue (no update past expected arrival)
   - blocked (waiting on user decision)
   - at risk (no follow-up scheduled)
   - complete (decision already made, ready to archive)
3. For each overdue or blocked item, suggests the minimal next action.
4. Surfaces which suppliers need a follow-up message (does not send it).
5. Flags any sample where the test result changes the shortlist ranking.

## Output format

**Samples needing action:**

| Product | Supplier | Status | Days since update | Suggested action |
|---------|----------|--------|-------------------|-----------------|

**Ready to archive:** [list any resolved items]

**Shortlist impact:** [note if any result should update a shortlist status]

## Rules

- Do not invent sample results, delivery dates, or test findings.
- Do not send follow-up messages to suppliers without user approval.
- If the tracker is empty or all samples are current, reply: `SAMPLE_TRACKER_OK`
- Flag patterns: a supplier that consistently delays samples is a signal worth noting.
- Mark items for archiving only after the user confirms the decision.
