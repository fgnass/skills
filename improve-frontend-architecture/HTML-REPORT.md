# HTML Report Format

The frontend review is rendered as a single self-contained HTML file in the OS temp directory, styled with **Tailwind via CDN**. For UI findings the **code diff is the argument** — show the real offending JSX/classNames beside the consolidated version. Keep prose sparse; let the before/after carry the weight.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Frontend review — {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
      .code { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; }
      .del { background: #fef2f2; }   /* before / removed */
      .ins { background: #f0fdf4; }   /* after / added */
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>…</header>
      <section id="summary">…</section>          <!-- detected stack + counts -->
      <section id="findings" class="space-y-10">…</section>
      <section id="top-recommendation">…</section>
    </main>
  </body>
</html>
```

## Header

Repo name, date, and a one-line **detected stack** summary — framework, styling, UI library, variant library, data layer (from [STACK-DETECTION.md](STACK-DETECTION.md)). Every recommendation is relative to this, so state it up front. A compact legend for the badges. No intro paragraph.

If the deep-read pass was **scoped** (a large codebase — see SKILL.md step 2), state the coverage in one line right under the stack summary, distinguishing the two passes: the **whole tree was grep-scanned** (detection greps always run repo-wide), while the **deep reading covered** the named slice (e.g. "checkout feature + `ui/`") and **did not cover** the rest. Don't let a scoped deep-read pass read as an exhaustive review — but don't undersell the grep coverage either. On a small project (no scoping), omit this line entirely.

## Summary band

A short row of counts that make the scale concrete: "12 raw `<button>`s bypass `Button`", "7 one-off colors", "3 components consolidate to 1", "2 backend-access patterns for the same resource". These are the hook — keep them quantified.

Include an **applied count** chip here — `0 / 11 applied` at first — that the apply loop bumps as findings flip to `Done` (SKILL.md step 4). Give it a stable `id` so step 4 can rewrite just that number.

## Finding card

Group cards under the dimension headings from [CHECKS.md](CHECKS.md) (Reuse, Primitives, UI library, Variants, Tokens, Linting, Backend seam, Further). Each finding is one `<article>`:

- **Number** — a stable number shown in the card heading (flat `1…N` across the whole report). The handoff prompt and the user's replies refer to findings by this number, so they can be selected without pasting any text; the `id` doubles as the anchor target for the Top-recommendation link.
- **Title** — names the move, not the symptom (e.g. "Consolidate the three Button forks", "Tokenize the brand blue").
- **Badge row** — recommendation strength (`Strong` = emerald, `Worth exploring` = amber, `Speculative` = slate) and effort (`mechanical` / `localized` / `cross-cutting`, neutral slate).
- **Status pill** — a state the apply loop (SKILL.md step 4) owns: `Pending` (slate) at first, flipped to `Done` (emerald, with a ✓) once the change is applied *and verified*, or `Skipped` (muted slate) if the user declined it. Give each card a stable `id` (e.g. `id="finding-7"`) and the pill a predictable marker (e.g. `data-status` / a fixed class) so step 4 can locate and rewrite exactly one card. On `Done`, also dim the card body (`opacity-60`) so a scan of the report shows the remaining work at a glance. The cards are otherwise static — this status edit is the only mutation after the report is first written.
- **Files** — monospaced list of involved paths, `font-mono text-sm`, with a count where it matters ("…and 9 more").
- **Before / After** — the centrepiece. Two columns, real code. See patterns below.
- **Problem** — one sentence. What hurts.
- **Solution** — one sentence. What changes.
- **Wins** — bullets, ≤6 words each, in glossary terms: "one variant axis, three forks gone", "brand color changes in one place", "inherits Radix focus management".

No paragraphs. If the diff needs a paragraph to explain it, the diff isn't clear enough — trim it to the lines that matter.

## Before/After patterns

Pick what fits; mix them.

> **The AFTER is exemplary — it must pass every check this skill runs.** It's the model code the user will copy, so it can't contain a smell the report would flag elsewhere: no residual passthrough `class`/`className` on a primitive (F1), no interpolated/dynamic class spliced into a component (checks 5 + F1), no fresh one-off value where a token exists (check 7), no hand-branched className (check 5). A half-fix — e.g. stripping `!important` but leaving `class={`overflow-hidden ${dealIn}`}` on the primitive — is a *worse* deliverable than no card, because it launders the smell as the recommended pattern. Before writing each AFTER, re-read it against the check it's resolving **and** F1; if it still trips one, fix it before it ships.

### Code diff (the workhorse)
Two side-by-side `<pre class="code">` blocks — the hand-rolled version (`.del` tint) and the consolidated version (`.ins` tint). Trim each to the lines that carry the point; elide the rest with `…`. This is the default for checks 1–7.

```html
<div class="grid md:grid-cols-2 gap-3">
  <pre class="code text-xs p-3 rounded border border-rose-200 del overflow-x-auto">className={clsx(
  primary && "bg-blue-600 …",
  danger && "bg-red-600 …",
)}</pre>
  <pre class="code text-xs p-3 rounded border border-emerald-200 ins overflow-x-auto">&lt;Button intent="danger" /&gt;</pre>
</div>
```

### Variant matrix
For consolidation (check 6): a small table of the forked components × the classes that differ, collapsing to one row of variant props. Makes "these are one component with an axis" visually obvious.

### Token table
For checks 7–8: two columns — the scattered literals found (`#3b7af0` ×6, `#3b7bf1` ×2, `mt-[13px]` ×4) on the left, the proposed token names (`--color-brand`, `--spacing-1.5`) on the right. Show the near-duplicate hexes adjacent so the drift is visible.

### Call-map (backend seam)
For check 10: a small list/grid of resources × access mechanism, with the mixed ones flagged red. "`Order`: server action *and* `fetch` → pick one." Keep it as plain styled divs, not a heavy diagram.

### Inventory list
For check 2 (underused primitives): the existing primitive on one side, the N hand-rolled sites that should use it on the other.

## Style guidance

- Lean editorial, generous whitespace. One accent (indigo or emerald) plus rose for "before" and emerald for "after"; amber for caveats.
- Code blocks are the visual centre — give them room, `overflow-x-auto`, readable mono at `text-xs`/`text-sm`.
- Keep each card scannable in a few seconds: badges → files → diff → three wins.
- The only script is the Tailwind CDN. The report is otherwise static — no app code, no interactivity.
- Don't paste whole files into diffs. Show the smallest excerpt that proves the finding.

## Top recommendation section

One larger card: which finding to do first (usually the highest `Strong` × `mechanical`), one sentence why, and an anchor link to its card. That's it.

## Tone

Plain English, concise, and always in [GLOSSARY.md](GLOSSARY.md) terms.

**Use exactly:** primitive, component, variant, token, variant library, hand-rolled, one-off value, backend seam.

**Never substitute:** widget/control (for primitive) · style/modifier (for variant) · constant/magic number (for token) · "API call" used loosely (be specific: server action, query hook, raw fetch).

**Wins bullets** name the gain in those terms — "one decision, one place", "rule of three satisfied", "off-palette colors stop existing". Don't write "cleaner code" or "easier to maintain"; those aren't in the glossary and don't earn their place. No hedging, no throat-clearing. If a sentence could be a bullet, make it a bullet; if a bullet could be cut, cut it.
