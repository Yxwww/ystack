# Architecture Mental Model

Per-repo ledger tracking what the reviewer already understands well, what has drifted
since they last looked, and what remains **fog of war**. Keeps PR briefs delta-focused
for known areas and anchor-bridged for unfamiliar ones.

## Storage path resolution

Resolve the root directory in order:

1. `$ARCH_MAP_DIR` environment variable, if set and non-empty.
2. `dir` field in `~/.agents/arch-map/config.json` (e.g. `{"dir": "~/Notes/Architecture"}`),
   expanding leading `~`. This lets the reviewer store maps inside an Obsidian vault or
   synced notes folder without editing the skill.
3. Default: `~/.agents/arch-map`.

Per-repo file path: `<root>/<owner>/<repo>.md` (lowercase `<owner>` and `<repo>`).
Create parent directories on write. Keep the file clean, plain Markdown so a human can
browse or hand-edit it anytime.

## File schema

Keep each repo file concise (target **<150 lines**) so it loads cheaply on every review.

```markdown
---
repo: <owner>/<repo>
default_branch: <main|master>
updated: <YYYY-MM-DD>
---

# <repo> — Architecture Mental Model

## Subsystems

| Area | Paths | Familiarity | Last PR | Last SHA | Updated | Core mental model (1–2 sentences) |
|---|---|---|---|---|---|---|
| `<area-slug>` | `src/foo/, src/bar/` | `solid` | #123 | `a1b2c3d` | 2026-01-10 | Owns X lifecycle; delegates Y to `<other-area>`. |

## Seam Map
- `<area-a>` → `<area-b>`: <data/control contract in one line>
- `<area-b>` → `<area-c>`: <data/control contract in one line>

## Taste & Invariants
- <Repo-specific architectural rule, boundary invariant, or recurring trap caught in reviews>

## Open Questions
- `<area-slug>`: <Specific fuzzy spot to clarify next time a PR touches this area>

## Recent Reviews
- <YYYY-MM-DD> [#<num>](<url>) — <areas touched>: <1-line takeaway>
```

## Familiarity levels

| Level | Meaning | How `pr-review-prep` responds |
|---|---|---|
| `solid` | Deep intuition; owns or recently reviewed carefully. | **Delta only.** Skip basics; highlight broken invariants, subtle edge cases, and judgment calls. |
| `familiar` | Understands role and main seams; may miss deep internals. | **Delta + brief seam reminder** when the PR changes internals. |
| `familiar (seeded)` | Inferred during cold-start from PR history, not yet confirmed. | Treat as `familiar`, but note `(seeded)` in the header so the reviewer can downgrade if rusty. |
| `drifted` | Was `solid`/`familiar`, but significant structural commits landed since `Last SHA`. | Give a **2-line drift catch-up** before the PR delta, then refresh `Last SHA` after review. |
| `glanced` | Seen in a brief or skimmed once; not yet internalized. | Treat as **fog of war** — bridge from nearest known **anchor**. |
| *(unlisted)* | Never visited (`fog of war`). | **Full onboarding bridge** from nearest known **anchor** + highlight as fog of war in the visual map. |

## Cold-start seeding (when the file does not exist)

Do not block the PR review or interrogate the user to fill out a blank form. Seed the
map silently in parallel during Step 1:

1. **Discover the subsystem map** from the repo's own sources of truth:
   - Read top-level architecture docs if present (`ARCHITECTURE.md`, `AGENTS.md`,
     `CLAUDE.md`, `docs/architecture*`, `packages/*/package.json`, or top-level
     `src/*/` layout).
   - Group into **6–15 human-meaningful subsystems** (product/domain seams, not every
     tiny leaf directory).
2. **Infer already-known areas** from recent GitHub activity (fast, bounded queries):
   ```bash
   gh pr list -R <owner/repo> --author @me --state all --limit 20 --json number,mergedAt,files
   gh pr list -R <owner/repo> --search "reviewed-by:@me" --state all --limit 20 --json number,mergedAt,files
   ```
   - Areas appearing in ≥2 authored/reviewed PRs in the last 90 days → `familiar (seeded)`
     with the most recent PR number and current `HEAD` (or merge commit) SHA.
   - All other discovered subsystems → leave unlisted (or list with familiarity
     `fog of war` in `## Seam Map` only) so fog of war stays explicit without cluttering
     the table.
3. **Write the initial file** and mention `(freshly seeded from recent PRs)` once in
   the brief's `**Model:**` line so the reviewer can correct any row.

## Drift detection (for known areas)

Whenever a PR touches a subsystem marked `solid` or `familiar` that has a recorded
`Last SHA`, check whether the ground shifted underneath the reviewer:

```bash
git -C <worktree-path> log --oneline <last_sha>..<baseRefName> -- <area-paths>
```

Flag the area as **`drifted`** when **any** of the following hold:
- ≥4 non-test, non-doc commits touched `<area-paths>` since `<last_sha>`, OR
- New files were added/removed or public exports/types changed in `<area-paths>`, OR
- `Updated` is older than 60 days and ≥1 non-trivial commit landed there.

When `drifted`: inspect `git diff --stat <last_sha>..<baseRefName> -- <area-paths>` (and
the commit subjects) to write a sharp 1–2 line **Drift catch-up** explaining what
changed structurally before showing the current PR's delta.

If `<last_sha>` is unreachable (shallow clone or rebased history), skip drift detection
quietly and refresh `Last SHA` after this review.

## Update discipline

- **Never fabricate mastery.** Delivering a brief proves the *agent* read the code, not
  that the *reviewer* internalized it. On the initial brief:
  - Append a 1-line entry to `## Recent Reviews` (cap at 20 newest entries).
  - Add newly encountered fog-of-war areas as `glanced` with a 1-sentence summary of
    what they own, without altering existing `solid`/`familiar` rows.
- **Upgrade familiarity only on real engagement:**
  - Reviewer completes a `walkthrough` or `explain <area>` → offer or apply `familiar`.
  - Reviewer makes substantive architectural comments/decisions, approves the PR, or
    explicitly says `mark <area> solid` / `update map` → update `Familiarity`, `Last PR`,
    `Last SHA` (to the PR's head or base SHA), `Updated`, and crisp 1–2 sentence model.
- **Harvest taste automatically:** Whenever the reviewer points out a design preference,
  layering rule, or recurring bug during a review, add one terse bullet under
  `## Taste & Invariants` (deduplicating against existing bullets) and confirm in one
  line.
- **Clear resolved questions:** When a review answers an item in `## Open Questions`,
  fold the answer into the subsystem's summary and remove the open question.
