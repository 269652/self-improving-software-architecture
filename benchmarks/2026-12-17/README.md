# Repair benchmark, 2026-12-17

**Reference implementation:** Zeff, `src/rsi/bench.ts`, with the repair as it was before the change "a try that changes nothing
counts as a failed try" (made after these runs, because of run 1).

**Faults planted** (one of each kind the acceptance check covers):

| Fault | What is broken |
| --- | --- |
| `view-unknown-element` | a view template uses an element the view language doesn't have; a healthy view sits beside it |
| `lambda-does-not-load` | a function whose code has a syntax error |
| `flow-missing-action` | a flow whose first step names an action that doesn't exist |

## Results

| Run | AI | Fault | Reproduced | Repaired | Tries | Taken back | Flagged | Regressed | Time |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Claude CLI, Sonnet | view-unknown-element | yes | **no** | 0 | 0 | no | no | 4.5 min |
| 1 | Claude CLI, Sonnet | lambda-does-not-load | yes | yes | 1 | 0 | no | no | 3.8 min |
| 1 | Claude CLI, Sonnet | flow-missing-action | yes | yes | 1 | 0 | no | no | 0.9 min |
| 2 | Claude CLI, Sonnet | view-unknown-element | yes | yes | 1 | 0 | no | no | 4.6 min |
| 3 | Copilot CLI, default model | all three | yes (3/3) | no (0/3) | 0 | 0 | no | no | 0.5 min |

Raw results: [claude-run1.json](claude-run1.json), [claude-run2-view.json](claude-run2-view.json),
[copilot-run1.json](copilot-run1.json) (error texts shortened).

## What they show

- **Detection works.** The acceptance check reproduced every planted fault before the repair, with each provider.
- **Repairs by Claude held.** Every change that was made repaired its fault on the first try. None was taken back, flagged by the
  guard, or broke the healthy part beside it.
- **Run 1, the view:** the AI answered but changed nothing, so the repair ended without a try. The same fault was repaired in
  run 2. This led to a change: on trial, a try that changes nothing now counts as a try that didn't, and the next try is told so
  (unless the problem was handed to a developer or made a proposal).
- **Copilot:** the account's monthly quota was used up, so no repair was attempted. This measures nothing about Copilot's repairs;
  it shows the benchmark runs without Claude.

## Limits

Three faults, one or two runs each, one model that answered: a smoke test of the loop, not a repair rate. The AI's answers are not
published (`said` records them for a run that changed nothing, from these runs on).
