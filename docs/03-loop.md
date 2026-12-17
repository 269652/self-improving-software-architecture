# 3. The improvement loop

```
 signal ──▶ situation ──▶ rule ──▶ intent ──▶ safety tier ──▶ act ──▶ judge ──▶ keep / roll back
   ▲                                                                                │
   └────────────────────────────── the next signals show whether it helped ─────────┘
```

## Steps

**1. Signal.** The lower layers emit plain events: a run ended, a part was used, an attempt failed, with a subject, a result and
a duration. Problems are recorded in the kernel's sink. Nothing here interprets anything.

**2. Situation.** The RSI layer reads what is kept and names what is going on with a part. Situations are **derived, not
recorded**. They are worked out from problems, uses and trails each time they are asked for, so they never drift from the
facts. A useful starting set:

| Situation | From |
| --- | --- |
| `fails` | an open problem, or at least a fifth of a part's uses failing (at least 3 times) |
| `hangs` | a scheduled job running past its limit |
| `slow` | something a person waits for (an action) taking 3 s or more on average |
| `tool-fails` | an agent's tool failing again and again |
| `step-failed`, `obstacle` | a job step failed; an agent reported being blocked |
| `routine` | the same steps done by hand in the same order on several days |
| `back-and-forth`, `undone`, `retried` | patterns in the trail of uses |
| `ignored`, `favoured`, `closed` | how a candidate in an adaptive place is treated |
| `off-goal` | a declared goal does not hold |

Each situation names a **subject**, a typed path to the part: `flow:<page>:<name>`, `function:<name>`, `view:<db>:<view>`,
`tool:<plugin>/<tool>`, `action:<name>`, `task:<plugin>:<id>`, `slot:<name>/<candidate>`.

**3. Rule.** Rules in the [RSI language](04-rsi-language.md) match situations to intents. The person's rules come first, then
the plugins', then the system's defaults. The first rule that matches a situation and intent counts.

**4. Intent.** What should happen: `look`, `notify`, `repair`, `propose`, `automate`, `build-tool`, `learn`, `escalate`,
`promote`, `demote`, `make-it-work`, `improve`.

**5. Safety tier.** Fixed per intent, not per rule ([chapter 6](06-safety.md#safety-tiers)). The tier decides whether the intent
runs by itself, runs on trial, becomes a proposal, or waits for a click.

**6. Act.** The intent is carried out by the generic machinery: the repair assistant on a problem, a proposal in the review
queue, a changed order in an adaptive place, a message to the developer.

**7. Judge.** Something **outside the AI** judges the result:

- the part's own **check, red then green**: before the change the part is asked again without doing anything for real (a flow's
  failed run, dry, with its input; a view against its data; a probe). The failure should show. After the change, it should not;
- a **guard** reads the change itself and names what looks like a failure hidden instead of repaired (an error swallowed, a check
  taken out). A change it names is never kept by itself;
- a **probe** (a read-only check declared by the plugin) runs again at once;
- the **problem returning** rolls the change back;
- for anything new, a **person** decides.

**8. Keep or roll back.** A try whose check still fails, or which the guard names, is taken back at once. A try that changes
nothing counts as one that didn't either, unless it handed the problem on (to a developer, or as a proposal). The next try is
told what the earlier ones did and why they didn't count, up to a small limit (for example three). Every try is archived with
the problem. A change on trial is held as one undo entry. It is kept on the person's word or after a quiet period
(for example 7 days without the problem returning). It is rolled back with one click, or by itself when the judge says so.

## Relation to MAPE-K

The loop is a variant of the autonomic computing loop (monitor, analyse, plan, execute over shared knowledge). It adds an
explicit decision step:

| MAPE-K | Here |
| --- | --- |
| Monitor | signals, uses (names and counts), problems with owners, probes, drift samples |
| Analyse | situations; owners; usage digests (unused, failing, slow, repeated) |
| Plan | rules → intents; the assistant's plan for a repair; a pitch a person refines |
| Execute | the intent, on trial, as one undo entry |
| Knowledge | the kit's self-description; part versions; the feedback ledger; the rules |
| **Decide** (added) | the part's check red → green, the guard, a probe, the problem's return, or a person: keep or roll back |

## Two speeds

- **Repair** (fast, narrow): something broken in a kit part. It may start by itself, on trial, limited in rate (for example
  one at a time, at most three a day, never one tried in the last 24 hours or one an automatic repair already failed on).
- **Improvement** (slow, wide): something that could be better. It is always a proposal: a person reads the pitch, refines it,
  lets the assistant build it on trial, steers it, and keeps it or rolls it back.

## Recursion: the loop improves its own rules

The rules are data in the kit, so the loop can propose changes to them like any other part:

- `learn`: a rule derived from repeated corrections, proposed for review (a person makes it a rule);
- **measuring intents**: each intent acted on is noted. After a settling period (for example three days) it counts as having
  helped if its situation went away, or as persisting if not. A rule's weight is (helped + 1) / (decided + 2). Offers of rules
  that helped come first, and a rule that keeps not helping is marked weak for a person to change;
- **repair memory**: a repair that was kept is remembered by the kind of part and the shape of its error, and offered to the
  next repair of a similar problem;
- **the repairer improves itself**: its own instructions and a variant repair the same planted faults (a benchmark). If the
  variant does better, it becomes a proposal that a person applies.

What the loop can never change is the loop's ground: the safety tiers, the rights gate, undo, versions and safe mode. That is
what keeps the recursion bounded.
