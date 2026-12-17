# 5. Mechanisms

A catalogue of the mechanisms that make the loop work. Each one is described by its purpose, how it works, what it guarantees
and how to check it. None of them knows a feature: all are generic, and plugins use them through the kit.

## Problem sink

**Purpose.** Every runtime failure becomes something the improver can see and act on.

**How.** One kernel call records a problem: the part, where it was seen, the error, its stack and log. The same part failing the
same way counts up instead of adding a row. When the part runs well again, the problem closes by itself. States: open, being
fixed, fixed (re-opened if it comes back), for the developer, dismissed.

**Guarantees.** The sink lives in the kernel, below the improver, so a failure is kept even if the analysing layer is broken.
Recording is idempotent per part and kind.

**Check.** Tests that make a flow, a function, a view and a scheduled job fail, and assert that exactly one problem with an owner
and the right part appears and closes again after a successful run.

## Owners

**Purpose.** Decide who repairs a problem.

**How.** Every problem has an owner: its layer (kernel, OS or app), the plugin and its version, and the part. Where the code that
records it doesn't say, the RSI layer works it out. A problem owned by a kit part goes to the repair assistant. One owned by core
code goes to the developer, with a report that contains the reproduction and the log.

## Probes

**Purpose.** Keep checking what a plugin set up (a connection answers, a folder exists, a board can be read), not only what
happens to run.

**How.** Declared in the manifest as `{ id, every, check: { do, with, is }, fix }`. The scheduler runs it every few minutes to
once a day. `check.do` may only be an action a view may do by itself, so a probe never changes anything. A probe that stops
holding records a problem with what it checked and the fix in words. When it holds again, the problem closes.

**Role in the loop.** Probes are the **external judge** of automatic repairs: after a repair, the probe runs again at once, and the
repair is rolled back if it still fails.

## Drift samples

**Purpose.** Notice when the outside world changes shape (an API answers differently).

**How.** A part that receives an unexpected shape records a problem with a short, **redacted** sample: addresses, tokens, values
under secret-like keys and long character runs are removed.

## `attempt` and `makeItWork`

**Purpose.** "If it doesn't work, make it work", as a primitive instead of ad-hoc retry loops.

**How.** `attempt(subject, fn, { retries, fallback, otherwise })` tries, retries, falls back and signals each outcome with its
duration. `makeItWork(subject, fn)` adds: when all tries fail, a problem is recorded and the rules decide (by default: repair).
The same primitive exists as a flow action.

**Guarantees.** A recorded situation is not retried blindly by the rules (`retry` and `fallback` exist only inside `attempt`).
Every failure ends as a problem, never as silence.

## Scheduled-task watchdog

**Purpose.** A hanging background job must not hold up all the others, and must become visible.

**How.** Each scheduled task has a wait limit (for example 3 minutes, 30 s for fast ones). A task that runs past it is left
running but skipped on later turns, recorded as a `hangs` problem of its plugin, and closed once it finishes.

## Repairs on trial

**Purpose.** Repair broken kit parts without waiting for a person, without risking a silent regression.

**How.** Periodically the RSI layer looks at open problems owned by kit parts (a flow, a function, a view, a probe) and hands one
to the repair assistant. The assistant may change only kit parts, with a fixed set of editing tools, and changes the smallest
thing that repairs the problem.

- one at a time, a daily limit, never one tried recently or one an automatic repair already failed on;
- the change is held as **one undo entry** past the usual history limits;
- a note offers *Keep it* and *Roll back*;
- the part is checked red before and green after the change (see *Acceptance check*); a probe's repair is checked at once;
- a try that doesn't count is taken back and the next one is told why, up to three tries (see *Tries and their archive*);
- if the problem returns later, the change is rolled back and the problem waits for a person;
- after a quiet period the change is kept, unless the guard named it;
- one switch turns automatic repairs off; safe mode stops them.

## Acceptance check

**Purpose.** Know at once whether a repair repaired what was seen, without waiting for the problem to return.

**How.** Before the change, the part a problem is about is asked again without doing anything for real: a flow's failed run
again, dry (nothing written, nothing sent), with the input it had; a view's template checked against its data; a probe asked
again. The failure should show (red). After the change the same check should pass (green). A check is only decisive when the
failure showed before. A part that can't be checked without running it for real (a function the AI changed stays off) gets no
verdict, and the later judges decide.

## The guard

**Purpose.** Catch a repair that makes a failure invisible instead of fixing it: the objective hacking reported for
self-improving agents.

**How.** The guard reads the change's diffs (each part as it was and as it is) and names patterns: an error caught and dropped;
going on after an error; a throw or assertion taken out; a check, probe or test taken out; more than half of a part taken out. A
change it names doesn't count as a try on trial and is never kept by itself. It reads patterns, so it can be wrong both ways: it
is one more judge, not the last one.

## Tries and their archive

**Purpose.** One failed try should not end a repair, and the next try should learn from it.

**How.** On trial, up to a small number of tries (three in the reference). A try whose check still fails, or which the guard
names, is taken back at once. A try that changes nothing doesn't count either, unless it handed the problem on (to a developer,
or as a proposal only a person applies): then changing nothing was right. The next try is given what the earlier ones did and
why they didn't count. If none counts, the
last one is taken back too, and the problem waits for a person. Every try (what it changed, what its check and the guard said)
is kept with the problem, as an archive of candidates.

## Repair memory

**Purpose.** What worked before is tried first.

**How.** A repair that is kept (by a person, or after its quiet period) is remembered by the kind of part and the shape of its
error, with names and numbers taken out, together with what the assistant said it changed. The next repair is told the most
similar ones (word overlap of the error shapes; the same kind of part counts more). Only names and error shapes are kept, never
content; the newest hundred.

## Effects of rules

**Purpose.** Rules are judged by what came of them, not by what they say.

**How.** Each time an intent is acted on (a click, an automatic repair), the rule, the intent and the subject are noted, once a
day per subject. After a settling period the note counts as *helped* (the situation is gone) or *persisting* (it is still there).
Weight = (helped + 1) / (decided + 2). Offers are ordered by it; a rule decided at least four times with a weight under ¼ is
marked weak. Nothing is changed automatically: a weak rule is shown to a person.

## Fault-injection benchmark

**Purpose.** Measure the repairer itself, on faults whose answer is known.

**How.** Known faults are planted in a throwaway account, one of each kind the acceptance check covers: a view with an element
the language doesn't have, a function that doesn't load, a flow with an action that isn't there. Each is recorded as the problem
it would be at runtime and handed to the repair on trial. Measured: reproduced, repaired, tries, taken back, flagged by the
guard, regressed (a healthy part beside it broken), time. A fault may bring its own "does it work now?" question where the
acceptance check gives no verdict.

## The repairer improving itself

**Purpose.** Improve the improver, under the same consent rules as everything else.

**How.** The repair's current instructions and a variant repair the same planted faults. The scores are compared outside the AI
(more repaired and not regressed, then fewer flagged, then fewer tries). A variant that does better becomes a proposal to change
the instructions, with both scores as its reason. Only a person applies it, and it can be undone like any proposal.

## Proposals and pitches

**Purpose.** Improvements that add or change behaviour go through a person.

**How.**

1. **Suggest.** Periodically, and on request, the AI gets a brief of names and counts (never content) and the kit's health. It
   returns a few improvements the numbers support, each with a kind, the numbers behind it, what would be done and the effort.
2. **Pitch.** On a suggestion or a person's wish, the AI says what would be built: what is shown, what is kept, what runs by itself,
   which rights it would ask for, and what is still open. It is given the kit *as it is on this machine*, so it pitches only what
   can be built.
3. **Refine** as often as wanted.
4. **Try it.** The order for the assistant is shown word for word. On confirmation it is built from kit parts, on trial, with a
   change card that lists every part made or changed.
5. **Steer.** Further changes join the same trial.
6. **Keep or roll back** the whole trial in one click.

What the assistant may not change itself (its own prompts, the settings of agents) it **proposes**, and a person applies it. So
no page, mail or ticket the AI reads can talk it into rewriting its own rules.

## Adaptive slots

**Purpose.** Places in the UI that decide what to show and improve from use, declaratively, for any plugin.

**How.** A **slot** is a named place on a page. It says what it is *for*, not what it shows. Any page or plugin offers
**candidates**: blocks, each with a weight, a reason (`why`) and conditions. Conditions are `when` (an expression over the page's
data) or `show` (a read action, asked on the server), `about` (the kind of context), and `at` and `days` (hours and days).

```html
<adaptive name="ticket.top" about="ticket" max="3" layout="stack">
  <candidate id="qa" block="qa-findings" when="data.qa.failed" weight="3" why="The check on test failed"/>
  <candidate id="deploy" block="deploy-state" when="data.deploy.running" why="A deploy is running"/>
</adaptive>
```

```json
"slotItems": [{ "slot": "today.cards", "id": "setup", "block": "my-plugin.setup-card",
                "show": { "do": "my-plugin.status", "is": "!done" }, "weight": 2, "why": "Setup isn't finished" }]
```

Ranking: the person's pins first; what they hid never; then `weight × learned`. `learned` is derived from the rules on every read
(`ignored` → demote ×½, `favoured` → promote ×2, `closed` → demote), clamped to ¼…4, never stored. The slot notes only names:
which candidate was shown, used or closed. Layouts: stack, tabs, grid, one, rotate. "ⓘ Why here?" shows the reasons and what was
learned. Pin, hide and reset are clicks.

**Guarantees.** A candidate whose check fails is left out: a page is never broken by a candidate. Candidates are blocks, so their
buttons can do only what a view may do.

## Usage notes

**Purpose.** Know what is used and what gets in the way, without knowing what it contained.

**How.** One row per use: when, kind (page, flow, function, action, tool, AI, error), the part's name, what started it (click,
view, clock, agent), how long it took, and whether it worked. A page's time counts only while it is visible and the person was
active. **Never** noted: what a page showed, titles, texts, rows, messages, files, what was typed, inputs or outputs, error texts.
Kept locally, with retention limits, one switch to turn it off, a page that shows everything kept, and delete.

## The feedback ledger

**Purpose.** Measure whether AI steps help, without training on the person's data.

**How.** One row per decision a person makes on something an AI step proposed (done or dropped, accepted or rejected). From it:
acceptance per AI step over time, and rule proposals from repeated rejections (for example the same kind of item from the same
sender rejected three times, none accepted). Only a person turns a proposal into a rule, and such a rule never hides something
that must be done.

## Safe mode and the start guard

**Purpose.** A way back that works even when the stored parts are broken.

**How.** One switch turns off everything stored: no runtime patch runs, every external plugin reads as off, nothing starts by
itself (no scheduled flows, no automations). Pages, their history, rollback and the AI still work. The **start guard** writes down
every start with the step it is in. After two starts in a row that never got through, the system comes up in safe mode by itself
and names the step it stopped in.

**Why not "switch off only the broken part"?** Which stored part broke a start can only be guessed. A wrong guess would leave the
broken part running.

## Signed packages and merge by field

**Purpose.** Updates of kit parts that keep the person's changes and can't be forged.

**How.** Releases carry file hashes and a signature checked against keys only a core release can change. Updates merge the old
base, the new base and the person's overlay: structure field by field by stable id, text line by line. Only real conflicts wait,
side by side, with an AI proposal a person accepts or changes. The package's tests run on the merged result.
