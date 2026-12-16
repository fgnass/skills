# HTML Report

One self-contained HTML file, Tailwind via CDN as the only script, otherwise static. For UI findings **the code diff is the argument**: real offending code beside the consolidated version. Prose stays minimal.

## Layout

1. **Header** — repo name, date, one-line detected stack (framework, styling, UI library, variant library, data layer), badge legend. If the deep read was scoped, one line: whole tree grep-scanned; deep-read slice; not covered. Omit on small projects. No intro paragraph.
2. **Summary band** — quantified counts ("12 raw `<button>`s bypass `Button`", "7 one-off colors", "3 components → 1"), plus an **applied count** chip (`0 / 11 applied`) with a stable `id` so the apply loop can rewrite it.
3. **Findings** — grouped by dimension (Reuse, Primitives, UI library, Variants, Tokens, Linting, Backend seam, Further).
4. **Top recommendation** — one card: which finding first (usually highest `Strong` × `mechanical`), one sentence why, anchor link to its card.

## Finding card

One `<article id="finding-N">` per finding:
- **Number** — flat `1…N` across the report; the selection prompt and the user's replies use it.
- **Title** — names the move, not the symptom ("Consolidate the three Button forks").
- **Badges** — strength (`Strong` emerald, `Worth exploring` amber, `Speculative` slate) and effort (neutral).
- **Status pill** — `Pending` → `Done` (emerald ✓, card body `opacity-60`) or `Skipped`, with a stable marker (e.g. `data-status`) so the apply loop can rewrite exactly one card. This is the only change after the report is written.
- **Files** — mono list, with "…and 9 more" where it matters.
- **Before / After** — two side-by-side code blocks (rose tint / emerald tint), trimmed to the lines that prove the point, `…` for the rest.
- **Problem** and **Solution** — one sentence each.
- **Wins** — bullets of ≤6 words in glossary terms ("one variant axis, three forks gone", "brand color changes in one place"). Never "cleaner code" or "easier to maintain".

No paragraphs: if a diff needs one, trim the diff.

**The AFTER must pass every check in this skill.** It is the code the user will copy. No residual `class`/`className` on a primitive (F1), no interpolated class, no new one-off value where a token exists, no hand-branched className, no hand-rolled variant map. Re-read each AFTER against the check it resolves **and** F1 before you write it.

## Alternative visual forms

Use where they show the point better than a diff:
- **Variant matrix** (check 6) — forks × differing classes, collapsing to one row of variant props.
- **Token table** (checks 7–8) — found literals with counts, near-duplicates adjacent, → proposed token name.
- **Call map** (check 10) — resources × access mechanism, mixed ones in red.
- **Inventory** (check 2) — existing primitive beside the N hand-rolled sites.
