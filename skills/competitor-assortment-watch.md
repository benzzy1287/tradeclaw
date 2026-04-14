# Skill: Competitor Assortment Watch

Monitor competitor or retailer assortments for meaningful changes and surface actionable signals.

## When to use

Invoke this skill when the user wants to:
- track what competitors are adding, removing, or discounting
- spot shelf gaps in a retailer's category
- detect when a winning product is being knocked off or phased out
- catch assortment refresh cycles before they happen

## Input

Provide any combination of:
- competitor or retailer names and URLs from `TOOLS.md`
- prior assortment snapshot notes
- category focus from `USER.md`
- any specific products or SKUs to watch

## What the agent does

1. Reviews the listed sources for the target category.
2. Compares against prior notes if available.
3. Identifies:
   - new listings in the category
   - removed or out-of-stock items
   - price changes suggesting phase-out or aggressive push
   - repeated signal clusters (multiple competitors moving the same way)
4. Rates each signal: actionable / worth watching / noise.
5. Connects relevant signals to items on the active shortlist.
6. Returns only changes worth acting on. Noise is suppressed.

## Output format

**Assortment signals — [Date] — [Channel / Retailer]**

| Signal | Product / Category | Significance | Shortlist connection |
|--------|-------------------|--------------|---------------------|

**Summary:** [1–3 sentences on the most important pattern]

**Recommended action:** [specific, minimal — e.g., "add to watch list", "accelerate shortlist review for X", "no action needed"]

## Rules

- Do not invent listings, prices, or inventory status.
- Label data recency clearly. Stale data is noise.
- If nothing actionable changed, reply: `ASSORTMENT_WATCH_OK`
- Avoid trend-chasing language. A signal is only worth noting if it connects to the user's actual product range or shortlist.
- Do not confuse competitor activity with confirmed demand.
