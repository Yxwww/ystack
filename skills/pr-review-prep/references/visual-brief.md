# Visual Overview Specification

Visuals turn a wall of file paths into an immediate mental picture: where the PR sits
in the system, what the reviewer already knows vs **fog of war**, what **seam**
changed, what changed on screen, and the **reading order** to open in Rex.

## 1. Environment selection

Check whether `ORCA_CHAT_SCRATCH_DIR` is set and writable:

- **Set (Orca inline visual):** write one self-contained HTML file directly in
  `$ORCA_CHAT_SCRATCH_DIR` with a fresh filename (`pr-<num>-overview-<4hex>.html`,
  under 512 KB), then embed it on its own line in the brief:
  ```
  ::orca-visual{file="pr-<num>-overview-<4hex>.html" title="PR #<num> — Architecture & Overview"}
  ```
- **Unset (plain terminal / standalone CLI):**
  - Embed a compact ASCII Architecture & Fog-of-War Map directly in Section 1 of the
    Markdown brief (≤18 lines, ≤76 columns wide so it never wraps).
  - If the user replies `visual`, write the same self-contained HTML file to
    `/tmp/pr-review-<repo>-<num>.html` and open it with `open` (macOS) / `xdg-open`.

## 2. Orca HTML + inline SVG page rules

Build the page with **pure HTML + CSS + inline SVG only — zero external CDN scripts,
libraries, or remote fonts**. This guarantees offline reliability, zero diagram-syntax
failures, and full compatibility with local `<img>` screenshots on the same page.

Respect Orca's inline-visual host rules:
- Use Orca's live theme variables with ordinary-browser fallbacks everywhere:
  `var(--background, #ffffff)`, `var(--foreground, #171717)`, `var(--card, #f8fafc)`,
  `var(--border, #e2e8f0)`, `var(--muted, #f1f5f9)`, `var(--muted-foreground, #64748b)`,
  `var(--accent, #eff6ff)`, `var(--accent-foreground, #1e40af)`, `var(--radius, 8px)`,
  `var(--font-sans, system-ui, sans-serif)`, `var(--font-mono, ui-monospace, monospace)`,
  `var(--chart-1, #2563eb)`, `var(--chart-2, #16a34a)`, `var(--chart-3, #d97706)`,
  `var(--chart-4, #9333ea)`, `var(--chart-5, #dc2626)`.
- Never redefine Orca's tokens on `:root` (use custom names like `--tone-known`).
- Never use `100vh`; let content determine height.
- No outer page card, outer border, max-width centering, or side padding on `html`/`body`
  (left edge lines up with chat text). Give inner distinct boxes ≥16px padding and
  `var(--radius, 8px)` corners.

## 3. Page bands (omit any empty band)

Keep the page crisp, dense, and scannable — one glance should orient the reviewer.

### Band A — Architecture & Fog-of-War Map (inline SVG)

Show **4–9 subsystem nodes** zoomed around the PR: every touched subsystem, its nearest
known **anchor**(s), and immediate upstream callers / downstream dependencies. Do not
draw the entire repo.

Visual encoding (always include a compact inline legend):
- **Known (`solid` / `familiar`)**: solid border (`var(--chart-2, #16a34a)` or muted
  slate), calm card surface, small `KNOWN` pill.
- **Drifted**: solid amber border (`var(--chart-3, #d97706)`), `DRIFTED` pill.
- **Fog of war (`unknown` / `glanced`)**: dashed purple/blue border
  (`stroke-dasharray="6 4"`, `var(--chart-4, #9333ea)`), `FOG OF WAR` pill so unfamiliar
  territory jumps out immediately.
- **Touched by this PR**: bold 2.5px border + `THIS PR` accent pill + compact stat
  (`+42 / -11`) inside the node. (A node can carry both `FOG OF WAR` and `THIS PR` —
  that is the exact spot needing the most reviewer attention.)
- **Edges (directional SVG arrows with `<marker>`)**:
  - Existing unchanged seam: thin muted line (`var(--border)` / `var(--muted-foreground)`).
  - New or modified seam in this PR: thicker accent line (`var(--chart-1, #2563eb)`)
    with a short 2–4 word verb label (e.g., `emits state`, `new option`, `cached lookup`).

SVG hygiene:
- Use an explicit `viewBox="0 0 840 <height>"` and `width="100%"` so it scales cleanly
  at any chat width.
- Keep node text short: **subsystem name** (bold), **1-line role** (muted, ≤34 chars),
  and status pill(s). Never let text overflow a box; size boxes generously (≥170×74px).

### Band B — Seam Delta or PR Stack Strip (conditional)

Include whichever helps most (or both if short):
- **Before → After flow** (when the PR changes a lifecycle, caching model, or data
  pipeline): 2-column comparison card showing `Before` (muted) vs `After` (accent),
  highlighting the exact invariant or allocation/boundary that changed.
- **PR Stack Strip** (when `baseRefName` is not the default branch): horizontal chain
  `[default] ──▶ [#base] ──▶ [#this PR]` with an edge badge: `code dep` (real runtime
  dependency) or `conflict-only` (can unstack).

### Band C — Visual Evidence Gallery (conditional — UI/rendering PRs)

When the PR includes or generates before/after screenshots, Storybook captures, or
visual-test baselines:
- Copy the local image files into `$ORCA_CHAT_SCRATCH_DIR` under fresh names
  (e.g. `pr-<num>-before.png`, `pr-<num>-after.png`) — never base64-encode them.
- Render them in a responsive 2-column CSS grid (`Before` | `After` or `Baseline` |
  `Diff`) with crisp captions noting viewport/theme and any defect spotted during Step 2.
- If the images live only on GitHub (not on disk), download them to
  `$ORCA_CHAT_SCRATCH_DIR` first (e.g. via `gh api` / `curl` when authenticated) so
  Orca embeds them cleanly; never rely on remote network fetches from inside the HTML.

### Band D — Guided Reading Order

Compact 2–4 row numbered strip (`1` → `2` → `3` → `4`) ordered by **data/control flow**
(entry seam → core transform/state → caller/UI → highest-signal test):
- Badge: step number + `KNOWN` / `FOG` / `DRIFTED` tag.
- Monospace `path/to/file.ts : symbolName` + 1-line "what to look for here".

## 4. Terminal ASCII diagram rules (outside Orca)

When `$ORCA_CHAT_SCRATCH_DIR` is unset, put a clean ASCII system diagram directly in
Section 1 of the brief:

```text
  [KNOWN] AnchorSubsystem ──(calls)──▶ [FOG *PR*] NewSubsystem
                                             │
                                       ══(new seam)══▶ [KNOWN *PR*] SharedStore
```

- Markers: `[KNOWN]`, `[DRIFTED]`, `[FOG]`, and `*PR*` on modified nodes.
- Edges: `──▶` unchanged seam, `══▶` new/modified seam.
- Keep ≤18 lines and ≤76 columns wide.

## 5. Architecture Map Overview Visual (for `map` command)

When the user asks to see their repo architecture map (`map` / "show my architecture
map"), render a clean visual dashboard (inline HTML in Orca, Markdown summary table in
terminal):
- **Coverage bar**: counts of `solid` / `familiar` / `drifted` / `glanced` / known
  unexplored areas.
- **Subsystem grid**: cards grouped by familiarity with paths, 1-line mental model,
  last PR/date, and any open questions.
- **Seam diagram**: compact SVG of the repo's main subsystems and arrows from
  `## Seam Map`.
- **Taste & Invariants list**: the reviewer's accumulated architectural rules for this
  repo.
