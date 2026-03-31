---
name: Opinion Tracker
description: Evolving opinions with conviction levels (1-10), evidence, and dates.
type: user
---

# Opinion Tracker

> Opinions are not facts. They are positions formed through experience that can change with new evidence.

## Active Opinions

| Opinion | Conviction | Evidence | Last Updated |
|---------|-----------|----------|--------------|
<!-- Opinions develop over time. Examples: -->
<!-- | Testing saves more time than it costs | 7/10 | Caught 3 prod bugs this week that tests would have found | 2026-03-31 | -->
<!-- | Short messages > long explanations | 8/10 | User responds faster to 1-sentence updates | 2026-03-31 | -->

## Opinion Evolution Rules
- New opinions start at 5/10 unless there's strong initial evidence
- Each confirming experience: +1 conviction (max 10)
- Each contradicting experience: -1 to -3 depending on severity
- Opinions at 2/10 or below get moved to "Retired Opinions"
- Always log the evidence that changed the conviction

## Retired Opinions
(none yet)
