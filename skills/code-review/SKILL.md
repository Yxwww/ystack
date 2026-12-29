---
name: code-review
description: "Multi-axis code review of the changes since a fixed point: Spec (does it implement what was asked?), Architecture (placement and the repo's documented standards), Local optimization (does it cost what it should on the hot path?), OpenSpec (when the diff touches openspec/: is each change to the OpenSpec standard, and do its scenarios and tasks match the code?), and Docs (when the diff touches Markdown docs outside openspec/: audience fit, bloat/duplication, and accuracy against the diff). Architecture and Local optimization delegate to the design-review skill in diff mode. Axes run as parallel sub-agents with independent context, each writing its own report file, and are reported separately. Use when reviewing a branch, a PR, or work-in-progress, or when asked to \"review since X\"."
---

Multi-axis review of the diff between a fixed point and the working tree:

- **Spec** — does it implement what the originating issue or task asked for?
- **Architecture** — placement and the repo's documented standards. Delegates to `design-review` in diff mode.
- **Local optimization** — does it cost what it should, on the paths that actually run often? Delegates to `design-review` in diff mode.
- **OpenSpec** — only when the diff touches an `openspec/` tree: is each change written to the OpenSpec standard, and do its scenarios and tasks match the code?
- **Docs** — only when the diff touches Markdown documentation outside `openspec/`, `.scratch/`, and `pr-review/`: does each doc fit its audience without bloat, duplication, or false claims?

Each axis runs as a **sub-agent with a fresh context window** so one axis cannot anchor another, and so clean placement can't mask a Spec failure. This skill routes and aggregates; it does not review inline.

**Every run leaves a record on disk.** Each axis writes its own file under `<run>/axes/` and the coordinator writes `<run>/README.md` — see [§3](#3-decide-where-the-record-goes). The chat answer is a summary of the record, never a substitute for it: a review that exists only in the transcript is gone when the session ends, and a coordinator retyping findings is producing a transcription, not evidence.

The order below is the process. Do not skip ahead to findings.

## 1. Pin the fixed point

Take the ref from the user — a SHA, branch, tag, `main`, `HEAD~5`. If they didn't name one, ask; do not guess `main`.

Reviewing a PR, or when the caller supplies a base SHA, makes **that base the fixed point**: `git diff --merge-base <base>`. Fall back to the merge-base with the default branch only when no base is given — a local `master` can point somewhere else and produce a diff for a tree nobody asked about.

```bash
git rev-parse <fixed-point>                   # fail here, not inside three sub-agents
git diff --merge-base <fixed-point> --stat    # merge-base vs working tree: committed + uncommitted
git log <fixed-point>..HEAD --oneline
git diff --merge-base <fixed-point>           # untracked files are listed separately
git ls-files --others --exclude-standard --full-name -- ':(top)' ':(top,exclude).scratch' ':(top,exclude)pr-review'   # untracked outside the plan and review records
```

`--merge-base` gives the same diff as the old three-dot form on a clean tree, and adds uncommitted tracked edits. Untracked files never appear in `git diff`; list them and review their contents too. `.scratch/` and `pr-review/` are excluded: the plan is the input, and the records are this review's own output, not part of the change.

Empty diff and no untracked files → stop, say so, don't spawn anyone. Before reviewing, size the change:

```
~100 lines    Good — reviewable in one sitting.
~300 lines    Acceptable if it is a single logical change.
~1000 lines   Too large; ask for a split before reviewing.
```

Watch *file* size as well as diff size. A small diff that pushes a file past ~1000 total lines is a decomposition hint, not a nit. Complete file deletions and mechanical refactors are the exception — the reviewer only verifies intent.

## 2. Find the spec

**Spec source**, in order: `.scratch/<branch>/plan.md` first, where `<branch>` is `git branch --show-current` and `/` in branch names becomes folders; on a detached HEAD, use `.scratch/detached-<short-sha>/plan.md` from `git rev-parse --short HEAD`; then issue/ticket references in the commit messages (`#123`, `Closes #45`, `ABC-42`); a path the user passed; a spec under `docs/` or `specs/`. If none exists, ask once — then let the Spec axis report "no spec available" rather than inventing requirements.

The Architecture axis finds the repo's standards files itself — `design-review` owns that step.

**OpenSpec changes.** List every path in the diff and the untracked list under `**/openspec/`. Each `<root>/openspec/changes/<id>/` outside `changes/archive/` is a change under review; `<root>` is the directory holding that `openspec/`, so nested projects keep their own root. Also note archive moves (`changes/archive/…`) and direct edits to `openspec/specs/`. None of these → the OpenSpec axis does not run; say "not applicable — diff touches no `openspec/`" in the index instead of spawning it.

**Docs files.** List every `*.md` / `*.mdx` path in the diff and the untracked list outside `**/openspec/`, `.scratch/`, and `pr-review/`. None → the Docs axis does not run; say "not applicable — diff touches no docs" in the index instead of spawning it.

## 3. Decide where the record goes

A review that exists only in the transcript is lost the moment the session ends, and a coordinator that retypes findings into a file produces a *transcription* rather than a record. So every run leaves files on disk, **written as it proceeds** — not reconstructed afterwards from what is still in context.

| Situation | `<root>` |
|---|---|
| Reviewing a pull request | `<repo>/pr-review/<number>/` |
| Reviewing a branch with no PR | `<repo>/pr-review/<branch-slug>/` |
| Reviewing local work before any branch exists | `.scratch/review-<date>/` |

**One directory per run, never over the last one.** A PR gets reviewed repeatedly — new push, force-push, a second opinion a month later — and a record that overwrites itself is a record of the most recent opinion only. Write to `<root>/runs/<yyyy-mm-dd>-<hhmm>-<head7>/`, where `<head7>` is the short SHA you reviewed. `<root>/README.md` is the current state and the only file a later run may rewrite; everything under `runs/` is immutable, including findings you now disagree with — write a new run that says so instead of editing the old one.

Put it under the **repo being reviewed**, not the reviewer's workspace: the record is about that code and must survive the workspace being torn down. `pr-review/<number>/` is keyed by PR number because that is the stable identity — a branch can be renamed and a head SHA moves on every push.

Resolve the run directory **once**, to an absolute path, and pass it to every axis. Resolving it per-axis is how you get three axes writing to three directories.

Add the directory to `.gitignore` only if the repo already ignores review notes; otherwise leave it untracked and let the author decide. Never commit a review to the reviewed branch.

## 4. Spawn the axes in parallel

Issue all sub-agent calls together, in the foreground, and aggregate what comes back. Paste each axis's material into its brief — a sub-agent has no other access to it.

**Model split (Phase 6 Round 1):** Keep the strong review model (e.g. Neon) strictly for **Architecture**, **Spec**, and **final synthesis** (plus **Local optimization** only when the diff touches a hot path). Explicitly run mechanical **OpenSpec**, **Docs**, and **cold-path Local optimization** subagents on the standard model (`litellm/mappedin/standard`).

**Each axis writes its own file**, so a finding cannot be softened or dropped in transit. Put this line in every brief:

> Write your report to `<run>/axes/<axis>.md` before you finish. It is the record; your returned summary may be shorter. Do not write anywhere else.

An axis is therefore read-only in the reviewed working tree; code changes happen only in the [probe worktree](#probe-worktree). Say so explicitly, because "read-only" and "mutate to verify" otherwise read as a contradiction and the agent skips the mutation:

> Read-only in the reviewed working tree: do not modify the code under review. Mutations happen only in the probe worktree. Your report file is the one permitted write.

If an axis could not run (no spec, all cold paths), it still writes its file saying which and why. An absent file is indistinguishable from a crash.

**Give every axis a deadline** — ~15 minutes — then check whether the agent is still working or dead. Re-run it once if dead; if it still yields nothing, write `<run>/axes/<axis>.md` as `not completed — <why>` and say the same in the run README. Never wait silently, and never let a missing file read as a pass: the file exists so absence and failure are distinguishable.

**If an axis drives a browser**, cap those at 3 at once and queue the rest; they share the one running dev server and each closes its own browser session. Note high machine load (`uptime` above the core count) next to any timing-sensitive finding — a loaded machine manufactures flakes that look like real regressions.

### Premise, Scope & Test Economy

This is the **opening question** of the Spec and Architecture axes, before line-by-line diff linting: is this change needed at all, is it in the right layer, and what existing code or test can absorb it? Both briefs must carry it:

- Challenge whether new abstractions, options, or spec files should exist at all, or be folded into an existing home or an existing scenario test.
- Prefer extending existing scenario tests (and adding visual assertions there) over adding duplicate spec files.
- Require visual baselines on SDK or visible-UI changes.
- Flag unproved RED tests (never seen failing without the fix) and mocked SDK returns.
- Reject flake papering: raising timeouts, budgets, or retries instead of fixing the root cause.

### Spec

Brief includes the diff command, the untracked-file list, commit list, and the spec text or path.

> Open with **Premise, Scope & Test Economy**: is this needed, and what existing code or test can absorb it? Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep), including new abstractions, options, or spec files that should fold into an existing home or existing scenario test; (c) requirements that look implemented but where the implementation looks wrong; (d) unproved RED tests or mocked SDK returns; (e) flake papering via timeout/budget raises. SDK/UI changes with no visual baseline are a finding. Quote the spec line for each. Under 400 words.

No spec → skip this axis and say so. Do not manufacture requirements.

### Mutation — give it to an axis, not to prose

A green suite is evidence of nothing until a deliberate break makes it red. **Mutation is a step in an axis brief, not a paragraph in this skill**, because a step the reader has to interpret is a step that gets skipped. The Architecture axis does its own mutation check (see `design-review`); give this one to the Spec axis when a claimed behaviour has no test reaching it:

- **Spec**, when a claimed behaviour has no test reaching it: delete or invert the call site the claim depends on and re-run. Report the number of tests that stayed green; if it is the whole suite, say so in those words.

Every mutation runs in the [probe worktree](#probe-worktree) and restores the file before moving on, and the report says which mutations were tried and what each result was. A mutation that stayed green because the code is *unreachable* is a different finding from one that stayed green because no test covers it — say which, and prove it (an unreachable branch can be shown with a one-line script; an untested one cannot).

### Probe worktree

Reviewers should keep changing code to verify things, but concurrent axes mutating the reviewed checkout gave a dogfood run a leftover mutation and an HMR reload mid-measurement, and that checkout is also where a dev server is watching. So **all code-changing work happens in one probe worktree per review**, never in the reviewed checkout; read-only analysis stays parallel and reads the reviewed checkout directly.

- Put the probe **outside the record**: a caller-supplied probe dir if given, else a fresh `mktemp -d`. Nothing under `<run>/` may be a worktree or a lock — the record is immutable and may sit inside another repo. `git worktree add <probe> HEAD` on first need.
- Set it up store-linked and offline — e.g. `pnpm install --frozen-lockfile --prefer-offline`; hard links make it cheap.
- **Mirror the working tree into the probe, not just HEAD.** After `git worktree add`, run `git diff HEAD --binary | git -C <probe> apply --allow-empty` to replay uncommitted tracked edits (a no-op on a clean tree), then copy untracked files NUL-safely, excluding the plan and review records: `git -C <reviewed> ls-files -z --full-name --others --exclude-standard -- ':(top)' ':(top,exclude).scratch' ':(top,exclude)pr-review' | while IFS= read -r -d '' f; do mkdir -p "<probe>/$(dirname "$f")"; cp -p "<reviewed>/$f" "<probe>/$f"; done` (`<reviewed>` is the reviewed checkout root). Also copy in any caller-supplied `localFiles`. Then snapshot the mirrored tree as a throwaway detached commit: `git -C <probe> add -A && git -C <probe> -c core.hooksPath=/dev/null -c commit.gpgsign=false -c user.name=review -c user.email=review@localhost commit --allow-empty -qm 'probe snapshot'` and set `snapshot=$(git -C <probe> rev-parse HEAD)`. The `-c` flags turn hooks and signing off for this command only — not `--no-verify` — because the snapshot lives only in the probe; real commits keep their hooks. The commit is detached, never pushed, and never touches the user's branches. Without the mirror, mutations run against code that is not under review; without the snapshot, the guard below would delete the mirrored untracked files.
- Take turns with `mkdir <probe>.lock`; the holder writes its axis name and a timestamp to `<probe>.lock/owner`. Waiters give up after ~10 min. Release with `rm -rf <probe>.lock` only after the restore below. A lock older than the axis deadline (~15 min) whose holder is confirmed dead may be broken — but run the guard and restore the probe first.
- `git worktree remove --force <probe>` when the review ends.

Before any restore or clean, run this guard literally. `git -C ""` runs in cwd, so an empty `$probe` otherwise wipes the reviewed checkout:

```bash
[ -n "$probe" ] || { echo "probe path empty"; exit 1; }
probe=$(cd "$probe" && pwd -P) || exit 1
[ -n "$reviewed" ] || { echo "reviewed path empty"; exit 1; }
reviewed=$(cd "$reviewed" && pwd -P) || exit 1
[ -n "$snapshot" ] || { echo "snapshot empty"; exit 1; }
probe_top=$(git -C "$probe" rev-parse --show-toplevel) || exit 1
reviewed_top=$(git -C "$reviewed" rev-parse --show-toplevel) || exit 1
[ "$probe_top" = "$probe" ] || { echo "probe toplevel mismatch"; exit 1; }
[ "$probe_top" != "$reviewed_top" ] || { echo "probe is the reviewed checkout"; exit 1; }
git -C "$probe" reset --hard "$snapshot" && git -C "$probe" clean -fd
```

Never write `cd <probe> && git clean`.

### Architecture

Brief: "Run the `design-review` skill (`~/.agents/skills/design-review/SKILL.md`) in diff mode, architecture lens, against `<fixed-point>`. You are the reviewer; do not spawn another. Read its Questions and Verify sections first. Open with **Premise, Scope & Test Economy**: is each unit needed, what existing code or test can absorb it, and what can be deleted? Challenge new abstractions, options, and spec files that should fold into an existing home or scenario test; require visual baselines on SDK/UI changes; flag unproved RED tests, mocked SDK returns, and flake papering via timeout/budget raises. Lead your report with **`API: NONE`** or a prominent **`API CHANGES`** table auditing every public surface against both `<fixed-point>` and the latest release tag — in App Framework, check all 8 surfaces: `src/public/*` exports, plugin `zod` config keys/defaults, `services.get(...)` methods, `defineExtensionPoint`, layout/block slots, URL routes & query params, `data-mi-element` CSS hooks, and `docs/features/*.md`. Flag any unapproved Tier A API change (breaking, default, route/query-param, or new plugin/service/extension-point/slot contract) as **Critical:** (blocks merge)." It asks whether each new unit, test included, belongs in an existing home — a loop to fold into, a better layer, an existing test to extend — and whether the change follows the repo's documented standards. Read-only in the reviewed checkout except its own report file; mutate only in the [probe worktree](#probe-worktree).

**Oracle & diff hygiene** (same brief): verify every parity, API, or runtime claim against the oracle's source (`file:line`, e.g. Apollo or the SDK checkout) or a live run — never trust a generated summary or PR description. Run `git diff --name-status` and flag out-of-scope edits, stale or redundant PNGs, incidental lockfile churn, and silent default or behaviour changes.

### Local optimization

Brief: "Run the `design-review` skill (`~/.agents/skills/design-review/SKILL.md`) in diff mode, local optimization lens, against `<fixed-point>`. You are the reviewer; do not spawn another." It triages hot vs cold across the diff, and if all changed paths are cold, says so and stops. Every finding names the path it runs on, its measurement status (`measured` | `estimated` | `unverified`), and the cost-model rule. Full detail in `design-review`'s `references/perf-systems.md`. Read-only apart from its own report file.

### OpenSpec

Runs only when §2 found OpenSpec paths. Brief includes each `<root>` and change id, the archive moves and `openspec/specs/` edits, the diff command and its fixed point, and the untracked-file list. The standard is whatever the reviewed repo resolves, not a checklist from memory. Mechanical checks run through the `openspec` CLI — reading is for the gaps the CLI does not cover — and every finding names the command that fixes it.

> Review OpenSpec changes against this repo's standard. Run `openspec` from `<root>`. Per change id:
>
> 1. **Complete but not archived.** `openspec list --json`: an active change with `status: "complete"` on the base branch, or this change once review is clean, is Required. Fix: `openspec archive <id> --yes` then `openspec validate --all --strict`, as the PR's last commit. Team convention: OpenSpec only says "Archive the change after the project's review requirements are satisfied." (schema.yaml:259); it never mentions PRs.
> 2. **Archive is the real gate.** On a throwaway copy: `tmp=$(mktemp -d); cp -R <root>/openspec "$tmp/"; (cd "$tmp" && openspec archive <id> --yes --json)`. Non-zero is Required; quote the error. Read-only — no worktree or repo write; the root resolves without git.
> 3. **Archived changes finished.** `openspec validate --archived`; any failure is Required, quoted, naming the change and incomplete task.
> 4. **Edits to another change.** Team convention. From the repo root: `git diff --name-only <base>... -- '<root>/openspec/changes/'` plus untracked files there, minus this change and `changes/archive/`. Any remaining path is Required: if complete, `openspec archive <that-id> --yes`, then re-express it as a `MODIFIED` requirement (whole requirement, every surviving scenario — sync-specs.js:242); if active, its own PR.
> 5. **Validator.** `openspec validate <id> --type change --strict --json`. Every issue is Required, quoted with its path. No `openspec` on `PATH`: say "validator unavailable" and do the reading checks by hand; never install it.
> 6. **Resolved standard.** Schema: `openspec schema which <schema>` (name in `.openspec.yaml`); read its `schema.yaml`, `templates/` and `openspec/config.yaml` `rules:`. Check every artifact (proposal, design, tasks, deltas) against its template sections and rules; a missing section or broken rule is Required, quoted.
> 7. **Validator gaps.** Each `#### Scenario:` has a concrete WHEN and observable THEN ("works correctly" is not one). Each `MODIFIED` restates the whole requirement (archive replaces the whole block) from `openspec show <capability> --type spec`; `openspec show <id> --type change --diff` previews it. Each `REMOVED` gives a reason and migration. Proposal capabilities match `specs/` folders. Id is kebab-case, verb-first.
> 8. **Spec against code**, when the diff has non-`openspec/` files. Per scenario name the reaching test (`file:line`) or "no test"; per task, `[x]` work is in the diff. A `[ ]` whose work is in the diff, or uncovered diff behaviour, is a finding.
> 9. **Visual evidence**, when the change is user-visible. Every visual scenario must be covered — either by a committed visual-test baseline on the branch, or by a consolidated `evidence/<capture-slug>/before.png` and `after.png` pair with an `evidence/README.md` row listing all `#### Scenario:` headings (word for word) and setup that frame proves. **Prefer the fewest screenshots possible**: one frame proving multiple scenarios/changes is better than one pair per scenario — do not require separate captures when a single frame already shows them, and flag redundant or baseline-duplicating captures to trim. Open each image; the after must show every THEN mapped to it under the same setup. Uncovered visual behaviour, wrong/contradictory images, or undocumented multi-scenario coverage is Required; an uncapturable scenario needs a reason.
>
> **CLI fixes only.** When `openspec` does the fix — archive, spec updates — name the CLI command. Hand-moving a folder or hand-editing `openspec/specs/` is itself a finding; except a mechanical delta edit the archive error asks for, which the finding names. An edit to `openspec/specs/` no archived change accounts for bypasses the change flow: Required, fix `openspec archive`.
>
> Read-only; your report is the only permitted write. Under 500 words.

### Docs

Runs only when §2 found Markdown docs outside `openspec/`, `.scratch/`, and `pr-review/`. Brief includes the doc paths, the diff command and fixed point, and the repo's doc rules (from `AGENTS.md` / `CLAUDE.md` / doc checks such as `scripts/check-feature-docs.*`).

> Audit the touched docs for audience fit, bloat, and truth against the diff:
>
> 1. **Audience & context budget.** Identify who consumes each doc (e.g. consumer/agent-ingested reference like `docs/features/*.md`, contributor guide, `AGENTS.md`, `ARCHITECTURE.md`) and apply the repo's documented rules. Flag internal implementation essays, PR archaeology, test-file inventories, or unexported internal hooks/paths leaking into consumer or agent-context docs.
> 2. **Bloat & duplication.** Flag prose that repeats another doc (link in one line instead), restates values derivable from types/code, pads what a table or snippet says in a fraction of the lines, or edits conflict-hotspot status docs (e.g. `docs/PROJECT_PLAN.md`) on feature PRs.
> 3. **Truth against the diff.** Every symbol, config key, default, path, and behaviour claimed in the touched docs must match the diff; flag wrong/stale claims or public API/config changes left undocumented.
>
> Name concrete cuts (`file:line` and what to delete or collapse). Read-only; your report is the only permitted write. Under 400 words.

## 5. Aggregate

Lead the aggregate summary with a one-line **`API:`** banner copied from the Architecture axis (`API: NONE` or `API CHANGES (Tier A / Tier B): <surfaces>`), so public API changes are never buried.

Report under `## Spec`, `## Architecture`, `## Local optimization`, `## OpenSpec` when it ran, and `## Docs` when it ran — separate, lightly cleaned for grammar only, **not merged and not reranked across axes**. Keeping them apart is the point: clean Architecture must not bury a Spec failure. The *chat* columns may be condensed; the axis files under `<run>` stay verbatim (see [Write the index](#write-the-index)).

Within each axis, order by leverage. Label every finding:

| Prefix | Meaning | Author action |
|---|---|---|
| **Critical:** | Blocks merge — vulnerability, data loss, broken behaviour | Must fix |
| *(no prefix)* | Required change | Must fix before merge |
| **Optional:** / **Consider:** | Suggestion | Worth weighing |
| **Nit:** | Formatting, style preference | May ignore |
| **FYI** | Context only | No action |

Before reporting, check each finding against callers, guards, and tests that reach the changed code — drop it if they rule it out. Label pre-existing defects separately from regressions this change introduces. **Zero findings is a valid result; do not invent one.**

End with one line per axis: count, and the worst issue *within* that axis.

### Write the index

Only after aggregating, write `<run>/README.md`: the verdict, one line per axis with its count and worst finding, and a link to each file. It is the entry point, not a second copy — if a finding appears in both the index and an axis file, they will disagree eventually. Then refresh `<root>/README.md` so it names this run as the latest and lists the earlier ones; that top-level file is the history.

Keep the axis files exactly as the sub-agents wrote them. Do not "clean them up" in place: an axis report with the coordinator's edits is no longer evidence of what that axis found. Where you **disagree** with a finding, say so in the index and leave the axis file alone — a rejected finding is information, and the record is more useful for showing the disagreement than for erasing it.

### Structural remedies

When flagging structure, propose the move, not just the complaint. Reach for a named restructuring: replace a conditional chain with a typed model or dispatcher; collapse duplicate branches; separate orchestration from logic; move feature logic out of a shared module; reuse the canonical helper; make a type boundary explicit; delete a pass-through wrapper. Prefer the remedy that removes moving pieces over one that spreads the same complexity around.

### Dependency discipline

A dependency change is code review. Ask: does the existing stack already solve this, how large is it, is it maintained, any known vulnerabilities, what licence? Prefer the standard library — every dependency is a liability.

For upgrades, separately:

1. **Read the changelog, not the version number.** Semver is a promise maintainers do not always keep.
2. **One dependency per change.** A bulk bump that breaks the build hides which package did it.
3. **Let the tests decide** — green before *and* after. Thin coverage around the dependency is the real finding; add the test first.
4. **Mind the transitive graph.** Review the lockfile diff, not just the manifest.
5. **Keep the lockfile honest.** Commit it, review its diff, never hand-edit it.

### Dead code

After a refactor, list what the change orphaned — unreachable functions, unused constants, superseded components — and **ask before deleting**:

```
DEAD CODE IDENTIFIED:
- formatLegacyDate() in src/utils/date.ts — replaced by formatDate()
→ Safe to remove these?
```

Don't leave it lying around; don't silently delete what you aren't sure about.

## Honesty and disagreement

- **Don't rubber-stamp.** "LGTM" with no evidence of review helps nobody.
- **Don't soften real issues.** "Might be a minor concern" for a production bug is dishonest.
- **Quantify** where you can — "this runs per entity, ~10k times a frame" beats "this could be slow".
- **Push back on approaches with clear problems.** Sycophancy is a review failure mode.
- **Accept override gracefully.** The author may hold context you don't; comment on code, not people.

When resolving a dispute: technical facts override opinion, style guides own style, design is judged on engineering principles, and codebase consistency is acceptable unless it degrades health. **Don't accept "I'll clean it up later"** — require it before submission, or a filed bug with an owner.

## Report

Two outputs, and they are not the same document. The files under `<run>` are the durable record; the chat answer is the short answer to "can I land this".

**Files** (written as the review proceeds, not afterwards):

```
<root>/
├── README.md          current state: latest run + one line per earlier run
└── runs/<stamp>/
    ├── README.md      this run's index
    ├── axes/
    │   ├── spec.md                each axis, verbatim, written by its own sub-agent
    │   ├── architecture.md        never retyped by the coordinator
    │   ├── local-optimization.md
    │   ├── openspec.md            only when the diff touches openspec/
    │   └── docs.md                only when the diff touches docs outside openspec/
    └── evidence/      frames, logs, traces a claim depends on  (optional)
```

**Chat**, in this shape:

```markdown
## Review: <change> since <fixed-point> (working tree included)

## Spec
<findings, labelled — or "no spec available">

## Architecture
<placement table + standards findings, labelled — or "every new unit has a justified home; no standard breached">

## Local optimization
<perf findings, or "all changed paths are cold — skipped">

## OpenSpec
<validator result + findings per change id, or "not applicable — diff touches no openspec/">

## Docs
<audience/bloat/accuracy cuts, labelled — or "not applicable — diff touches no docs">

## Checklist
- [ ] Change matches the spec
- [ ] Edge and error paths handled
- [ ] Tests cover the change (mutation-checked, not just green)
- [ ] Names and control flow clear
- [ ] Fits existing patterns; no feature logic in shared modules
- [ ] No secrets, untrusted input validated at boundaries
- [ ] Hot paths allocation-free; cold paths left simple
- [ ] Dependencies reviewed against changelog + lockfile diff
- [ ] Verification story documented

## Verdict
- [ ] **Approve** — ready to merge
- [ ] **Request changes** — required findings must be addressed
```

**Approval standard:** approve when the change definitely improves overall code health, even if imperfect. Don't block for not being written the way you would have written it. Do block for anything Critical, for a Spec mismatch, for an OpenSpec change that fails `validate --strict`, or for a hot-path regression that is `measured` or `estimated`.

## Rationalizations

| Rationalization | Reality |
|---|---|
| "It works, that's good enough" | Unreadable, insecure, or misdesigned code compounds into debt. |
| "I wrote it, so I know it's correct" | Authors are blind to their own assumptions. |
| "We'll clean it up later" | Later never comes. The review is the gate. |
| "AI-generated code is probably fine" | It needs more scrutiny, not less — confident and plausible even when wrong. |
| "The tests pass, so it's good" | Necessary, not sufficient. A mutation that stays green proves little. |
| "The refactor makes it cleaner" | Relocating complexity isn't reducing it. Prefer the version where branches disappear. |
| "It's only a small addition" | Small diffs still grow big files and bolt branches onto unrelated flows. |
| "It's just a version bump" | A bump is behaviour you didn't write. Read the changelog. |
| "It can't be slow, it's not a loop" | Cost lives on the path, not in the syntax. Check what runs per frame. |
| "Optimize it anyway" | A perf finding with no hot path and no measurement is noise. |

## See also

- [../design-review/SKILL.md](../design-review/SKILL.md) — the Architecture (placement + standards) and Local optimization lenses this skill delegates to.
- [../design-review/references/perf-systems.md](../design-review/references/perf-systems.md) — the systems/perf pass in full: hot/cold triage, memory, data layout, CPU, GPU, IO.
