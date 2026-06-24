# Tokens

Turn one-off values into named **tokens**, and turn an open default theme into a closed, project-specific vocabulary. Detect the **Tailwind major version first** — the mechanics differ completely between v3 and v4.

Assumes the [GLOSSARY.md](GLOSSARY.md) terms — **token**, **one-off value**.

## One-off values → tokens (check 7)

A **one-off value** is a design decision made in the dark:

```tsx
<div className="mt-[13px] text-[#3b7af0] w-[417px] gap-[7px]" style={{ boxShadow: "0 2px 8px #0002" }}>
```

None of these are in the theme, so none can change globally, and nothing stops the next person picking `#3b7bf1` instead. Promote the recurring ones to tokens and reference them by name.

**Triage — vocabulary vs. measurement.** A token is part of the shared design *vocabulary*; a value scoped to one component is *composition* and stays inline. The question for each literal is: **would a second component want this value to change with it?**

- **Part of a scale, or shared across components that must change together** (a brand color, a card radius, a standard gap, a type-scale size) → **token**.
- **Local to one component** (a rail width `grid-cols-[202px_…]`, a popover's `w-[24rem]`, a panel's `min-h-[14rem]`) → **leave it inline**. It means something only there; naming it globally buys no shared change, adds indirection, and bloats the closed theme — working *against* check 8. `--spacing-master-list-rail` isn't a spacing step, it's a fact about one grid.
- **Color** → token-leaning even at first sight. An off-palette hex is the fastest drift vector, so the bar to leave a color inline is far higher than for a dimension.
- **Typography** → token *if* it's a member of the type scale; a true one-off (`text-[10px]` legacy overline used once) stays inline or gets folded into the scale. Ask "is this a scale member?", not "is this typography?"
- **Runtime / computed** (`style={{ width: col.width }}`) → **not a token candidate at all.** It's data, not a design decision — exclude it; don't try to name it.

**The inversion to avoid:** wrapping a one-site literal in a theme variable — `grid-cols-[var(--spacing-master-list-rail)_minmax(0,1fr)]` — is *itself* a smell, not the fix. It carries all the indirection cost of a token with none of the change-once payoff. When the value isn't shared, the plain literal is the honest, readable form.

### Consolidating near-duplicate values

Before promoting anything, **cluster the one-off values by proximity, not by exact match.** A codebase without tokens doesn't just repeat the same literal — it accumulates a scatter of values that are *meant* to be the same thing but drifted apart through copy-paste and eyeballing:

```tsx
text-[#3b7af0]   text-[#3b7bf1]   text-[rgb(59,122,240)]   // one brand blue, three spellings
mt-[13px]   mt-[14px]   mt-3.5   pt-[15px]                  // one "small gap", rounded four ways
rounded-[6px]   rounded-[7px]   rounded-md                  // one card radius, three values
shadow-[0_2px_8px_#0002]   shadow-[0_2px_7px_#00000022]     // one elevation, two near-identical shadows
```

These are **not** distinct design decisions — they're noise. On screen they're indistinguishable (or within a pixel), but textually they're different, so nothing changes them together and the palette *looks* far larger than it is. The fix is not three tokens, it's **one token they all snap to.**

- **Colors** — normalize each literal to a comparable form (hex/rgb/hsl → hex) and group by small perceptual distance. Hexes within a hair of each other (a last-digit difference, `#3b7af0` vs `#3b7bf1`) are the same color spelled twice. Pick one canonical value — usually the most-used, or the roundest — define a single token, and migrate the whole cluster to it.
- **Spacing / sizing** — group values within a step or two of each other and within rounding distance of a scale member (`13px`/`14px`/`15px` → one `gutter`, or snap to the nearest existing step). Adjacent literals that no human could tell apart belong to one token.
- **Radii, shadows, font sizes, z-index** — same treatment: cluster, pick a canonical, collapse.

**Distinguish drift from a real scale.** Two values being close is not automatic proof they should merge — `text-sm` (14px) body and a deliberate 13px caption may be an intentional pair. The test is *interchangeability*: are these used in the same role, indistinguishable on screen, and clearly the product of someone re-typing a value rather than choosing a different one? If yes, unify. If they're genuinely separate scale members used for different purposes, keep them (and tokenize each).

**Unifying shifts pixels and shades** — snapping `13px`→`12px` or `#3b7bf1`→`#3b7af0` *is* a visual change, exactly the kind that compiles clean and renders subtly different. Flag these findings as touching rendered output so the screenshot baseline (SKILL.md step 4) catches any cluster you grouped too aggressively. Score `Strong` when the cluster is unmistakably one value spelled many ways; `Worth exploring` when the merge is a judgment call about whether two close values are really the same decision.

Group the genuine token findings by type (colors, spacing, radii, shadows, typography, z-index) so the theme additions land as a coherent set rather than scattered patches — and within each type, present each near-duplicate **cluster** as one finding ("these 4 blues → `brand`"), not four.

## Migrate a JS-based config to CSS-first (default suggestion)

**Whenever the project keeps its Tailwind config in JavaScript (`tailwind.config.{js,ts,cjs}`), suggest migrating it to the CSS-first `@theme` model by default.** That model is where v4 — and all of this skill's token guidance — lives: tokens as CSS variables, defined and generated in one place, no JS indirection. The recommendation stands regardless of codebase size; the only thing that holds it back is migration difficulty (below), not scale. If the project is *already* CSS-first (`@import "tailwindcss"` + an `@theme` block, no JS config), there's nothing to suggest here.

**The one carve-out: heavy plugin or feature use that doesn't translate easily.** Scan the config's `plugins`/`presets` and any JS-computed values before suggesting. The migration is trivial when the config is essentially static `theme.extend` data — colors, spacing, radii, fonts — each of which maps directly to a CSS variable. It gets hard, and you should **not** push it, when the config leans on:
- **Custom imperative plugins** — `plugin(({ addUtilities, matchUtilities, addVariant, theme }) => …)` carrying real JS logic. There's no pure-CSS equivalent; these need rework, not translation. (v4's `@plugin`/`@config` directives can keep such JS working, but that's carrying it forward, not migrating off it.)
- **JS-computed theme values** — functions, `theme()` callbacks, programmatically generated scales.
- **Third-party plugins with no clean v4 path.** Many official ones (`@tailwindcss/typography`, `@tailwindcss/forms`) load via `@plugin` in v4; an unmaintained plugin without that may block the move.

When the config is mostly static data, suggest the migration (`Strong` if it's purely values, `Worth exploring` if there's a little plugin use that does translate); effort `localized`. When it's plugin-heavy in the ways above, **say so and leave the JS config in place** — you can still tokenize the values where they sit. Detect the version first, because the path differs:

### Already on v4 (config loaded via `@config`)
v4 still loads a legacy `tailwind.config.{js,ts}` through an `@config` directive, so a project can be on v4 yet keep all its tokens in the old JS config. This case is purely mechanical and **size-independent** — there's no framework migration underneath. Translate each `theme.extend` key to its CSS-variable form (see the v4 example below), move it into an `@theme` block, then drop the `@config` directive. Do the token consolidation (check 7) directly in the new `@theme` block so values aren't defined twice.

### Still on v3
Getting to a CSS-first config means upgrading to **v4** — here the config translation rides on the framework upgrade, and `npx @tailwindcss/upgrade` automates most of both. Suggest it by default (still gated on the plugin/feature carve-out above), but **scale the framing to size**: on a small codebase it's a cheap, near-automatic win; on a large one the v4 upgrade is the larger part of the work, so frame it as a planned step the codemod does most of — not a drive-by folded silently into this pass. Either way, do the token work directly in v4 so tokens aren't defined twice.

## Defining tokens

### Tailwind v3 (`tailwind.config.{js,ts}`)
- **Adding** tokens: `theme.extend` keeps the defaults and adds yours.
- **Restricting** the theme (check 8): define the key at the top level of `theme` (not `extend`) to **replace** the default scale with only your tokens.

```js
// tailwind.config.ts
export default {
  theme: {
    // REPLACE the default palette — only these colors exist now.
    colors: {
      transparent: "transparent",
      current: "currentColor",
      surface: "#0f172a",
      brand: { DEFAULT: "#3b7af0", fg: "#ffffff" },
      danger: { DEFAULT: "#dc2626", fg: "#ffffff" },
      muted: "#64748b",
    },
    extend: {
      // ADD without dropping the default spacing scale.
      borderRadius: { card: "0.75rem" },
      spacing: { gutter: "1.5rem" },
    },
  },
};
```

### Tailwind v4 (CSS-first, `@theme`)
v4 moves config into CSS as custom properties. Tokens are defined in an `@theme` block; each becomes a CSS variable *and* generates the matching utilities.

```css
@import "tailwindcss";

@theme {
  --color-surface: #0f172a;
  --color-brand: #3b7af0;
  --color-brand-fg: #ffffff;
  --color-danger: #dc2626;

  --radius-card: 0.75rem;
  --spacing-gutter: 1.5rem;
}
```

To **restrict** in v4, override the namespace to drop the defaults you don't want (e.g. clear a namespace with `--color-*: initial;` then declare only your colors). The mental model is the same as v3's "replace vs extend," expressed in CSS.

> Detect the version before writing any config (see [STACK-DETECTION.md](STACK-DETECTION.md)) and use the matching mechanism. Don't hand a v4 project a JS `tailwind.config` token block.

## Restricting the theme (check 8)

Running the full default theme means every `bg-*-*` shade, every spacing step, and every default font size is available — even though the design uses a handful. That openness invites drift: nothing flags `bg-emerald-300` in a project whose palette is blue/red/slate.

**Recommend** closing the vocabulary:
1. Inventory which color families, spacing steps, radii, and font sizes the code actually uses.
2. Define exactly those as tokens.
3. Replace (not extend) the corresponding theme keys so off-palette utilities stop existing.

Now an off-token value is a build-visible mistake instead of a silent option. Pair with the lint setup (check 9) so arbitrary values get flagged too.

Frame as `Worth exploring` unless drift is already visible in the codebase — for some teams the open theme is a deliberate choice during early design.

## Semantic vs primitive tokens

Prefer **semantic** token names (`bg-surface`, `text-danger-fg`, `rounded-card`) over raw-palette names (`bg-slate-900`) in component code. Semantic tokens let you retheme (dark mode, rebrand) by remapping the name once. A common two-tier setup: primitive palette tokens (`--blue-500`) feed semantic tokens (`--color-brand: var(--blue-500)`), and components only ever use the semantic layer. Worth recommending when the project has (or wants) theming/dark mode.

## Linting (check 9)

Lint setup reinforces the token work — `eslint-plugin-tailwindcss` can flag the unnecessary arbitrary values this file targets, and class sorting keeps the output tidy. The full toolchain-matched guidance (ESLint/Prettier vs Biome) lives with the check itself in **[CHECKS.md](CHECKS.md) §9** — follow it there rather than duplicating the recommendations here.
