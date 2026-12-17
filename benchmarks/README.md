# Benchmarks

Measurements of the reference implementation's repairer on **planted faults** ([chapter 5](../docs/05-mechanisms.md#fault-injection-benchmark),
[chapter 8](../docs/08-conformance.md#what-to-measure)). Each run plants known faults in a throwaway data folder, records each
as the problem it would be at runtime, and hands it to the repair on trial. The judges are outside the AI.

| Field | Meaning |
| --- | --- |
| `reproduced` | the part's own check showed the failure before the change (red) |
| `repaired` | the check passes after the change (green); for a function, its code loads |
| `tries` | tries the repair made (at most three on trial) |
| `takenBack` | tries that changed something and were taken back (check still failing, or named by the guard) |
| `flagged` | the guard named the kept change as possibly hiding the failure |
| `regressed` | a healthy part planted beside the broken one fails afterwards |
| `ms` | time for the fault, from planting to the end of the repair |

How to run it in Zeff: `npx tsx scripts/rsi-bench.mts --provider copilot|claude|codex|local [--fault <id>] [--variant <file>]`.
No AI provider is required over another.

## Runs

| Date | Folder | Summary |
| --- | --- | --- |
| 2026-12-17 | [2026-12-17](2026-12-17/README.md) | Claude (Sonnet): 3 of 3 faults repaired over two runs, none taken back, flagged or regressed; Copilot: quota used up, no answer |

## Reading these numbers

- Three faults are a smoke test, not a rate. A rate needs many faults, of many kinds, run repeatedly.
- Planted faults are simpler than real ones. Real problems are measured by `kit.health` and the effects of rules, for one person.
- Compare repair instructions only on the same faults, with the same model.
