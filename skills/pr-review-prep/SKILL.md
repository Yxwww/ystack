---
name: pr-review-prep
description: >-
  Interactive human PR review prep anchored to the reviewer's per-repo
  architecture mental model. Use when the user wants to review a PR ("review
  #X", "next one in the chain"), onboard into unfamiliar code touched by a PR,
  or inspect/update their architecture model ("show my architecture model",
  "explain an area", "mark an area known"). Not for diff-only automated review
  (use code-review) or live browser dogfooding/proof reports (use pr-dogfood).
compatibility: >-
  Requires `gh` for PR metadata. Optional: `rex` for airdropped shells and
  preview tabs, `agent-browser` for the live smoke load, and Orca inline visuals
  when `$ORCA_CHAT_SCRATCH_DIR` is set; plain terminals get an ASCII map.
---

# PR Review Prep

Turn the first 3–4 setup turns of an interactive PR review into one turn, anchored
to the reviewer's own architecture mental model. For areas the reviewer knows well,
give the **delta**; for **fog of war** areas, bridge from the nearest known **anchor**
with a visual system map before diving into the diff.

The body below airdrops a Rex shell into the checkout, starts and verifies a
persistent LAN preview for the PR's demo/app, renders a visual system overview
and UI evidence, audits design traps and repo invariants, and delivers a scannable
Reviewer Brief with a guided reading order.

If the user asks to inspect or edit their model without a PR (`show my architecture model`,
`mark <area> ...`, `explain <area>`), read [`references/mental-model.md`](references/mental-model.md)
and jump straight to [On-demand follow-ups](#6-on-demand-follow-ups).

## 1. Resolve PR, checkout, Rex airdrop, and mental model (parallel)

Run these together before writing anything:

1. **Resolve the PR & check for an unmerged base PR** (by number/URL first — never rely on a local branch name alone):
   ```bash
   gh pr view <num> -R <owner/repo> --json number,title,body,state,isDraft,url,headRefName,baseRefName,headRefOid,mergeable,reviewDecision,additions,deletions,changedFiles,files,reviews,statusCheckRollup
   ```
   - **Stacked PR gate:** if `baseRefName` is not the repo's default branch (`main`/`master`), walk open base PRs (`gh pr list -R <owner/repo> --head <baseRefName> --state open --json number,title,url,baseRefName,isDraft,mergeable`) to the bottom-most open base PR. Unless the user explicitly asked to skip the base or invoked `next`, **flag the stack in one line and review the bottom-most open base PR instead** (airdrop Rex, visual overview, and brief for that base PR, noting the originally requested PR can follow via `next`).
2. **Locate the checkout & airdrop Rex:** check `git worktree list` in the repo (and
   any local workspace folders for that repo) for `headRefName`.
   - If a worktree exists on that branch, **immediately airdrop a Rex window** there
     without stealing focus — use the `rex-airdrop` skill's `airdrop.sh` if installed,
     otherwise `rex window new -s <session-id> -c <worktree-path> --focus=false`:
     ```bash
     airdrop.sh <worktree-path> "PR #<num> <short-topic>"
     ```
   - If no worktree exists, note it in one line and offer to check it out (ask before
     creating a worktree).
3. **Load the Architecture Mental Model:** read [`references/mental-model.md`](references/mental-model.md)
   and load the repo's mental-model file (cold-start seeding it in the same turn if absent).
   Classify every subsystem the PR touches:
   - **Known (`solid` / `familiar`)** — run the drift check against `last_sha`. If
     structural commits landed since the last visit, mark it **`drifted`** and prepare
     a 2-line catch-up delta.
   - **Fog of war (`unknown` / `glanced`)** — identify the nearest known **anchor**
     subsystem and trace the data/control-flow edge connecting anchor → fog-of-war area.
4. **Read the diff and its architectural neighbourhood:** read the changed production,
   test, and doc files plus their callers, owned state, and boundary interfaces in the
   checkout so every claim is code-verified. When the PR calls or references an upstream
   dependency, package, or reference app, read its **source repo** (path named in the
   repo's `AGENTS.md` or repo dev skill) rather than digging into compiled `node_modules/`
   or `dist/` builds.
5. **Start & verify a persistent preview for the target demo/app** *(whenever a local
   checkout exists and the repo has a runnable web/UI app)*:
   - **Identify the target demo/app** from the PR body, evidence notes, or active
     project scope per the repo's `AGENTS.md` or repo dev skill (e.g. the project's
     canonical demo app or a specific demo fixture — never silently fall back to an
     unconfigured default when the PR targets a specific one).
   - **Wire gitignored local dev config/auth & repro overrides:** check whether the
     worktree already has the local config/auth file the app needs (path and format
     named in the repo's `AGENTS.md` or repo dev skill, e.g. a gitignored dev config or
     `.env.local`). If missing, copy the matching gitignored config from a sibling
     checkout, and if reproducing or verifying the PR requires minimal test
     overrides that aren't on `master` yet (e.g. a few runtime override values the
     PR's evidence harness used), add them in that gitignored dev config so the
     change is actually visible live. Verify with `git check-ignore` and
     `git status` that the working tree stays clean, and never commit credentials.
   - **Run persistently on LAN:** reuse a dev server already running for this worktree;
     otherwise start one bound to `0.0.0.0` on a free port (`--host 0.0.0.0 --port <port> --strictPort`)
     inside a **persistent Rex tab** in the PR's Rex session without stealing focus:
     ```bash
     rex window new -s <session-id> -c <worktree-path> --focus=false --keep-open "dev-<port>" -- <dev-cmd>
     ```
     Never rely on an ephemeral per-turn background job that dies when the turn ends,
     and never kill other running servers. (Only fall back to a detached process if
     Rex is unavailable.)
   - **Verify it actually works & capture a 2-step click-path before reporting:**
     1. Confirm the server responds `200 OK` on the LAN IP (`http://<lan-ip>:<port>/`)
        and that any local config script (e.g. a runtime-config endpoint) returns
        its real content type (`text/javascript`, not an SPA HTML fallback).
     2. Run a quick headless smoke load against the target URL (including the PR's
        relevant route/query params, e.g. `?<param>=<value>`) with `agent-browser` (one
        session, closed cleanly afterward) to confirm the target demo/app actually loads
        and renders with zero auth failures, page errors, or fatal console errors. Fix
        any config/boot issue before handing the URL to the reviewer, and note the
        exact 1–2 click steps to exercise the change (or compare `before` vs `after`).

**Completion criterion:** Every touched subsystem is classified (`known` / `drifted` /
`fog of war`), every fog-of-war area has a named known **anchor** (or top-level entry
point if the repo is brand new), any runnable UI preview is live and verified on the
target demo/app, and you can state in one sentence what breaks if this PR is reverted.

## 2. Audit design traps & repo invariants

Check all eight before writing the brief so red flags surface on turn 1:

1. **Public API changes & defaults (always highlight)** — Audit every **added,
   updated, or removed** public API surface against **both `baseRefName` and the
   latest published release tag** (`git tag --sort=-creatordate | head -n 1`). The
   repo's `AGENTS.md` or repo dev skill defines which public surfaces to audit
   (exports, config keys/defaults, service methods, extension points, URL
   routes & query params, CSS/DOM hooks, and consumer doc contracts).
   **Breaking / Contract API Change** and **Additive Opt-In API Change** are
   defined in [`../code-review/SKILL.md`](../code-review/SKILL.md)
   (`Public API changes`); if the repo defines its own terms, follow the repo.
   Flag options inferable from runtime/domain data with zero
   config, overlapping/duplicate option names, silent default changes affecting
   existing consumers, unapproved **breaking / contract** API changes, and any API change that
   isn't clearly warranted.
2. **State & caching lifetime** — Flag module-level mutable stores, singletons, or
   `Map`/`WeakMap` caches that outlive an app/instance when an owning instance service
   exists.
3. **Ownership, coupling & reference-app parity** — Check module/package boundaries:
   flag circular imports, extension points used merely to pass a callback, or feature
   logic leaked into shared core modules. When a PR introduces a new URL contract,
   browser-API write (e.g. `history.replaceState`), or edge-case fallback, check
   whether the reference app / sibling repos named in the repo's `AGENTS.md` or repo dev
   skill actually support or need that behaviour before locking in a workaround.
4. **Primitives & dependency contracts over workarounds** — Flag hand-rolled hacks when
   platform primitives (`Intl`, standard CSS/DOM) or existing repo helpers/components
   already solve it. Whenever the PR adds or edits dependency/library calls, verify them
   against the **dependency's source repo** (path named in the repo's `AGENTS.md` or repo
   dev skill; never `node_modules/`) and flag global wipes, destroy-and-recreate where an
   in-place update/move API exists, internal API reliance, unverified reset/stale-handle
   semantics, or mock-only tests of dependency contracts.
5. **Stacking, slicing & open-PR collisions** — If `baseRefName` is not the default
   branch, state **why** it is stacked (real runtime code dependency at `file:line` vs
   incidental conflict) and whether it can be unstacked. Flag PRs sliced too finely
   (internal plumbing separated from its only UI caller). Also scan open PRs in the
   repo touching the same files/docs/seams (`gh pr list --state open`) to surface
   merge-order or architectural overlaps on Turn 1.
6. **Cold-path clarity & PR/doc drift** — Flag deeply nested inline factory/resolver
   chains in setup/`init()`, dead or misleading helper names, internal-heavy consumer
   docs, stale PR titles/bodies that no longer match `HEAD`, or unverified claims.
7. **Visuals & CI** — Open and visually inspect any before/after or visual-test
   baseline images referenced in the PR (broken icons, alignment, viewport, missing
   detail), verify what ran locally vs CI, and surface failing or pending checks.
8. **Recorded repo invariants & taste** — Check the diff against every rule under
   `## Taste & Invariants` in the repo's mental-model file.

## 3. Build the Visual Overview

Visuals carry structure faster than prose. Read [`references/visual-brief.md`](references/visual-brief.md)
and generate a visual overview whenever the PR crosses a **seam**, touches a **fog of
war** or **drifted** area, sits in a PR stack, or has UI/visual changes (skip only for
trivial 1-file mechanical diffs in a `solid` area).

The visual answers four questions at a glance:
- **Where in the system does this live?** (Zoomed subsystem diagram distinguishing
  `known`, `drifted`, `fog of war`, and `changed in this PR`, with directional edges.)
- **What seam or flow changes?** (Before → After flow or PR stack strip when relevant.)
- **What changed visually?** (Side-by-side PR screenshots/baselines when UI changed.)
- **Where should I read first?** (Numbered 2–4 stop **reading order** by data flow.)

Adapt to the host environment:
- **`$ORCA_CHAT_SCRATCH_DIR` set:** write one self-contained HTML + inline-SVG page
  (zero external CDN scripts so diagrams and local images coexist) and embed it via
  `::orca-visual`.
- **Plain terminal (no `$ORCA_CHAT_SCRATCH_DIR`):** place a compact ASCII system map
  (≤18 lines, ≤76 columns) inside Section 1 of the brief, and offer `visual` to open
  an HTML overview in the browser.

## 4. Output: Architecture-Anchored Reviewer Brief

**Tone:** Relaxed, chill, and curious — like two teammates exploring what got built
together, noticing interesting choices, and wondering aloud where something feels
clever or a bit awkward. Stay sharp and concrete (still verify everything against the
code and run all 8 checks), just drop the stiff audit-report voice. Format every PR
mention as a clickable Markdown link with its full URL.

```markdown
**[repo#<num>](<url>)** — `<title>` (`<headRefName>` → `<baseRefName>`, `<head7>`, <Draft|Ready>)
**Rex:** <added window / created session> `<label>` in `<worktree-path>` (<clean|dirty>)
**Preview:** `http://localhost:<port>/<path-or-query>` · LAN `http://<lan-ip>:<port>/<path-or-query>` (`<target-demo>`, verified live in Rex tab `<tab>`) *(omit if non-UI or no checkout)*
**Model:** Known: `<areas or none>` · Fog of war: `<areas or none>` · Drifted: `<areas or none>` · **API:** `<None | +N added / ~N updated / -N removed>` *(omit Drifted if none; note if freshly seeded)*

<::orca-visual{file="..." title="..."} when in Orca, or compact ASCII system diagram in terminal>

### 1. What's going on here
- **The story:** 2–4 relaxed, plain-English sentences explaining *what we already had → why it changed → what this PR does* (e.g., *"We already had search suggestions for empty Search. Now the empty Directions field needs the same list, so this PR pulls it out where Directions can reuse it without Search's side effects."*). Skip file paths, symbol soup, and line counts here — save those for the pointers below.
- **Quick tour of `<fog-of-war>` (from `<anchor>`):** *(Only for fog-of-war areas.)* 1–3 easy-going sentences on what `<area>` is for and how it hooks into `<anchor>`.
- **What moved since last time:** *(Only if a known area drifted since `last_sha`.)* 1–2 casual lines on what shifted structurally since you last looked.
- **Visuals:** <1–2 line summary from looking at the PR screenshots/baselines, or "No visual change">.

### 2. Interesting choices & things worth a closer look
- **Questions / trade-offs:** 1–3 curious, honest questions about the design, naming, ownership, or stacking — the judgment calls only you can make.
- **Spotted along the way:** Concrete quirks, bugs, dependency/library API mismatches (flagging any global wipes, destroy-and-recreate, internal API reliance, or mock-only dependency checks when touching library calls), or polish nits with `file:line` (or "Looked clean across all 8 checks").

### 3. API changes & anything external *(always highlight)*
- If **any** public API changed (export, service method, config key, option/type field, extension point, event, or default), put a crisp, scannable callout or table right here:
  - `Symbol / Option | Change (Added / Updated / Removed) | vs. latest release | Worth it?`
  - Plus a chill 1-line take on blast radius for existing apps and whether each change earns its keep.
- If nothing external changed, say so plainly: `Nothing external — all internal.`

### 4. Why it's stacked on `<baseRefName>` *(omit if base is the default branch)*
- Real code dependency (`file:line`), or "Just an incidental conflict in `<file>` — easy to unstack."

### 5. Where to poke around
- **Good reading order in Rex:** 2–4 stops following the flow (`1. <entry seam> → 2. <core logic> → 3. <caller/UI> → 4. <key test>`), skipping boilerplate.
- **What's verified:** <unit / visual / live browser — vs just read>.
- **Remote (`<head7>`):** `<MERGEABLE|CONFLICTING>`, CI `<X/Y pass|fail|running>`, reviews `<status>`.

Reply **`before`** (temporarily revert locally to repro live), **`walkthrough`** (tour stop by stop), **`explain <area>`** (explore a fog-of-war area), **`lan <demo>`** (switch demo/restart preview), **`next`** (next PR in stack), or **`done`** (clean up & update map).
```

## 5. Update the Mental Model

Follow [`references/mental-model.md`](references/mental-model.md) for update rules:

- **After delivering the initial brief:** log the PR in `## Recent Reviews` and add any
  brand-new fog-of-war areas as `glanced` (leaving already-known levels unchanged).
  Never auto-promote an area to `familiar` or `solid` just for printing a brief.
- **During or at the end of the review** (when the user completes a `walkthrough` or
  `explain`, makes an architectural ruling, approves/wraps up, or replies `update map`
  / `mark <area> ...`):
  - Promote reviewed areas (`glanced` → `familiar` → `solid`), updating `last_pr`,
    `last_sha`, and 1–2 lines of crisp invariants/seams.
  - Record any new repo-specific rule or trap the user caught under `## Taste & Invariants`.
  - Capture unresolved fuzzy spots under `## Open Questions` for the next review in
    that area.
  - Report the update in one line.

## 6. On-demand follow-ups

- **`lan [demo]` / "serve on local network":** start, restart, or switch the
  persistent Rex-hosted LAN preview (`0.0.0.0` on a free port, never killing unrelated
  servers) for the requested or PR-target demo/app, wire any gitignored config/auth,
  verify it boots cleanly on the LAN URL with zero auth/page errors, and print both
  localhost and LAN URLs plus which demo/config is loaded.
- **`walkthrough` / "walk me through it":** tour the PR in **reading order** (entry
  seam → state/logic → side effects/UI → tests), 1–2 stops per turn, anchoring each
  stop to the system map and updating the mental model as areas click.
- **`explain <area>` / "zoom into <area>":** give a focused architectural primer on a
  fog-of-war subsystem (responsibility, lifecycle, key files, invariants, gotchas,
  and a visual diagram bridged from known anchors), then offer to mark it `familiar`.
- **`map` / "show my architecture model":** render a visual coverage overview of the
  repo's tracked subsystems (`solid`, `familiar`, `drifted`, `glanced`, `fog of war`),
  recorded invariants, and open questions.
- **`mark <area> <solid|familiar|glanced|fuzzy>` / `update map`:** adjust familiarity
  directly or save an invariant/open question.
- **`visual` (outside Orca):** write the self-contained HTML overview to a temp file
  and open it in the default browser.
- **`before` / "undo the change" & `restore`:** temporarily revert the PR's production
  file(s) in the working tree to `<baseRefName>` (`git checkout origin/<base> -- <files>`
  followed by `git reset HEAD -- <files>` so changes stay unstaged and never commit)
  so Vite/HMR lets the reviewer reproduce the unfixed bug live on the running preview
  URL; `restore` runs `git checkout HEAD -- <files>` to bring the PR back.
- **`done` / "merged, clean up":** verify PR state if merged, restore any temporary
  `before` working-tree diff, remove temporary gitignored dev overrides/config added
  for the review, stop the preview dev server and close its Rex tab, and update the
  architecture mental model (promoting reviewed areas + recording any new invariants
  or follow-up tickets) in one turn.
- **`next` / "next one in the chain":** find the next dependent PR
  (`gh pr list --base <current-headRefName>`) and run this skill for it immediately.
