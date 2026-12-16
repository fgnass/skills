---
name: improve-frontend-architecture
description: Analyze a React or Preact + Tailwind frontend and suggest improvements to component reuse, primitives, variants, design tokens, and backend-access consistency. Use when the user wants to improve frontend architecture, find duplicated UI, extract reusable components, adopt or align on a UI/variant library (shadcn/ui, cva, classname-variants), consolidate components into one with variants, tokenize one-off Tailwind values, set up Tailwind linting, or make data-fetching patterns consistent.
---

# Improve Frontend Architecture

Find consolidation opportunities: moves that turn scattered, hand-rolled UI into a small set of reusable **primitives** and **components** driven by **variants** and **tokens**, with one consistent way to reach the backend. Goal: one place to change each visual decision.

**Scope.** Written for React/Preact + Tailwind. On other frameworks or styling layers the principles hold but the concrete advice doesn't map; say so instead of forcing it, and skip the Tailwind-only checks (7–9). **Non-goals:** performance, full a11y audit, test coverage, visual redesign, general code review.

## Vocabulary

Use these terms exactly, in the report, in diffs and in commit messages. Never drift to "widget", "control", "style", "modifier", "constant", "magic number", "wrapper component", or a loose "API call".

- **Primitive** — domain-agnostic building block (Button, Input, Dialog, Stack). Lives in `ui/`; must be liftable into another project unchanged.
- **Component** — composes primitives with domain knowledge (`OrderCard`, `UserMenu`).
- **Variant** — named modification of a primitive selected by prop (`intent`, `size`, `tone`), resolved by a **variant library** (`cva`, `classname-variants`, `tailwind-variants`), never by branching in JSX.
- **Token** — named design decision (color, spacing, radius, font size, shadow, z-index).
- **One-off value** — raw literal used inline (`mt-[13px]`, `text-[#3b7af0]`, `style={{ marginTop: 13 }}`).
- **Hand-rolled** — built in place although an equivalent primitive or library component exists (or should).
- **Backend seam** — the single way a concern reaches the server (query hooks, server actions, typed RPC client).

## Principles

- **Rule of three.** Extract a primitive only at the third occurrence. Two is at most a `Speculative` note.
- **Branch in the variant map, not in JSX.**
- **One decision, one place.** Every primitive has one definition; every shared visual value is a token.
- **Consolidate to variants, don't fork.** Delete the forks once the variant version exists.
- **No passthrough `className`** into components or primitives. Appearance → variant; layout/positioning → wrapper the parent owns. Details in CHECKS.md F1.
- **Don't introduce `tailwind-merge`/`cn`.** Keep it where the project already has it.
- **One backend seam per concern.** The smell is mixing, not the choice.
- **Primitive vs component is enough.** Don't impose Atomic Design unless the project already uses it.
- **Align before adopting.** Conform to tools the project already uses; suggest a tool only when none fills the role.
- **Components render; logic lives elsewhere.** If it can be tested without a render, it belongs in a framework-free module.

## Process

### 1. Detect the stack

Everything is relative to what exists. Establish: framework and rendering (React vs Preact, Next app/pages router, server components), styling and **Tailwind major version** (v4 can still load a legacy JS config via `@config` — note that), UI library, variant library, className helper, data layer, state management (for Preact: signals, hooks, or mixed), lint/format toolchain.

Points that are easy to miss:
- **shadcn/ui** is copied in, not a dependency: detect `components.json` + `components/ui/`. Note the flavor (Radix vs Base UI imports).
- A **primitives doc** (per-project skill, `ui/README.md`, UI section in `CLAUDE.md`/`AGENTS.md`) is the canonical vocabulary. Align findings to it; flag it only if it has drifted from the code.
- An unfamiliar linter/formatter is the established toolchain, not "no linter".

### 2. Analyze

**Detection greps always run on the whole tree.** Never sample or scope them. The grep inventory is the backbone of the report.

Only the **deep-read** passes (consolidation candidates, responsibilities of a component, whether look-alikes are one primitive) may be scoped:
- **Small app** (a few dozen components): read everything. A partial pass here is a bug.
- **Large codebase**: ask the user which area matters; deep-read that feature/route **plus the shared `ui/` layer**. Never an arbitrary handful of files.
- State the coverage in the report: grep-scanned (whole tree), deep-read (named slice), not covered.

Use parallel sub-agents (e.g. `Explore`) when available. Walk the checks in [CHECKS.md](CHECKS.md) that the stack makes relevant:

1. Repeating patterns → extract a primitive/component
2. Underused primitives → hand-rolled duplicates
3. UI-library bypass
4. Missing or undocumented `ui/` layer
5. Variant handling
6. Consolidation into one component with variants
7. One-off values → tokens
8. Theme bloat → closed theme
9. Tailwind linting
10. Backend seam

Plus further checks F1–F11 (passthrough `className`/`!important`, a11y primitives, forms, state, RSC boundary, icons, prop API, loading/error/empty, folders, business logic in components, oversized components).

Don't follow the list mechanically: note where you feel friction, then map it to the nearest check.

### 3. Report

Write a self-contained HTML report to `$TMPDIR` (fallback `/tmp`, `%TEMP%` on Windows) as `frontend-review-<timestamp>.html`, never into the repo. Open it and give the absolute path. Format and rules: [REPORT.md](REPORT.md).

Do not edit code yet. Hand off for selection so the user never has to copy text out of the report. **The prompt must reach every finding** — never a curated subset:
- With an interactive multi-select (e.g. AskUserQuestion): list all findings as "number + title + badges", spread over several questions (one per dimension) if needed. If there are more findings than the picker can hold, offer one option per dimension ("All token findings (7)") and say the user can also reply with finding numbers.
- Without a picker: recommend the Top recommendation and ask the user to confirm it or name findings by number.

### 4. Apply loop

**Visual findings need a screenshot baseline first** (checks 5–8, and any change that touches rendered output). These changes compile clean and render wrong (a dropped `compoundVariant`, a token that resolves to another shade).

1. Confirm a tool that can capture the running app exists in this harness (browser-automation MCP, project screenshot command, `run` skill, …).
2. Capture "before" screenshots of every screen the picked findings touch.

**If you cannot get "before" screenshots, stop.** Don't apply visual findings blind. Offer to apply only non-visual findings (e.g. backend seam) and ask how to continue.

Then apply **one finding per change**: rebuild, capture "after", compare with the baseline, confirm only intended changes. Then update the report in place: card → `Done` only after it is applied **and** verified (never on a clean compile alone), declined → `Skipped`, bump the applied count. Tell the user to refresh the tab.

Order inside a finding:
- **First variant library or `ui/` layer:** add the dependency, convert one primitive (usually Button) end-to-end with its call sites, let the user confirm the shape, then migrate the rest one primitive at a time.
- **Tokens:** add the token, migrate call sites, then prune the theme.
- **Consolidation:** build the variant-driven primitive, migrate call sites, delete the forks.
- **Backend seam:** migrate one feature fully before the next.
