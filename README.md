# Self-Improving Software Architecture

A reference architecture for software that repairs and improves itself **while it runs**, without a new release, and without
giving up control to the thing that improves it.

It is written for architects and engineers who want to build such a system, and for researchers who want to compare one. It
describes principles, layers, a control loop, a small rule language, a catalogue of mechanisms and a safety model. Each part
says what it is for, what it must guarantee and how to check that it does.

The model was distilled from [Zeff](https://github.com/269652/Zeff), a local-first personal work OS that has used these ideas
every day since 2025. Zeff is the reference implementation: [Zeff as the reference](docs/07-reference-implementation.md) maps
every concept to its code. The model itself does not depend on Zeff, on a language or on a particular AI.

## The idea in one picture

```
                    ┌────────────────────────────────────────────────────────────┐
   people  ───────▶ │ Apps        features as data: views, flows, functions,     │ ◀── changed by people
                    │             manifests (the "kit" parts)                    │     and by the AI, on trial
                    ├────────────────────────────────────────────────────────────┤
                    │ RSI layer   recursive self-improvement: situations, rules, │ ◀── the only place where
                    │             intents, repairs, proposals, adaptive places   │     improving logic lives
                    ├────────────────────────────────────────────────────────────┤
                    │ OS          rights, app runtime, AI access, scheduling     │ ◀── changed by developers
                    ├────────────────────────────────────────────────────────────┤
                    │ Kernel      storage, sandboxes, connections, signals,      │ ◀── changed by developers
                    │             problem sink, undo, versions, safe mode        │
                    └────────────────────────────────────────────────────────────┘
                         lower layers only *signal*; they never call upward
```

A system built this way splits itself in two:

- **A small, fixed core** (kernel and OS) that knows no feature. It stores, runs and checks code, holds connections and decides
  rights. It also owns the **way back**: undo, versions, and a safe mode that switches off everything stored.
- **Everything else is data** written in the system's own, checkable languages: declarative views, flows, small sandboxed
  functions and a manifest per plugin. This is what the system may change by itself, and only on trial.

Between the two sits the **RSI layer** (recursive self-improvement). It turns what the lower layers signal into
**situations** ("this flow fails", "this part is slow", "this place is ignored"). Rules written in a small language map
situations to **intents** ("repair", "propose", "demote"). Every intent carries a fixed **safety tier** that says how far it
may go without a person.

## Principles

1. **The improver never changes its own ground.** The kernel, the rights gate, undo, versions and safe mode are outside the reach
   of anything automatic. They are changed only by developers, through a normal release.
2. **Features are data in checkable languages.** What can be improved at runtime is written in languages the system parses,
   validates, renders before showing and keeps in versions. These are declarative views, bounded flows and sandboxed functions,
   not arbitrary code.
3. **Grow the kit, never a special case.** When a feature can't be expressed, the language gains one generic element, action or
   manifest slot that any plugin can use, and it is documented where the AI reads it. A screen or route for one feature is never
   added to the core.
4. **Lower layers signal, the improving layer listens.** The kernel and OS emit plain events: something ran, how long it took,
   whether it worked. They never import the logic that acts on them. Self-improvement can be removed or replaced without
   touching the core.
5. **Every failure is visible to the improver.** What can fail at runtime records a problem with enough context to repair the
   part it came from: owner, part, version, error and log. A failure that only reaches a log file can't be improved.
6. **Rules, not hard-wired reflexes.** What happens in which situation is written in a small rule language that people, plugins
   and the system share. Rules are read, checked and changed like any other data.
7. **Every intent has a fixed safety tier.** Looking costs nothing. A repair runs on trial with one undo. Anything new is a
   proposal that a person applies. Anything that leaves the system is a person's click. The tier belongs to the intent, not to
   the rule, so no rule can raise it.
8. **Trial, then keep.** An automatic change is held as one undo entry. It is judged by something outside the AI: the part checked
   red before and green after, a guard against hidden failures, a probe, the problem returning or a person. Then it is kept or
   rolled back. What the improver does is measured, its rules by their effects and the repairer on planted faults.
9. **Consent at the boundary.** Writes to the outside world (a message, a comment, a booking) need a person's click. An AI that
   processes incoming content (mail, tickets, web pages) gets no tools that act.
10. **Parity before replacement.** A rebuilt feature replaces the old one only when it does everything the old one did (1:1).
    Until then both exist and both are tested.
11. **Names and counts, not content.** Behaviour is observed as which part was used, how often, how long and whether it worked,
    never as what it showed or what was typed. Observation stays local and can be switched off and deleted.
12. **Faults below the line go to people with evidence.** What only core code can fix is handed to a developer with a
    reproduction, the log and, where possible, a failing test, never patched around at runtime.

## Contents

| Chapter | What it covers |
| --- | --- |
| [1. Layers and the line](docs/01-layers.md) | Kernel, OS, RSI, Apps; the dependency rule; what belongs below and above the line; the kernel contract |
| [2. The kit](docs/02-kit.md) | The languages that features are written in, and why they make improvement safe |
| [3. The improvement loop](docs/03-loop.md) | Signal → situation → rule → intent → act → judge → keep or roll back, and how it maps to MAPE-K |
| [4. The RSI language](docs/04-rsi-language.md) | A small rule language for self-improvement: grammar, semantics, defaults, goals |
| [5. Mechanisms](docs/05-mechanisms.md) | The catalogue: problem sink, owners, probes, drift, `attempt` / `makeItWork`, repairs on trial, the acceptance check, the guard, tries and their archive, repair memory, effects of rules, the fault-injection benchmark, the repairer improving itself, proposals and pitches, adaptive slots, usage notes, the feedback ledger, safe mode |
| [6. Safety model](docs/06-safety.md) | Invariants, safety tiers, the rights gate, consent, threats and what counters them |
| [7. Zeff as the reference](docs/07-reference-implementation.md) | Every concept with the file that implements it |
| [8. Conformance and measurement](docs/08-conformance.md) | A checklist with tests that make each guarantee checkable, what to measure, and open questions |
| [Benchmarks](benchmarks/README.md) | Runs of the reference implementation's repairer on planted faults, with real AI providers |

## Status

This is a description of an architecture that is built and in daily use. It is not a standard, and it publishes no benchmark.
Where something is planned rather than built, the text says so. See
[open questions](docs/08-conformance.md#open-questions) for what is not solved.

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0); see [LICENSE](LICENSE). You may share and adapt it for any purpose, as long as you give credit and link to this
repository. The reference implementation, [Zeff](https://github.com/269652/Zeff), has its own license (AGPL-3.0).
