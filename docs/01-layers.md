# 1. Layers and the line

## Four layers

```
Apps     features as data: packages, views, blocks, flows, functions, manifests, texts
  ↓ may use
RSI      everything that makes the system better by itself; a superset of the OS
  ↓ may use
OS       policy: one rights gate, the app runtime, caches of parsed parts, AI access, scheduling
  ↓ may use
Kernel   mechanism: storage, events and signals, clock, sandboxes, connections, secrets, the problem sink,
         undo, versions, safe mode
```

**Dependency rule.** A layer uses only the layers below it. No import cycle runs through the kernel. This is checked by a test
that reads the import graph. A list of old exceptions is allowed, but it may only get shorter.

**Superset rule.** The RSI layer re-exports the whole OS. Code above it imports one module and gets the OS plus the
self-improvement API. Nothing above needs to know where a function lives.

**Signal rule.** The kernel and the OS never import the RSI layer or the stores it reasons about (usage, proposals, learning,
problem analysis). They only emit **signals**:

```ts
signal({ kind: "run.ended", subject: "flow:42:sync", ok: false, ms: 1830 });
signal({ kind: "use.action", subject: "action:mail.send", ok: true, ms: 240 });
signal({ kind: "attempt.failed", subject: "tool:browser/open" });
```

The RSI layer subscribes. With the RSI layer removed, the system still works. It just stops improving.

**What stays below on purpose.** The kernel keeps the problem **sink** (recording a problem), so a failure is kept even when
the layer that analyses failures is broken. Undo, versions and safe mode also stay below. The improver must never be able to
damage the way back.

## The line

A part belongs **below the line** (kernel or OS) when at least one of these holds:

1. **It runs or checks other code:** the view renderer, the flow engine, the function sandboxes, the formula evaluator, the
   checkers.
2. **It decides rights:** accounts, grants, the check of what a part asks for, the rule that new code starts switched off.
3. **It moves or keeps everything else:** storage, the package system (install, update, migrate, test, roll back), part
   versions, backup.
4. **You need it to repair the rest:** safe mode and a minimal shell that works with every stored part switched off.
5. **It is a driver:** it holds a process or connection a sandbox can't, such as OAuth callbacks, mail connections or a browser.
   A driver stays thin and exposes one capability to the kit. What is done *with* that capability lives above the line.
6. **It is a kit element:** a UI piece the view language draws, or an action a flow can call. Kit elements are generic. None
   of them knows a feature.

Everything else is **above the line**: what a plugin knows about its domain, its screens, syncs, AI tasks, prompts, schedules
and rules.

**Why the line matters for self-improvement.** Above the line, the AI can read, repair and change a part with the same tools
and under the same rights as a person, and every change can be taken back. Below the line, only a developer can repair.
The more a system moves above the line, the more of it can improve itself.

## The kernel contract

The core promises one interface to everything above it, and the interface has a version:

- the calls available to functions and views;
- the elements of the view language;
- the kinds of flow steps;
- the extension points, each with a **stored form** (a manifest entry naming a function or a view), so a plugin can reach it
  without core code;
- the manifest schema and the package format.

A test compares the written contract with the code **in both directions**. Something new in the code that is missing from the
contract fails the test. Something in the contract that is gone from the code also fails, because removing it is a breaking
change. A contract item is removed only after a deprecation, once the installed packages' tests show nothing uses it.

Every extension point must say which form it has:

| Form | Meaning |
| --- | --- |
| stored | a plugin contributes to it through its manifest |
| covered | reached another way (a view element, another manifest key) |
| kernel | the core's own surface; plugins use a named alternative |
| owner | one built-in owns it |

A new extension point without a form fails the test. So the core can't grow a back door that only core code can use.

## How an update arrives

- **Above the line**, an update is data: a package version with its migrations. It is applied at runtime, tested, and rolled back
  as a whole if a test fails. A part the person changed is an **overlay**. An update merges the old base, the new base and the
  person's change, field by field (by stable id) for structure and line by line for text. Only real conflicts wait for a
  person.
- **Packages from a feed are signed.** A release carries every file's hash and a signature checked against keys that only a
  core release can change. Access to the repository alone is not enough to ship code.
- **Below the line**, an update is an ordinary release: build, schema migration, restart. Before it, the system lists the
  installed packages that need a contract version it would not have.
