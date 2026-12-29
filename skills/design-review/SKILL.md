---
name: design-review
description: "Design review of a plan or a diff, through two lenses. Architecture: for every new function, loop, state, option, or test, find its existing home — the loop or state compute to fold it into, the right layer, the repo's pattern, the existing test to extend — and check the change against the repo's documented standards. Local optimization: triage hot vs cold, then name the cheaper path for each finding on the paths that actually run often. Plan mode rewrites the plan; diff mode writes a report. Use before ExitPlanMode, when reviewing a plan, from code-review, or when asked \"where should this go\", \"can this be combined\", or \"is this fast enough\"."
---

New code is locally safe to add and globally expensive to keep. This skill pushes every new piece of a plan or diff toward an existing **home**: the module that owns the concern, the loop that already walks the data, the test that already builds the fixture. A new home is fine when it is justified; an unexamined one is the finding. It then checks that the change and its home obey the repo's documented standards and its cost model.

Two lenses:

- **Architecture** — Placement plus Standards.
- **Local optimization** — Perf on the paths that run often.

Two modes, same questions:

- **Plan mode**: input is a plan (the current plan-mode plan, or a spec/plan file). Output: the plan, rewritten.
- **Diff mode**: input is a git ref. Output: a report. Edits belong to the author or `simplify`.

When the caller names one lens (e.g. `code-review`'s Architecture or Local optimization axis), run that lens only.

## 1. Pin the input

- Plan mode: the plan text, verbatim. If it lives only in conversation, write it to `.scratch/<branch>/plan.md`, where `<branch>` is `git branch --show-current` and `/` in branch names becomes folders; on a detached HEAD, use `.scratch/detached-<short-sha>/plan.md` from `git rev-parse --short HEAD`, so the reviewer can read it.
- Diff mode: take the ref from the user or the calling skill; if none was named, ask. Then `git diff --merge-base <ref>` (committed + uncommitted) and `git ls-files --others --exclude-standard --full-name -- ':(top)' ':(top,exclude).scratch' ':(top,exclude)pr-review'` (untracked, excluding the `.scratch` plan and `pr-review` records; `git diff` skips them).
- Standards source: every file in the repo that documents how code should be written. `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md`, and any style doc must all be on the list if present.

Empty plan, or an empty diff with no untracked files → stop and say so.

## 2. Inventory the new units

List every **unit** the input adds:

- function, module, type, or file
- loop or pass over a collection
- state: a field, cache, derived value, option, or flag
- a new call site wiring one layer into another
- test, tagged with its tier: unit / integration / e2e

Done when every plan step or diff hunk maps to at least one unit, or is marked "no new unit" (renames, deletions, pure edits to existing lines).

## 3. Dispatch a fresh reviewer

Spawn one `general-purpose` subagent per lens with a **fresh** context. Never a fork: the author's reasoning is exactly the anchor this review exists to escape. If you already are a subagent (e.g. `code-review`'s Architecture or Local optimization axis), run steps 4–5 yourself for the lens you were given.

The brief carries:

- the plan file path or the diff command
- the inventory from step 2
- Architecture: the repo's standards files by path, and [the smell baseline](#the-smell-baseline) pasted in full
- Local optimization: `~/.agents/skills/design-review/references/perf-systems.md`; the reviewer performs the hot/cold triage itself
- an instruction to read the **Questions** and **Verify** sections of this file: `~/.agents/skills/design-review/SKILL.md`
- search rules: `rg` scoped to source directories, `rg -l` before reading, bounded `--max-count`

Ask for the report shape in [Report](#report) for that lens, under 500 words.

More than ~15 units across unrelated areas → split the Architecture lens by area into up to 4 parallel reviewers. Local optimization is one reviewer per fixed point.

## 4. Questions

Ask every question of every unit. Each answer is a search, not an opinion: run `rg` for the data, the type, the collection, and the sibling names before answering.

### Architecture — Code

- **Premise & removal**: why is this needed, what existing code or test can absorb it, and what can be deleted? A unit that cannot answer all three is a finding before any placement question.
- **Home**: does a module already own this concern? Find where the same data type is created, mutated, or validated. A new file beside an existing owner is a finding.
- **State lifetime**: does any new mutable store, singleton, or cache live at module scope (including a module-level `WeakMap` or venue/locale-keyed map) when the app/instance already has a service lifecycle (`mapService`, `localeService`, plugin service)? Module-level state leaks across instances and forces keying workarounds; attach per-instance state and caches to the owning service so they live and die with the instance.
- **Fold**: does an existing loop, pass, or state compute function already walk the same data at the same time? Two passes over one collection, or a derived value computed outside the function that computes its siblings, should **fold** into one. Same lifetime and same trigger are the test; the same data alone is not enough.
- **Layer & coupling**: is the change made at the layer that owns the invariant, with one-way dependencies? Fixing a value downstream in each consumer when the producer could emit it correctly is the wrong layer; feature logic inside a shared core module is the wrong layer the other way. Two plugins importing or consuming each other, or using an extension point merely to expose a callback when inverted ownership or a service fits, is a finding. Shared cross-plugin helpers lift to `lib/`, and zero magic cross-plugin URL strings: URLs encode **domain**, never layout chrome (`/discovery/<tab>`, `/info`, never `/home/*`).
- **Pattern & primitives**: how do the two or three nearest siblings solve the same problem? Cite them. A documented repo rule wins; otherwise the majority of siblings is the standard. A deviation needs a stated reason. Flag crude workarounds ported verbatim from a reference app or upstream package when a standard platform primitive (`Intl`, CSS `:has()` / `data-*` attributes) or an existing repo helper/icon primitive already does the job cleanly.
- **SDK / dependency contract**: whenever a plan or diff adds or modifies calls into an upstream SDK or core library, inspect that dependency's **source repo** (never compiled `node_modules/` or `dist/` builds, and never trust surrounding consumer code on faith) to verify it uses the canonical lifecycle primitives. Flag global wipes (`*All`), destroy-and-recreate on update when an in-place update/move API exists, `@internal` field reliance, unverified reset/stale-handle semantics, or consumer-side workarounds lacking a cited upstream `file:line` reason. Also flag SDK integration changes verified solely by hand-rolled mocks instead of the real SDK or live DOM.
- **Config minimalism**: for every new config option, flag, or public knob, check whether the right behaviour can be inferred from existing venue/map/runtime data with zero config. If an option is still needed, check its name reads clearly and matches sibling conventions, and check whether default-on opt-out or opt-in fits the blast radius. Collapse or rename an unreleased option before merge rather than carrying a bad name as backwards-compat debt.
- **Oracle**: verify every parity, API, or runtime claim against the actual oracle source (`file:line`, e.g. Apollo or the SDK checkout) or a live run — never a generated summary or an assumption. A parity claim with no verified oracle is unproven and a finding.
- **Cold-path readability**: flag deeply nested inline factory/resolver closures in setup or `init()` paths when extracting a small named helper and passing resolved dependencies keeps the flow flat, and flag dead or misleading helper names.
- **Existing way in**: before judging the units, ask how this repo already lets someone do this kind of thing (a documented extension point, hook, slot, or config). Search the docs and ADRs as well as the code, list every way it offers, and quote the rule for each. Giving an existing name, setting, or default a new meaning in shared code counts as a second way when an extension point could keep the change in the one app that needs it. When one exists and the change adds a second way, that is a Required finding, even if the plan, the ticket, or an earlier ruling chose the second way. An existing way that covers only some of the cases is the one to extend: compare the cost of extending it with the cost of the new one, and never drop it only because it is incomplete today.
- **Cheaper**: is there a faster path? An existing index, cache, or lookup; moving work from per-frame to load time; deleting the work outright. Name the path it runs on. Deep hot-path analysis is the Local optimization lens below.

### Architecture — Structural taste (blocking, plan and diff)

These four are blocking in plan and diff mode alike: a hit is a finding even when the code works.

1. **One sync path, pure guard**: one unified `sync()` closure plus one pure `getUsable*(): T | null` guard. Duplicated boot + subscribe guards, or a boolean-returning side-effect method that signals "skipped", is a finding.
2. **Closed store mutations**: a closed `Command` union, one pure `reduce(state, cmd)`, and narrow domain verbs, with the store exported read-only (`Omit<Store<T>, 'setState'>`). Wide-open `store.setState`, generic `set*(partial)` backdoors, and scattered `setState` closures are findings.
3. **Per-instance factories**: `create*Store()` factories owned by `init()` and torn down on `destroy()` (or owned by an app service such as `mapService`/`localeService`). New module-level mutable stores, singletons, or `WeakMap`/`Map`/`Set` caches needing a manual `reload()` reset hack are findings; a thin read-only compat facade is the only allowed exception.
4. **Derive, don't mirror**: compute from the DOM, URL, or SDK source of truth on demand instead of maintaining a synced shadow copy in state.

### Architecture — Standards

- **Documented**: does the diff violate a documented standard? Report every place it does, citing the file and the rule. Documented breaches may be hard violations.
- **Baseline smell**: name it and quote the hunk. See [The smell baseline](#the-smell-baseline) for the binding rules.
- **Mutation** (diff mode only): check the change's tests by experiment, not by reading. Invert one condition the change adds (drop a negation, swap `&&` for `||`), run the suite, restore the file in the review's probe worktree when one exists; the probe must mirror the reviewed working tree, not just HEAD. A mutation that stays green is a finding — name the missing test case, and say whether it went green because the code is unreachable or because no test covers it. Report which mutations were tried and what each result was. A green suite that survives a deliberate break is evidence of nothing.

### Architecture — Tests

- **Extend**: which existing test already builds this fixture or exercises this path? Prefer adding assertions there, with a one-line comment naming the case and why it lives in that test. A new test is justified only when no existing setup fits.
- **Tier**: what is the lowest tier that can observe this behaviour? Details, branches, and edge cases belong in unit tests. An e2e test covers wiring that exists only end-to-end, one happy path per feature, and states what no unit test can see. Every new e2e test without that statement is a finding.

### Local optimization

Read [references/perf-systems.md](references/perf-systems.md) before this lens; it owns the triage definitions, the evidence model, and the five-axis systems pass (memory, layout, cpu, gpu, io). Perf is **its own pass, not a table of web-backend smells**; that file's "Not this skill" section lists what stays out. Three rules govern it:

1. **Triage hot vs cold first**; cold work may stay simple.
2. **All cold → skip the lens and say so**, naming the entry points checked.
3. **No hot path, no finding**: name the path, the measurement status (`measured` | `estimated` | `unverified`), and the cost-model rule.

## 5. Verify

Before a finding is reported:

- An Architecture/Placement finding cites `file:line` of the concrete home: the loop, the owner module, the sibling, the existing test. **No citation, no finding.**
- The suggested home fits: same lifetime, same data, no new dependency from a lower layer to a higher one. A merge that couples unrelated concerns is worse than the duplicate.
- A Standards finding cites the documented rule, or names the baseline smell and quotes the hunk.
- A Local optimization finding names the path, its measurement status, and the rule.
- Pre-existing problems the change didn't touch are labelled **FYI**, not findings.

Zero findings is a valid result.

## 6. Act on the report

- **Plan mode**: rewrite the affected plan steps in place so they target the cited homes, follow the cited standards, and take the cheaper path where the work is hot. Append a short `## Architecture` section: one line per moved unit (what, where, why), one line per unit that stays new with its justification, and the standards applied. Append a short `## Local optimization` section: one line per hot-path change, or `all planned work is cold`. Then continue (e.g. `ExitPlanMode`).
- **Diff mode**: return the reports unchanged. Labels follow `code-review`: unprefixed = required, **Consider:** = worth weighing, **FYI** = context.

## Report

Architecture:

```markdown
## Architecture: <plan name | diff since <ref>, working tree included>

| Unit | Verdict | Home | Evidence |
|---|---|---|---|
| `computeBounds()` loop | fold | `layout.ts:212` `updateLayout` pass | both iterate `nodes` per frame on resize |
| `floor-switch.e2e.ts` | demote → unit | `floor.test.ts:88` | e2e asserts label text only; unit test reaches it |
| `LabelCache` | keep | — | no existing owner; `rg LabelCache\|labelCache` empty |

### Standards
- **`src/ports.ts:44`** — Home rule: `isUserProcess` duplicates `classifyProcess`. Reuse it.

<one line: N units, M moved, worst finding>
```

Verdicts: `keep` (new home justified), `fold`, `move`, `reuse`, `extend-test`, `demote → unit`, `drop`.

Local optimization:

```markdown
## Local optimization: <diff since <ref>, working tree included>
Hot paths
  onFrame -> updateEntities   per-entity
Findings
  Memory  render/batch.ts:88  +1 array per entity per frame  estimated  CLAUDE.md > Programming Style > Memory and CPU
<one line: N findings, worst — or "all changed paths are cold — skipped">
```

## The smell baseline

Applies even when a repo documents nothing. Two rules bind it: **the repo overrides** — a documented standard always wins where it endorses something flagged here; and **always a judgement call** — each is a labelled heuristic ("possible Feature Envy"), never a hard violation. Skip anything tooling already enforces.

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.
