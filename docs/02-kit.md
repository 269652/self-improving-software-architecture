# 2. The kit

The kit is the set of languages and parts that features are made of. It is also the **only** thing the system improves by
itself. Its design decides how safe self-improvement can be.

## Parts

| Part | What it is | Why it is safe to change at runtime |
| --- | --- | --- |
| Databases and pages | Typed tables with fields and views; pages with text | Versioned; every change is one undo entry |
| View language | Declarative templates of generic elements (layout, lists, tables, charts, forms, dialogs, chats …); `<data do="…">` reads, `<button do="…">` acts on a click | Parsed and validated on save; rendered on sample data before it is shown; can only do what a view may do |
| Blocks | Named view parts a package ships and others reuse | Same as views; referenced by name |
| Flows | Steps: actions, branches, loops, sub-flows, AI steps, scripts; started by hand, by the clock or by an event | Bounded (depth and step limits); run only with the permissions granted to them; a new flow only reads |
| Functions | Small functions, each in its own process: they read only their folder, reach only the domains they name, call only the actions they name, under memory and time limits | Sandboxed; a function the AI wrote stays switched off until a person switches it on |
| Packages | Versions, requirements, migrations, tests, history | Installed, tested and rolled back as a whole |
| Manifest | What a plugin contributes and what it asks for | Validated against a schema; checked against the kernel contract |
| Texts | One file per language | Data |
| Rules | Lines in the RSI language ([chapter 4](04-rsi-language.md)) | Compiled with errors per line; a broken line is left out, never guessed |

## Properties the kit must have

**Declarative where possible, bounded where not.** Views are declarative on purpose. Flows and functions are
Turing-complete within limits. This lets the AI build complex things on the fly out of generic, checked pieces, without
handing it a general-purpose language with full rights.

**One rights question per action.** Every action the kit offers says by itself whether a view may do it without a click (a
read), only on a click (a write), or never. There is one gate that decides this. A view's buttons can therefore be checked
statically: a test renders every block a plugin ships and asserts that it only uses actions a view may use.

**Self-describing.** What the AI is told about the kit is generated from the code: the list of actions with what they need, the
flow step kinds, the permissions, the view elements and their attributes. A tag or action added to the core is in that
reference at once. A catalog call lists what can be built *on this machine, right now*. The AI is told to build only from it.

**Errors that point.** An unknown element or attribute is reported with its line and a guess ("Did you mean …?") to whoever
wrote it, person or AI. A view that fails to render reports the part and its version.

**Extensible only in general terms.** When something can't be expressed, the kit grows by one general element, flow action,
manifest slot or filter. It is documented in the reference the AI reads. A screen or route for one feature is never added to
the core.

## What a feature looks like

A feature is a plugin made only of kit parts:

```
my-plugin/
  zeff-plugin.json        manifest: what it contributes and what it asks for
  my-plugin.package.json  databases, views, blocks, flows
  lambdas/<name>/         sandboxed functions
  i18n/<lang>.json        texts
```

A manifest says where its parts go, through named slots. Examples of slots worth having:

- `apps`: a menu entry that opens a page of the package;
- `setupSteps`: steps of a guided setup, each a block;
- `slotItems`: candidates for adaptive places on any page ([chapter 5](05-mechanisms.md#adaptive-slots));
- `offers`: something done for you on one click, offered while its check holds;
- `probes`: read-only checks the scheduler runs again and again;
- `rules`: the plugin's own self-improvement rules;
- `services`: a function that fills a fixed capability of the core (web search, a bank statement), whichever plugin
  answers;
- `prompts`, `aiTasks`, `flowActions`, `tools`, `settings`, `locales`.

## The parity rule

Rebuilding a hard-coded feature as a plugin is how a system moves above the line. The rule: **the plugin replaces the built-in
only once it does everything the built-in did.** Until then both exist and both are tested. Anything the plugin can't express
becomes a general kit piece, never a dropped feature.
