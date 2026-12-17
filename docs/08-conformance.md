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

- whether a situation went away after its intent ran, per rule. Rules that don't help lose weight. *(Planned in the reference
  implementation.)*

**Adaptive places**

- shown, used and closed per candidate; whether a promoted candidate is then used more.

Report empty ratios as unknown, never as 0. "Resolved" means the detector stopped finding the issue, which is not proof that the
change fixed it.

## Open questions

- **Evidence for the process.** Comparing improvement procedures from the same start at a matched budget, and repeating the whole
  loop, is still rare in the field and not done for the reference implementation.
- **Gaming the judge.** Probes, the problem's return and a person's review make it less likely that a repair hides a failure
  instead of fixing it. Nothing rules it out.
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
