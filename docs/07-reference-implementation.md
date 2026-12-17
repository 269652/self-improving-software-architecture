# 7. Zeff as the reference

[Zeff](https://github.com/269652/Zeff) is a local-first personal work OS (AGPL-3.0, TypeScript, Next.js, SQLite) that
implements this model. Its plugins live in a separate repository,
[zeff-plugins](https://github.com/269652/zeff-plugins). Zeff is alpha software, built for and used by one person every day. The
paths below are in the Zeff repository unless noted.

## Layers

| Concept | Where |
| --- | --- |
| Kernel | `src/kernel/` |
| Signals | `src/kernel/signals.ts` (`signal`, `onSignal`) |
| Problem sink | `src/kernel/problems.ts` |
| Safe mode, start guard | `src/kernel/safe-mode.ts`, `src/kernel/boot-guard.ts` |
| Signed releases | `src/kernel/release.ts` |
| Kernel contract | `src/kernel/contract.ts`, checked by `tests/kernel-contract.test.ts` |
| OS | `src/os/`; the one rights gate is `src/os/rights.ts` |
| RSI layer | `src/rsi/` (`index.ts` re-exports the OS) |
| Dependency and signal rules | `tests/layers.test.ts` |

## The loop and the language

| Concept | Where |
| --- | --- |
| Situations | `src/rsi/situations.ts` |
| RSI language (compiler, interpreter) | `src/rsi/language.ts` |
| Default rules, rule precedence | `src/rsi/rules.ts` |
| Offers, act, improve | `src/rsi/engine.ts` |
| `attempt`, `makeItWork` | `src/rsi/attempt.ts` |
| Flow actions (`rsi.offers`, `rsi.act`, `rsi.rules`, `rsi.attempt`, `rsi.slot` …) | `src/rsi/flow-actions.ts` |
| Trail patterns (routines, back-and-forth, undone, retried) | `src/rsi/trail.ts` |
| Tests | `tests/rsi.test.ts` |

## Mechanisms

| Mechanism | Where |
| --- | --- |
| Owners | `src/rsi/owners.ts` |
| Probes | `src/rsi/probes.ts`; declared under `contributes.probes` |
| Repairs on trial | `src/rsi/auto-fix.ts` |
| Repair assistant, tries and their archive | `src/rsi/repair.ts` (`MAX_ATTEMPTS`, `experience`) |
| Acceptance check (red → green) | `src/rsi/verify.ts` |
| The guard | `src/rsi/guard.ts` |
| Repair memory | `src/rsi/memory.ts` |
| Effects of rules | `src/rsi/effects.ts`; the flow action `rsi.effects` |
| Fault-injection benchmark | `src/rsi/bench.ts` |
| The repairer improving itself | `src/rsi/harness.ts`; tests in `tests/rsi-gaps.test.ts` |
| An agent's failing tool | `src/rsi/tool-failures.ts`, on the signal `run.ended` |
| Offers in the attention list | `src/rsi/offers.ts`, `src/rsi/attention.ts`; the OS's `attentionSources` |
| Scheduled-task watchdog | `src/lib/plugin-kit/scheduled-tasks.ts` (`waitMs`) |
| Adaptive slots | `src/rsi/slots.ts`; view elements `<adaptive>` and `<candidate>` in `src/plugins/workspace/view-template.ts`; `src/plugins/workspace/ui/adaptive-box.tsx`; `tests/adaptive-slots.test.ts` |
| Usage notes | `src/lib/usage/` |
| Proposals and the review queue | `src/lib/proposals/`; prompt and agent changes as proposals in `src/plugins/workspace/change-proposals.ts` |
| Building on request (`assistant.run`) | `src/plugins/workspace/flows/assistant-actions.ts` |
| Feedback ledger and proposed rules | `src/lib/learning/rules.ts` |
| Merge by field and line | `src/plugins/workspace/merge-parts.ts`, `tests/merge-parts.test.ts` |
| Runtime patches to core code (switched on by a person; never the kernel) | `src/lib/mods/` |

## The kit

| Concept | Where |
| --- | --- |
| View language (elements, help text the AI reads) | `src/plugins/workspace/view-template.ts` |
| Manifest schema | `src/lib/ext/manifest.ts`; generated JSON schema `docs/plugins/zeff-plugin.schema.json` |
| A plugin built only from kit parts | `plugins/team-setup` in zeff-plugins (setup steps and a card on Today, all blocks) |
| Self Improvement (usage digest, suggestions, pitches; its findings as an adaptive slot with `<improve/>`) | `plugins/introspection-ext` in zeff-plugins |
| Test that a plugin's blocks render and use only view-safe actions | `tests/setup-guide.test.ts` |
| The repair benchmark with a real AI (any provider: Copilot, Claude, Codex or a local model) | `scripts/rsi-bench.mts`; results in [benchmarks/](../benchmarks/README.md) |

## Longer write-ups in the Zeff repository

- `docs/rsi.md`: the RSI layer.
- `docs/adaptive-slots.md`: adaptive slots.
- `docs/zeff-kernel.md`: the line, the contract, safe mode, how updates arrive.
- `docs/self-improvement.md`: the whole loop, with a survey of related research and an honest list of limits.
- `docs/kernel-contract.md`, `docs/plugins/manifest.md`.
