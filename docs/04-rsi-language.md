# 4. The RSI language

A small rule language that says what the system does when something is going on with one of its parts. People, plugins and the
system's defaults write in it. A compiler turns text into rules and reports each error with its line and column. An interpreter
matches the rules against the current situations and returns **offers**: an intent on a subject, with why.

## Grammar

```
rule      := ("when" | "if") [subject] situation [count] [window] [threshold] [share] "=>" intents
goal      := "goal" subject ("fails" "<" percent | "slow" "<" duration)
count     := <n> "times"
window    := "in" <n> "days"
threshold := "over" duration          # 3s, 500ms, 2m
share     := <n> "%"
intents   := intent ["(" arg ")"] { "," intent ["(" arg ")"] }
subject   := kind ":" pattern         # flow:*:sync, tool:browser/*, slot:today.cards/*  (default: *)
```

One rule per line. `#` starts a comment. Aliases keep rules readable: `doesnt-work` and `broken` mean `fails`; `stuck`, `blocked`
and `facing obstacle` mean `obstacle`.

## Examples

```
when flow:* fails 3 times in 7 days => repair
if tool:browser/* doesnt-work => make-it-work
when action:* slow over 3s => look, propose
when facing obstacle => build-tool
when routine 4 times => automate
when undone 2 times => learn
when slot:* ignored 10 times => demote
when slot:* favoured => promote
goal flow:* fails < 10%
```

## Semantics

- **Precedence.** The person's rules, then the plugins' (from their manifests), then the defaults. For each situation and intent,
  the first matching rule counts. So a person can always override a plugin, and a plugin can override a default.
- **Goals** are standing conditions. When one does not hold, the situation `off-goal` arises for its subject, and rules can act on
  it like on any other situation.
- **Errors never guess.** A line that does not compile is left out and listed with its position. It is never "fixed" silently.
- **No side effects in matching.** Evaluating rules only produces offers. Acting on an offer is a separate step, gated by its safety
  tier.
- **Derived state.** What a rule changes in ranking (for example `promote` doubling a candidate's factor and `demote` halving it,
  clamped to ¼…4) is worked out from the rules on every read and never stored. So it can't run away, and resetting it only moves
  the point where counting starts.

## Intents and their tiers

| Intent | Does | Tier |
| --- | --- | --- |
| `look` | opens where the situation is seen | none |
| `notify` | puts it in the attention list | none |
| `promote`, `demote` | change a candidate's learned factor in an adaptive place | none (derived, resettable) |
| `repair` | hands the problem to the repair assistant; one undo entry | trial |
| `make-it-work` | retry → fallback → repair | trial |
| `propose`, `automate`, `build-tool`, `learn`, `improve` | a proposal in the review queue; built on a person's apply | review |
| `escalate` | sends the problem to the developer with evidence | click |
| `retry`, `fallback` | only inside `attempt()`; a recorded situation is not retried blindly | click |

The tier belongs to the intent. A rule can choose an intent but can't raise its tier.

## Using it from each kind of part

- **Code above the OS:**

  ```ts
  await makeItWork("flow:42:sync", () => runFlow(42));          // retries, then a problem the rules take up
  const page = await attempt("tool:browser/open", () => open(url), { retries: 2, fallback: () => openPlain(url) });
  const offers = await improve("flow:42:*");                     // what could be done about this part now
  ```

  Every try is signalled (`attempt.ok`, `attempt.failed`, `attempt.fallback`) with its duration. A part that never works
  becomes a problem. The next time it works, the problem closes.

- **A flow:** a generic action `rsi.attempt` (do, with, retries, fallback, otherwise, subject).
- **A view:** an element `<improve subject="…"/>` that shows the offers with their buttons, or `<data do="rsi.offers">` to read
  them. Acting (`rsi.act`) is a click.
- **A manifest:** `contributes.rules`, a list of lines.

## Why a language and not configuration

- People, plugins and the AI can all read and write it, and it is diffable, versioned and reviewable.
- The interpreter is small and fully tested. What it may cause is bounded by the tiers, not by trust in the rule's author.
- New situations and intents extend the language in one place and become available to every plugin at once.
