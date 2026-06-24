---
name: improve-frontend-architecture
description: Analyze a React or Preact + Tailwind frontend and suggest improvements to component reuse, primitives, variants, design tokens, and backend-access consistency. Use when the user wants to improve frontend architecture, find duplicated UI, extract reusable components, adopt or align on a UI/variant library (shadcn/ui, cva, classname-variants), consolidate components into one with variants, tokenize one-off Tailwind values, set up Tailwind linting, or make data-fetching patterns consistent.
---

# Improve Frontend Architecture

Surface frontend friction and propose **consolidation opportunities** — moves that turn scattered, hand-rolled UI into a small set of reusable **primitives** and **components** driven by **variants** and **tokens**. The aim is one place to change each visual decision, and one consistent way to reach the backend.

## Scope

This skill assumes a **React or Preact** codebase styled primarily with **Tailwind**. The concrete guidance — JSX, `cva`/`classname-variants`, the token mechanics — is written for that stack. On a non-React framework (Vue, Svelte, Angular) or a non-Tailwind styling layer (CSS Modules, vanilla-extract, styled-components), the *principles* still hold but the specific recommendations and code won't map — say so rather than forcing them. The token, theme-restriction, and Tailwind-linting checks (7–9) only apply when Tailwind is the styling layer; skip them otherwise.

**Non-goals.** This is an architecture-and-consolidation pass, not a general code review. It does **not** do performance optimization, a full accessibility audit (only primitive selection where a11y is a side benefit), test coverage, or visual redesign. The opinionated state/data defaults in the further checks (signals, jotai, form/validation libraries) are *defaults to suggest*, not findings to impose — flag them as preferences and defer to whatever the project already does.

## Glossary

Use these terms exactly in every suggestion. Consistent language is the point — don't drift into "widget," "style," or "wrapper." Full definitions in [GLOSSARY.md](GLOSSARY.md).

- **Primitive** — a universal, domain-agnostic UI building block (Button, Input, Dialog, Stack). Knows nothing about your domain. Lives in `ui/`.
- **Component** — composes primitives with domain knowledge (`OrderCard`, `UserMenu`).
- **Variant** — a named modification of a primitive selected by prop (`size`, `intent`, `tone`), resolved by a variant library, not by branching JSX.
- **Token** — a named design decision (color, spacing, radius, font size) referenced by name, never by raw value.
- **Variant library** — `cva` or `classname-variants`: maps variant props to class strings in one declaration.
- **Hand-rolled** — a thing built in place that duplicates a primitive or library component that already exists (or should).
- **One-off value** — a raw literal (`mt-[13px]`, `text-[#3b7af0]`) used inline instead of a token.
- **Backend seam** — the single, consistent way the app talks to the server.

Key principles (full list in [GLOSSARY.md](GLOSSARY.md)):

- **Rule of three.** Two look-alikes is a coincidence; the third proves a primitive. Don't extract before the third.
- **Branch in the variant map, not in JSX.** A component with `if (primary) … else if (danger) …` className soup wants a variant library.
- **One decision, one place.** Every color, spacing step, and radius is a token; every primitive has exactly one definition.
- **One backend seam.** Pick server actions *or* an API/query layer per concern and use it consistently — mixing both for the same data is the smell.

## Process

### 1. Detect the stack

Before judging anything, learn what the project already uses. See [STACK-DETECTION.md](STACK-DETECTION.md) for the exact files and greps. Establish:

- **Framework & rendering**: React / Preact / Next (app or pages router) / Remix / Vite SPA. Are there Server Components?
- **Styling**: Tailwind (which major version?), CSS Modules, vanilla-extract, styled-components, plain CSS.
- **UI library**: shadcn/ui (look for `components/ui/` + `components.json`), Radix/Ark/React Aria, MUI, Mantine, Chakra — or none.
- **Variant handling**: `cva` (class-variance-authority), `classname-variants`, `tailwind-variants`, or hand-branched classNames.
- **className helper**: `cn`/`clsx` + `tailwind-merge`, or string concatenation.
- **Data layer**: TanStack Query / SWR / RTK Query, server actions, tRPC, raw `fetch` in `useEffect`.
- **Linting**: `eslint-plugin-tailwindcss`, `prettier-plugin-tailwindcss`.
- **Primitives doc**: an existing per-project skill, `ui/README.md`, or UI section in `CLAUDE.md`/`AGENTS.md` documenting the component vocabulary — if present, it's canonical; align findings to it.

Everything downstream is **relative to what exists**. If the project already standardizes on `cva`, align *to* `cva` — don't suggest switching. Recommend adopting a tool only when none is present.

### 2. Analyze

**Detection is grep-first and runs on the whole tree — always.** The mechanical detection in every check (the `rg` commands for one-off values, hand-branched classNames, `!important`, exported class strings, backend patterns, icon sprawl…) is cheap and must scan the **entire** codebase regardless of size. **Never sample, scope, or spot-read the detection greps** — that's what makes a report miss obvious hits and feel like it looked at "random bits." Run the full grep set first; that inventory is the backbone of the analysis.

**Scoping applies only to the deep-read judgment passes, and only above small.** Some checks need actual reading and design judgment, not a grep — spotting consolidation candidates (check 6), tracing a component's responsibilities (F11), judging whether near-look-alikes are really one primitive (check 1). That *reading* is what gets expensive on a big codebase. So:
- **Small app** (you can read every component in one pass — roughly a few dozen components): **no scoping.** Read all of it. Don't invoke the "sample" escape hatch at all; on a small project there's nothing to scope away, and a partial pass here is a bug, not a saving.
- **Large codebase**: scope *the deep reading* (not the greps) to a **coherent unit** — a real feature/route boundary **plus the shared `ui/` layer** — chosen by asking the user which area matters most, never an arbitrary handful of files you happened to open. The grep inventory above still covers the whole tree; you're only narrowing where you read deeply.
- Either way, **state the coverage in the report**: what was grep-scanned (the whole tree), what was deep-read (the named slice), and what was not. Never imply you reviewed everything when you scoped the reading.

Walk the codebase against the checks in [CHECKS.md](CHECKS.md): full-tree greps first, then deep reading over the in-scope slice. If the harness offers a sub-agent or parallel-search capability (e.g. Claude Code's `Explore` agent via the Agent tool), use it to fan the walk out; otherwise do it directly with the file-search and read tools. Run the checks the detected stack makes relevant; skip the ones it rules out. The dimensions:

1. **Repeating patterns** → extract a reusable primitive/component (rule of three).
2. **Underused primitives** → hand-rolled duplicates of something that already exists.
3. **UI-library bypass** → hand-rolled components that should come from the installed library (shadcn/ui etc.).
4. **Missing (or undocumented) `ui/` layer** → no home for universal primitives, or no written vocabulary for the ones that exist.
5. **Variant handling** → see [VARIANTS.md](VARIANTS.md). Align on the existing variant library, or adopt one; replace className branching.
6. **Consolidation** → near-identical components that should be one component with variants.
7. **One-off Tailwind values** → see [TOKENS.md](TOKENS.md). Promote literals to tokens.
8. **Theme bloat** → restrict a default theme to the tokens actually used.
9. **Tailwind linting** → set it up if absent.
10. **Backend access** → one consistent seam; flag mixed patterns.

Plus the **further checks** in [CHECKS.md](CHECKS.md): passthrough `className` / `!important` overrides (refactor the component — never patch with `cn`/`tailwind-merge`), accessibility primitives, forms, data-fetching/state consistency, Server/Client boundaries, icon-set sprawl, prop-API design, loading/error/empty patterns, folder organization, business logic that belongs outside the component (extract testable logic into its own file), and oversized multi-responsibility components (split by responsibility, never by line count).

Don't follow the list mechanically — note where you feel friction, then map it to the nearest check. Apply the **rule of three** before proposing any extraction: two occurrences is not yet a primitive.

### 3. Present findings as an HTML report

Write a self-contained HTML file to the OS temp directory so nothing lands in the repo. Resolve the temp dir from `$TMPDIR`, falling back to `/tmp` (or `%TEMP%` on Windows), and write to `<tmpdir>/frontend-review-<timestamp>.html`. Open it (`open` on macOS, `xdg-open` on Linux, `start` on Windows) and tell the user the absolute path.

The report is **Tailwind via CDN**, grouped by the dimensions above. Each finding is a card with a **before/after**: the actual offending JSX/classNames on the left, the consolidated version on the right. For UI work the diff *is* the argument — show real code, real variant maps, real token names. See [HTML-REPORT.md](HTML-REPORT.md) for the scaffold and card patterns.

Each card carries a **recommendation strength** badge (`Strong`, `Worth exploring`, `Speculative`) and an **effort** tag (`mechanical`, `localized`, `cross-cutting`). End with a **Top recommendation** section.

Do NOT start editing yet. After the file is written, hand off for selection — don't make the user copy text back out of the report. **Whatever you present must cover every finding in the report — by item when they fit, by group when they don't. Never a curated subset.** The prompt is how the user drives the apply loop, not a shortlist of your favourites.

- **If the harness has an interactive multi-select / checklist prompt** (e.g. Claude Code's question UI), present findings as selectable items labeled by report number + title + badges:
  - **When the findings fit the picker's option budget**, list them *all* — spread across several grouped questions (e.g. one question per dimension) if one question can't hold them — so nothing is dropped.
  - **When there are more findings than the picker can show individually**, don't truncate to the top few. Switch *granularity*: present one selectable option per dimension ("All Token findings (7)", "All Variant findings (3)", …) so every finding is still reachable, and tell the user they can also reply with specific finding numbers for finer control.
- **Otherwise** (no interactive picker), recommend starting with the **Top recommendation** and ask the user to confirm it or name the findings they want — by number/title, so nothing has to be pasted.

Either way, sanity-check before sending: does the prompt give the user a path to *every* finding the report surfaced? If not, regroup until it does.

### 4. Apply loop

**Before applying any visual finding, establish a screenshot baseline.** Consolidating forks into one variant-driven primitive and remapping one-off values to tokens is exactly the kind of change that compiles clean and renders *wrong* — a dropped `compoundVariant`, a token resolving to a different shade. "It builds" does not catch this; only a before/after visual comparison does.

So, before touching any consolidation (check 6), variant-migration (check 5), or token (checks 7–8) finding:

1. Confirm a screenshot-capable tool is actually available in *this* harness — a browser-automation MCP (e.g. Chrome DevTools), a project screenshot/visual-test command, a headless capture script, or any flow that can drive the running app and capture rendered output. (Under Claude Code that may be a `run`/`verify` skill; under another harness use whatever equivalent it offers.)
2. Capture **"before" screenshots** of every screen/component the picked findings touch.

**If you cannot produce the "before" screenshots — no suitable tool is available, or the app won't run — stop. Do not apply visual findings blind.** Report that you have no way to verify visual changes, hand the user the findings report to act on manually (or apply only the non-visual findings, e.g. the backend-seam consolidation, which has no rendered output to regress), and ask how they want to proceed. Bailing is correct here; a silent unverified restyle is not.

With a baseline in hand, apply incrementally — one finding per change. After each, rebuild **and** capture an "after" screenshot, diff it against the baseline, and confirm the only changes are intended. **Then update the report in place** (it's the same file you wrote in step 3): flip that finding's card to `Done` *only after it's applied and verified* — never on a clean compile alone — and mark any finding the user declined as `Skipped`. The report doubles as the running checklist of what's applied versus outstanding; tell the user to refresh the tab to see progress (and update the applied count in the summary band as you go). See [HTML-REPORT.md](HTML-REPORT.md) for the status mechanics. As decisions crystallize:

- **Adopting a variant library or `ui/` layer for the first time?** Set up the smallest viable version first (one primitive end-to-end), confirm it fits, then migrate the rest. See [VARIANTS.md](VARIANTS.md).
- **Promoting one-off values to tokens?** Add the token, migrate call sites, then prune the theme — in that order. See [TOKENS.md](TOKENS.md).
- **Consolidating components?** Build the variant-driven replacement, migrate call sites, delete the originals. The duplicates are waste once the variant version exists — delete them, don't leave them beside the new one.
- **Standardizing the backend seam?** Migrate one feature fully before touching the next, so the codebase is never half-converted in a confusing way.

Keep using the glossary terms while you work — a consistent vocabulary in the diffs and commit messages is part of the deliverable.
