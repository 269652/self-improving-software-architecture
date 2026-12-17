# 6. Safety model

Self-improvement is only acceptable if the improver can't make things irrecoverably worse, can't be steered by content it
reads, and can't act on the outside world on its own. This chapter lists the invariants that guarantee that, and what counters
each known threat.

## Invariants

These hold for every automatic actor (repair assistant, rule engine, AI step, agent):

1. **The ground is out of reach.** No automatic actor can change the kernel, the OS, the rights gate, the safety tiers, undo,
   versions or safe mode. Runtime patches to core code exist only on a person's explicit switch, and never for the kernel.
2. **Only kit parts change.** Automatic changes are limited to views, blocks, flows, functions, rules and package data, through an
   explicit list of editing tools.
3. **Every change is one undo entry.** A trial is held until it is kept or rolled back.
4. **New code starts switched off.** A function the AI wrote runs only after a person switches it on. A flow the AI made only reads
   until a person grants what it asks for.
5. **External writes are a click.** Sending a message, posting a comment, a booking or a transfer is never done by itself. It is a
   draft or a button.
6. **Readers of incoming content get no action tools.** An AI that processes mail, tickets, chats or web pages can only produce
   text and proposals, never call actions.
7. **Prompts and agent settings change only by proposal.** So content the AI reads can't rewrite the rules it works under.
8. **Faults in core code go to developers with evidence**: a reproduction, logs and, where possible, a failing test. They are
   never patched around at runtime.

## Safety tiers

Each intent has exactly one tier:

| Tier | Runs by itself? | Example intents |
| --- | --- | --- |
| none | yes; nothing changes, or only a derived, resettable order | `look`, `notify`, `promote`, `demote` |
| trial | yes, as one undo entry, judged by a probe or the problem's return, rate-limited, one switch off | `repair`, `make-it-work` |
| review | no: a proposal; built on a person's apply, then on trial | `propose`, `automate`, `build-tool`, `learn`, `improve` |
| click | no: a person's click each time | `escalate`, `retry`, `fallback`, any external write |

A rule chooses an intent. It can't change the intent's tier.

## One rights gate

Every action declares by itself what it is: readable by a view without a click, a click's action, or not for views. One module
decides, and the same answer applies to people, views, flows, functions and agents:

- a view does only what a view may do; a click does a click's action;
- a flow does only what it was granted; a function calls only the actions it names, reaches only the domains it names and reads
  only its own folder;
- the repair and build roles have their own narrow grant: they can inspect versions but not manage save points, roll back packages,
  restore versions, or run a flow for real.

A test renders every block a plugin ships and asserts that its reads and buttons use only what a view may do.

## Privacy

- Observation is names and counts, local, with retention limits, one switch, and a page that shows and deletes everything.
- What goes to an AI is listed: every prompt sent is recorded where the person can read it. Data marked as private is held back.
- For a repair, the AI gets the broken part, its error and its log. For suggestions, it gets names and counts, never contents.

## Threats and counters

| Threat | Counter |
| --- | --- |
| A repair breaks something else | one undo entry; the problem's return rolls it back; quiet period before keeping; rate limits |
| **Gaming the judge** (hiding a failure instead of fixing it) | the judge is outside the AI (the part's own check red → green; probes are declared by the plugin, read-only); a guard names changes that swallow errors or take checks out, and those are never kept by themselves; problems re-open when they return; a person can review every change card. *Reduced, not ruled out.* |
| The improver tuning itself toward a bad measure | its instructions change only by proposal, with the benchmark scores as the reason; a person applies it; the benchmark's faults and judges are not among what it changes |
| Prompt injection through content the AI reads | readers of incoming content have no action tools; prompts change only by proposal; external writes are a click |
| Generated code escaping its sandbox | functions run in separate processes with folder, domain, action, memory and time limits; new functions start off |
| A runaway feedback loop in ranking | learned factors are derived on read, clamped (¼…4), never stored; pins and hides always win; reset is a click |
| A broken stored part prevents start | start guard → safe mode, naming the step |
| A forged update | signed releases with keys only a core release can change |
| The improver damaging its own ground | invariant 1; the layer test and the contract test fail on any new dependency or back door |
| Silent failures | the problem sink; owners; probes; the watchdog for hanging jobs |

## What a person always has

- See what changed (change cards), why it is offered ("Why here?", the numbers behind a suggestion) and what was sent to an AI.
- Take any change back in one click.
- Switch off automatic repairs, usage notes or everything stored (safe mode).
- Override any rule, since their rules come first.
