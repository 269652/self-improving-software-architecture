# 8. Conformance and measurement

## A checklist

A system follows this model when each of these holds, and the right column says how to make it checkable.

| # | Guarantee | Check |
| --- | --- | --- |
| 1 | Layers use only layers below; no cycle through the kernel | an import-graph test; a list of old exceptions that may only shrink |
| 2 | Core and OS never import the improving layer | the same test, with the improving layer's modules named |
| 3 | The core's interface is written down and matches the code | a contract test comparing both directions |
| 4 | Every extension point has a stored form or says why not | the contract test fails on a point without a form |
| 5 | Every runtime failure becomes a problem with an owner | tests that make each kind of part fail and assert one problem |
| 6 | Every action declares what it is (view, click, never) | a test that each registered action has a declaration |
| 7 | A plugin's views use only view-safe actions | a test that renders every shipped block and checks its actions |
| 8 | Automatic changes touch only kit parts | the repair role's tool list is fixed and tested |
| 9 | Every automatic change is one undo entry and can be rolled back | a test that repairs, then rolls back, and compares |
| 10 | New functions start off; new flows only read | tests on the build path |
| 11 | External writes need a click | the actions that write outside are click-only in the rights gate |
| 12 | Readers of incoming content have no action tools | a test on the tool list given to those AI steps |
| 13 | Rules compile with errors per line and never guess | language tests |
| 14 | Intents have fixed tiers that rules can't raise | language and engine tests |
| 15 | Safe mode turns off everything stored and still allows repair | a test that starts in safe mode and repairs a broken part |
| 16 | Usage notes contain names and counts only | a test that records uses with content and asserts it is not kept |
| 17 | A repair is checked red before and green after, outside the AI | a test that plants a fault, repairs it and reads the check kept with the repair |
| 18 | A change that hides a failure is never kept by itself | a test where the change swallows the error: it is taken back, and not kept after the quiet period |
| 19 | A try that didn't count is taken back, and the next one is told why | a test with a first try that changes the wrong part |
| 20 | The improver's own instructions change only by proposal | a test where a better variant yields an open proposal and nothing is applied |

## What to measure

Self-improving systems are usually measured by how good the final product is. The harder and more honest question is whether the
**improving process** works. Measure it from times and identifiers only, never content:

**Repairs**

- `changes`: automatic changes with an undo entry;
- `verified`: changes followed by a success of the same part, with no rollback and no recurrence;
- `medianToSuccess`: from the first occurrence to that success;
- `regressed`: changes after which the failure count rose, even after rollback.

**Offers and proposals**

- `medianObservedToOffer`: from when the issue was first noticed to the offer;
- `acceptedShare`: accepted / (accepted + dismissed);
- `afterAccept`: whether the detector still finds the issue after acceptance: persisting, resolved, or unknown (too early).

**Intents**

- per rule: tries, helped, persisting, not yet decided; weight = (helped + 1) / (decided + 2); weak when decided at least four
  times with a weight under ¼.

**The repairer, on planted faults**

- reproduced (red before), repaired (green after), tries, taken back, flagged by the guard, regressed (a healthy part beside it
  broken), time. Compare instructions on the same faults, never across different fault sets.

**Adaptive places**

- shown, used and closed per candidate; whether a promoted candidate is then used more.

Report empty ratios as unknown, never as 0. "Resolved" means the detector stopped finding the issue, which is not proof that the
change fixed it.

## Open questions

- **Evidence for the process.** The reference implementation has a benchmark of planted faults and compares repair instructions
  on it. First runs with a real model are in [benchmarks/](../benchmarks/README.md): a smoke test of three faults, not a rate. It
  does not yet run on a schedule, and there are no scores over time. Comparing
  procedures at a matched budget, and repeating the whole loop, is still rare in the field.
- **Planted faults are not real faults.** A benchmark of known faults measures what it plants. Real problems are messier; the
  repair memory and the effects of rules measure on those, but only for the one person using the instance.
- **Gaming the judge.** The acceptance check, the guard, probes, the problem's return and a person's review make it less likely
  that a repair hides a failure instead of fixing it. The guard reads patterns, so nothing rules it out.
- **Did a kept change help?** Comparing use before and after a trial is not built in the reference implementation yet.
- **The core still needs people.** What lives below the line (tens of thousands of lines in the reference implementation) is
  repaired by developers. How small a useful core can get is open.
- **Dependence on a capable model.** Repairs and builds are only as good as the model behind the assistant.
- **Names and counts miss the why.** Observation sees what is used, not why. A person's own words fill that gap.
- **One person per instance.** The reference implementation is used by one person on their own machine. Whether the model helps
  teams, and how shared rules should merge, is open.

## Related work

The model builds on, and differs from, these lines of work:

- autonomic computing and its MAPE-K loop (Kephart and Chess, *The Vision of Autonomic Computing*, IEEE Computer, 2003);
- automatic program repair in research and industry (GenProg; SapFix; Getafix; CodeMender), where a person reviews repairs before
  they land;
- coding agents on real issues (SWE-bench and its successors);
- agents that improve their own code (Gödel Machines, STOP, ADAS, Gödel Agent, Darwin Gödel Machine, Huxley-Gödel Machine), mostly
  in sandboxes and judged by benchmark scores;
- programs evolved against an evaluator (AlphaEvolve);
- malleable software and generative UI.

The difference: here the target is the user's own running application, made of small, checked, versioned kit parts. The judge
sits outside the AI. Consent is part of the loop. The improver can never change its own ground.
