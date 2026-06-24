# Stack Detection

Everything this skill recommends is **relative to what already exists**. Run these first so you align with the project instead of fighting it. The whole step is cheap — a `package.json` read plus a handful of greps.

## Read first

- `package.json` — dependencies and devDependencies. The fastest signal for almost every dimension below.
- `components.json` — present ⇒ **shadcn/ui**. Note the configured `aliases` (where `ui/` lives) and `tailwind` settings.
- `tailwind.config.{js,ts,cjs}` and/or `@theme` blocks in CSS — Tailwind config and version.
- `tsconfig.json` paths / aliases — where `ui/`, `components/`, `lib/` resolve.
- `.eslintrc*` / `eslint.config.*` and `.prettierrc*`, or `biome.json` / `biome.jsonc` — linting and formatting tooling.
- The framework config: `next.config.*`, `vite.config.*`, `remix.config.*`.
- A **primitives doc** — a per-project skill describing the component vocabulary, a `ui/README.md`, or a "UI"/"components" section in `CLAUDE.md`/`AGENTS.md`. Present ⇒ it's the canonical vocabulary; align findings to it.

## What to establish

### Framework & rendering
- React vs **Preact** (`preact` in deps — matters for the variant library's `styled` import and for `clsx`/JSX runtime).
- **Next.js**: app router (`app/` dir) vs pages router (`pages/`). App router ⇒ Server Components exist; grep `'use client'`.
- Remix / Vite SPA / CRA. Determines whether server actions are even available.

### Styling
- **Tailwind**, and which major version:
  - `tailwind.config.*` + `tailwindcss` v3.x in `package.json` ⇒ **v3** (JS config, `theme.extend`).
  - `@import "tailwindcss";` + `@theme { … }` in a CSS file, `tailwindcss` v4.x ⇒ **v4** (CSS-first config, CSS variables). This changes every token recommendation — see [TOKENS.md](TOKENS.md).
  - `tailwindcss` v4.x in `package.json` **but still a `tailwind.config.{js,ts}`** (loaded via an `@config` directive, since v4 no longer auto-detects it) ⇒ **v4 on a legacy JS config**. It works, but forgoes the CSS-first `@theme` home this skill's token guidance assumes — note a migrate-config-to-CSS opportunity (mechanical, size-independent). See [TOKENS.md](TOKENS.md).
  - **v3 (JS config)** ⇒ note an upgrade-to-v4 opportunity by default; v4's `@theme` is the modern token home and `npx @tailwindcss/upgrade` automates most of it. Suggest it regardless of size, scaling the framing (cheap win when small; a planned step when large) — see [TOKENS.md](TOKENS.md).
  - **Any JS-based config — check the plugins before suggesting migration.** Scan `plugins`/`presets` and JS-computed theme values: static `theme.extend` data migrates trivially, but custom imperative `plugin(…)` logic, function-computed values, or third-party plugins with no v4 path are the carve-out where migration is *not* easily done — flag the value-tokenization but leave the JS config. See [TOKENS.md](TOKENS.md).
- CSS Modules (`*.module.css`), vanilla-extract (`*.css.ts`), styled-components/emotion, or plain global CSS. A project may mix — note it.

### UI library
- **shadcn/ui**: `components.json` + a `components/ui/` folder of owned source files. (shadcn is *copied in*, not a dependency — detect by the folder, not `package.json`.) Also note the **flavor**: Radix-based (`@radix-ui/*` imports) vs Base UI-based (`@base-ui-components/*`). A project should use one, not both — mixed imports across `ui/` are a flag (see check 3). And check whether a dedicated **shadcn/ui skill** is available in the environment; component installs should go through the CLI / that skill, never be hand-written from memory.
- Headless: `@radix-ui/*`, `@ark-ui/*`, `react-aria`/`react-aria-components`, `@headlessui/react`.
- Batteries-included: `@mui/*`, `@mantine/*`, `@chakra-ui/*`, `antd`.
- None — only hand-rolled components.

### Existing primitives documentation
Does the project already document its `ui/` layer — a per-project skill, a `ui/README.md`, or a UI section in `CLAUDE.md`/`AGENTS.md`? If so it's the **canonical vocabulary**: it states what the project considers a primitive and how each is meant to be used. Align findings to it instead of re-deriving the vocabulary. If it has **drifted** from the code (documents a primitive that no longer exists, or misses recent ones), flag that as its own finding — a stale catalog misleads every agent that trusts it. Recommend creating one only when absent; see [CHECKS.md](CHECKS.md) check 4.

### Variant handling
- `class-variance-authority` (**cva**) — the shadcn default.
- `classname-variants` — its `styled` helper plus the `variants()` function.
- `tailwind-variants` (`tv`).
- None: grep for ternary/`clsx`-object className branching — that's hand-branched variants.

### className composition
- `clsx` or `classnames`, and crucially **`tailwind-merge`** (often wrapped as `cn` in `lib/utils`). Its absence with Tailwind present is a real bug source — see [CHECKS.md](CHECKS.md) further check 1.

### Data layer
- `@tanstack/react-query`, `swr`, `@reduxjs/toolkit` (RTK Query), `@trpc/*`, `urql`/`@apollo/client`.
- Server actions: grep `'use server'` and `<form action={…}>`.
- Raw access: `fetch(` / `axios` inside components or `useEffect`.
- The point is to find which of these coexist for the *same* data — see [CHECKS.md](CHECKS.md) dimension 10.

### State management
- `zustand`, `jotai`, `redux`, `@reduxjs/toolkit`, `valtio`, `recoil`, plain Context. Multiple coexisting is a flag to note (further check 4).
- **Signals vs hooks** (drives F4a): is `@preact/signals` (Preact) / `@preact/signals-react` present, and is it actually used? Grep `signal(`/`computed(`/`useSignal(` vs `useState(`. For a **Preact** app the preferred model is signals — note whether the project is signals-based, hook-based, or mixed (mixed is the flag). For a **React** app, hooks are fine; no signal expectation.

### Linting / formatting
- **ESLint/Prettier stack**: `eslint-plugin-tailwindcss`, `prettier-plugin-tailwindcss` — present, configured, both?
- **Biome** (`@biomejs/biome` + `biome.json`/`biome.jsonc`): a single Rust-based linter+formatter that replaces ESLint *and* Prettier. If present, recommend its Tailwind class-sorting rule rather than the ESLint/Prettier plugins — don't bolt a second toolchain onto a Biome project. See check 9.
- **Oxlint / Vite+** (`oxlint` in deps, a `vite-plus`/`vp` setup, or an `.oxlintrc.json`): a fast Oxc-based linter plus the Oxfmt formatter, increasingly bundled via VoidZero's Vite+ (`vp lint`/`vp check`). A valid toolchain to align to — but it currently lacks Tailwind class-sorting / arbitrary-value rules, so note that gap rather than adding a second tool. See check 9.
- The toolchain list is **not exhaustive** — if `package.json` shows a linter/formatter you don't recognize, treat *that* as the established toolchain and align to it; never misclassify an unfamiliar linter as "no linter."
- `eslint-plugin-react`, `eslint-plugin-jsx-a11y` — relevant to the accessibility check (no Biome equivalent for the Tailwind-specific rules yet, but Biome covers general a11y lints).

## Useful greps

```bash
# UI library / variant tooling presence
rg -l "class-variance-authority|classname-variants|tailwind-variants" --type ts --type tsx
test -f components.json && echo "shadcn/ui present"

# shadcn flavor mix: both lines hitting ⇒ Radix and Base UI are mixed (flag it)
rg -l "@radix-ui/" components/ui 2>/dev/null
rg -l "@base-ui-components/|@base-ui/" components/ui 2>/dev/null

# Hand-branched className variants (candidates for a variant library)
rg "className=\{.*\?.*:.*\}" -t tsx        # ternary in className
rg "clsx\(\{|classNames\(\{" -t tsx        # object-style conditional classes
rg "className=\{\`" -t tsx                 # template-literal className: interpolated variants, or `text-${x}-500` that breaks static extraction
rg "export const \w*[Cc]lass" -t tsx -t ts # modules exporting bare className strings — a primitive stuck as a string
rg "const \w*(Class(es)?|Styles|Variants|Map)\s*=\s*\{" -t tsx -t ts  # hand-rolled variant map: prop → class-string lookup object
rg "\[(intent|variant|size|tone|color|kind|type|status|state)\]" -t tsx  # classes indexed by a variant-ish prop (confirm values are class strings)

# One-off Tailwind values (candidates for tokens)
rg "\-\[[0-9]" -t tsx                       # arbitrary numeric: w-[417px], mt-[13px]
rg "\[#[0-9a-fA-F]{3,8}\]" -t tsx           # arbitrary hex colors
rg "style=\{\{" -t tsx                      # inline styles — keep literals (style={{marginTop:13}}), drop computed (style={{width:col.width}})

# Backend access patterns coexisting
rg "'use server'|use server" -t ts -t tsx
rg "useQuery|useMutation|useSWR" -t tsx
rg "fetch\(|axios\." -t tsx

# Server/Client boundary (Next app router)
rg -l "'use client'" app/ 2>/dev/null | wc -l

# tailwind-merge / cn helper
rg "tailwind-merge|twMerge|\bcn\(" -t ts -t tsx
```

Adjust extensions to the project (`.jsx`, `.vue`, `.svelte` if relevant). Record the findings compactly — the rest of the skill keys off them.
